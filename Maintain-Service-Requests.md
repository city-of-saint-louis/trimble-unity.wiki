Part of the [[Maintain Usage Guide|Maintain-Usage-Guide]].

Create a service request with a `ProblemSid` and caller fields. Find requests by caller email with one search. A phone number needs two steps, because Maintain has no caller phone search filter.

## Create a service request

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

## Retrieve by ID

```js
const { Value: requests } = await tu.maintain.service_request.getById([5001, 5002])
```

## Retrieve by caller email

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

## Retrieve by caller phone number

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

## Related helpers

- `service_request.update({ RequestId, ... })` and `service_request.close([requestId])`
- `service_request.getComments(requestId, { publicOnly: true })`
- `service_request.linkWorkOrder(requestId, workOrderSid)`

## See also

- [[Inspections|Maintain-Inspections]] and [[Work Orders|Maintain-Work-Orders]] linked to a request
- [[Batch Execute|Maintain-Batch-Execute]]: everything about one request in one call
- [[Queries and Saved Searches|Maintain-Queries-and-Saved-Searches]]
