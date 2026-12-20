Part of the [[Maintain Usage Guide|Maintain-Usage-Guide]]. Install the package, point it at your Maintain site, and authenticate once. Every later call reuses the stored bearer token.

## Install

```sh
npm install trimble-unity
```

The package runs on Node.js 18 or later and ships CommonJS, ES module and TypeScript builds.

```js
const tu = require('trimble-unity')
// or
import * as tu from 'trimble-unity'
```

## Environment variables

Copy the repository's `dotenv` template to `.env` and fill it in. Never commit `.env`.

| Variable | What to put in it |
| --- | --- |
| `MAINTAIN_HOST` | The site root, such as `https://maintain.unity.trimble.com/CLIENT_InstanceName`, or the `ProtectedServicesBaseUrl` copied from the Unity Maintain navbar |
| `MAINTAIN_GATEWAY_ENABLED` | `true` for a gateway root ending in `/vN/{tenant}`; `false` (the default) for a site root |
| `MAINTAIN_LOGIN` | The Maintain login name of the account the integration runs as |
| `MAINTAIN_PASSWORD` | That account's password |

Do not use the API documentation URL as the host. The wrapper adds `/api/protected` itself, uses `/api/public` for authentication, and `/api-download/protected` for file downloads.

## Configure and authenticate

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

## Reuse a token

To avoid logging in on every run, store the token and restore it later:

```js
const token = tu.maintain.getToken()
// ...later, in another process
tu.maintain.setToken(token)
```

## More than one Maintain site

`tu.maintain` is a shared default client. For a second site, create another client. It has the same helper modules, including `permit`:

```js
const { TrimbleUnityMaintain } = tu.maintain
const testSite = new TrimbleUnityMaintain(process.env.MAINTAIN_TEST_HOST, { gatewayEnabled: false })
await testSite.authenticate(login, password)
await testSite.service_request.getById([5001])
```

The generated `API.*` methods always send through the default `tu.maintain` client, even when you call them as `testSite.API.*`. On a second client, use only its helper modules.

## Optional inputs and `null`

An omitted (`undefined`) input is left out of the request, so Maintain applies its own default. Pass `null` only when you mean to send `null`: Maintain returns HTTP 500 when a non-nullable field, such as a boolean, is sent as `null`.

## See also

- [[Calling Generated Endpoints|Maintain-Calling-Generated-Endpoints]]: positional arguments, named inputs and `runRequest`
- [[Errors and Troubleshooting|Maintain-Errors-and-Troubleshooting]]
