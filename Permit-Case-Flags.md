Part of the [[Maintain Usage Guide|Maintain-Usage-Guide]]. A case flag is a marker staff see on a Trimble Unity Permit case, such as "Stop work order", "Code violation on file" or "Taxes due", with a severity, notes, and dates for when it was applied and completed. This page lists flag kinds and severities, then reads, adds, edits, completes and removes flags.

> **Tested live on 2026-12-19.** On the City's sandbox with release 1.3.0, a `TAXES_DUE` flag kind was set up in Permit's admin site, and a person added, edited, completed and removed flags on a case in the Permit screens while the browser recorded the API calls those screens made. Every example on this page was then run through the wrapper on a disposable `TU-TEST` case, deleted afterwards. Five endpoints, `Pll/Flags/All`, `Pll/FlagSeverity/All`, `Pll/CaseFlags/Update`, `Pll/CaseFlags/UpdateFlagToComplete` and `Pll/CaseFlags/SearchObject`, are **not in Trimble's published contracts**. The wrapper has generated methods for them from the first release after 1.3.0, built from contracts this project wrote from the screens' calls; expect that Trimble may change them without notice. On 1.3.0, call them with `tu.maintain.runRequest` and the same inputs. The examples use the generated methods and `callNamed` from [[Calling Generated Endpoints|Maintain-Calling-Generated-Endpoints]].

## The endpoints

| Call | Does | In Trimble's contract |
| --- | --- | --- |
| `API.Pll.Flags.All()` | Every flag kind set up in Permit | No |
| `API.Pll.FlagSeverity.All()` | Every allowed severity | No |
| `API.Pll.CaseFlags.ByCaObjectId(caObjectId)` | Every flag on a case | Yes |
| `API.Pll.CaseFlags.Add(...)` | Put a flag on a case | Yes |
| `API.Pll.CaseFlags.Update(CaFlagId, CompletedBy?, DateCompleted?, Notes?, Severity?)` | Edit or complete a flag in place | No |
| `API.Pll.CaseFlags.UpdateFlagToComplete(CaFlagId, CompletedBy?, DateCompleted?)` | Complete a flag | No |
| `API.Pll.CaseFlags.Delete(caFlagId)` | Remove one flag that is not completed | Yes |
| `API.Pll.CaseFlags.DeleteByCaObjectId(caObjectId)` | Remove every flag from a case, completed or not | Yes |
| `API.Pll.CaseFlags.Search(CaFlagId?, Flag?, FlagDesc?)` | Find case flags on any case by code or description; returns `CaFlagId`s | Yes |
| `API.Pll.CaseFlags.SearchObject(CaFlagId?, Flag?, FlagDesc?)` | The same search, returning flag records | No |

## How a flag is identified

| Field | What it is |
| --- | --- |
| `FlagId` | The kind of flag, as set up in Permit's admin site. The same on every case |
| `Flag`, `FlagDesc` | That kind's code and description |
| `CaFlagId` | One flag on one case. Use it to edit or delete |
| `CaObjectId` | The case |

`AppliedBy`, `CompletedBy` and `ModifiedBy` hold a Maintain employee SID. For the integration login, `tu.maintain.employee.current()` resolves with `Value.EmployeeSid`.

## Flag kinds and severities

Flag kinds are set up in Permit's admin site; the API cannot create them. List them, and the severities, with:

```js
async function getFlagSetup() {
  const [{ Value: kinds }, { Value: severities }] = await Promise.all([
    tu.maintain.API.Pll.Flags.All(),
    tu.maintain.API.Pll.FlagSeverity.All()
  ])
  return {
    kinds: (kinds ?? []).filter(kind => kind.ExpiredFlag !== 'Y'),
    severities: (severities ?? []).map(severity => severity.Severity)
  }
}
```

Each kind has `FlagId`, `Flag`, `FlagDesc`, a default `Severity`, `ExpiredFlag`, `AnonymousFlag`, `RegisteredFlag` and `DisciplineId`. Each severity has `Severity` (the code to send) and `SeverityDesc`.

The sandbox's severities, which come with Permit:

| `Severity` | `SeverityDesc` |
| --- | --- |
| `CASE` | Case Level Hold |
| `CASE STOP` | Case Type Restriction |
| `CONDITION` | Conditional permit HOLD - changes ok |
| `DISCIPLINE` | Will Accept One Discipline Code |
| `FLAG` | Notification or Informational flag only |
| `INSPECTION` | Depends On Severity |
| `LANDLOCK` | Applied To Land Objects |
| `VIEWSTOP` | Stop view of transaction data |

Look the `FlagId`s up once and keep them in your configuration; they differ between the sandbox and production.

## Read a case's flags

```js
async function getCaseFlags(caObjectId) {
  const { Value: flags } = await tu.maintain.API.Pll.CaseFlags.ByCaObjectId(caObjectId)
  return flags ?? []
}

const isActive = flag => !flag.DateCompleted
```

Each flag has `CaFlagId`, `FlagId`, `Flag`, `FlagDesc`, `Severity`, `Notes`, `DateApplied`, `AppliedBy`, `DateCompleted`, `CompletedBy`, `DisciplineId`, the case's number, name, type and status, and the usual created and modified fields. A flag with a `DateCompleted` is completed but stays on the case.

