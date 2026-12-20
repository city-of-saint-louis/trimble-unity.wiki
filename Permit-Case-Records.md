Part of the [[Maintain Usage Guide|Maintain-Usage-Guide]]. Besides tasks, flags and fees, a Trimble Unity Permit case holds people, notes, conditions, instruments (bonds and liens), violations, comments and documents. This page reads, adds, edits, completes and removes each of them, and points out where Permit behaves in ways the API contracts don't say.

> **Tested live on 2026-12-19.** Every call on this page was run through the wrapper on the City's sandbox, on an open test case and on disposable `TU-TEST` cases. Only records the tests created were changed, and each was deleted afterwards. Twelve endpoints marked "No" in the tables below are **not in Trimble's published contracts**. The Permit case screens use them. The wrapper has generated methods for them from the first release after 1.3.0, built from contracts this project wrote from the screens' calls; expect that Trimble may change them without notice. On 1.3.0, call them with `tu.maintain.runRequest('Pll/<Group>/<Action>', inputs)` and the same inputs. The examples use the generated methods and `callNamed` from [[Calling Generated Endpoints|Maintain-Calling-Generated-Endpoints]].

## Before you start

**Look IDs up in the setup lists.** Condition kinds, violation kinds, instrument types and people roles are set up in Permit's admin site; the API cannot create them. Read them with:

```js
async function getCaseRecordSetup() {
  const active = ({ Value }) => (Value ?? []).filter(item => item.ExpiredFlag !== 'Y')
  const [conditions, violations, instrumentTypes, roles] = await Promise.all([
    tu.maintain.API.Pll.Conditions.All(),
    tu.maintain.API.Pll.Violations.All(),
    tu.maintain.API.Pll.InstrumentType.All(),
    tu.maintain.API.Pll.PeopleRole.All()
  ])
  return {
    conditions: active(conditions),           // ConditionId, ConditionCode, ConditionDesc, ConditionDetail
    violations: active(violations),           // ViolationId, ViolationType, ViolationDesc, FeeSetupId
    instrumentTypes: active(instrumentTypes), // InstTypeId, InstType, InstDesc
    roles: active(roles)                      // RoleId, RoleCode, RoleDesc, RequiredFields, PAFields
  }
}
```

None of the four is in Trimble's published contracts. The IDs differ between the sandbox and production, so look them up by code rather than hard-coding them.

**Know who is acting.** `AppliedBy`, `CompletedBy`, `Issuedby` and `ReleasedBy` hold a Maintain employee SID. For the integration login, `tu.maintain.employee.current()` resolves with `Value.EmployeeSid`. Where the tables say a field defaults to the caller, Permit fills it in when you leave it out.

**Completing is permanent.** Permit refuses to delete a completed condition or violation (`Completed Record: cannot be deleted`), and nothing in the API reopens one. Complete a record only when it is really resolved.

**Several calls report success for IDs that don't exist.** `CaseViolations.CompleteViolations`, `CaseObjectComments.Update` and `CaseObjectComments.Delete` answer `Status: 0` for an unknown ID. Read the record back if it matters.

## People

| Call | Does | In Trimble's contract |
| --- | --- | --- |
| `API.Pll.CasePeople.ByCaObjectId(caObjectId)` | Every person on a case, with their `Roles` | Yes |
| `API.Pll.CasePeople.Add(...)` | Put a person on a case | Yes |
| `API.Pll.CasePeople.Update(...)` | Replace a person's details | No |
| `API.Pll.CasePeople.UpdateRoles(CaPeopleId, RoleIds)` | Replace a person's roles | No |
| `API.Pll.CasePeople.Delete(caPeopleId)` | Remove one person | Yes |
| `API.Pll.CasePeople.Search(...)`, `SearchObject(...)` | Find people by name, role or case; IDs or records | Yes |

### Add a person

`Add` needs `CaObjectId` and `Name`. Roles go in `RoleIds`:

