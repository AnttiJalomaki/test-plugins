# Apollo Server Runtime, HTTP, and Execution

## Runtime upgrade, dependencies, and integrations

### Server 4 end of life — server-v5-migration-update-2

Server 4 reached end of life on January 26, 2026.

### Runtime and GraphQL.js minimums — server-v5-migration

Upgrade to Node.js 20.0.0 or later and bring the `graphql` peer dependency up to at least 16.11.0 before upgrading the server.

### GraphQL.js dependency on Server 4 (4.9.4) — server-changelog

Use `graphql@16.7.0` or later on Server 4 to avoid a process crash in 16.6.0. The Server 4 peer dependency still permits 16.6.0, so check the installed version during upgrades.

### ES2023 compilation target — 5.0.0

The TypeScript build now emits ES2023 JavaScript, up from ES2020. Check the emitted server bundle if your build targets an older JavaScript version.

### Separate Express middleware packages — server-v5-migration

Move the `expressMiddleware` import from `@apollo/server/express4` to `@as-integrations/express4` for Express 4. For Express 5, use `@as-integrations/express5` with the same API. Both packages also work with Server 4, so you can switch integrations before upgrading the server.

```sh
npm install @as-integrations/express4
```

```ts
import { expressMiddleware } from '@as-integrations/express4';
```

### Standalone server uses Node.js HTTP directly — server-v5-migration

`startStandaloneServer` now uses Node's HTTP server directly, so Express-specific request and response behavior such as `X-Powered-By: Express` and automatic `ETag` headers drops away. Use `expressMiddleware` if you depend on Express behavior.

### DOM types in integration test suites — server-v5-migration

`@apollo/server-integration-testsuite` dropped its assumption that DOM globals are available. If your integration tests use those globals, include `DOM` alongside the existing libraries in the test suite's `tsconfig.json`.

```json
{
  "compilerOptions": {
    "lib": ["ES2023", "DOM"]
  }
}
```

### CommonJS declarations (4.7.5) — server-changelog

CommonJS consumers using TypeScript's `moduleResolution: "node16"` or `"nodenext"` now resolve CommonJS declarations from the package.

### Landing-page nonce option removed — 5.0.0

Remove `precomputedNonce` from landing-page plugin options when upgrading to 5.0.0.

## Outbound fetch, proxies, and reporting

### Outbound plugin fetch configuration — 5.0.0

The usage reporting, schema reporting, and subscription callback plugins now default to the built-in Node.js `fetch`, so proxy settings specific to `node-fetch` need to be updated. `ApolloServerPluginSubscriptionCallback` now accepts a `fetcher` option, which lets an existing callback plugin keep using `node-fetch` explicitly.

```js
import nodeFetch from "node-fetch";

const callbackPlugin = ApolloServerPluginSubscriptionCallback({
  fetcher: nodeFetch,
});
```

### Outbound HTTP proxy configuration — server-v5-migration

When migrating off `global-agent`, remove its bootstrap import and call, and replace `GLOBAL_AGENT_HTTP_PROXY`, `GLOBAL_AGENT_HTTPS_PROXY`, and `GLOBAL_AGENT_NO_PROXY` with `HTTP_PROXY`, `HTTPS_PROXY`, and `NO_PROXY` respectively. On Node.js 24 or later, start with `NODE_USE_ENV_PROXY=1`. On Node.js 20 or 22, configure Undici's global dispatcher with an `EnvHttpProxyAgent`.

```sh
NODE_USE_ENV_PROXY=1 HTTPS_PROXY=http://proxy.example:8080 NO_PROXY=localhost node server.js
```

To keep the existing `global-agent` setup for reporting, install `node-fetch@2` and pass it as `fetcher` to the reporting plugins you use. If you enabled reporting through environment variables alone, add `ApolloServerPluginUsageReporting` explicitly for `APOLLO_KEY` and `APOLLO_GRAPH_REF`, or `ApolloServerPluginSchemaReporting` for `APOLLO_SCHEMA_REPORTING`, and supply the `fetcher` option.

### Reporting API key validation (4.9.3) — server-changelog

