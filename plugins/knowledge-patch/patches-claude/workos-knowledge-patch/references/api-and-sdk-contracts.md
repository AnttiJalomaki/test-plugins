# API and SDK Contracts

## Client initialization and PKCE

### PKCE for Node public clients

Initialize with only a client ID in a browser, mobile app, or CLI. Open the returned `url` for sign-in and keep `codeVerifier` in secure on-device storage until the callback, including across app restarts.

```ts
import { WorkOS } from '@workos-inc/node';

const clientId = 'client_...';
const sdk = new WorkOS({ clientId });

function beginSignIn() {
  return sdk.userManagement.getAuthorizationUrlWithPKCE({
    provider: 'authkit',
    redirectUri: 'myapp://callback',
    clientId,
  });
}

function exchangeCode(code: string, codeVerifier: string) {
  return sdk.userManagement.authenticateWithCode({ clientId, code, codeVerifier });
}
```

### PKCE for Node confidential clients

Use the same flow with `new WorkOS('sk_...')` on the server. When `authenticateWithCode()` receives `codeVerifier`, it sends both `client_secret` and `code_verifier`.

### Python synchronous and asynchronous clients

The `workos` package accepts `api_key` and `client_id` in both client constructors. `AsyncWorkOSClient` provides asyncio support for a subset of SDK methods.

```python
from workos import AsyncWorkOSClient, WorkOSClient

sync_client = WorkOSClient(api_key="sk_...", client_id="client_...")
async_client = AsyncWorkOSClient(api_key="sk_...", client_id="client_...")
```

### Go v6 package-scoped clients

Install with `go get -u github.com/workos/workos-go/v6` and import feature packages under `github.com/workos/workos-go/v6/pkg/`, such as `usermanagement`, `auditlogs`, `organizations`, and `webhooks`. Each package has a default client configured through package functions and a `Client` type for custom configuration.

```go
package main

import (
    "github.com/workos/workos-go/v6/pkg/directorysync"
    "github.com/workos/workos-go/v6/pkg/sso"
)

func main() {
    sso.Configure("sk_...", "client_...")
    directorysync.SetAPIKey("sk_...")
}
```

## Backend, framework, and mobile SDK selection

### Elixir and Rust backend SDKs

Use the official `workos-elixir` or `workos-rust` client for an Elixir or Rust backend. [Elixir SDK](https://workos.com/docs/sdks/elixir) · [Rust SDK](https://workos.com/docs/sdks/rust)

### Java SDK name

The Java SDK guide lists the library as `workos-kotlin`. [Java SDK](https://workos.com/docs/sdks/java)

### Laravel backend SDK

For a Laravel backend, use the framework-specific `workos-php-laravel` library. [Laravel SDK](https://workos.com/docs/sdks/laravel)

### AuthKit for Astro and React Router

Astro and React Router have dedicated AuthKit SDKs, listed as `authkit-astro` and `authkit-react-router`. [Astro SDK](https://workos.com/docs/sdks/authkit-astro) · [React Router SDK](https://workos.com/docs/sdks/authkit-react-router)

### Native mobile SDKs

The official mobile libraries are `workos-android` for Android and `workos-ios` for iOS. [Android SDK](https://workos.com/docs/sdks/android) · [iOS SDK](https://workos.com/docs/sdks/ios)

### AuthKit framework and platform integrations

TanStack Start has a server-first AuthKit SDK, and Laravel Cloud has a prebuilt AuthKit starter kit. AuthKit is the default authentication provider for Convex and can be configured as a third-party auth provider for Supabase.

### AuthKit for application platforms

Hosting and app-building platforms can embed AuthKit into the applications built on their platform.

## Integration setup and API contract

### AuthKit CLI setup

Run the CLI to start an AuthKit integration.

```bash
npx workos@latest
```

### Published OpenAPI contract

The API contract is published as OpenAPI 3.1.1 YAML. The repository includes scripts for generating Postman collections under `scripts/postman/`. [spec/open-api-spec.yaml](https://github.com/workos/openapi-spec/blob/main/spec/open-api-spec.yaml)
