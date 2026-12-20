Part of the [[Maintain Usage Guide|Maintain-Usage-Guide]].

`General/Batch/Execute` sends several Maintain requests in one HTTP call and returns one response per request, matched by the `Id` you give it. Use it to cut round trips when you need several independent reads at once. It has no helper, so call the generated method.

## Signature

```js
tu.maintain.API.General.Batch.Execute(Requests, MaxDegreeOfParallelism, RunInParallel)
```

| Input | Type | Meaning |
| --- | --- | --- |
| `Requests` | array of `{ Id, Method, Request }` | `Id`: a number you choose to match results. `Method`: the endpoint path without a leading slash, such as `'Ams/ServiceRequest/ByIds'`. `Request`: that endpoint's inputs, by name |
| `MaxDegreeOfParallelism` | number, optional | How many sub-requests run at once when `RunInParallel` is `true` |
| `RunInParallel` | boolean, optional | `true` runs sub-requests concurrently, each in its own scope. Use it only for independent operations |

## Example: everything about one service request in one call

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

## Things to know

- **Check each sub-response.** The wrapper rejects only when the batch call's own `Status` is not 0. A sub-request that fails comes back as an item whose `Response.Status` is not 0, so test it before using its `Value`.
- **Independent requests only.** A sub-request cannot use another's result in the same batch, such as a search followed by `ByIds` on its IDs. Run the search first, then batch the follow-ups.
- **Writes.** Batches can carry create and update calls, but leave `RunInParallel` off when the order matters, and do not assume a failed item rolls back the others: the contract says nothing about transactions.
- **Default client only.** `API.General.Batch.Execute` sends through the default `tu.maintain` client. A second `TrimbleUnityMaintain` client cannot batch; make the calls one by one with its helper modules.

## See also

- [[Calling Generated Endpoints|Maintain-Calling-Generated-Endpoints]]