Startup trims whitespace from API keys and throws if the resulting key is invalid as an HTTP header value. Check the configured key if a deployment starts failing after this upgrade.

### Reporting request timeout (4.0.5) — server-changelog

Each usage report send attempt has a 30-second timeout by default. Change it with `ApolloServerPluginUsageReporting({ requestTimeoutMs: 15_000 })`.

### Disabling environment-configured schema reporting (4.0.5) — server-changelog

Add `ApolloServerPluginSchemaReportingDisabled()` to `plugins` to override `APOLLO_SCHEMA_REPORTING`. Startup rejects combining a disabled reporting plugin with its enabled counterpart.

### Reporting on federated subgraphs (4.2.0 and 4.3.1) — server-changelog

A detected subgraph with an API key and graph ref logs a warning and skips automatic usage reporting. Explicit installation can still enable usage reporting. From 4.3.1, subgraph detection recognizes both `_Service.sdl: String` and `_Service.sdl: String!`, including for inline trace activation and the startup check for schema reporting.

### Error masking in reports and traces (4.0.0) — server-changelog

Usage reporting and inline traces now default to the error message `<masked>` and an extension named `maskedBy`. Replace the old `rewriteError` option with `sendErrors` for `ApolloServerPluginUsageReporting` or `includeErrors` for `ApolloServerPluginInlineTrace`.

## Variable coercion and document validation

### Testing variable coercion responses before upgrading — server-v5-migration-update-2

Starting in Server 4.6.0, set `status400ForVariableCoercionErrors: true` to test how clients and monitoring handle HTTP 400 for variable coercion errors before upgrading. The option is planned for removal in a future major release.

```ts
const server = new ApolloServer({ schema, status400ForVariableCoercionErrors: true });
```

### HTTP 400 for variable coercion errors — server-v5-migration

Invalid GraphQL variable values now return HTTP 400 by default. To preserve Server 4's HTTP 200 response for these errors, set `status400ForVariableCoercionErrors: false` in the server constructor.

```ts
const server = new ApolloServer({
  typeDefs,
  resolvers,
  status400ForVariableCoercionErrors: false,
});
```

### Variable coercion error limit — 5.3.0

Set `executionOptions.maxCoercionErrors` in the `ApolloServer` constructor to limit errors collected while coercing GraphQL variables.

```js
const server = new ApolloServer({
  typeDefs,
  resolvers,
  executionOptions: { maxCoercionErrors: 50 },
});
```

### Custom variable coercion error codes (4.2.0) — server-changelog

A custom scalar's `parseValue` can throw an error with `extensions.code`, which the server preserves during variable coercion. `BAD_USER_INPUT` is the fallback when the error has no code.

### Document validation error limit — 5.3.0

Set `validationOptions.maxErrors` in the `ApolloServer` constructor to cap the errors collected during GraphQL document validation.

```js
const server = new ApolloServer({
  typeDefs,
  resolvers,
  validationOptions: { maxErrors: 10 },
});
```

### Recursive selection limit (4.12.0) — server-changelog

`maxRecursiveSelections` caps selections after expanding fragments. The rule is off by default. Set `maxRecursiveSelections: true` for a limit of 10,000,000 or pass a numeric limit, as in `new ApolloServer({ schema, maxRecursiveSelections: 100_000 })`.

### Schema suggestions in validation errors (4.11.0) — server-changelog

Set `new ApolloServer({ schema, hideSchemaDetailsFromClientErrors: true })` to suppress “Did you mean” suggestions in client-facing validation errors. The setting applies independently of introspection.

### Detecting disabled introspection (4.0.2) — server-changelog

Errors for disabled introspection carry `extensions.validationErrorCode`. Compare that value with `ApolloServerValidationErrorCode.INTROSPECTION_DISABLED`, exported from `@apollo/server/errors`.

### Skipping document validation (4.10.0) — server-changelog

The Server 1 `skipValidation` option returns as `dangerouslyDisableValidation`. `new ApolloServer({ schema, dangerouslyDisableValidation: true })` skips GraphQL document validation, so only use it when another trusted layer has already validated every operation against the same schema.