```js
async function addCasePerson(caObjectId, person, roleCode) {
  const { roles } = await getCaseRecordSetup()
  const role = roles.find(candidate => candidate.RoleCode === roleCode)
  if (!role) {
    throw new Error(`No active people role ${roleCode}`)
  }
  const { Value: added } = await callNamed(tu.maintain.API.Pll.CasePeople.Add, {
    CaObjectId: caObjectId,
    RoleIds: [role.RoleId],
    ...person
  })
  return added
}

await addCasePerson(caObjectId, {
  Name: 'TU-TEST Applicant',
  AddressLine1: '100 TEST ST',
  City: 'ST LOUIS',
  StateCode: 'MO',
  ZipCode: '63103',
  Email: 'tu-test@example.com'
}, 'APPLICANT')
```

Observed:

- **An unknown `RoleId` is not refused.** The person is saved with a role that has no `RoleCode`. That's why the example looks the role up first.
- Leaving `RoleIds` out adds a person with no roles.
- `AddToPeople: true` did not create a people-directory record; `PeopleId` stayed `null`.
- A role's `RequiredFields` (for example `name|address`) are what the Permit screens ask for. `Add` didn't enforce them.

### Edit a person

`CasePeople.Update` keeps the person's `CaPeopleId` and roles, but **every field you leave out is cleared**, including `Name` and the address. A call with only `CaPeopleId` and a new phone number left the person with a phone number and nothing else.

There is a second trap: `Update` takes the field names `Add` takes, `City` and `Company`, while `ByCaObjectId` reads them back as `CityName` and `CompanyName`. Send a record back exactly as you read it and the service ignores those two names, so the city and company are cleared.

So read the person, map the fields, and send everything back:

```js
async function updateCasePerson(caObjectId, caPeopleId, changes) {
  const { Value: people } = await tu.maintain.API.Pll.CasePeople.ByCaObjectId(caObjectId)
  const current = (people ?? []).find(person => person.CaPeopleId === caPeopleId)
  if (!current) {
    throw new Error(`Person ${caPeopleId} is not on case ${caObjectId}`)
  }
  const { Value: updated } = await callNamed(tu.maintain.API.Pll.CasePeople.Update, {
    CaPeopleId: current.CaPeopleId,
    CaObjectId: current.CaObjectId,
    Name: current.Name,
    AddressLine1: current.AddressLine1,
    AddressLine2: current.AddressLine2,
    AddressLine3: current.AddressLine3,
    City: current.CityName,
    StateCode: current.StateCode,
    ZipCode: current.ZipCode,
    CountryCode: current.CountryCode,
    Company: current.CompanyName,
    Email: current.Email,
    PhoneWork: current.PhoneWork,
    PhoneWorkExt: current.PhoneWorkExt,
    PhoneHome: current.PhoneHome,
    PhoneMobile: current.PhoneMobile,
    FaxNumber: current.FaxNumber,
    WebSiteUrl: current.WebSiteUrl,
    CommentText: current.CommentText,
    PeopleId: current.PeopleId,
    ...changes
  })
  return updated
}

await updateCasePerson(caObjectId, caPeopleId, { PhoneWork: '314-555-0100' })
```

`changes` uses the `Update` names, so a new city is `{ City: 'CLAYTON' }`. An unknown `CaPeopleId` gets HTTP 500 rather than an error response.

### Change roles

`UpdateRoles` sets the person's roles to exactly the list you send. Roles not listed are removed, and an empty list removes them all. To add a role, send the existing ones too:

```js
async function addRoleToCasePerson(person, roleId) {
  const roleIds = (person.Roles ?? []).map(role => role.RoleId)
  if (roleIds.includes(roleId)) {
    return person.Roles
  }
  const { Value: roles } = await tu.maintain.API.Pll.CasePeople.UpdateRoles(person.CaPeopleId, [...roleIds, roleId])
  return roles
}
```

It resolves with the person's roles after the change. Like `Add`, it saves an unknown `RoleId` without complaint.

### Find and remove people

`CasePeople.Search` takes `Name`, `RoleCode`, `CaObjectId`, `Email` and the address fields, and returns `CaPeopleId`s; `Name` matched part of the name. `SearchObject` takes the same fields and returns the records. Both filter by `CaObjectId`.

