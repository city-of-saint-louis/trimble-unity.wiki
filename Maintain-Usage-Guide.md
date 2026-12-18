How to use the `trimble-unity` wrapper with Trimble Unity Maintain (Cityworks): setup, service requests, inspections, work orders, cases and batch execute. Request inputs in this guide were checked against Trimble's published API contracts in `test/contracts/maintain/`.

## How the wrapper is organized

`trimble-unity` wraps the Trimble Unity Maintain (Cityworks) REST API in three layers, all on `tu.maintain`. Use the highest layer that covers your task.

| Layer | What it is | Example |
| --- | --- | --- |
| Helper modules | Hand-written shortcuts that take one filter object | `tu.maintain.service_request.search({ CallerEmail: [email] })` |
| Generated API | Every published endpoint, as `API.<Area>.<Controller>.<Action>(...)`, with **positional** arguments | `tu.maintain.API.Pll.CaseObject.ByIds([900])` |
| `runRequest` | Any endpoint path with a named-input object | `tu.maintain.runRequest('Pll/CasePeople/SearchObject', { Email })` |

The generated methods take inputs in the order the contract lists them, and some have 15 or more optional parameters. When you only need a few inputs from a long list, `runRequest(path, { Name: value })` is easier to read and cannot shift if Trimble adds a parameter. Both send the same request.

Every call returns a Promise of Maintain's response envelope: `Status` (0 = OK), `Message`, `ErrorMessages`, and `Value`, which holds the data. A non-zero `Status` rejects the Promise. Search endpoints usually return **IDs only** in `Value`, so most lookups are a search followed by a `ByIds` call.

