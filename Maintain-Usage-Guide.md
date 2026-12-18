How to use the `trimble-unity` wrapper with Trimble Unity Maintain (Cityworks): setup, service requests, inspections, work orders, cases, retrying permit submissions and batch execute. Request inputs in this guide were checked against Trimble's published API contracts in `test/contracts/maintain/`.

## How the wrapper is organized

`trimble-unity` gives you two ways to call Trimble Unity Maintain (Cityworks), both on `tu.maintain`. Every example in this guide uses one of them.

| Layer | What it is | Example |
| --- | --- | --- |
| Helper modules | Hand-written methods that take one filter or input object, or do a multi-step job for you | `tu.maintain.service_request.search({ CallerEmail: [email] })` |
| Generated API | Every published endpoint, as `API.<Area>.<Controller>.<Action>(...)`, with **positional** arguments | `tu.maintain.API.Pll.CaseObject.ByIds([900])` |

Use a helper module whenever one covers your task: `workorder`, `inspection`, `service_request`, `case`, `permit`, `asset`, `employee`, `cost` and `comment`. Use a generated method only when no helper exists. Generated methods take inputs in the order the contract lists them, so check the order on the [docs site](https://city-of-saint-louis.github.io/trimble-unity/) and pass `undefined` for inputs you skip.

Every call returns a Promise of Maintain's response envelope: `Status` (0 = OK), `Message`, `ErrorMessages`, and `Value`, which holds the data. A non-zero `Status` rejects the Promise. Search endpoints usually return **IDs only** in `Value`, so most lookups are a search followed by a `getById` or `ByIds` call. The `permit` helpers are the exception: they resolve with their own result objects, described in sections 5 and 6.

## 1. Setup and configuration

Install the package, point it at your Maintain site, and authenticate once. Every later call reuses the stored bearer token.

### Install

```sh
npm install trimble-unity
```

The package runs on Node.js 18 or later and ships CommonJS, ES module and TypeScript builds.

```js
const tu = require('trimble-unity')
// or
import * as tu from 'trimble-unity'
```

### Environment variables

Copy the repository's `dotenv` template to `.env` and fill it in. Never commit `.env`.

| Variable | What to put in it |
| --- | --- |
| `MAINTAIN_HOST` | The site root, such as `https://maintain.unity.trimble.com/CLIENT_InstanceName`, or the `ProtectedServicesBaseUrl` copied from the Unity Maintain navbar |
| `MAINTAIN_GATEWAY_ENABLED` | `true` for a gateway root ending in `/vN/{tenant}`; `false` (the default) for a site root |
| `MAINTAIN_LOGIN` | The Maintain login name of the account the integration runs as |
| `MAINTAIN_PASSWORD` | That account's password |

Do not use the API documentation URL as the host. The wrapper adds `/api/protected` itself, uses `/api/public` for authentication, and `/api-download/protected` for file downloads.

### Configure and authenticate

```js
require('dotenv').config()
const tu = require('trimble-unity')

const maintain = tu.maintain
maintain.configure(process.env.MAINTAIN_HOST, {
  gatewayEnabled: process.env.MAINTAIN_GATEWAY_ENABLED === 'true'
})
await maintain.authenticate(process.env.MAINTAIN_LOGIN, process.env.MAINTAIN_PASSWORD)
```

`configure` throws if the URL is not a full HTTP(S) address, or if it is a public or download scope URL. Maintain has no default host, so any API call made before `configure` throws.

### Reuse a token

To avoid logging in on every run, store the token and restore it later:

```js
const token = tu.maintain.getToken()
// ...later, in another process
tu.maintain.setToken(token)
```

### More than one Maintain site

`tu.maintain` is a shared default client. For a second site, create another client. It has the same helper modules, including `permit`:

```js
const { TrimbleUnityMaintain } = tu.maintain
const testSite = new TrimbleUnityMaintain(process.env.MAINTAIN_TEST_HOST, { gatewayEnabled: false })
await testSite.authenticate(login, password)
await testSite.service_request.getById([5001])
```

The generated `API.*` methods always send through the default `tu.maintain` client, even when you call them as `testSite.API.*`. On a second client, use only its helper modules.

### Optional inputs and `null`

An omitted (`undefined`) input is left out of the request, so Maintain applies its own default. Pass `null` only when you mean to send `null`: Maintain returns HTTP 500 when a non-nullable field, such as a boolean, is sent as `null`.

## 2. Service requests

Create a service request with a `ProblemSid` and caller fields. Find requests by caller email with one search. A phone number needs two steps, because Maintain has no caller phone search filter.

### Create a service request

`service_request.create` requires `ProblemSid`, the numeric ID of a problem code, not the code text. Look the code up first:

```js
const { Value: problems } = await tu.maintain.service_request.getProblemCodes()
const pothole = problems.find(problem => problem.ProblemCode === 'POTHOLE')

const { Value: created } = await tu.maintain.service_request.create({
  ProblemSid: pothole.ProblemSid,
  Address: '1200 Market St',
  CallerFirstName: 'Pat',
  CallerLastName: 'Example',
  CallerEmail: 'pat@example.com',
  CallerHomePhone: '3145550100',
  CallerComments: 'Large pothole in the right lane.'
})
const requestId = created.RequestId
```

Create also accepts `CallerCellPhone`, `CallerWorkPhone`, `CallerOtherPhone`, `X`/`Y`, `Priority`, `SubmitToSid` and custom-field inputs. The first caller is saved with the request, so there is no need to add them separately.

No helper adds a second caller to an existing request. The generated method is `API.Ams.CustomerCall.AddToRequest(RequestId, ...)`, which takes 40 positional inputs; check their order on the docs site before using it.

### Retrieve by ID

```js
const { Value: requests } = await tu.maintain.service_request.getById([5001, 5002])
```

### Retrieve by caller email

`service_request.search` filters on `CallerEmail` and returns request IDs. Like most search filters, `CallerEmail` takes an **array**, even for one value. Fetch the records with `getById`:

```js
async function getRequestsByCallerEmail(email) {
  const { Value: requestIds } = await tu.maintain.service_request.search({ CallerEmail: [email] })
  if (!requestIds?.length) {
    return []
  }
  const { Value: requests } = await tu.maintain.service_request.getById(requestIds)
  return requests
}
```

Add `MaxResults`, `Status` (an array, such as `['OPEN']`) or a date range (`DateTimeInitBegin` and `DateTimeInitEnd`, ISO date strings) to narrow the search.

A resident who has an incident number can be matched exactly. No helper covers this, so use the generated method, which takes the email first:

```js
const { Value: request } = await tu.maintain.API.Ams.ServiceRequest.ByIncidentAndEmail(email, incidentNumber)
```

### Retrieve by caller phone number

No published search filter matches a caller's phone number. `service_request.search` filters only on the assigned employee's phone (`SubmitToPhone`), and callers have no search. Phone numbers are stored on each caller record, so:

1. Search for candidate requests with filters you do have, such as a date range, problem code, status or address.
2. Load their callers with the generated `API.Ams.CustomerCall.ByRequestIds`, since no helper reads callers.
3. Keep the requests where any caller phone field matches, after stripping formatting.

```js
const digitsOnly = value => (value ?? '').replace(/\D/g, '')

async function getRequestsByCallerPhone(phone, searchFilters) {
  const target = digitsOnly(phone)
  const { Value: requestIds } = await tu.maintain.service_request.search(searchFilters)
  if (!requestIds?.length) {
    return []
  }

  const { Value: callers } = await tu.maintain.API.Ams.CustomerCall.ByRequestIds(requestIds)
  const matchingIds = new Set()
  for (const caller of callers ?? []) {
    const phones = [caller.HomePhone, caller.WorkPhone, caller.CellPhone, caller.OtherPhone]
    if (phones.some(number => digitsOnly(number) === target)) {
      matchingIds.add(caller.RequestId)
    }
  }
  if (matchingIds.size === 0) {
    return []
  }

  const { Value: requests } = await tu.maintain.service_request.getById([...matchingIds])
  return requests
}

// Requests opened in the last 30 days whose caller used this number
const since = new Date(Date.now() - 30 * 24 * 60 * 60 * 1000).toISOString()
await getRequestsByCallerPhone('(314) 555-0100', { DateTimeInitBegin: since })
```

Keep the candidate search narrow: `ByRequestIds` returns every caller for every ID you pass. If phone lookups are frequent, a saved service request search built in Maintain can be run with `API.Ams.Search.Execute(searchId)`, if your search builder offers caller phone criteria.

### Related helpers

- `service_request.update({ RequestId, ... })` and `service_request.close([requestId])`
- `service_request.getComments(requestId, { publicOnly: true })`
- `service_request.linkWorkOrder(requestId, workOrderSid)`

## 3. Inspections

`inspection.search` filters directly on a linked service request (`RequestId`) and on assets (`EntityType` + `EntityUids`). Both return inspection IDs; load the records with `inspection.getById`.

### By linked service request

```js
async function getInspectionsForRequests(requestIds) {
  const { Value: inspectionIds } = await tu.maintain.inspection.search({ RequestId: requestIds })
  if (!inspectionIds?.length) {
    return []
  }
  const { Value: inspections } = await tu.maintain.inspection.getById(inspectionIds)
  return inspections
}

await getInspectionsForRequests([5001])
```

The `RequestId` filter is an array of request IDs, so one search covers several requests. An inspection record itself has no `RequestId` field, so this search is the way to go from a request to its inspections.

### By asset ID

An asset is identified by its entity type (the GIS layer, such as `WATER_MAIN`) and its `EntityUid`. List the types with `tu.maintain.asset.getEntityTypes()`.

```js
async function getInspectionsForAsset(entityType, entityUid) {
  const { Value: inspectionIds } = await tu.maintain.inspection.search({
    EntityType: entityType,
    EntityUids: [entityUid]
  })
  if (!inspectionIds?.length) {
    return []
  }
  const { Value: inspections } = await tu.maintain.inspection.getById(inspectionIds)
  return inspections
}
```

`EntityType` is a single string; `EntityUids` takes several UIDs of that type. Add `Status` (an array), `InspDateBegin`/`InspDateEnd` or `MaxResults` to narrow the result.

For a quick history instead of full records, `tu.maintain.asset.getInspections(entityType, entityUid)` returns one summary row per inspection: `Id`, `Sid`, `Kind`, `Description`, `Status` and its dates.

### Related helpers

- `inspection.getResults(inspectionId)`: the inspection's answers
- `inspection.getComments(inspectionId)`
- Inspections on a work order have no helper: use `tu.maintain.API.Ams.Inspection.ByWorkOrderIds(['WO-100'])`

## 4. Work orders

Work order search has no service request filter. Get a request's work orders with `service_request.getLinkedWorkOrders`, and reach work orders created from its inspections through activity links. Asset lookups use `workorder.search` with `EntityType` and `EntityUids`.

Work orders have two identifiers. `workorder.getById` picks the endpoint from the type you pass, and you cannot mix the two in one call:

| Identifier | Type | Example | `getById` calls |
| --- | --- | --- | --- |
| `WorkOrderId` | string | `'WO-100'` | `Ams/WorkOrder/ByIds` |
| `WorkOrderSid` | number | `1234` | `Ams/WorkOrder/BySids` |

### By linked service request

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

### Through the request's inspections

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

### By asset ID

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

### Related helpers

- `workorder.getEntities(workOrderIds)`: the assets on a work order
- `workorder.getTasks(workOrderIds)`
- `workorder.getComments(id, { publicOnly: true })`
- `service_request.linkWorkOrder(requestId, workOrderSid)`: add a Related link

## 5. Cases (permits)

A permit case is built from a template (a business case, identified by its `BusCaseId`). The template decides which data details, people roles, addresses and documents a case needs. Read the template's expectation first, use it to build your intake form, then send the completed form with `permit.submitCase`, which creates the case, attaches its people, addresses and documents, and checks that Permit saved everything.

> Everything in this section is in release 1.2.0 except asset addresses (`assetId`, `assetType`, `featureAssetId` and `featureClass` on `addresses`), which arrive with [#36](https://github.com/city-of-saint-louis/trimble-unity/pull/36). In 1.2.0, every address needs street fields.

### Read the template's expectation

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

### How the expectation maps to a submission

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

### Submit a case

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

- `cacheDir` (required): an absolute path. `submitCase` saves every submission there before sending it, so nothing is lost if a call fails partway. There is no default, because the folder holds residents' personal data and documents. See section 6.
- `submissionId`: your own ID, such as your form's record ID: 1 to 100 letters, digits, `.`, `_` or `-`, starting with a letter or digit. Passing one stops a double submit: an ID already in the cache rejects with `SUBMISSION_EXISTS`. Without one, a random UUID is used and every call is sent.
- `createTimeoutMs`: how long to wait for the create call, from `1000` to `840000`. The default is `120000`.
- `signal`: an `AbortSignal`, checked once before the create call.

Give each case a unique `caseName`. If a create call times out, the name and creation time are how a retry finds out whether the case was made.

Documents take either `content` (a `Buffer` or `Uint8Array`) or `path` (an absolute path to a file), plus optional `contentType` and `comment`.

### Read the result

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
// failed, unknown, partial or pending: the cached submission is retried later (section 6).
return { received: true }
```

| Status | Meaning | What to do |
| --- | --- | --- |
| `complete` | The case exists, every document is uploaded and labelled, and read-back found everything | Nothing |
| `invalid` | Validation failed and nothing was sent | Fix the data and call `submitCase` again with a new ID |
| `failed` | Permit refused the create call, or the template rules could not be loaded. No case exists | Retry (section 6) |
| `unknown` | The create call ended without a usable answer, so the case may or may not exist | Retry (section 6); it checks for the case before sending again |
| `partial` | The case exists, but a document upload or label failed, or read-back could not run | Retry (section 6); it redoes only what failed |
| `needsReview` | Read-back found something missing (`NOT_SAVED`), or a retry could not tell whether an earlier attempt made the case (`DUPLICATE_AMBIGUOUS`) | A person checks the case |
| `pending` | Only when `signal` aborted the run before the create call (`ABORTED`) | Retry (section 6) |

Labelling a document needs the integration login's role to have the "Related Documents - Edit" permission. Without it, documents upload but stay unlabelled, the issue is `LABEL_NOT_PERMITTED`, and the submission stays `partial`.

### Find cases by the email of a person in a role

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

### Related helpers

- `case.getComments(caObjectIdOrCaseNumber, { publicOnly: true })`
- `comment.add({ recordType: 'Case', recordId, comment, email })`: comment and notify the case's assignee
- Cases by `CaseNumber`, `CaseName`, type, status or date entered have no helper: use `API.Pll.CaseObject.Search`, checking its input order on the docs site

## 6. Retrying permit submissions and keeping the cache tidy

This section is for the developer who runs the integration. `submitCase` saves every submission to `cacheDir` before it sends anything, and keeps a status for it there. Three helpers work on that cache:

- `permit.resubmit` continues one submission that did not finish.
- `permit.resubmitFailed` does that for every unfinished submission, oldest first.
- `permit.rotateSubmissions` deletes old submissions so the cache does not grow for ever.

None of them needs the original submission again: everything, including the documents, is read from the cache.

### What is in the cache

```
<cacheDir>/
  2026-12/              month, in UTC
    18/                 day, in UTC
      <submissionId>/
        submission.json     the submission, without document bytes
        files/0-site-plan.pdf
        status.json         status, timestamps, attempts, caObjectId, per-document results, issues
        lock                present while a call is working on the submission
```

The cache holds residents' names, addresses and documents in plain files. Put it in a folder only the service account can read, on a local disk (the lock is not reliable on network shares), and rotate it.

Two statuses appear only in the cache: `pending` (saved, not yet sent) and `sending` (written just before the create call). A `pending` or `sending` submission with no fresh lock means the call that owned it crashed, so the helpers below treat it as `failed` or `unknown`.

To see what is there:

```js
const unfinished = await tu.maintain.permit.listSubmissions({
  cacheDir: CACHE_DIR,
  status: ['failed', 'unknown', 'partial', 'needsReview'] // optional: one status or a list
})
// newest first: [{ submissionId, status, createdAt, updatedAt, caObjectId, caseNumber, attempts, folder }]

const details = await tu.maintain.permit.getSubmission({ cacheDir: CACHE_DIR, submissionId: 'APP-2027-0001' })
// status.json plus `submission`, or null when no submission has that ID
```

`listSubmissions` also takes `from` and `to` dates (UTC), and lists a folder whose `status.json` cannot be read as `unreadable` instead of throwing. `getSubmission` rejects when `status.json` is missing or unreadable.

### `resubmit`: retry one submission

```js
const result = await tu.maintain.permit.resubmit({ cacheDir: CACHE_DIR, submissionId: 'APP-2027-0001' })
```

It resolves with the same result shape as `submitCase`. It also takes `createTimeoutMs` and `signal`, with the same rules. What it does depends on the stored status:

| Stored status | What `resubmit` does |
| --- | --- |
| `pending` or `failed`, never sent | Runs again from loading the template rules, so a fixed template or a corrected permission takes effect |
| Sent before with no `caObjectId` (`unknown`, `sending`, or `failed`/`pending` after an earlier send) | Checks whether the earlier attempt made the case before sending again (see below) |
| `partial` | The case exists, so it redoes only the uploads and labels that failed, then reads the case back. An upload that actually landed is adopted, not sent twice |
| `complete`, `invalid` or `needsReview` | Rejects with `NOT_RESUBMITTABLE: <status>` |

When the case might already exist, `resubmit` makes sure it never creates a second one:

1. **Quiet period.** For 15 minutes after an `unknown` or `sending` attempt started, Permit may still be saving the first case, so `resubmit` sends nothing. The result stays `unknown` with `DUPLICATE_CHECK_TOO_SOON`, and its message says when to try again.
2. **Duplicate check.** It searches cases by `CaseName`, reads the matches, and looks for one with the same name (ignoring case and surrounding spaces), the same `BusCaseId`, created no earlier than 5 minutes before the attempt started.
3. **Act on the result.**
   - Exactly one match: the case is adopted, and documents and read-back carry on from there.
   - No match: the create call is sent again.
   - Several matches, or a match it cannot be sure of: `needsReview` with `DUPLICATE_AMBIGUOUS`. A person must decide.
   - The search itself failed: nothing is sent, and the status stays `unknown` with `DUPLICATE_CHECK_FAILED`, so a later retry tries again.

`resubmit` rejects, rather than resolving, in these cases:

| Rejection | Cause | What to do |
| --- | --- | --- |
| `TUError`, `Message` starts with `NOT_RESUBMITTABLE` (`Code` 202) | The status is `complete`, `invalid` or `needsReview` | `invalid`: call `submitCase` with corrected data and a new ID. `needsReview`: a person checks the case |
| `TUError`, `Message` starts with `SUBMISSION_LOCKED` (`Code` 201) | Another call is working on this submission | Try again later |
| `Error`: no cached submission has the ID | Wrong ID or `cacheDir` | Check both |
| `TypeError` | Bad arguments, such as a relative `cacheDir` | Fix the call |

Use `resubmit` yourself after fixing something by hand. For example, once the integration's role has been given "Related Documents - Edit", resubmit each `partial` submission that was held back with `LABEL_NOT_PERMITTED`:

```js
const held = await tu.maintain.permit.listSubmissions({ cacheDir: CACHE_DIR, status: 'partial' })
for (const { submissionId } of held) {
  const result = await tu.maintain.permit.resubmit({ cacheDir: CACHE_DIR, submissionId })
  logger.info('resubmitted permit submission', { submissionId, status: result.status })
}
```

### `resubmitFailed`: retry everything that can be retried

```js
const outcomes = await tu.maintain.permit.resubmitFailed({
  cacheDir: CACHE_DIR,
  statuses: ['failed', 'unknown', 'partial'], // optional: this is the default
  limit: 20                                   // optional: at most 20 retries in this run
})
// [{ submissionId, result?, skipped?, error? }, ...]
```

It runs `resubmit` on one submission at a time, oldest first. Each outcome has exactly one of:

- `result`: what `resubmit` resolved with.
- `skipped`: either `SUBMISSION_LOCKED` (another call has it), or a `LABEL_NOT_PERMITTED` message for a `partial` submission whose only problem is the missing label permission. Retrying cannot fix a permission, so fix the role and call `resubmit` yourself.
- `error`: the message of anything `resubmit` threw. One submission's error does not stop the loop.

`limit` counts only submissions actually retried; skipped ones do not use it up.

Run `resubmitFailed` from one scheduled job, never from several at once. The lock stops two calls from working on the same submission, but overlapping runs still compete and skip each other's work.

### `rotateSubmissions`: delete old submissions

```js
const { removed, kept } = await tu.maintain.permit.rotateSubmissions({
  cacheDir: CACHE_DIR,
  olderThanDays: 30,
  includeUnfinished: false // optional: the default
})
```

It deletes submissions created more than `olderThanDays` days ago, then removes empty day and month folders, and resolves with the IDs it removed and kept. `olderThanDays` must be a whole number of 0 or more, or it throws a `TypeError`.

- By default it removes only `complete` and `invalid` submissions. Every other status still holds the only copy of data that has not reached Permit, so it is kept. Pass `includeUnfinished: true` to remove those too, once you are sure they are no longer needed.
- A folder whose `status.json` cannot be read is dated from its folder and counts as unfinished.
- A folder with a fresh lock is never removed.

Rotation does not take the lock, so run it when no retry job is running.

### A scheduled job

One job that retries, reports what needs a person, and rotates, run on a single schedule (for example every 30 minutes):

```js
const RETRY_LIMIT = 20
const KEEP_DAYS = 30

async function runPermitSubmissionJob() {
  const outcomes = await tu.maintain.permit.resubmitFailed({ cacheDir: CACHE_DIR, limit: RETRY_LIMIT })
  for (const { submissionId, result, skipped, error } of outcomes) {
    if (error) {
      logger.error('permit resubmit failed', { submissionId, error })
    } else if (skipped) {
      logger.warn('permit resubmit skipped', { submissionId, skipped })
    } else {
      logger.info('permit resubmitted', { submissionId, status: result.status, caseNumber: result.caseNumber })
    }
  }

  const needsReview = await tu.maintain.permit.listSubmissions({ cacheDir: CACHE_DIR, status: 'needsReview' })
  if (needsReview.length > 0) {
    notifyPermitStaff(needsReview.map(({ submissionId, caseNumber }) => ({ submissionId, caseNumber })))
  }

  const { removed } = await tu.maintain.permit.rotateSubmissions({ cacheDir: CACHE_DIR, olderThanDays: KEEP_DAYS })
  logger.info('permit cache rotated', { removedCount: removed.length })
}
```

A submission that stays `unknown` with `DUPLICATE_CHECK_TOO_SOON` is simply picked up again by a later run once its quiet period ends.

### Retry issue codes

| Code | Status it leaves | Meaning |
| --- | --- | --- |
| `DUPLICATE_CHECK_TOO_SOON` | `unknown` | Within 15 minutes of the last attempt; nothing was sent |
| `DUPLICATE_CHECK_FAILED` | `unknown` | The duplicate check could not run; nothing was sent. Retried later |
| `DUPLICATE_AMBIGUOUS` | `needsReview` | It could not tell whether an earlier attempt made the case, or which file an uploaded document is |
| `LABEL_NOT_PERMITTED` | `partial` | The login's role lacks "Related Documents - Edit"; `resubmitFailed` skips these |
| `SUBMISSION_LOCKED` | unchanged | Another call holds the submission's lock |
| `NOT_RESUBMITTABLE` | unchanged | The status is `complete`, `invalid` or `needsReview` |

## 7. Batch execute

`General/Batch/Execute` sends several Maintain requests in one HTTP call and returns one response per request, matched by the `Id` you give it. Use it to cut round trips when you need several independent reads at once. It has no helper, so call the generated method.

### Signature

```js
tu.maintain.API.General.Batch.Execute(Requests, MaxDegreeOfParallelism, RunInParallel)
```

| Input | Type | Meaning |
| --- | --- | --- |
| `Requests` | array of `{ Id, Method, Request }` | `Id`: a number you choose to match results. `Method`: the endpoint path without a leading slash, such as `'Ams/ServiceRequest/ByIds'`. `Request`: that endpoint's inputs, by name |
| `MaxDegreeOfParallelism` | number, optional | How many sub-requests run at once when `RunInParallel` is `true` |
| `RunInParallel` | boolean, optional | `true` runs sub-requests concurrently, each in its own scope. Use it only for independent operations |

### Example: everything about one service request in one call

```js
const requestId = 5001

const { Value: results } = await tu.maintain.API.General.Batch.Execute(
  [
    { Id: 1, Method: 'Ams/ServiceRequest/ByIds', Request: { RequestIds: [requestId] } },
    { Id: 2, Method: 'Ams/CustomerCall/ByRequestId', Request: { RequestId: requestId } },
    { Id: 3, Method: 'Ams/ServiceRequest/RequestWorkOrders', Request: { RequestIds: [requestId] } },
    { Id: 4, Method: 'Ams/Inspection/Search', Request: { RequestId: [requestId] } }
  ],
  4,
  true
)

const responseById = new Map(results.map(result => [result.Id, result.Response]))
const request = responseById.get(1).Value?.[0]
const callers = responseById.get(2).Value
const workOrderLinks = responseById.get(3).Value
const inspectionIds = responseById.get(4).Value
```

Each item in `Value` has the generated `BatchResponse` shape: `{ Id, Method, Response }`, where `Response` should be the sub-request's normal envelope with its own `Status` and `Value`.

### Things to know

- **Check each sub-response.** The wrapper rejects only when the batch call's own `Status` is not 0. A sub-request that fails comes back as an item whose `Response.Status` is not 0, so test it before using its `Value`.
- **Independent requests only.** A sub-request cannot use another's result in the same batch, such as a search followed by `ByIds` on its IDs. Run the search first, then batch the follow-ups.
- **Writes.** Batches can carry create and update calls, but leave `RunInParallel` off when the order matters, and do not assume a failed item rolls back the others: the contract says nothing about transactions.
- **Default client only.** `API.General.Batch.Execute` sends through the default `tu.maintain` client. A second `TrimbleUnityMaintain` client cannot batch; make the calls one by one with its helper modules.

## Errors and troubleshooting

A call rejects in one of two ways. When Maintain answers with a non-zero `Status`, the Promise rejects with Maintain's own response body. When the request fails at the HTTP level, it rejects with a `TUError`. `TUError` is not an `Error` subclass and is not exported: recognize it by `Name === 'Trimble Unity Exception'`, and read its capitalized fields `Code`, `Message` and `Info`.

| `TUError` code | Cause |
| --- | --- |
| 2 | HTTP 401: not authenticated, or the token expired. Call `authenticate` again |
| 3 | HTTP 403: the account lacks permission for that service |
| 6 | Any other HTTP error, such as `API error: 500` |
| 7 | No response: check `MAINTAIN_HOST` and the network |
| 100, 101 | Authentication returned no token, or rejected the login |
| 200, 201, 202 | Permit submissions: `SUBMISSION_EXISTS`, `SUBMISSION_LOCKED`, `NOT_RESUBMITTABLE` (sections 5 and 6) |

```js
try {
  await tu.maintain.service_request.getById([5001])
} catch (error) {
  if (error?.Name === 'Trimble Unity Exception') {
    // HTTP-level failure: error.Code, error.Message, error.Info
  } else if (typeof error?.Status === 'number') {
    // Maintain response body: error.Status, error.Message, error.ErrorMessages
  } else {
    // Thrown before sending, e.g. not configured or a required input missing
    throw error
  }
}
```

`permit.submitCase` and `permit.resubmit` report Permit failures as issues in their result rather than rejecting; see sections 5 and 6.

Common problems:

- **HTTP 500 on a search or create:** usually a scalar where the contract expects an array (`CallerEmail`, `Status`, `RequestId`, `ProblemCode`), or `null` sent for a non-nullable field.
- **"Required input is missing for API call":** a generated method was called without a required positional argument, or the arguments are in the wrong order. Check the order on the docs site, or use a helper module if one covers the endpoint.
- **Empty `Value` from a search:** searches return IDs; an empty array means no match, not an error. Check that filters are arrays where needed.
- **Wrong client:** generated `API.*` methods always use the default `tu.maintain` client, even after you create a second `TrimbleUnityMaintain`.