`CasePeople.Delete(caPeopleId)` removes one person. The read includes login IDs of the staff who created and changed each record (`CreatedByLoginId` and so on); don't log them unless you need them.

## Notes

Case notes are internal notes on a case, separate from comments.

| Call | Does | In Trimble's contract |
| --- | --- | --- |
| `API.Pll.CaseNotes.ByCaObjectId(caObjectId)` | Every note on a case | Yes |
| `API.Pll.CaseNotes.Add(...)` | Add a note | Yes |
| `API.Pll.CaseNotes.Update(CaNotesId, Notes?, printOnCase?)` | Edit a note in place | No |
| `API.Pll.CaseNotes.Delete(caNotesId)` | Remove one note | Yes |
| `API.Pll.CaseNotes.Search(...)` | Find notes; returns `CaNotesId`s | Yes |

```js
const { Value: note } = await callNamed(tu.maintain.API.Pll.CaseNotes.Add, {
  CaObjectId: caObjectId,
  Notes: 'Applicant called about the review timeline.',
  printOnCase: 'N'
})

await tu.maintain.API.Pll.CaseNotes.Update(note.CaNotesId, 'Applicant called; review due Friday.', 'N')
```

Observed:

- `CommentId` links the note to a predefined comment, whose code is read back as `CommentCode`. An unknown `CommentId` is refused with `Comment Id is Invalid`.
- `printOnCase` is `'Y'` to print the note on the case and `'N'` not to.
- The Permit screen's edit sends all three `Update` fields, so do the same. An unknown `CaNotesId` is refused with `Case Type could not be identified.`

## Conditions

A condition is a requirement attached to a permit, such as "Erosion control in place before grading".

| Call | Does | In Trimble's contract |
| --- | --- | --- |
| `API.Pll.CaseCondition.ByCaObjectId(caObjectId)` | Every condition on a case | Yes |
| `API.Pll.CaseCondition.Add(...)` | Put a condition on a case | Yes |
| `API.Pll.CaseCondition.Update(CaConditionId, CompletedBy?, DateCompleted?, DefaultText?, DisciplineId?, Notes?, PrePostExistFlag?, TaskId?)` | Edit or complete a condition | No |
| `API.Pll.CaseCondition.Delete(caConditionId)` | Remove one condition that is not completed | No |
| `API.Pll.CaseCondition.DeleteByCaObjectId(caObjectId)` | Remove every condition on the case | Yes |
| `API.Pll.CaseCondition.Search(...)`, `SearchObject(...)` | Find conditions; IDs or records | Yes |

### Add a condition once

**A case can hold each condition kind only once.** Adding a `ConditionId` the case already has is refused with a raw database message about the unique index `IX_CA_OBJECT_ID_CONDITION_ID`. Check first:

```js
async function ensureCaseCondition(caObjectId, conditionId, notes) {
  const { Value: existing } = await tu.maintain.API.Pll.CaseCondition.ByCaObjectId(caObjectId)
  const found = (existing ?? []).find(condition => condition.ConditionId === conditionId)
  if (found) {
    return found
  }
  const { Value: added } = await callNamed(tu.maintain.API.Pll.CaseCondition.Add, {
    CaObjectId: caObjectId,
    ConditionId: conditionId,
    Notes: notes
  })
  return added
}
```

`AppliedBy` defaults to the caller and `DateApplied` to now. `DefaultText` holds the condition's wording on this case. An unknown `ConditionId` is refused with `Condition Id is invalid`.

### Edit, complete and remove a condition

`Update` changes only the fields you send. Send `CompletedBy` and `DateCompleted` to complete the condition:

```js
await tu.maintain.API.Pll.CaseCondition.Update(caConditionId, undefined, undefined, undefined, undefined, 'Silt fence inspected.')

const { Value: me } = await tu.maintain.employee.current()
await tu.maintain.API.Pll.CaseCondition.Update(caConditionId, me.EmployeeSid, new Date().toISOString())
```