The read also includes the login IDs of the staff who applied, completed and modified the flag (`AppliedByLoginId` and so on). These identify people, so don't log or copy them unless you need them.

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
  flagId: TAXES_DUE_FLAG_ID,
  severity: 'CASE STOP',
  notes: 'Taxes overdue on this parcel.'
})
```

Observed:

- Any severity from `FlagSeverity/All` is accepted, not only the kind's default; `FLAG` was accepted on a kind whose default is `CASE STOP`.
- A severity not on that list is refused with `Status: 1` and `Severity is invalid.` in `Message` (`ErrorMessages` empty). A `FlagId` that does not exist adds `Flag Id is Invalid.`
- The Permit screen sends the same `Add`, with the person's SID as `AppliedBy`.

### Add a flag only once

`Add` does not check for an existing flag of the same kind: adding the same kind twice gave the case two flags. An integration that runs twice can flag a case twice, so check first:

```js
async function ensureCaseFlag(caObjectId, flag) {
  const flags = await getCaseFlags(caObjectId)
  const existing = flags.find(candidate => candidate.FlagId === flag.flagId && isActive(candidate))
  return existing ?? addCaseFlag(caObjectId, flag)
}
```

## Edit a flag

`CaseFlags.Update` changes a flag in place and keeps its `CaFlagId`. Send the `CaFlagId` and the fields to change; fields you leave out keep their values:

```js
async function updateCaseFlag(caFlagId, changes) {
  const { Value: updated } = await callNamed(tu.maintain.API.Pll.CaseFlags.Update, { CaFlagId: caFlagId, ...changes })
  return updated
}

await updateCaseFlag(caFlagId, { Notes: 'Taxes overdue; owner contacted 2026-12-19.' })
await updateCaseFlag(caFlagId, { Severity: 'FLAG' })
```

Observed: a call with only `CaFlagId` and `Notes`, or only `CaFlagId` and `Severity`, changed just that field. `Update` checks the severity as `Add` does (`Severity is invalid.`). Permit fills in `ModifiedBy` and `DateModified`. The Permit screen's edit uses this same call.

Fields sent as `null` are ignored too, so `Update` cannot undo a completion. A `CaFlagId` that does not exist is refused with `Ca Flag Id is null.`

`callNamed` throws on a misspelt field name, because it checks names against the method's inputs. With `runRequest` on 1.3.0, a misspelt field is sent and silently ignored, so read the flag back if the change matters.

### Complete a flag

Completing is an edit that sets `CompletedBy` and `DateCompleted`:

```js
async function completeCaseFlag(caFlagId, note) {
  const { Value: me } = await tu.maintain.employee.current()
  const changes = { CompletedBy: me.EmployeeSid, DateCompleted: new Date().toISOString() }
  if (note) {
    changes.Notes = note
  }
  return updateCaseFlag(caFlagId, changes)
}
```

`Notes` replaces the existing notes; read the flag first and append if you want to keep them.

The Permit screen's "complete" action uses `CaseFlags.UpdateFlagToComplete(caFlagId, completedBy, dateCompleted)`. It works, but it answers `Status: 0` even for a `CaFlagId` that does not exist, and its response echoes the inputs rather than the saved flag, so `Update` is the safer choice. The Permit screen sends a date only, so flags completed there show midnight local time in `DateCompleted`.

## Remove flags

```js
// One flag that is not completed
await tu.maintain.API.Pll.CaseFlags.Delete(caFlagId)

// Every flag on the case, completed or not: use with care
await tu.maintain.API.Pll.CaseFlags.DeleteByCaObjectId(caObjectId)
```

Observed:

- **A completed flag cannot be deleted.** `Delete` refuses with `Status: 1` and `Completed Record: cannot be deleted`, through the API and in the Permit screen alike. Completing a flag is how Permit keeps its history.
- `DeleteByCaObjectId` removed completed flags along with the rest.

Deleting cannot be undone, and a deleted flag leaves no trace on the case. If staff need the history, complete the flag instead.

## Find cases with a flag

`CaseFlags.Search` filters case flags on every case by the flag's code (`Flag`) or description (`FlagDesc`) and returns `CaFlagId`s, not cases. `CaseFlags.SearchObject(undefined, 'TAXES_DUE')` takes the same filters and returns the flag records instead, each with its `CaObjectId` and `CaseNumber`. Pass `Flag` as one string: an array makes the service answer HTTP 500. `FlagDesc` matches part of the description. Neither call filters by case: a `CaObjectId` input is ignored, so filter the results yourself. For richer filters, use a Permit saved search built in Maintain (`Ams/Search/PllSaved` and `Ams/Search/Execute`) or the query language; see [[Queries and Saved Searches|Maintain-Queries-and-Saved-Searches]].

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

When the violation closes, call `completeCaseFlag` for each `caFlagId` you recorded. The `CaFlagId` does not change when a flag is edited or completed, so the stored IDs stay valid.

## See also

- [[Permit Case Records|Permit-Case-Records]]
- [[Permit Workflow Tasks|Permit-Workflow-Tasks]]
- [[Permit Fees and Payments|Permit-Fees-and-Payments]]
- [[Permit Case Intake|Permit-Case-Intake]]