## HTTP bodies, headers, serialization, and batches

### Standalone server request body encodings — 5.4.0

`startStandaloneServer` now accepts only UTF-8, UTF-16 (little- or big-endian), and UTF-32 (little- or big-endian) request bodies. Requests using any other charset receive HTTP `415 Unsupported Media Type`.

### Standalone GraphQL GET content types — 5.5.0

To mitigate a browser-dependent CSRF bypass affecting deployments that authenticate with cookies or HTTP Basic Auth, `startStandaloneServer` now returns HTTP 415 for GraphQL `GET` requests with a `Content-Type` other than `application/json` (parameters such as `charset=utf-8` are allowed). With default CSRF prevention enabled, a GraphQL `GET` request without `Content-Type` requires a non-empty `X-Apollo-Operation-Name` or `Apollo-Require-Preflight` header.

### Standalone body limit (4.2.0) — server-changelog

`startStandaloneServer` restores the 50 MB request body limit used by Server 3.

### POST envelope validation (4.2.0 and 4.2.2) — server-changelog

A GraphQL POST returns HTTP 400 for a non-string `operationName` or a non-object `variables` or `extensions`. From 4.2.2, each of these optional fields also accepts JSON `null`.

### HTTP headers in integrations (4.3.1 and 4.3.2) — server-changelog

Express integration request headers use `HeaderMap` for case-insensitive lookups from 4.3.1. From 4.3.2, custom integrations passing a typed `HeaderMap` must use `new HeaderMap()` because a plain `Map` no longer satisfies the type.

### Custom HTTP result serialization (4.8.0 and 4.10.0) — server-changelog

The `stringifyResult` constructor option receives a formatted GraphQL execution result and returns the HTTP serialization. From 4.10.0 it can return `Promise<string>` and is also called for error responses.

```js
const server = new ApolloServer({
  schema,
  stringifyResult: (result) => JSON.stringify(result, null, 2),
})
```

### HTTP state for batched operations (4.1.0 and 4.1.1) — server-changelog

Use `requestContext.requestIsBatched` to detect operations in an HTTP batch. Plugins share `requestContext.request.http` across the batch and see one another's response header and status changes. Gateways receive `requestIsBatched` from 4.1.1.

### Cache control for HTTP batches (4.1.0) — server-changelog

The cache-control plugin sets the HTTP `Cache-Control` header using the policies of all operations in the batch. It leaves an existing header alone if its format is one the plugin would never emit.

## Incremental delivery and subscription callbacks

### Incremental protocols and legacy executor configuration — 5.0.0, 5.1.0, 5.2.0

(5.0.0) The experimental `@defer` and `@stream` support in 5.0.0 requires exactly `graphql@17.0.0-alpha.2`. It uses the same incremental response protocol as Server 4, so keep clients configured for that protocol.

```sh
npm install --save-exact graphql@17.0.0-alpha.2
```

(5.1.0) Install `graphql@17.0.0-alpha.9` and add `@defer` and `@stream` to the schema to enable incremental delivery. Clients use the following `Accept` header to receive multipart responses. If you use GraphQL.js 16 without incremental delivery, you can keep it without changes.

```sh
npm install --save-exact graphql@17.0.0-alpha.9
```

```http
Accept: multipart/mixed; incrementalSpec=v0.2
```

(5.1.0) Upgrade from `graphql@17.0.0-alpha.2` to `graphql@17.0.0-alpha.9` to keep incremental delivery working. If clients still send `Accept: multipart/mixed; deferSpec=20220824`, install `@yaacovcr/transform`. The server loads it on demand and returns an error for those requests if the package is missing.

(5.2.0) To serve clients that send `Accept: multipart/mixed; deferSpec=20220824`, pass `legacyExecuteIncrementally` from `@yaacovcr/transform` as the `legacyExperimentalExecuteIncrementally` option when constructing `ApolloServer`. The server returns an error for these requests when the option is omitted.

```ts
import { ApolloServer } from '@apollo/server';
import { legacyExecuteIncrementally } from '@yaacovcr/transform';

const server = new ApolloServer({
  schema,
  legacyExperimentalExecuteIncrementally: legacyExecuteIncrementally,
});
```