`CaseCondition.Delete(caConditionId)` removes one condition that is not completed. A completed one is refused with `Completed Record: cannot be deleted`. `DeleteByCaObjectId` removes every condition on the case, so don't use it to remove just one.

For unknown IDs, `Update` is refused with `Applied By is null.` and `Delete` gets HTTP 500.

## Instruments and releases

An instrument is a bond, lien or similar security held against a case. A release returns part of it.

| Call | Does | In Trimble's contract |
| --- | --- | --- |
| `API.Pll.CaseInstrument.ByCaObjectId(caObjectId)` | Every instrument on a case, with `AmountReleased` | Yes |
| `API.Pll.CaseInstrument.Add(...)` | Add an instrument | Yes |
| `API.Pll.CaseInstrument.Update(CaInstrumentId, Amount?, DateExpire?, InstTypeId?, ...)` | Edit an instrument in place | No |
| `API.Pll.CaseInstrument.Delete(caInstrumentId)` | Remove one instrument that has no releases | Yes |
| `API.Pll.CaseInstReleases.Add(...)` | Release part of an instrument | Yes |
| `API.Pll.CaseInstReleases.Search(...)` | Find releases; returns `CaInstReleasesId`s | Yes |
| `API.Pll.CaseInstReleases.SearchObject(...)` | The same search, returning release records | No |
| `API.Pll.CaseInstReleases.Delete(caInstReleasesId)` | Remove one release | Yes |

### Add and edit an instrument

`Add` needs `Amount`, `CaObjectId`, `DateExpire` and `InstTypeId`:

```js
const { Value: bond } = await callNamed(tu.maintain.API.Pll.CaseInstrument.Add, {
  CaObjectId: caObjectId,
  InstTypeId: bondTypeId,
  Amount: 1000,
  DateExpire: '2027-12-31T00:00:00',
  SerialNumber: 'TU-TEST-1',
  Company: 'TU-TEST Surety'
})

await tu.maintain.API.Pll.CaseInstrument.Update(bond.CaInstrumentId, 1500)
```

Observed: a `DateExpire` in the past is accepted. An unknown `InstTypeId` is refused with `Inst Type Id is Invalid`. `Update` changes only the fields you send. For an unknown `CaInstrumentId` it is refused with `Case Number is null.`

### Release part of an instrument

`CaseInstReleases.Add` needs `AmountReleased`, `CaInstrumentId`, `DateReleased`, `PercentReleased` and `ReleasedBy`:

```js
const { Value: me } = await tu.maintain.employee.current()
await callNamed(tu.maintain.API.Pll.CaseInstReleases.Add, {
  CaInstrumentId: bond.CaInstrumentId,
  AmountReleased: 250,
  PercentReleased: 0,
  DateReleased: new Date().toISOString(),
  ReleasedBy: me.EmployeeSid
})
```

Observed:

- **`PercentReleased` is required but ignored.** Permit works the percentage out from `AmountReleased` and the instrument's `Amount`. Sending 25 for 250 of 1,500 saved 16.67.
- Each release adds to the instrument's `AmountReleased`.
- A release that would take the total past the instrument's `Amount` is refused with `Total Amount Released Exceeds the Amount.`

To list an instrument's releases as records:

```js
const { Value } = await tu.maintain.API.Pll.CaseInstReleases.SearchObject(undefined, undefined, caInstrumentId)
const releases = Value ?? []
```

`SearchObject` resolves with **`null` rather than an empty array** when nothing matches. With no search field, it lists every release in the tenant.

### Remove an instrument

An instrument with releases can't be deleted: `Delete` is refused with a foreign-key error. Delete the releases first:

```js
async function deleteInstrument(caInstrumentId) {
  const { Value: releaseIds } = await tu.maintain.API.Pll.CaseInstReleases.Search(undefined, undefined, caInstrumentId)
  for (const caInstReleasesId of releaseIds ?? []) {
    await tu.maintain.API.Pll.CaseInstReleases.Delete(caInstReleasesId)
  }
  await tu.maintain.API.Pll.CaseInstrument.Delete(caInstrumentId)
}
```

