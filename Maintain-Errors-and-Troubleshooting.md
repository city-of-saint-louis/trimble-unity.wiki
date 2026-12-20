Part of the [[Maintain Usage Guide|Maintain-Usage-Guide]].

A call rejects in one of two ways. When Maintain answers with a non-zero `Status`, the Promise rejects with Maintain's own response body. When the request fails at the HTTP level, it rejects with a `TUError`. `TUError` is not an `Error` subclass and is not exported: recognize it by `Name === 'Trimble Unity Exception'`, and read its capitalized fields `Code`, `Message` and `Info`.

| `TUError` code | Cause |
| --- | --- |
| 2 | HTTP 401: not authenticated, or the token expired. Call `authenticate` again |
| 3 | HTTP 403: the account lacks permission for that service |
| 6 | Any other HTTP error, such as `API error: 500` |
| 7 | No response: check `MAINTAIN_HOST` and the network |
| 100, 101 | Authentication returned no token, or rejected the login |
| 200, 201, 202 | Permit submissions: `SUBMISSION_EXISTS`, `SUBMISSION_LOCKED`, `NOT_RESUBMITTABLE` ([[Permit Case Intake|Permit-Case-Intake]], [[Permit Submission Retries|Permit-Submission-Retries]]) |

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

`permit.submitCase` and `permit.resubmit` report Permit failures as issues in their result rather than rejecting; see [[Permit Case Intake|Permit-Case-Intake]] and [[Permit Submission Retries|Permit-Submission-Retries]].

Common problems:

- **HTTP 500 on a search or create:** usually a scalar where the contract expects an array (`CallerEmail`, `Status`, `RequestId`, `ProblemCode`), or `null` sent for a non-nullable field.
- **"Required input is missing for API call":** a generated method was called without a required positional argument, or the arguments are in the wrong order. Check the order on the docs site, or use a helper module if one covers the endpoint.
- **Empty `Value` from a search:** searches return IDs; an empty array means no match, not an error. Check that filters are arrays where needed.
- **Wrong client:** generated `API.*` methods always use the default `tu.maintain` client, even after you create a second `TrimbleUnityMaintain`.

## See also

- [[Setup|Maintain-Setup]]
- [[Calling Generated Endpoints|Maintain-Calling-Generated-Endpoints]]
