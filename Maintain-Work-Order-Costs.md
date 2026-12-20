Part of the [[Maintain Usage Guide|Maintain-Usage-Guide]]. Equipment, labor and material (ELM) costs record what a job used: who worked on it and for how long, which vehicles and tools ran, and which stock was issued. This page reads, adds and removes them on work orders, and covers the inspection and service request equivalents.

> **What has been checked.** Inputs on this page come from Trimble's contracts in `test/contracts/maintain/ams-{labor,equipment,material}-cost.openapi.json`. The live contract tests read costs from the City's sandbox, but every add was refused there for lack of a real work order or permission (see [Permissions](#permissions-and-common-refusals)), so no cost has been added end to end through the wrapper yet. Try your first adds on a sandbox work order.

## What is available

| Task | Labor | Equipment | Material |
| --- | --- | --- | --- |
| Read a work order's costs | `cost.getWorkOrderLabor(sid)` | `cost.getWorkOrderEquipment(sid)` | `cost.getWorkOrderMaterial(sid)` |
| Add to a work order | `cost.addWorkOrderLabor({...})` | `API.Ams.EquipmentCost.AddWorkOrderCosts` | `cost.addWorkOrderMaterial({...})` |
| Delete from a work order | `API.Ams.LaborCost.DeleteWorkOrderCosts` | `API.Ams.EquipmentCost.DeleteWorkOrderCosts` | `API.Ams.MaterialCost.DeleteWorkOrderCosts` |
| Inspection costs | `cost.getInspectionLabor`, `cost.addInspectionLabor` | `API.Ams.EquipmentCost.InspectionCostsByInspection`, `AddInspectionCosts` | none |
| Service request costs | `cost.getServiceRequestLabor`, `API.Ams.LaborCost.AddRequestCosts` | `API.Ams.EquipmentCost.RequestCostsByRequest`, `AddRequestCosts` | none |

No endpoint updates a cost. To correct one, delete it and add it again.

Every add and read also takes `Estimated`. Maintain keeps estimated and actual costs separately: leave `Estimated` out (or `false`) for actual costs, and pass `true` to read or write the estimate.

## Identify the work order

Every work order add needs **both** the work order's `WorkOrderId` (string, such as `'WO-100'`) and its `WorkOrderSid` (number). The contract marks both required, and the generated methods throw if either is missing. If you have one, `workorder.getById` gives you the other:

```js
async function getWorkOrderKeys(idOrSid) {
  const { Value: [workOrder] } = await tu.maintain.workorder.getById([idOrSid])
  if (!workOrder) {
    throw new Error(`Work order ${idOrSid} was not found.`)
  }
  return { WorkOrderId: workOrder.WorkOrderId, WorkOrderSid: workOrder.WorkOrderSid }
}
```

The `cost.get…` helpers take the `WorkOrderSid`.

## Read a work order's costs

```js
async function getWorkOrderCosts(workOrderSid) {
  const [labor, equipment, material] = await Promise.all([
    tu.maintain.cost.getWorkOrderLabor(workOrderSid),
    tu.maintain.cost.getWorkOrderEquipment(workOrderSid),
    tu.maintain.cost.getWorkOrderMaterial(workOrderSid)
  ])
  const sum = rows => (rows ?? []).reduce((total, row) => total + (row.Cost ?? 0), 0)
  return {
    labor: labor.Value,
    equipment: equipment.Value,
    material: material.Value,
    totals: { labor: sum(labor.Value), equipment: sum(equipment.Value), material: sum(material.Value) }
  }
}
```

Each row has its own ID (`LaborCostId`, `EquipmentCostId` or `MaterialCostId`, which you need to delete it), `Cost`, `TransDate`, the work order and task it is on (`WorkOrderSid`, `WOTaskId`, `TaskName`), the asset (`EntityType`, `EntityUid`) and `AcctNum`. Then:

- Labor: `LaborName`, `LaborSid`, `LaborType`, `Hours`, `StartDate`, `FinishDate`, the cost split (`RegularCost`, `OvertimeCost`, `HolidayCost`, `BenefitCost`, `OverheadCost` and so on) and `LaborCostDetails` by cost code.
- Equipment: `EquipmentSid`, `EquipmentUid`, `Description`, `HoursRequired`, `UnitsRequired`, `InitialRead`, `FinalRead`, `OperatorId`.
- Material: `MaterialSid`, `MaterialUid`, `Description`, `UnitsRequired`, `Source`, `StockModified`.

The helpers send only `WorkOrderSids` to the `…CostsByWorkOrder` endpoints, although the contract lists `WorkOrderIds` as required too. To read the costs of several work orders in one call, use `runRequest` the same way:

```js
const { Value: laborRows } = await tu.maintain.runRequest('Ams/LaborCost/WorkOrderCostsByWorkOrder', {
  WorkOrderSids: [1234, 1235, 1236]
})
```

For a single total per work order rather than rows, `API.General.CostSummary` has summary endpoints; check its inputs on the docs site.

## Add labor

Labor needs `Hours`, the work order keys, **who** (`EmployeeSids` or `ContractorSids`), and **how it is costed**: either `EmployeeCostCodes`, or at least one of the rate flags `EmployeeRegular`, `EmployeeOvertime`, `EmployeeHoliday`, `EmployeeShiftDiff`, `EmployeeStandby`, `EmployeeBenefit`, `EmployeeOverhead` or `EmployeeOther` set to `true`. Without one of each, Maintain refuses the add.

```js
async function addRegularLabor(workOrderIdOrSid, employeeSids, hours, startDate, finishDate) {
  const keys = await getWorkOrderKeys(workOrderIdOrSid)
  const { Value: added } = await tu.maintain.cost.addWorkOrderLabor({
    ...keys,
    Hours: hours,
    EmployeeSids: employeeSids,
    EmployeeRegular: true,
    StartDate: startDate,   // ISO date-time strings
    FinishDate: finishDate
  })
  return added // the new labor cost rows
}

await addRegularLabor('WO-100', [42], 3.5, '2026-12-18T08:00:00', '2026-12-18T11:30:00')
```

`cost.addWorkOrderLabor` passes the object straight to `Ams/LaborCost/AddWorkOrderCosts`, so the names are the contract's. Useful extras:

| Input | Effect |
| --- | --- |
| `EmployeeCostCodes` | Cost by these codes instead of the rate flags. `API.Ams.LaborCost.CostCodes(employeeSids)` lists the codes the employees can use |
| `EmployeeJobCode` | The job code to cost at; `API.Ams.LaborCost.JobCodes()` lists them |
| `EmployeeGroupId` | Cost a crew by group |
| `TaskIds` | Put the cost on these work order tasks (`WOTaskId`s from `workorder.getTasks`) |
| `Entities` | Put the cost on these assets of the work order |
| `AcctNum`, `Description` | Account number and a note |
| `ContractorSids`, with `ContractorHourly`, `ContractorOvertime`, `ContractorHoliday`, `ContractorPerUnit` or `ContractorFixed` + `ContractorFixedCost` | Contractor labor instead of employees |

### Overtime and regular hours in one go

Each add uses one set of rate flags, so split mixed hours into two adds:

```js
async function addShift(workOrderIdOrSid, employeeSid, regularHours, overtimeHours) {
  const keys = await getWorkOrderKeys(workOrderIdOrSid)
  const base = { ...keys, EmployeeSids: [employeeSid] }
  const results = []
  if (regularHours > 0) {
    results.push(await tu.maintain.cost.addWorkOrderLabor({ ...base, Hours: regularHours, EmployeeRegular: true }))
  }
  if (overtimeHours > 0) {
    results.push(await tu.maintain.cost.addWorkOrderLabor({ ...base, Hours: overtimeHours, EmployeeOvertime: true }))
  }
  return results
}
```

## Add equipment

Equipment has no add helper, so call the generated method. It needs the work order keys and either your own equipment (`EquipmentSids`) or a contractor's (`ContractorSids` with `ContractorEquipmentId`, `ContractorEquipmentDescription` and `ContractorEquipmentCost`), plus how much it was used:

```js
async function addEquipmentUse(workOrderIdOrSid, equipmentSid, hours, operatorSid) {
  const keys = await getWorkOrderKeys(workOrderIdOrSid)
  const { Value: added } = await callNamed(tu.maintain.API.Ams.EquipmentCost.AddWorkOrderCosts, {
    ...keys,
    EquipmentSids: [equipmentSid],
    Hours: hours,
    OperatorId: operatorSid,           // the employee who ran it; actual costs only
    StartDate: '2026-12-18T08:00:00',
    FinishDate: '2026-12-18T11:30:00'
  })
  return added
}
```

`callNamed` is on [[Calling Generated Endpoints|Maintain-Calling-Generated-Endpoints]]. Use `Units` for equipment charged per unit rather than per hour, and `InitialRead` and `FinalRead` for metered equipment such as a hydro-excavator's hour meter.

### Find the equipment

```js
// All equipment the login can see
const { Value: allEquipment } = await tu.maintain.API.Ams.Equipment.All(true)

// By description or ID
const { Value: equipmentSids } = await callNamed(tu.maintain.API.Ams.Equipment.Search, {
  Description: ['VACTOR'],
  MaxResults: 20
})
const { Value: equipment } = await tu.maintain.API.Ams.Equipment.ByIds(equipmentSids)
```

`Equipment.Search` returns `EquipmentSid`s; `ByIds` loads the records, with `EquipmentUid` and `Description`.

## Add material

Material needs `Units`, the work order keys, and either `MaterialSids` from the storeroom or a contractor's material (`ContractorSids` with `ContractorMaterialId`, `ContractorMaterialDescription` and `ContractorMaterialCost`):

```js
async function issueMaterial(workOrderIdOrSid, materialSid, units) {
  const keys = await getWorkOrderKeys(workOrderIdOrSid)
  const { Value: added } = await tu.maintain.cost.addWorkOrderMaterial({
    ...keys,
    MaterialSids: [materialSid],
    Units: units,
    TransDate: new Date().toISOString()
  })
  return added
}
```

Storeroom material can be issued from stock when it is added; `StockModified` on the cost row says whether it was. Other inputs:

| Input | Effect |
| --- | --- |
| `MaterialSerialIds` | For serialized material: the serial numbers to issue, keyed by `MaterialSid`. The `MaterialSid` must also be in `MaterialSids` |
| `CombineIssuesByMaterialSid` | Combine issues of the same material into one commit. Defaults to `true` |
| `Source` | Where the material came from |
| `TaskIds`, `Entities`, `AcctNum` | As for labor |

Find material with `API.Ams.Material.Search` (filters such as `Description` and `Category`, as arrays) and `API.Ams.Material.ByIds`, or list it with `API.Ams.Material.All(true)`.

## Delete a cost

Pass the row IDs from the read.

```js
await tu.maintain.API.Ams.LaborCost.DeleteWorkOrderCosts([laborCostId])
await tu.maintain.API.Ams.EquipmentCost.DeleteWorkOrderCosts([equipmentCostId])
await tu.maintain.API.Ams.MaterialCost.DeleteWorkOrderCosts([materialCostId])

// An estimated cost: pass Estimated: true
await tu.maintain.API.Ams.LaborCost.DeleteWorkOrderCosts([estimatedLaborCostId], true)
```

### Correct a labor entry

```js
async function correctLaborHours(workOrderSid, laborCostId, newHours) {
  const { Value: rows } = await tu.maintain.cost.getWorkOrderLabor(workOrderSid)
  const row = rows.find(candidate => candidate.LaborCostId === laborCostId)
  if (!row) {
    throw new Error(`Labor cost ${laborCostId} is not on work order ${workOrderSid}.`)
  }
  const keys = { WorkOrderId: row.WorkOrderId, WorkOrderSid: row.WorkOrderSid }
  const { Value: replacement } = await tu.maintain.cost.addWorkOrderLabor({
    ...keys,
    Hours: newHours,
    EmployeeSids: [row.LaborSid],
    EmployeeRegular: true,
    StartDate: row.StartDate,
    TaskIds: row.WOTaskId ? [row.WOTaskId] : undefined
  })
  await tu.maintain.API.Ams.LaborCost.DeleteWorkOrderCosts([laborCostId])
  return replacement
}
```

It adds the replacement before deleting the original, so a failed add leaves the original in place. The rate flag here is an assumption: set the one the original used. This sketch assumes the row is employee labor (`LaborSid` is an `EmployeeSid`); for contractor labor, use `ContractorSids` and the contractor flags.

## Inspections and service requests

The same pattern, with the activity's own ID and no work order keys:

```js
await tu.maintain.cost.addInspectionLabor({
  InspectionId: inspectionId,
  Hours: 1.5,
  EmployeeSids: [42],
  EmployeeRegular: true
})

await callNamed(tu.maintain.API.Ams.EquipmentCost.AddInspectionCosts, {
  InspectionId: inspectionId,
  EquipmentSids: [equipmentSid],
  Hours: 1.5
})

await callNamed(tu.maintain.API.Ams.LaborCost.AddRequestCosts, {
  RequestId: requestId,
  Hours: 0.5,
  EmployeeSids: [42],
  EmployeeRegular: true
})
```

Material costs exist only on work orders.

## Permissions and common refusals

Maintain checks the integration login's rights on each add. These are the messages the City's sandbox returned when the live tests called the adds:

| Message | Meaning |
| --- | --- |
| `EmployeeSidsAndContractorSidsAreNull` | A labor add had neither `EmployeeSids` nor `ContractorSids` |
| `NoPermissionToAddEquipmentToWorkorder` | The login's group may not add equipment to that work order |
| `NoPermissionToAddMaterialToWorkorder` | The login's group may not add material to that work order |

The sandbox gave the last two for a work order that does not exist, so they can also mean a wrong work order ID or SID, or one the login cannot see. Check the keys, then the group's work order cost permissions in Maintain.

A refused add rejects with Maintain's response body (`Status` not 0, with `ErrorMessages`); see [[Errors and Troubleshooting|Maintain-Errors-and-Troubleshooting]].

## See also

- [[Work Orders|Maintain-Work-Orders]] for finding work orders and their tasks
- [[Calling Generated Endpoints|Maintain-Calling-Generated-Endpoints]] for `callNamed` and `runRequest`
