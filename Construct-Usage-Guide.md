How to use the `trimble-unity` wrapper with Trimble Unity Construct (formerly e-Builder): setup, authentication, the nine Construct modules, paging and querying, and error handling.

> **What this guide is checked against.** Maintain requests are checked against Trimble's published contracts in `test/contracts/`; Construct has no contract snapshots yet. The method names, URL paths and errors below come from the wrapper's source (`src/*.ts`), and the live test suite checks only that authentication returns a token. For the fields in each response, and for the filter fields a `query` accepts, use the [Construct API documentation](https://developer.trimble.com/docs/unity-construct).

## How the Construct client is organized

Construct lives at the top level of the package, separate from `tu.maintain`:

| Export | What it is |
| --- | --- |
| `tu.TrimbleUnity` | The shared Construct client: `configure`, `authenticate`, `getToken`, `setToken`, `runRequest` |
| `tu.project`, `tu.budget`, `tu.commitment`, `tu.invoice`, `tu.company`, `tu.contact`, `tu.document`, `tu.funding_source`, `tu.process` | Helper modules, one per Construct resource. They all send through `tu.TrimbleUnity` |

Every helper returns a Promise of the Construct API's JSON body, **as the API sent it**. Unlike Maintain, there is no `{ Status, Value }` envelope to unwrap: read the fields the Construct API documents for that endpoint.

## 1. Setup and configuration

### Install

```sh
npm install trimble-unity
```

Node.js 18 or later. The package ships CommonJS, ES module and TypeScript builds.

```js
const tu = require('trimble-unity')
// or
import * as tu from 'trimble-unity'
```

### Environment variables

Copy the repository's `dotenv` template to `.env` and fill in the Construct lines. Never commit `.env`.

| Variable | What to put in it |
| --- | --- |
| `CONSTRUCT_HOST` | The API host name only, with no protocol or path: `api2.e-builder.net` |
| `CONSTRUCT_LOGIN` | The Construct login (an email address) the integration runs as |
| `CONSTRUCT_PASSWORD` | That account's password |

### Configure and authenticate

```js
require('dotenv').config()
const tu = require('trimble-unity')

tu.TrimbleUnity.configure(process.env.CONSTRUCT_HOST)
await tu.TrimbleUnity.authenticate(process.env.CONSTRUCT_LOGIN, process.env.CONSTRUCT_PASSWORD)
```

`authenticate` posts the login to `https://{host}/api/v2/Authenticate`, stores the returned token, and resolves `true`. Every later request sends it as `Authorization: Bearer …`.

`configure(host, settings)` accepts three optional settings:

| Setting | Default | Effect |
| --- | --- | --- |
| `secure` | `true` | `false` uses `http://` (only for a local stub server) |
| `version` | `2` | The API version in the URL: `/api/v{version}/…` |
| `path` | `''` | A path segment inserted before `/api`, for a host that serves the API under a prefix |

Requests go to `{protocol}://{host}{/path}/api/v{version}/{endpoint}` with a 30-second timeout. If you never call `configure`, the host is `api2.e-builder.net`.

### Reuse a token

```js
const token = tu.TrimbleUnity.getToken()
// ...later, in another process
tu.TrimbleUnity.setToken(token)
```

The wrapper does not refresh tokens. When a request rejects with `TUError` code `2` (HTTP 401), call `authenticate` again and retry; see [Errors](#6-errors-and-troubleshooting).

## 2. The modules

Each row is one method and the endpoint it calls. IDs are strings. A method that takes an ID rejects before sending anything if the ID is empty.

### Projects: `tu.project`

| Method | Endpoint |
| --- | --- |
| `getAll(params?)` | `GET Projects` |
| `getById(projectId)` | `GET Projects/{id}` |
| `query(queryData)` | `POST Projects/Query` |
| `getCustomFields(projectId)` | `GET Projects/{id}/customfields` |
| `getBudgetLineItems(projectId)` | `GET Projects/{id}/budgetlineitems` |
| `getCommitments(projectId)` | `GET Projects/{id}/commitments` |
| `getContacts(projectId)` | `GET Projects/{id}/contacts` |
| `getCompanies(projectId)` | `GET Projects/{id}/companies` |
| `getProcesses(projectId)` | `GET Projects/{id}/processes` |
| `getDocuments(projectId)` | `GET Projects/{id}/documents` |

### Budgets: `tu.budget`

| Method | Endpoint |
| --- | --- |
| `getAll(params?)` | `GET Budgets` |
| `getById(budgetId)` | `GET Budgets/{id}` |
| `query(queryData)` | `POST Budgets/Query` |
| `getLineItems(budgetId)` | `GET Budgets/{id}/items` |
| `getCustomFields(budgetId)` | `GET Budgets/{id}/customfields` |
| `getTransactions(budgetId)` | `GET Budgets/{id}/transactions` |
| `getAdjustments(budgetId)` | `GET Budgets/{id}/adjustments` |

### Commitments: `tu.commitment`

| Method | Endpoint |
| --- | --- |
| `getAll(params?)` | `GET Commitments` |
| `getById(commitmentId)` | `GET Commitments/{id}` |
| `query(queryData)` | `POST Commitments/Query` |
| `getItems(commitmentId)` | `GET Commitments/{id}/items` |
| `getChanges(commitmentId)` | `GET Commitments/{id}/changes` |
| `getCustomFields(commitmentId)` | `GET Commitments/{id}/customfields` |
| `getInvoices(commitmentId)` | `GET Commitments/{id}/invoices` |

### Invoices: `tu.invoice`

Construct has two kinds of invoice. Commitment invoices are billed against a commitment; general invoices are not.

| Method | Endpoint |
| --- | --- |
| `getAll(params?)` | `GET CommitmentInvoices` |
| `getById(invoiceId)` | `GET CommitmentInvoices/{id}` |
| `query(queryData)` | `POST CommitmentInvoices/Query` |
| `getLineItems(invoiceId)` | `GET CommitmentInvoices/{id}/lineItems` |
| `getCustomFields(invoiceId)` | `GET CommitmentInvoices/{id}/customfields` |
| `getAllGeneral(params?)` | `GET GeneralInvoices` |
| `getGeneralById(invoiceId)` | `GET GeneralInvoices/{id}` |
| `queryGeneral(queryData)` | `POST GeneralInvoices/Query` |

### Companies: `tu.company`

| Method | Endpoint |
| --- | --- |
| `getAll(params?)` | `GET Companies` |
| `getById(companyId)` | `GET Companies/{id}` |
| `query(queryData)` | `POST Companies/Query` |
| `getContacts(companyId)` | `GET Companies/{id}/contacts` |
| `getProjects(companyId)` | `GET Companies/{id}/projects` |
| `getCustomFields(companyId)` | `GET Companies/{id}/customfields` |

### Contacts: `tu.contact`

| Method | Endpoint |
| --- | --- |
| `getAll(params?)` | `GET Contacts` |
| `getById(contactId)` | `GET Contacts/{id}` |
| `query(queryData)` | `POST Contacts/Query` |
| `getCustomFields(contactId)` | `GET Contacts/{id}/customfields` |
| `getProjects(contactId)` | `GET Contacts/{id}/projects` |

### Documents: `tu.document`

| Method | Endpoint |
| --- | --- |
| `getAll(params?)` | `GET Documents` |
| `getById(documentId)` | `GET Documents/{id}` |
| `query(queryData)` | `POST Documents/Query` |
| `getByProject(projectId, params?)` | `GET Documents?projectId={id}` plus any `params` |
| `getVersions(documentId)` | `GET Documents/{id}/versions` |

### Account funding sources: `tu.funding_source`

| Method | Endpoint |
| --- | --- |
| `getAll(params?)` | `GET AccountFundingSources` |
| `getById(fundingSourceId)` | `GET AccountFundingSources/{id}` |
| `getCustomFields(fundingSourceId)` | `GET AccountFundingSources/{id}/customfields` |
| `getAdjustments(fundingSourceId)` | `GET AccountFundingSources/{id}/adjustments` |
| `getTransactions(fundingSourceId)` | `GET AccountFundingSources/{id}/transactions` |
| `getDistributions(fundingSourceId)` | `GET AccountFundingSources/{id}/distributions` |

### Processes: `tu.process`

| Method | Endpoint |
| --- | --- |
| `getAll(params?)` | `GET Processes` |
| `getById(processId)` | `GET Processes/{id}` |
| `query(queryData)` | `POST Processes/Query` |
| `getByProject(projectId, params?)` | `GET Processes?projectId={id}` plus any `params` |
| `getCustomFields(processId)` | `GET Processes/{id}/customfields` |
| `getSteps(processId)` | `GET Processes/{id}/steps` |

## 3. Listing, paging and querying

### `getAll` and query-string parameters

Every `getAll(params)`, and `getByProject(projectId, params)` on documents and processes, sends `params` as the query string. Use it for the paging and filtering parameters the Construct API documents for that endpoint, such as a page size and page number:

```js
const firstPage = await tu.project.getAll({ pageSize: 100, pageNumber: 1 })
```

The parameter names are passed through unchanged, so spell them as the Construct documentation does. An empty object sends no query string.

### Read every page

How the API reports the last page depends on the endpoint, so this loop takes a function that pulls the records out of one response. Adjust `pageSize`, the parameter names, and `recordsOf` to match the documentation:

```js
async function getAllPages(getPage, recordsOf, pageSize = 100) {
  const all = []
  for (let pageNumber = 1; ; pageNumber++) {
    const response = await getPage({ pageSize, pageNumber })
    const records = recordsOf(response)
    all.push(...records)
    if (records.length < pageSize) {
      return all
    }
  }
}

// Example: if the endpoint returns { records: [...] }
const projects = await getAllPages(params => tu.project.getAll(params), response => response.records ?? [])
```

### `query`

`query(queryData)` posts `queryData` as the JSON body of `{Resource}/Query`. The wrapper sends it as given and does not check its fields, so build it from the Construct API's query schema for that resource:

```js
// Field names are examples: use the ones the Construct documentation lists.
const matches = await tu.project.query({ Name: 'Highway', Status: 'Active' })
```

## 4. How-tos

### A project's financial picture

`Promise.all` sends the project's reads together. They are independent, so one failing does not undo the others, but `Promise.all` rejects on the first failure; use `Promise.allSettled` to keep whatever succeeded.

```js
async function getProjectFinancials(projectId) {
  const [project, budgetLineItems, commitments, customFields] = await Promise.all([
    tu.project.getById(projectId),
    tu.project.getBudgetLineItems(projectId),
    tu.project.getCommitments(projectId),
    tu.project.getCustomFields(projectId)
  ])
  return { project, budgetLineItems, commitments, customFields }
}
```

### Every invoice billed against a project's commitments

```js
async function getInvoicesForProject(projectId, commitmentIdOf) {
  const commitments = await tu.project.getCommitments(projectId)
  const results = await Promise.allSettled(
    commitments.map(commitment => tu.commitment.getInvoices(commitmentIdOf(commitment)))
  )
  return results.map((result, index) => ({
    commitment: commitments[index],
    invoices: result.status === 'fulfilled' ? result.value : null,
    error: result.status === 'rejected' ? result.reason : null
  }))
}

// commitmentIdOf picks the ID field from a commitment record, as the Construct documentation names it.
```

This assumes `getCommitments` resolves with an array; if the endpoint wraps its records in an object, pull the array out first. Keep the number of commitments in mind: one request is sent per commitment.

### A company's contacts and the projects they are on

```js
async function getCompanyDirectory(companyId, contactIdOf) {
  const contacts = await tu.company.getContacts(companyId)
  return Promise.all(contacts.map(async contact => ({
    contact,
    projects: await tu.contact.getProjects(contactIdOf(contact))
  })))
}
```

### Track a process through its steps

```js
async function getProcessProgress(projectId, processIdOf) {
  const processes = await tu.process.getByProject(projectId)
  return Promise.all(processes.map(async process => ({
    process,
    steps: await tu.process.getSteps(processIdOf(process))
  })))
}
```

### A document and its version history

```js
const [document, versions] = await Promise.all([
  tu.document.getById(documentId),
  tu.document.getVersions(documentId)
])
```

### Funding source activity

```js
async function getFundingSourceActivity(fundingSourceId) {
  const [source, distributions, transactions, adjustments] = await Promise.all([
    tu.funding_source.getById(fundingSourceId),
    tu.funding_source.getDistributions(fundingSourceId),
    tu.funding_source.getTransactions(fundingSourceId),
    tu.funding_source.getAdjustments(fundingSourceId)
  ])
  return { source, distributions, transactions, adjustments }
}
```

## 5. Endpoints with no helper

`tu.TrimbleUnity.runRequest(endpoint, method, body, queryParams)` sends any Construct request with the stored token. `endpoint` is the path after `/api/v{version}/`. Only `GET` and `POST` are wired up: a `GET` sends `queryParams` as the query string, a `POST` sends `body` as JSON.

```js
// GET with a query string
const page = await tu.TrimbleUnity.runRequest('Projects', 'GET', undefined, { pageSize: 50 })

// POST with a JSON body
const found = await tu.TrimbleUnity.runRequest('Projects/Query', 'POST', { /* query fields */ })
```

It rejects with the same `TUError`s as the helpers.

## 6. Errors and troubleshooting

Every Construct failure rejects with a `TUError`. It is not an `Error` subclass and is not exported: recognize it by `Name === 'Trimble Unity Exception'`, and read `Code`, `Message` and `Info` (a JSON string of the response body or other details). When the API's body has a `Message`, it replaces the wrapper's message.

| `Code` | Cause |
| --- | --- |
| 2 | HTTP 401: not authenticated, or the token expired |
| 3 | HTTP 403: the account lacks permission |
| 4 | HTTP 404: no such resource (often a wrong ID) |
| 5 | HTTP 400: bad request, such as a malformed `query` body |
| 6 | Any other HTTP status, as `API error: {status}` |
| 7 | No response: check `CONSTRUCT_HOST` and the network |
| 8 | The request could not be built |
| 100 | `authenticate` got a reply with no token |
| 101 | `authenticate` was refused (HTTP 400 or 401): wrong login or password |
| 102 | `authenticate` failed with another HTTP status |
| 103 | `authenticate` could not reach the host |

A missing ID rejects before sending, with a message such as `projectId must be provided.` and a `Code` that is the method's own number (1 to 8). Those numbers overlap the HTTP codes above, so check `Message`, or validate IDs before calling.

### Re-authenticate once on an expired token

```js
// A missing-ID rejection can also have Code 2, but its Info records the ID it was given.
function isExpiredToken(error) {
  if (error?.Name !== 'Trimble Unity Exception' || error.Code !== 2) {
    return false
  }
  try {
    return !('provided' in JSON.parse(error.Info ?? '{}'))
  } catch {
    return true
  }
}

async function withConstructAuth(call) {
  try {
    return await call()
  } catch (error) {
    if (isExpiredToken(error)) {
      await tu.TrimbleUnity.authenticate(process.env.CONSTRUCT_LOGIN, process.env.CONSTRUCT_PASSWORD)
      return call()
    }
    throw error
  }
}

const project = await withConstructAuth(() => tu.project.getById(projectId))
```

Common problems:

- **`Invalid Credentials` (101):** the login or password is wrong, or the account cannot use the API.
- **No response (7) right away:** `CONSTRUCT_HOST` includes `https://` or a path. Give the host name only, and use the `path` setting for a prefix.
- **404 on every call:** the `version` or `path` setting does not match your host.
- **A `query` returns everything or rejects with 400:** the body's field names do not match the Construct query schema; the wrapper does not check them.

## See also

- [[Maintain Usage Guide|Maintain-Usage-Guide]] for Trimble Unity Maintain and Permit
- [API reference](https://city-of-saint-louis.github.io/trimble-unity/) generated from the source