Deleting releases erases the record that money was returned. If staff need that history, keep the instrument.

## Violations

| Call | Does | In Trimble's contract |
| --- | --- | --- |
| `API.Pll.CaseViolations.ByCaObjectId(caObjectId)` | Every violation on a case | Yes |
| `API.Pll.CaseViolations.Add(...)` | Issue a violation | Yes |
| `API.Pll.CaseViolations.Update(...)` | Edit a violation in place | Yes |
| `API.Pll.CaseViolations.CompleteViolations(...)` | Complete a violation | Yes |
| `API.Pll.CaseViolations.Delete(caViolationId)` | Remove one violation that is not completed | Yes |
| `API.Pll.CaseViolations.Search(...)` | Find violations; returns `CaViolationId`s | Yes |

```js
const { Value: me } = await tu.maintain.employee.current()
const { Value: violation } = await callNamed(tu.maintain.API.Pll.CaseViolations.Add, {
  CaObjectId: caObjectId,
  ViolationId: violationKindId,
  DateIssued: new Date().toISOString(),
  ViolationText: 'Work started before permit issued.',
  RemedialText: 'Stop work until the permit is issued.'
})

await callNamed(tu.maintain.API.Pll.CaseViolations.Update, {
  CaViolationId: violation.CaViolationId,
  RemedialText: 'Stop work; apply for an after-the-fact permit.'
})

await callNamed(tu.maintain.API.Pll.CaseViolations.CompleteViolations, {
  CaViolationId: violation.CaViolationId,
  CompletedBy: me.EmployeeSid,
  DateCompleted: new Date().toISOString()
})
```

Observed:

- `Issuedby` defaults to the caller. An unknown `ViolationId` is refused with `Violation Id is Invalid`.
- A violation kind can have a fee setup linked to it (`FeeSetupId` in `Violations/All`). Adding such a violation **did not add the fee** to the case. Add it yourself if you need it; see [[Fees and Payments|Permit-Fees-and-Payments]].
- `Update` changes only the fields you send. Fields sent as `null` or empty are ignored too, so it can't undo a completion.
- `CompleteViolations` answers `Status: 0` for an unknown `CaViolationId`.
- **A completed violation can't be deleted** (`Completed Record: cannot be deleted`) or reopened. The only other way to remove it is `DeleteByCaObjectId`, which deletes every violation on the case. A test violation completed in the sandbox had to be left on the case for that reason.

## Comments

For most work, use the wrapper's helpers: `tu.maintain.comment.add({ recordType: 'Case', recordId, comment, email?, isPublic? })` and `tu.maintain.case.getComments(id, { publicOnly })`. `recordId` takes either the case's `CaObjectId` or its case number. The helper refuses a public comment without the commenter's email, by design.

To reply to, edit or delete comments, use `CaseObjectComments` directly:

| Call | Does | In Trimble's contract |
| --- | --- | --- |
| `API.Pll.CaseObjectComments.ByCaObjectId(caObjectId)` | Every comment on a case | Yes |
| `API.Pll.CaseObjectComments.Add(...)` | Add a comment or reply | Yes |
| `API.Pll.CaseObjectComments.Update(CaObjectCommentId, Commenttext, PAVisibleFlag)` | Edit a comment's text and visibility | Yes |
| `API.Pll.CaseObjectComments.Delete(CaObjectCommentIds)` | Remove comments | Yes |

```js
const { Value: parent } = await callNamed(tu.maintain.API.Pll.CaseObjectComments.Add, {
  CaObjectId: caObjectId,
  CommentText: 'Plans received.',
  PAVisibleFlag: 'N'
})
await callNamed(tu.maintain.API.Pll.CaseObjectComments.Add, {
  CaObjectId: caObjectId,
  CommentText: 'Reviewer assigned.',
  ParentCommentId: parent.CaObjectCommentId,
  PAVisibleFlag: 'N'
})

await tu.maintain.API.Pll.CaseObjectComments.Update(parent.CaObjectCommentId, 'Plans received and logged.', 'Y')
```

