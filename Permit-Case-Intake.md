Part of the [[Maintain Usage Guide|Maintain-Usage-Guide]]. Create a Permit case from a template with `permit.submitCase`, and find cases by the people on them. Once a case exists, see [[Permit Workflow Tasks|Permit-Workflow-Tasks]], [[Permit Case Flags|Permit-Case-Flags]] and [[Permit Fees and Payments|Permit-Fees-and-Payments]].

A permit case is built from a template (a business case, identified by its `BusCaseId`). The template decides which data details, people roles, addresses and documents a case needs. Read the template's expectation first, use it to build your intake form, then send the completed form with `permit.submitCase`, which creates the case, attaches its people, addresses and documents, and checks that Permit saved everything.

> Asset addresses (`assetId`, `assetType`, `featureAssetId` and `featureClass` on `addresses`) need release 1.3.0 or later. In 1.2.0, every address needs street fields.

## Read the template's expectation

`permit.getTemplateDefaults(busCaseId)` describes everything the template is configured with except its document labels. The labels have no helper, so read them with the generated `API.Pll.BusCaseDocLabel.GetByBusCaseId`. Run both together:

```js
async function getTemplateExpectation(busCaseId) {
  const [template, labelResponse] = await Promise.all([
    tu.maintain.permit.getTemplateDefaults(busCaseId),
    tu.maintain.API.Pll.BusCaseDocLabel.GetByBusCaseId(busCaseId)
  ])

  const details = []
  for (const group of template.dataGroups) {
    for (const detail of group.details) {
      details.push({
        code: detail.code,
        description: detail.description,
        helpText: detail.helpText,
        required: detail.required,
        inputs: detail.inputs,
        listValues: detail.listValues,
        groupCode: group.code,
        pickOneInGroup: group.selection === 'radio'
      })
    }
  }

  return {
    busCaseId,
    caseType: template.caseType,
    subType: template.subType,
    addressRequired: template.showAddress,
    details,
    roles: template.roles.map(role => ({
      code: role.code,
      roleId: role.roleId,
      description: role.description,
      required: role.required,
      requiredFields: role.requiredFields,
      visibleFields: role.visibleFields
    })),
    documentLabels: (labelResponse.Value ?? []).map(row => ({
      label: row.LabelText,
      required: row.RequiredFlag === 'Y'
    }))
  }
}
```

`getTemplateDefaults` makes five requests in parallel and rejects if any of them fails, so it never returns half a template. A `busCaseId` with no template behind it rejects with `API error: 500`, which looks the same as a real server fault, so check the ID first. No Permit operation looks a template up by its code: keep the `BusCaseId` in your configuration.

## How the expectation maps to a submission

Each part of the expectation becomes part of the submission you pass to `submitCase`. `submitCase` loads the same rules itself and checks the submission against them before sending anything; the last column is the issue code it reports when a rule is broken.

| Template expectation | Submission field | Rule | Issue code |
| --- | --- | --- | --- |
| `details[].required` | `dataDetails[code]` | A required detail needs a value for each of its inputs | `REQUIRED_DETAIL_MISSING` |
| `details[].inputs` | `dataDetails[code]` | One input: a plain value. Several inputs: an object keyed by input name, such as `{ yesNo: true, comment: '...' }` | `INVALID_DETAIL_VALUE` |
| `details[].code` | `dataDetails` keys | Every key must be a detail on the template | `UNKNOWN_DETAIL` |
| `details[].pickOneInGroup` | `dataDetails` | At most one detail in a radio group has a value | `RADIO_GROUP_MULTIPLE` |
| `roles[].required` | `people[].role` | At least one person has each required role, given as its code or `roleId` | `REQUIRED_ROLE_MISSING`, `UNKNOWN_ROLE` |
| `roles[].requiredFields` | `people[]` fields | `name`, `address`, `city`, `state`, `zip`, `email` and `phone` must be filled for that role. Any other field name gives only a warning | `REQUIRED_PERSON_FIELD_MISSING`, `UNKNOWN_REQUIRED_FIELD` |
| `addressRequired` | `addresses` | At least one address. The first is the master address | `ADDRESS_REQUIRED` |
| (every template) | `addresses[]` fields | Each address needs an asset (`assetId` and `assetType`) or a street address (`streetName` plus `streetNumber` or `crossStreet`). `field` names what is missing | `ADDRESS_INCOMPLETE` |
| `documentLabels[].required` | `documents[].label` | A document with each required label | `REQUIRED_DOCUMENT_MISSING` |
| `documentLabels[].label` | `documents[].label` | Every label must be one of the template's labels | `UNKNOWN_DOCUMENT_LABEL` |

