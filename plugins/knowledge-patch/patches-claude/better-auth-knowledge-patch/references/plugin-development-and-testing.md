# Plugin Development and Testing

## Endpoint hooks, middleware, and context

### Endpoint hook middleware

_Source: `1.5-guide`._

Global and plugin `before` and `after` hooks share `AuthMiddleware`. Use `createAuthMiddleware` from `better-auth/api` directly for a global hook. Plugin hooks use arrays of `{ matcher, handler }` entries with the same middleware as the handler. An endpoint after hook can read the response from `ctx.context.returned`.

### Editing the context in an endpoint hook

Return an object with a `context` property from a before hook to pass revised input to the endpoint, for example `return { context: { ...ctx, body: { ...ctx.body, name: "Ada" } } }`. An after hook can use `ctx.context.newSession` when the endpoint created a session and `ctx.context.responseHeaders` for headers already set.

### Headers and cookies set by before hooks

_Source: `2026-11-better-auth-release-notes`._

From 1.7.15, headers and cookies set by `hooks.before` reach the response even if the hook returns nothing. When the endpoint sets the same header or cookie, its value takes precedence. [Response handling](https://github.com/better-auth/better-auth/pull/12145)

### Background work in auth hooks

Configure a handler through `advanced.backgroundTasks` for deferred work. Use `ctx.context.runInBackground(task)` for fire-and-forget tasks and `await ctx.context.runInBackgroundOrAwait(task)` for work that should be awaited when no handler is configured. Both take a promise.

### Plugin middleware and direct API calls

Plugin `middlewares: [{ path, middleware }]` apply to HTTP requests. Put checks needed for direct `auth.api` calls in the endpoint itself or endpoint middleware such as `use: [sessionMiddleware]`, which validates the session and provides `ctx.context.session`. In a hook, use `await getSessionFromCtx(ctx)` to read the session.

### Origin validation in plugin endpoints

Use `ctx.context.isTrustedOrigin(url, { allowRelativePaths: false })` to validate an absolute URL against the configured trusted origins. A plugin can contribute origins through its own `trustedOrigins` list.

### Typed plugin lookup and shared context

_Source: `1.5-guide`._

`PluginContext<Options>` provides `getPlugin` and `hasPlugin`. Register your plugin creator by augmenting `BetterAuthPluginRegistry` from `@better-auth/core` to type lookups by plugin ID. `getPlugin` returns `null` when the plugin is absent. The context passed to `init()` is shared through the auth lifecycle, and `init()` can return custom context values for other plugins.

```ts
declare module "@better-auth/core" {
  interface BetterAuthPluginRegistry<AuthOptions, Options> {
    "my-plugin": { creator: typeof myPlugin };
  }
}
```

## Plugin schemas, dispatch, and OpenAPI

### Plugin schema migration controls

A plugin can set `schema.<model>.disableMigration: true` to skip automatic schema work for that table. A plugin field's `references: { model, field, onDelete }` defaults to cascading deletes when `onDelete` is omitted.

### Client plugin endpoint dispatch

An inferred path such as `/my-plugin/hello-world` becomes `authClient.myPlugin.helloWorld()` when the client plugin declares `$InferServerPlugin: {} as ReturnType<typeof myPlugin>`. Bodyless calls default to GET. Set `pathMethods: { "/my-plugin/hello-world": "POST" }` for a bodyless write.

### OpenAPI JSON and reference UI

Register `openAPI({ disableDefaultReference: true })` to publish the JSON schema without the built-in reference UI. Read it through `auth.api.generateOpenAPISchema()` or serve it to an external reference UI from `/api/auth/open-api/generate-schema`.

## Errors and error hooks

### Machine-readable plugin errors

_Source: `1.5-guide`._

Plugin `$ERROR_CODES` now holds `RawError` objects with `code` and `message`. Build them with `defineErrorCodes` and pass the resulting entry to `APIError.from` to preserve its code in the response.

```ts
import { APIError } from "@better-auth/core/error";
import { defineErrorCodes } from "@better-auth/core/utils/error-codes";

const errors = defineErrorCodes({ INVALID_TOKEN: "Invalid token" });
throw APIError.from("BAD_REQUEST", errors.INVALID_TOKEN);
```

### Server-side error causes

_Source: `2026-10-better-auth-release-notes`._

In 1.7.12, `APIError.from("BAD_REQUEST", errors.INVALID_TOKEN, { cause })` preserves the underlying error for server-side callers and keeps it out of the HTTP response. When `auth.api.getSession()` fails during a database lookup, the original database error is available at `error.cause`. [Error causes](https://github.com/better-auth/better-auth/pull/11924)

### Awaited API error hooks

_Source: `2026-10-better-auth-release-notes`._

In 1.7.9, the server waits for `onAPIError.onError` before sending the response. A handler failure is logged and the response still goes out. [Error hook timing](https://github.com/better-auth/better-auth/pull/11766)

## Factories, sessions, and browser tests

### Test factories and authenticated requests

_Source: `1.5-guide`._

Register `testUtils` from `better-auth/plugins` on the test auth instance. Access its helpers through `(await auth.$context).test`. With `captureOTP: true`, `test.getOTP(email)` retrieves the captured code after a verification flow sends it.

```ts
const { test } = await auth.$context;
const user = test.createUser({ email: "test@example.com" });
await test.saveUser(user);
const { headers, session, token } = await test.login({ userId: user.id });
```

### Additional session fields in test helpers

_Source: `2026-09-better-auth-release-notes`._

In 1.7.4, the `testUtils` auth helpers support additional session fields, so tests can create sessions that include application-specific fields.

### Test browser cookies and OTP delivery

Use `test.getCookies({ userId, domain })` to create browser-test cookies, with `domain` defaulting to the base URL's hostname. OTP capture records a copy and still calls the configured delivery callback.

```ts
await context.addCookies(await test.getCookies({ userId, domain: "localhost" }))
```

### Test instance session context

In library tests, `getTestInstance()` returns `runWithUser(email, password, callback)`, which applies that user's session headers to test client calls inside the callback. `signInWithTestUser()` returns `runWithDefaultUser(callback)` for the fixture user. Both callbacks also receive headers for explicit server API calls.

```ts
const { client, runWithUser } = await getTestInstance();
await runWithUser("user@example.com", "password", async () => {
  const { data: session } = await client.getSession();
  console.log(session?.user.id);
});
```

## Database tests and compatibility

### Native transactions in database tests

_Source: `1.7.1`._

PostgreSQL and MySQL test instances can now use native database transactions.

### MySQL test instances

_Source: `2026-11-better-auth-release-notes`._

In 1.7.18, `getTestInstance({ testWith: "mysql" })` uses a local MySQL server at `127.0.0.1:3306` with the root password `root_password`. Each test instance uses its own database. [MySQL test setup](https://github.com/better-auth/better-auth/pull/12244)

### Vitest 5 compatibility

_Source: `2026-09-better-auth-release-notes`._

The 1.7.4 testing utilities support Vitest 5.
