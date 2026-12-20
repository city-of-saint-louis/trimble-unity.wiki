How to use the `trimble-unity` wrapper with Trimble Unity Maintain (Cityworks) and Trimble Unity Permit, the permitting, licensing and land (Pll) side of Maintain. Request inputs in this guide were checked against Trimble's published API contracts in `test/contracts/maintain/`. Each page says what has also been tried against the City's sandbox.

## Pages

### Getting started

- [[Setup|Maintain-Setup]]: install, environment variables, configure and authenticate, tokens, a second site
- [[Calling Generated Endpoints|Maintain-Calling-Generated-Endpoints]]: positional arguments, named inputs with `callNamed`, and `runRequest`
- [[Errors and Troubleshooting|Maintain-Errors-and-Troubleshooting]]

### Asset management (Ams)

- [[Service Requests|Maintain-Service-Requests]]: create, and find by caller email or phone
- [[Inspections|Maintain-Inspections]]: by linked service request or asset
- [[Work Orders|Maintain-Work-Orders]]: by linked service request, through inspections, or by asset
- [[Work Order Costs (Equipment, Labor and Material)|Maintain-Work-Order-Costs]]: read, add, correct and delete ELM costs
- [[Queries and Saved Searches|Maintain-Queries-and-Saved-Searches]]: helper searches, saved searches, the query language and quick search
- [[Batch Execute|Maintain-Batch-Execute]]: several requests in one call

### Permit (Pll)

- [[Permit Case Intake|Permit-Case-Intake]]: read a template's expectation, submit a case with `permit.submitCase`, find cases by a person's email
- [[Permit Submission Retries|Permit-Submission-Retries]]: retry unfinished submissions and keep the cache tidy
- [[Permit Workflow Tasks|Permit-Workflow-Tasks]]: read a case's tasks, set results, assign, schedule inspections, comment
- [[Permit Case Flags|Permit-Case-Flags]]: read, add, update, resolve and remove flags
- [[Permit Case Records|Permit-Case-Records]]: people, notes, conditions, instruments and releases, violations, comments and documents
- [[Permit Fees and Payments|Permit-Fees-and-Payments]]: balances, adding fees, recording payments, voids and refunds

## How the wrapper is organized

`trimble-unity` gives you two ways to call Maintain, both on `tu.maintain`. Every example in this guide uses one of them.

| Layer | What it is | Example |
| --- | --- | --- |
| Helper modules | Hand-written methods that take one filter or input object, or do a multi-step job for you | `tu.maintain.service_request.search({ CallerEmail: [email] })` |
| Generated API | Every published endpoint, as `API.<Area>.<Controller>.<Action>(...)`, with **positional** arguments | `tu.maintain.API.Pll.CaseObject.ByIds([900])` |

Use a helper module whenever one covers your task: `workorder`, `inspection`, `service_request`, `case`, `permit`, `asset`, `employee`, `cost` and `comment`. Use a generated method when no helper exists; [[Calling Generated Endpoints|Maintain-Calling-Generated-Endpoints]] explains the argument order and a way to pass inputs by name.

| Area | Helper modules | Generated API covers |
| --- | --- | --- |
| Ams (asset management) | `workorder`, `inspection`, `service_request`, `asset`, `employee`, `cost`, `comment` | everything else, such as saved searches, equipment and material |
| General | none | queries, activity links, batch execute, authentication |
| Pll (Permit) | `permit` (templates and case intake), `case` (comments), `comment` | tasks, flags, fees, payments and every other case record |
| Gis | none | map services |

Every call returns a Promise of Maintain's response envelope: `Status` (0 = OK), `Message`, `ErrorMessages`, and `Value`, which holds the data. A non-zero `Status` rejects the Promise. Search endpoints usually return **IDs only** in `Value`, so most lookups are a search followed by a `getById` or `ByIds` call. The `permit` intake and retry helpers are the exception: they resolve with their own result objects, described in [[Permit Case Intake|Permit-Case-Intake]] and [[Permit Submission Retries|Permit-Submission-Retries]].

## Quick start

```js
require('dotenv').config()
const tu = require('trimble-unity')

tu.maintain.configure(process.env.MAINTAIN_HOST, {
  gatewayEnabled: process.env.MAINTAIN_GATEWAY_ENABLED === 'true'
})
await tu.maintain.authenticate(process.env.MAINTAIN_LOGIN, process.env.MAINTAIN_PASSWORD)

const { Value: requestIds } = await tu.maintain.service_request.search({ Status: ['OPEN'], MaxResults: 10 })
const { Value: requests } = await tu.maintain.service_request.getById(requestIds)
```

See [[Setup|Maintain-Setup]] for the environment variables and options.

## See also

- [[Construct Usage Guide|Construct-Usage-Guide]] for Trimble Unity Construct
- [API reference](https://city-of-saint-louis.github.io/trimble-unity/) generated from the source
