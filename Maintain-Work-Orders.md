Part of the [[Maintain Usage Guide|Maintain-Usage-Guide]].

Work order search has no service request filter. Get a request's work orders with `service_request.getLinkedWorkOrders`, and reach work orders created from its inspections through activity links. Asset lookups use `workorder.search` with `EntityType` and `EntityUids`.

Work orders have two identifiers. `workorder.getById` picks the endpoint from the type you pass, and you cannot mix the two in one call:

| Identifier | Type | Example | `getById` calls |
| --- | --- | --- | --- |
| `WorkOrderId` | string | `'WO-100'` | `Ams/WorkOrder/ByIds` |
| `WorkOrderSid` | number | `1234` | `Ams/WorkOrder/BySids` |

## By linked service request

`service_request.getLinkedWorkOrders` returns `{ RequestId, WorkOrderId, WorkOrderSid }` for each work order linked to the request:

```js
async function getWorkOrdersLinkedToRequest(requestId) {
  const { Value: links } = await tu.maintain.service_request.getLinkedWorkOrders(requestId)
  if (!links?.length) {
    return []
  }
  const workOrderSids = links.map(link => link.WorkOrderSid)
  const { Value: workOrders } = await tu.maintain.workorder.getById(workOrderSids)
  return workOrders
}
```

## Through the request's inspections

When a crew inspects first and opens the work order from the inspection, the work order may be linked to the inspection rather than the request. Follow the chain:

1. Find the request's inspections with `inspection.search({ RequestId: [requestId] })`.
2. Read each inspection's activity links with the generated `API.General.ActivityLink.ByActivitySids`, since no helper reads links.
3. Keep the links whose other end is a work order, and load those work orders by SID.

```js
const { ActivityLinkActivityType } = tu.maintain.tuEnums

async function getWorkOrdersThroughInspections(requestId) {
  const { Value: inspectionIds } = await tu.maintain.inspection.search({ RequestId: [requestId] })
  if (!inspectionIds?.length) {
    return []
  }

  const { Value: links } = await tu.maintain.API.General.ActivityLink.ByActivitySids(
    inspectionIds,
    ActivityLinkActivityType.Inspection
  )
  const workOrderSids = new Set()
  for (const link of links ?? []) {
    if (link.DestType === ActivityLinkActivityType.WorkOrder) {
      workOrderSids.add(link.DestSid)
    }
    if (link.SourceType === ActivityLinkActivityType.WorkOrder) {
      workOrderSids.add(link.SourceSid)
    }
  }
  if (workOrderSids.size === 0) {
    return []
  }

  const { Value: workOrders } = await tu.maintain.workorder.getById([...workOrderSids])
  return workOrders
}
```

To cover both paths, run the two functions with `Promise.all` and merge the results on `WorkOrderSid`. Each link also carries `LinkType` (`Parent`, `Related` or `RequiredBy` in `tuEnums.ActivityLinkType`) if you only want one kind.

## By asset ID

`workorder.search` returns `WorkOrderId` strings, which `getById` sends to `WorkOrder/ByIds`:

```js
async function getWorkOrdersForAsset(entityType, entityUid) {
  const { Value: workOrderIds } = await tu.maintain.workorder.search({
    EntityType: entityType,
    EntityUids: [entityUid]
  })
  if (!workOrderIds?.length) {
    return []
  }
  const { Value: workOrders } = await tu.maintain.workorder.getById(workOrderIds)
  return workOrders
}
```

Narrow it with `Status` (an array) or `MaxResults`. For a summary list rather than full records, `tu.maintain.asset.getWorkOrders(entityType, entityUid)` returns the asset's work order history.

## Related helpers

- `workorder.getEntities(workOrderIds)`: the assets on a work order
- `workorder.getTasks(workOrderIds)`
- `workorder.getComments(id, { publicOnly: true })`
- `service_request.linkWorkOrder(requestId, workOrderSid)`: add a Related link

## See also

- [[Work Order Costs (Equipment, Labor and Material)|Maintain-Work-Order-Costs]]
- [[Service Requests|Maintain-Service-Requests]]
- [[Queries and Saved Searches|Maintain-Queries-and-Saved-Searches]]