The full generated reference is on the [docs site](https://city-of-saint-louis.github.io/trimble-unity/).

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

`tu.maintain` is a shared default client. For a second site, create another client. It has the same helper modules and methods:

```js
const { TrimbleUnityMaintain } = tu.maintain
const testSite = new TrimbleUnityMaintain(process.env.MAINTAIN_TEST_HOST, { gatewayEnabled: false })
await testSite.authenticate(login, password)
```

The generated `API.*` methods always send through the default `tu.maintain` client. On a second client, use its helper modules or `testSite.runRequest(path, data)`.

### Optional inputs and `null`

An omitted (`undefined`) input is left out of the request, so Maintain applies its own default. Pass `null` only when you mean to send `null`: Maintain returns HTTP 500 when a non-nullable field, such as a boolean, is sent as `null`.

## 2. Service requests

Create a service request with a `ProblemSid` and caller fields. Find requests by caller email with one search. A phone number needs two steps, because Maintain has no caller phone search filter.

### Create a service request

`Ams/ServiceRequest/Create` requires `ProblemSid`, the numeric ID of a problem code, not the code text. Look the code up first:

```js
const { Value: problems } = await tu.maintain.service_request.getProblemCodes()
const pothole = problems.find(problem => problem.ProblemCode === 'POTHOLE')

const { Value: created } = await tu.maintain.service_request.create({
  ProblemSid: pothole.ProblemSid,
  Address: '1200 Market St',
  CallerFirstName: 'Pat',
  CallerLastName: 'Resident',
  CallerEmail: 'resident@example.com',
  CallerHomePhone: '3145550100',
  CallerComments: 'Large pothole in the right lane.'
})
const requestId = created.RequestId
```

Create also accepts `CallerCellPhone`, `CallerWorkPhone`, `CallerOtherPhone`, `X`/`Y`, `Priority`, `SubmitToSid` and custom-field inputs. The README's `create({ ProblemCode })` example does not match the contract: send `ProblemSid`.

To add another caller to an existing request, use `tu.maintain.runRequest('Ams/CustomerCall/AddToRequest', { RequestId, FirstName, Email, HomePhone })`.

### Retrieve by ID

```js
const { Value: requests } = await tu.maintain.service_request.getById([5001, 5002])
```

### Retrieve by caller email

`Ams/ServiceRequest/Search` filters on `CallerEmail` and returns request IDs. Like most search filters, `CallerEmail` takes an **array**, even for one value. Fetch the records with `getById`:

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

Add `MaxResults`, `Status` (an array, such as `['OPEN']`) or a date range (`DateTimeInitBegin` and `DateTimeInitEnd`, ISO date strings) to narrow the search. A resident who has an incident number can be matched exactly with `tu.maintain.runRequest('Ams/ServiceRequest/ByIncidentAndEmail', { IncidentNumber, EmailAddress })`.

### Retrieve by caller phone number

No published search filter matches a caller's phone number. `ServiceRequest/Search` filters only on the assigned employee's phone (`SubmitToPhone`), and `CustomerCall` has no search. Phone numbers are stored on each caller record, so:

1. Search for candidate requests with filters you do have, such as a date range, problem code, status or address.
2. Load their callers with `Ams/CustomerCall/ByRequestIds`.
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

Keep the candidate search narrow: `ByRequestIds` returns every caller for every ID you pass. If phone lookups are frequent, a saved service request search built in Maintain can be run with `Ams/Search/Execute` and a `SearchId`, if your search builder offers caller phone criteria.

### Related helpers

- `service_request.update({ RequestId, ... })` and `service_request.close([requestId])`
- `service_request.getComments(requestId, { publicOnly: true })`
- `service_request.linkWorkOrder(requestId, workOrderSid)`

## 3. Inspections

`Ams/Inspection/Search` filters directly on a linked service request (`RequestId`) and on assets (`EntityType` + `EntityUids`). Both return inspection IDs; load the records with `inspection.getById`.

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

For a quick history instead of full records, `tu.maintain.asset.getInspections(entityType, entityUid)` calls `Ams/Entity/WorkActivityHistory` and returns one summary row per inspection: `Id`, `Sid`, `Kind`, `Description`, `Status` and its dates.

### Related helpers

- `inspection.getResults(inspectionId)`: the inspection's answers
- `inspection.getComments(inspectionId)`
- Inspections on a work order: `tu.maintain.API.Ams.Inspection.ByWorkOrderIds(['WO-100'])`

## 4. Work orders

Work order search has no service request filter. Get a request's work orders from `ServiceRequest/RequestWorkOrders`, and reach work orders created from its inspections through activity links. Asset lookups use `WorkOrder/Search` with `EntityType` and `EntityUids`.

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
2. Read each inspection's activity links with `General/ActivityLink/ByActivitySids`.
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

`Ams/WorkOrder/Search` returns `WorkOrderId` strings, which `getById` sends to `WorkOrder/ByIds`:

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

Narrow it with `Status` (an array) or `MaxResults`. For a summary list rather than full records, `tu.maintain.asset.getWorkOrders(entityType, entityUid)` returns the asset's work order history from `Ams/Entity/WorkActivityHistory`.

### Related helpers

- `workorder.getEntities(workOrderIds)`: the assets on a work order
- `workorder.getTasks(workOrderIds)`
- `workorder.getComments(id, { publicOnly: true })`
- `service_request.linkWorkOrder(requestId, workOrderSid)`: add a Related link

## 5. Cases (permits)

Create a case from its case type and subtype, then attach a person to it in a role. To find cases by a person's email, search case people by `Email` and `RoleCode`, then load the cases by `CaObjectId`.

### Get the IDs a new case needs

`Pll/Case/Create` needs a `CaseTypeId` and usually a `SubTypeId`. Attaching a person needs `RoleIds`. If you know the template's `BusCaseId`, one call returns all three:

```js
const template = await tu.maintain.permit.getTemplateDefaults(busCaseId)

const caseTypeId = template.caseType.caseTypeId
const subTypeId = template.subType?.subTypeId
const applicantRole = template.roles.find(role => role.code === 'APPLICANT')
```

Each role also lists its `requiredFields` and whether the template marks it `required`. The role codes, such as `APPLICANT` or `OWNER`, are set up in your Maintain tenant.

### Create a case

`API.Pll.Case.Create` has 18 positional parameters, so send named inputs with `runRequest`:

```js
const { Value: newCase } = await tu.maintain.runRequest('Pll/Case/Create', {
  CaseTypeId: caseTypeId,
  SubTypeId: subTypeId,
  CaseName: 'Fence permit',
  Location: '1200 Market St'
})
const { CaObjectId, CaseNumber } = newCase
```

Create also accepts `AssignedTo`, `CaseDataDetails`, `ProjectSid` and `X`/`Y` with `WKID`. For a full intake in one request (case, people, addresses, data details and fees), see `Pll/Case/CreateFromIntake`, which takes a `CaseObject` plus lists such as `CasePeoples`.

### Attach a person in a role

```js
await tu.maintain.runRequest('Pll/CasePeople/Add', {
  CaObjectId,
  Name: 'Pat Resident',
  Email: 'resident@example.com',
  PhoneHome: '3145550100',
  RoleIds: [applicantRole.roleId]
})
```

`CaObjectId` and `Name` are required, and `RoleIds` is an array. In the City's sandbox tenant, the contract test run of `CasePeople/Add` returned a server error, so try it on a test case before relying on it.

### Find cases by the email of a person in a role

`Pll/CasePeople/SearchObject` takes `Email` and `RoleCode` (or `RoleId`) and returns case-people records, each with its `CaObjectId`. Load the cases with `Pll/CaseObject/ByIds`:

```js
async function getCasesByPersonEmail(email, roleCode) {
  const { Value: people } = await tu.maintain.runRequest('Pll/CasePeople/SearchObject', {
    Email: email,
    RoleCode: roleCode
  })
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

await getCasesByPersonEmail('resident@example.com', 'APPLICANT')
```

The contract does not say whether the `Email` filter matches exactly or partially, so the function keeps only exact matches, ignoring letter case. Leave out `RoleCode` to find the person in any role. `Pll/CasePeople/Search` takes the same filters but returns only IDs.

To confirm a person's roles on one case, `Pll/CasePeople/ByCaObjectId` returns everyone on the case with their `Roles`, plus the case's number, type and status.

### Related helpers

- `case.getComments(caObjectIdOrCaseNumber, { publicOnly: true })`
- `comment.add({ recordType: 'Case', recordId, comment, email })`: comment and notify the case's assignee
- `Pll/CaseObject/Search` for cases by `CaseNumber`, `CaseType`, status or date entered

## 6. Batch execute

`General/Batch/Execute` sends several Maintain requests in one HTTP call and returns one response per request, matched by the `Id` you give it. Use it to cut round trips when you need several independent reads at once.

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
- **Other clients.** `API.General.Batch.Execute` sends through the default `tu.maintain` client. On a second `TrimbleUnityMaintain` client, call `client.runRequest('General/Batch/Execute', { Requests, RunInParallel: true, MaxDegreeOfParallelism: 4 })`.

## Errors and troubleshooting

A call rejects in one of two ways. When Maintain answers with a non-zero `Status`, the Promise rejects with Maintain's own response body. When the request fails at the HTTP level, it rejects with a `TUError`. `TUError` is not an `Error` subclass and is not exported: recognize it by `Name === 'Trimble Unity Exception'`, and read its capitalized fields `Code`, `Message` and `Info`. The README's `err.code` example reads a field that does not exist.

| `TUError` code | Cause |
| --- | --- |
| 2 | HTTP 401: not authenticated, or the token expired. Call `authenticate` again |
| 3 | HTTP 403: the account lacks permission for that service |
| 6 | Any other HTTP error, such as `API error: 500` |
| 7 | No response: check `MAINTAIN_HOST` and the network |
| 100, 101 | Authentication returned no token, or rejected the login |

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

Common problems:

- **HTTP 500 on a search or create:** usually a scalar where the contract expects an array (`CallerEmail`, `Status`, `RequestId`, `ProblemCode`), or `null` sent for a non-nullable field.
- **"Required input is missing for API call":** a generated method was called without a required positional argument, or arguments shifted position. Switch to `runRequest(path, { Name: value })`.
- **Empty `Value` from a search:** searches return IDs; an empty array means no match, not an error. Check that filters are arrays where needed.
- **Wrong client:** generated `API.*` methods always use the default `tu.maintain` client, even after you create a second `TrimbleUnityMaintain`.
