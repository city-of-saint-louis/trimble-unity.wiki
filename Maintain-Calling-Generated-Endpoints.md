Part of the [[Maintain Usage Guide|Maintain-Usage-Guide]]. Most of Maintain has no helper module. This page shows the three ways to reach those endpoints, and how to keep calls with many optional inputs readable.

## The three ways in

| Way | Arguments | Checks before sending | Use it when |
| --- | --- | --- | --- |
| `tu.maintain.API.<Area>.<Controller>.<Action>(...)` | positional, in contract order | throws if a required input is `undefined` or `null` | the endpoint has a few inputs |
| `callNamed(method, { ... })` (below) | one object, keyed by input name | the same, plus unknown names | the endpoint has many optional inputs |
| `tu.maintain.runRequest('Area/Controller/Action', { ... })` | one object, sent as the request body | none | you need to send something the generated method will not, such as leaving out an input the contract marks required |

All three send through the default `tu.maintain` client and resolve with Maintain's envelope (`Status`, `Message`, `ErrorMessages`, `Value`). A non-zero `Status` rejects.

## Positional arguments

Each generated method takes its inputs in the order the contract lists them: required inputs first, then optional ones in alphabetical order. Check the order on the [docs site](https://city-of-saint-louis.github.io/trimble-unity/) or in your editor's signature help, and pass `undefined` for an input you skip:

```js
// Pll/CaseTask/SetResult(CaTaskId, ResultCode, TaskCompleteDate?, TaskCompletedBy?)
await tu.maintain.API.Pll.CaseTask.SetResult(caTaskId, 'APPROVED')
```

An `undefined` input is left out of the request. `null` is sent as `null`, which Maintain answers with HTTP 500 for a non-nullable field such as a boolean.

The risk with long signatures is a value landing in the wrong slot. `Pll/CaseTask/Update` has 29 optional inputs, and `CaTaskId` is the fifth:

```js
// Hard to read and easy to get wrong
await tu.maintain.API.Pll.CaseTask.Update(undefined, undefined, undefined, undefined, caTaskId, ...)
```

## Named inputs with `callNamed`

`callNamed` calls a generated method with an object instead. It reads the input names from the method itself, so it stays correct if Trimble adds an input, and it throws on a misspelled name instead of sending nothing. The repository's live contract tests use the same function (`test/contracts/liveScenarios/callNamed.cjs`); copy it into your project:

```js
/**
 * Call a generated tu.maintain.API method with named inputs:
 *   callNamed(tu.maintain.API.Pll.CaseTask.Update, { CaTaskId: 42, ResponsibleUserId: 7 })
 */
function callNamed(method, inputs = {}) {
  // The generated method lists its inputs as { name: "X", ... } in positional order.
  const parameterNames = [...method.toString().matchAll(/\bname: "([^"]+)"/g)].map(match => match[1])
  const unknown = Object.keys(inputs).filter(name => !parameterNames.includes(name))
  if (unknown.length > 0) {
    throw new Error(`Unknown input(s) ${unknown.join(', ')}; expected one of ${parameterNames.join(', ')}`)
  }
  return method(...parameterNames.map(name => inputs[name]))
}

await callNamed(tu.maintain.API.Pll.CaseTask.Update, { CaTaskId: caTaskId, ResponsibleUserId: inspectorSid })
```

The other wiki pages use `callNamed` for any endpoint with more than a handful of optional inputs.

`callNamed` depends on the shape of the generated code. If a future release changes that shape, it throws `Unknown input(s)` for every name, and the live contract tests fail the same way, so you will know.

## `runRequest`

`tu.maintain.runRequest(path, body)` posts `body` to `{host}/api/protected/{path}` with the stored token, and nothing else. It does not check required inputs or names, so a typo is sent as is and usually ignored by Maintain. Use it when the generated method's checks get in the way, for example when the contract marks two alternative inputs as both required:

```js
// The contract lists WorkOrderIds and WorkOrderSids as required. Send just the SIDs:
const { Value: laborCosts } = await tu.maintain.runRequest('Ams/LaborCost/WorkOrderCostsByWorkOrder', {
  WorkOrderSids: [1234]
})
```

This is what the helper modules do internally. `runRequest` takes an optional third argument, `{ timeoutMs }`, for a slow endpoint.

On a second `TrimbleUnityMaintain` client, `runRequest` is a method of that client (`testSite.runRequest(...)`), so it is the way to reach an endpoint with no helper on a second site; its `API.*` methods always use the default client.

## Finding the endpoint you need

- The [docs site](https://city-of-saint-louis.github.io/trimble-unity/) lists every generated method with its inputs and descriptions.
- `test/contracts/maintain/` holds Trimble's OpenAPI document for each controller. Its `summary` and `description` often say which inputs are really needed together.
- `test/contracts/liveScenarios/` records, for each endpoint, how the City's sandbox answered when called with inputs that match no record (`accepted`, `refused('…')` with Maintain's message, or `serverError`). A `refused` message often names the input Maintain wanted.

## Enums

Numeric codes such as activity types are exported as `tu.maintain.tuEnums`:

```js
const { ActivityLinkActivityType, CommentActivityType } = tu.maintain.tuEnums
ActivityLinkActivityType.WorkOrder
```

Type definitions for request objects are on `tu.maintain.tuTypes`.

## See also

- [[Setup|Maintain-Setup]]
- [[Batch Execute|Maintain-Batch-Execute]]
- [[Errors and Troubleshooting|Maintain-Errors-and-Troubleshooting]]