Values by input name:

| Input | Value to send |
| --- | --- |
| `number`, `currency` | a finite number |
| `date` | an ISO date string, such as `'2026-12-18'` |
| `yesNo` | `true` or `false` (`'Y'` and `'N'` also work) |
| `list` | one of the detail's `listValues` |
| `multiList` | an array of the detail's `listValues` |
| any other input, such as `comment` | not type-checked by `submitCase`; usually a string |

`submitCase` also checks each file's type against Permit's allowed-attachment-types preference, and rejects empty files (`FILE_TYPE_NOT_ALLOWED`, `EMPTY_FILE`).

## Submit a case

Build the submission from your form, using the codes and labels the expectation gave you, and call `submitCase` with a cache folder:

```js
const CACHE_DIR = process.env.PERMIT_CACHE_DIR // an absolute path the service alone can read

async function submitPermit(form) {
  const result = await tu.maintain.permit.submitCase(
    {
      busCaseId: form.busCaseId,
      caseName: `Rear deck ${form.referenceNumber}`,
      location: form.siteAddress,
      addresses: [buildAddress(form)],
      people: [{ role: 'TUTAPPL', name: form.applicantName, address: form.applicantAddress }],
      dataDetails: {
        TUTDESC: form.workDescription,
        TUTSQFT: form.squareFeet,
        TUTSTART: form.startDate,
        TUTWORK: form.workType,
        TUTVAL: form.projectValue
      },
      documents: [{ label: 'TU Site Plan', fileName: 'site-plan.pdf', content: form.sitePlanBuffer }]
    },
    { cacheDir: CACHE_DIR, submissionId: form.referenceNumber }
  )
  return result
}

// Prefer the asset when the form has one; fall back to the street address.
function buildAddress(form) {
  if (form.assetId) {
    return { assetId: form.assetId, assetType: form.assetType }
  }
  return {
    streetNumber: form.streetNumber,
    streetName: form.streetName,
    streetType: form.streetType,
    city: form.city,
    state: form.state,
    zip: form.zip
  }
}
```

The codes in this example (`TUTAPPL`, `TUTDESC`, `TU Site Plan` and so on) belong to the City's sandbox test template, `TUTBLDGRES`. Use the ones your template's expectation lists.

Each address is a Permit case address, and the first one is the master address. Give the asset when you know it:

- **Asset (preferred):** `assetId` and `assetType`, always together. They are sent as Permit's `AssetId` and `AssetType`, and also as `FeatureAssetId` and `FeatureClass`, because in most cases `AssetId` is the same as `FeatureAssetId` and `AssetType` is the same as `FeatureClass`. When yours differ, pass `featureAssetId` or `featureClass` to send those instead. Street fields are optional with an asset, and are sent if you give them.
- **Street address:** `streetName`, plus `streetNumber` or `crossStreet`. `streetType`, `streetDirection`, `suite`, `city`, `state` and `zip` are optional. Permit stores the street number as a whole number, so send digits only.

Options:

- `cacheDir` (required): an absolute path. `submitCase` saves every submission there before sending it, so nothing is lost if a call fails partway. There is no default, because the folder holds residents' personal data and documents. See [[Permit Submission Retries|Permit-Submission-Retries]].
- `submissionId`: your own ID, such as your form's record ID: 1 to 100 letters, digits, `.`, `_` or `-`, starting with a letter or digit. Passing one stops a double submit: an ID already in the cache rejects with `SUBMISSION_EXISTS`. Without one, a random UUID is used and every call is sent.
- `createTimeoutMs`: how long to wait for the create call, from `1000` to `840000`. The default is `120000`.
- `signal`: an `AbortSignal`, checked once before the create call.

Give each case a unique `caseName`. If a create call times out, the name and creation time are how a retry finds out whether the case was made.

Documents take either `content` (a `Buffer` or `Uint8Array`) or `path` (an absolute path to a file), plus optional `contentType` and `comment`.

## Read the result

`submitCase` resolves with a result for every outcome except bad arguments (a `TypeError`), a cache it cannot write, or a submission ID that is already cached or locked (a `TUError` whose `Message` starts with `SUBMISSION_EXISTS` or `SUBMISSION_LOCKED`).

```js
{
  submissionId: 'APP-2027-0001',
  status: 'complete',
  caObjectId: 42,            // null until the case exists
  caseNumber: '000042',
  sections: {
    validation: { ok: true, issues: [] },
    case: { ok: true, call: 'Pll/Case/CreateFromIntake', issues: [] },
    documents: [
      { index: 0, labelText: 'TU Site Plan', fileName: 'site-plan.pdf',
        upload: { ok: true, caRelDocId: 7 }, label: { ok: true } }
    ],
    verification: { ok: true, issues: [] }
  },
  issues: []                 // every issue above, in one list
}
```