### Versioned incremental result types — 5.1.0

Add the `Alpha2` suffix to existing incremental result type imports from `@apollo/server` for legacy payloads. Use `Alpha9` types for the current protocol, which also exports types for pending and completed results.

```ts
import type {
  GraphQLExperimentalFormattedInitialIncrementalExecutionResultAlpha2,
  GraphQLExperimentalFormattedInitialIncrementalExecutionResultAlpha9,
  GraphQLExperimentalPendingResultAlpha9,
  GraphQLExperimentalFormattedCompletedResultAlpha9,
} from '@apollo/server'
```

### Plugin hooks for incremental payloads (4.0.0) — server-changelog

Use `didEncounterSubsequentErrors` to observe errors from later incremental results and `willSendSubsequentPayload` to observe each payload sent after the initial result.

### HTTP subscription callbacks (4.9.0 to 4.10.4) — server-changelog

Register `ApolloServerPluginSubscriptionCallback` on a subgraph to send subscription events to an HTTP callback URL registered by the Router. The plugin became generally available in 4.10.0, and callback subscriptions bypass `executionDidStart` and `willResolveField`.

```js
import { ApolloServer } from '@apollo/server'
import { ApolloServerPluginSubscriptionCallback } from '@apollo/server/plugin/subscriptionCallback'

const server = new ApolloServer({
  schema,
  plugins: [ApolloServerPluginSubscriptionCallback()],
})
```

From 4.10.4, heartbeats start before `subscribe()` resolves, allowing asynchronous subscription setup to continue while the server sends heartbeats.

## Plugin lifecycle and serverless startup

### Plugin request and startup contexts (4.0.0) — server-changelog

Plugins read `requestContext.contextValue` and must allow `requestDidStart` hooks to run in parallel. Rename `GraphQLServiceContext` to `GraphQLServerContext`, which exposes `startedInBackground` and drops `schemaHash`, `persistedQueries`, and `serverlessFramework`.

### Serverless startup (4.0.0) — server-changelog

Call `server.startInBackgroundHandlingStartupErrorsByLoggingAndFailingAllRequests()` when a serverless integration cannot await startup. The method logs startup failures and makes subsequent requests fail.

## Document caches, APQ, and cache-control types

### Shared parsed document store (4.6.0) — server-changelog

Entries in a custom `documentStore` are now keyed with a stable schema hash. Server instances using the same schema can reuse parsed and validated documents from a shared store.

### APQ cache prefixing (4.3.0) — server-changelog

For `persistedQueries.cache`, supply a cache that permits key prefixing so the server can apply `apq:`. The constructor rejects a cache configured with `PrefixingKeyValueCache.cacheDangerouslyDoesNotNeedPrefixesForIsolation` for this option.

### Cache-control type imports (4.0.0) — server-changelog

Import `CacheScope`, `CacheHint`, `CacheAnnotation`, `CachePolicy`, and `ResolveInfoCacheControl` from `@apollo/cache-control-types`. `CacheScope` is a TypeScript type and has no runtime enum export.

## Landing-page behavior and telemetry

### Embedded landing-page telemetry (4.7.0) — server-changelog

Pass `embed: { runTelemetry: false }` to `ApolloServerPluginLandingPageLocalDefault` or `ApolloServerPluginLandingPageProductionDefault` to turn off event and error telemetry in the embedded UI.

### Landing-page operation and endpoint settings (4.5.0) — server-changelog

Set `collectionId` and `operationId` on either landing-page plugin to preload a saved operation. On the local landing page, `embed.endpointIsEditable` controls the endpoint input, and `embed.initialState` sets schema polling and introspection headers.

```js
ApolloServerPluginLandingPageLocalDefault({
  collectionId: 'abcdef',
  operationId: '12345',
  embed: {
    endpointIsEditable: false,
    initialState: {
      pollForSchemaUpdates: false,
      sharedHeaders: { 'X-Client-Name': 'sandbox' },
    },
  },
})
```
