Part of the [[Maintain Usage Guide|Maintain-Usage-Guide]]. A case flag is a marker staff see on a Trimble Unity Permit case, such as "Stop work order", "Code violation on file" or "Fees on hold", with a severity, notes, and dates for when it was applied and resolved. This page reads, adds, updates and removes flags.

> **Tested live on 2026-12-19, partly.** On the City's sandbox (release 1.3.0, a disposable `TU-TEST` case, deleted afterwards), `ByCaObjectId`, `Search` and `DeleteByCaObjectId` worked. `Add` could not be completed: the sandbox has no flag kinds set up, and the API has no way to create one, so every `FlagId` tried was refused. The add, update and resolve examples below follow the contract but have not yet saved a flag. Set up a flag kind in Permit's admin site and try them on a sandbox case before relying on them. Flags have no helper module; the examples use the generated methods and `callNamed` from [[Calling Generated Endpoints|Maintain-Calling-Generated-Endpoints]].

## The endpoints

| Endpoint | Does |
| --- | --- |
| `API.Pll.CaseFlags.ByCaObjectId(caObjectId)` | Every flag on a case |
| `API.Pll.CaseFlags.Add(...)` | Put a flag on a case |
| `API.Pll.CaseFlags.Delete(caFlagId)` | Remove one flag from a case |
| `API.Pll.CaseFlags.DeleteByCaObjectId(caObjectId)` | Remove every flag from a case |
| `API.Pll.CaseFlags.Search(CaFlagId?, Flag?, FlagDesc?)` | Find case flags by flag code or description; returns `CaFlagId`s |