Each issue is `{ section, dataSet?, index?, field?, code, message, severity, call?, permitMessage? }`. `dataSet` and `index` point at the part of the submission (for example `people` and `0`), `field` names a detail code or a person or address field, and `call` and `permitMessage` name the Permit operation that failed and Permit's own message. A `warning` never blocks the submission.

Act on the status:

```js
const result = await submitPermit(form)

if (result.status === 'complete') {
  return { caseNumber: result.caseNumber }
}
if (result.status === 'invalid') {
  // Nothing was sent. Show the problems on the form, then submit again with a new submissionId.
  return { errors: result.sections.validation.issues }
}
if (result.status === 'needsReview') {
  // A person must check the case in Permit. Do not resubmit.
  notifyPermitStaff(result)
  return { received: true }
}
// failed, unknown, partial or pending: the cached submission is retried later (see Permit Submission Retries).
return { received: true }
```

| Status | Meaning | What to do |
| --- | --- | --- |
| `complete` | The case exists, every document is uploaded and labelled, and read-back found everything | Nothing |
| `invalid` | Validation failed and nothing was sent | Fix the data and call `submitCase` again with a new ID |
| `failed` | Permit refused the create call, or the template rules could not be loaded. No case exists | Retry ([[Permit Submission Retries|Permit-Submission-Retries]]) |
| `unknown` | The create call ended without a usable answer, so the case may or may not exist | Retry ([[Permit Submission Retries|Permit-Submission-Retries]]); it checks for the case before sending again |
| `partial` | The case exists, but a document upload or label failed, or read-back could not run | Retry ([[Permit Submission Retries|Permit-Submission-Retries]]); it redoes only what failed |
| `needsReview` | Read-back found something missing (`NOT_SAVED`), or a retry could not tell whether an earlier attempt made the case (`DUPLICATE_AMBIGUOUS`) | A person checks the case |
| `pending` | Only when `signal` aborted the run before the create call (`ABORTED`) | Retry ([[Permit Submission Retries|Permit-Submission-Retries]]) |

Labelling a document needs the integration login's role to have the "Related Documents - Edit" permission. Without it, documents upload but stay unlabelled, the issue is `LABEL_NOT_PERMITTED`, and the submission stays `partial`.

## Find cases by the email of a person in a role

Case people have no helper, so use the generated `API.Pll.CasePeople.SearchObject`. It takes 18 optional positional inputs; `Email` is the 8th and `RoleCode` the 13th. It returns case-people records, each with its `CaObjectId`. Load the cases with `API.Pll.CaseObject.ByIds`:

```js
async function getCasesByPersonEmail(email, roleCode) {
  const skip = undefined
  const { Value: people } = await tu.maintain.API.Pll.CasePeople.SearchObject(
    skip, skip, skip, skip, skip, skip, skip, // AddressLine1 ... CountryName
    email,                                    // Email
    skip, skip, skip, skip,                   // Name, PhoneHome, PhoneMobile, PhoneWork
    roleCode                                  // RoleCode
  )
  const target = email.trim().toLowerCase()
  const caObjectIds = [...new Set(
    (people ?? [])
      .filter(person => person.Email?.trim().toLowerCase() === target)
      .map(person => person.CaObjectId)
  )]
  if (caObjectIds.length === 0) {
    return []
  }

  const { Value: cases } = await tu.maintain.API.Pll.CaseObject.ByIds(caObjectIds)
  return cases
}

await getCasesByPersonEmail('pat@example.com', 'APPLICANT')
```

The contract does not say whether the `Email` filter matches exactly or partially, so the function keeps only exact matches, ignoring letter case. Pass `undefined` as `roleCode` to find the person in any role.

To confirm a person's roles on one case, `API.Pll.CasePeople.ByCaObjectId(caObjectId)` returns everyone on the case with their `Roles`, plus the case's number, type and status.

## Related helpers

- `case.getComments(caObjectIdOrCaseNumber, { publicOnly: true })`
- `comment.add({ recordType: 'Case', recordId, comment, email })`: comment and notify the case's assignee
- Cases by `CaseNumber`, `CaseName`, type, status or date entered have no helper: use `API.Pll.CaseObject.Search`, checking its input order on the docs site

## See also

- [[Permit Submission Retries|Permit-Submission-Retries]]
- [[Permit Workflow Tasks|Permit-Workflow-Tasks]]
- [[Permit Case Flags|Permit-Case-Flags]]
- [[Permit Fees and Payments|Permit-Fees-and-Payments]]