Observed:

- `PAVisibleFlag` is `'Y'` for a comment the public can see and `'N'` for an internal one.
- The `CaObjectCommentId` that `Add` returns is the `CommentId` that `ByCaObjectId` reads back. The read names the text `Comments`.
- **Send `PAVisibleFlag` with every `Update`.** Leaving it out is refused with a database error, because the column does not allow nulls. Note the lower-case t in `Commenttext`.
- **A comment with replies can't be deleted**: `Delete` is refused with `CommentHasReplies` in `ErrorMessages`, even when the replies are in the same call. Delete the replies first, in a separate call:

```js
await tu.maintain.API.Pll.CaseObjectComments.Delete(replyIds)
await tu.maintain.API.Pll.CaseObjectComments.Delete([parentId])
```

## Documents

| Call | Does | In Trimble's contract |
| --- | --- | --- |
| `API.Pll.CaseRelDocs.ByCaObjectId(caObjectId)` | Every document on a case | Yes |
| `runUploadRequest('Pll/CaseRelDocs/Add', form)` | Upload a file to a case | Yes (as JSON; the upload form isn't described) |
| `API.Pll.CaseRelDocs.Update(CaRelDocId, CommentText?, Description?, LabelText?, Title?)` | Label or describe a document | No |
| `API.Pll.CaseRelDocs.DownloadCaRelDocs(CaRelDocsId, Thumbnail?)` | Download a document | Yes |
| `API.Pll.CaseRelDocs.Delete(CaRelDocId)` | Remove one document | Yes |

`permit.submitCase` uploads and labels documents for you; see [[Case Intake|Permit-Case-Intake]]. To attach a file to an existing case yourself:

```js
async function attachToCase(caObjectId, fileName, bytes, type, label) {
  const form = new FormData()
  form.append('file', new Blob([bytes], { type }), fileName)
  form.append('data', JSON.stringify({ CaObjectId: caObjectId, DocName: fileName, LocationType: '' }))
  const { files } = await tu.maintain.runUploadRequest('Pll/CaseRelDocs/Add', form)
  const caRelDocId = Number(files[0].reldocsId)
  if (label) {
    await tu.maintain.API.Pll.CaseRelDocs.Update(caRelDocId, undefined, undefined, label)
  }
  return caRelDocId
}
```

Observed:

- The upload answers a `files` list (each with `reldocsId`, `name`, `size` and a download URL) instead of the usual `Value`. **`reldocsId` is a string**, while reads return the ID as a number, hence the `Number(...)` above.
- Some file types are refused, `.exe` among them (`The file type ".exe" is not permitted for security reasons.`).
- The plain JSON `CaseRelDocs.Add` was refused with `File name is required.` even with `Filename`, `Url` and `Comments` filled in, so it could not add a link to a case.
- **`LabelText` is not checked** against the template's document labels: any text is saved. Staff use labels to see which required documents are present, so match the label exactly. Labelling needs a login whose role has the "Related Documents - Edit" permission.
- `Update` changes only the fields you send. `ByCaObjectId` reads `CommentText` back as `Comments`, and the document's ID as `ReldocsId`.
- `Size` read `0` for every file in `ByCaObjectId`, so don't rely on it.

### Download a document

```js
const content = await tu.maintain.API.Pll.CaseRelDocs.DownloadCaRelDocs(caRelDocId, false)
```

**Pass `false` for `Thumbnail`.** Left out, or `true`, the call returns a small PNG preview, not the file. With `false`, a text file came back byte for byte. The file's content is the resolved value; there is no `Status` envelope. `tu.maintain.runDownloadRequest('Pll/CaseRelDocs/Download', { CaRelDocsId: caRelDocId })` returns the file too; it is the download URL the upload answers with.

## See also

- [[Permit Case Flags|Permit-Case-Flags]]
- [[Permit Workflow Tasks|Permit-Workflow-Tasks]]
- [[Permit Fees and Payments|Permit-Fees-and-Payments]]
- [[Permit Case Intake|Permit-Case-Intake]]