There is **no update endpoint** in the published contract. To change a flag, add the changed flag and delete the old one, as shown in [Update a flag](#update-a-flag).

## How a flag is identified

| Field | What it is |
| --- | --- |
| `FlagId` | The kind of flag, as set up in Permit's admin site. The same on every case |
| `Flag`, `FlagDesc` | That kind's code and description |
| `CaFlagId` | One flag on one case. Use it to delete |
| `CaObjectId` | The case |

`AppliedBy` and `CompletedBy` hold a Maintain employee SID. For the integration login, `tu.maintain.employee.current()` resolves with `Value.EmployeeSid`.

## Read a case's flags

```js
async function getCaseFlags(caObjectId) {
  const { Value: flags } = await tu.maintain.API.Pll.CaseFlags.ByCaObjectId(caObjectId)
  return flags ?? []
}

const isActive = flag => !flag.DateCompleted
```

Each flag has `CaFlagId`, `FlagId`, `Severity`, `Notes`, `DateApplied`, `AppliedBy`, `DateCompleted`, `CompletedBy`, `DisciplineId` and the usual created and modified fields. A flag with a `DateCompleted` has been resolved but is still on the case; staff decide whether to delete resolved flags.

### Does a case have an active flag of a kind?

Integrations often need to stop before acting on a case with a hold on it:

```js
async function hasActiveFlag(caObjectId, flagId) {
  const flags = await getCaseFlags(caObjectId)
  return flags.some(flag => flag.FlagId === flagId && isActive(flag))
}

if (await hasActiveFlag(caObjectId, STOP_WORK_FLAG_ID)) {
  throw new Error('This case has an active stop-work flag; inspections cannot be scheduled online.')
}
```

## Find the `FlagId` and severity to use

`ByCaObjectId` returns `FlagId` but not the flag's code or description, and the published API has no list of flag kinds. Look them up once and keep the `FlagId`s in your configuration:

- **From a template:** `permit.getTemplateDefaults(busCaseId)` returns the template's raw default items, and their `Flags` list has each default flag's `FlagId`, `Flag`, `FlagDesc` and `Severity`:

  ```js
  const template = await tu.maintain.permit.getTemplateDefaults(busCaseId)
  const defaultFlags = (template.raw.defaultItems?.Flags ?? []).map(flag => ({
    flagId: flag.FlagId,
    code: flag.Flag,
    description: flag.FlagDesc,
    severity: flag.Severity
  }))
  ```

- **From a case staff have flagged:** read it with `ByCaObjectId` and copy the `FlagId` and `Severity`.
- **From Permit's admin site:** the flag setup lists each flag's ID.

`Severity` is a string whose allowed values are set up in Permit, and the contract does not list them. Copy a value from an existing flag rather than guessing.

Observed: Permit checks both. With no flag kinds on the sandbox, `Add` was refused with `Flag Id is Invalid.` and `Severity is invalid.` for every severity tried (`H`, `HIGH`, `High`, `MEDIUM`, `M`, `LOW`, `L`, `1`, `CRITICAL`, `WARNING`, `INFO`). The severity check may depend on the flag kind, so this does not show that those values are wrong in general. A refused add rejects with `Status: 1` and those lines in `Message`; `ErrorMessages` was empty.

## Add a flag

`Add` needs `AppliedBy`, `CaObjectId`, `DateApplied`, `FlagId` and `Severity`. `Notes`, `DisciplineId`, `CompletedBy` and `DateCompleted` are optional. It resolves with the new flag, including its `CaFlagId`.

```js
async function addCaseFlag(caObjectId, { flagId, severity, notes }) {
  const { Value: me } = await tu.maintain.employee.current()
  const { Value: added } = await callNamed(tu.maintain.API.Pll.CaseFlags.Add, {
    CaObjectId: caObjectId,
    FlagId: flagId,
    Severity: severity,
    AppliedBy: me.EmployeeSid,
    DateApplied: new Date().toISOString(),
    Notes: notes
  })
  return added
}

await addCaseFlag(caObjectId, {
  flagId: CODE_VIOLATION_FLAG_ID,
  severity: CODE_VIOLATION_SEVERITY,
  notes: 'Open violation 2026-000123 at this address.'
})
```

The constants are values from your site, found as described above.

### Add a flag only once

`Add` does not check for an existing flag of the same kind, so an integration that runs twice can flag a case twice. Check first:

```js
async function ensureCaseFlag(caObjectId, flag) {
  const flags = await getCaseFlags(caObjectId)
  const existing = flags.find(candidate => candidate.FlagId === flag.flagId && isActive(candidate))
  return existing ?? addCaseFlag(caObjectId, flag)
}
```

## Update a flag

With no update endpoint, an update is an add followed by a delete. Add first, so a failed add leaves the original flag in place:

```js
async function updateCaseFlag(caObjectId, caFlagId, changes) {
  const flags = await getCaseFlags(caObjectId)
  const current = flags.find(flag => flag.CaFlagId === caFlagId)
  if (!current) {
    throw new Error(`Flag ${caFlagId} is not on case ${caObjectId}.`)
  }

  const { Value: replacement } = await callNamed(tu.maintain.API.Pll.CaseFlags.Add, {
    CaObjectId: caObjectId,
    FlagId: current.FlagId,
    AppliedBy: current.AppliedBy,
    DateApplied: current.DateApplied,
    Severity: changes.severity ?? current.Severity,
    Notes: changes.notes ?? current.Notes,
    DisciplineId: current.DisciplineId ?? undefined,
    CompletedBy: changes.completedBy ?? current.CompletedBy ?? undefined,
    DateCompleted: changes.dateCompleted ?? current.DateCompleted ?? undefined
  })

  await tu.maintain.API.Pll.CaseFlags.Delete(caFlagId)
  return replacement
}
```

Things to know:

- The flag gets a new `CaFlagId`. If you stored the old one, store the new one.
- `AppliedBy` and `DateApplied` are copied, so the flag still shows who applied it and when. The created and modified fields show the integration and today.
- `?? undefined` turns a `null` from the read into an omitted input, because sending `null` can make Maintain answer HTTP 500.
- If the delete fails after the add succeeded, the case has both the old and the new flag. The function rejects; log the old `CaFlagId` and delete it by hand or in a later run. Do not simply retry the update, which would add a third.

### Resolve a flag

Resolving is the most common update: set `DateCompleted` and `CompletedBy`, and keep the notes:

```js
async function resolveCaseFlag(caObjectId, caFlagId, note) {
  const { Value: me } = await tu.maintain.employee.current()
  const flags = await getCaseFlags(caObjectId)
  const current = flags.find(flag => flag.CaFlagId === caFlagId)
  return updateCaseFlag(caObjectId, caFlagId, {
    completedBy: me.EmployeeSid,
    dateCompleted: new Date().toISOString(),
    notes: note ? `${current?.Notes ?? ''}\nResolved: ${note}`.trim() : undefined
  })
}
```

## Remove flags

```js
// One flag
await tu.maintain.API.Pll.CaseFlags.Delete(caFlagId)

// Every flag on the case: use with care
await tu.maintain.API.Pll.CaseFlags.DeleteByCaObjectId(caObjectId)
```

Deleting cannot be undone, and a deleted flag leaves no trace on the case. If staff need the history, resolve the flag instead.

## Find cases with a flag

`CaseFlags.Search` filters case flags by the flag's code (`Flag`) or description (`FlagDesc`) and returns `CaFlagId`s, not cases. To list the cases that carry a flag, use a Permit saved search built in Maintain (`Ams/Search/PllSaved` and `Ams/Search/Execute`) or the query language; see [[Queries and Saved Searches|Maintain-Queries-and-Saved-Searches]].

## A worked example: flag cases at an address with an open violation

A code enforcement system reports an open violation at an address. Flag that address's open permit cases, once:

```js
async function flagCasesForViolation(caObjectIds, violationNumber) {
  const results = []
  for (const caObjectId of caObjectIds) {
    try {
      const flag = await ensureCaseFlag(caObjectId, {
        flagId: CODE_VIOLATION_FLAG_ID,
        severity: CODE_VIOLATION_SEVERITY,
        notes: `Open violation ${violationNumber}.`
      })
      results.push({ caObjectId, caFlagId: flag.CaFlagId })
    } catch (error) {
      results.push({ caObjectId, error })
    }
  }
  return results
}
```

When the violation closes, call `resolveCaseFlag` for each `caFlagId` you recorded.

## See also

- [[Permit Workflow Tasks|Permit-Workflow-Tasks]]
- [[Permit Fees and Payments|Permit-Fees-and-Payments]]
- [[Permit Case Intake|Permit-Case-Intake]]
