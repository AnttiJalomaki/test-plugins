# Modern server framework integrations

## Fastify error filtering

### Fastify error filtering

(`10.0.0`)

Pass `shouldHandleError` to `fastifyIntegration()` to control which errors it captures. This example captures only `TypeError` instances through the integration.

```js
Sentry.init({
  integrations: [
    Sentry.fastifyIntegration({ shouldHandleError: (error) => error instanceof TypeError }),
  ],
});
```

## Elysia setup and error filtering

### Elysia setup and error filtering

(`modern-server-frameworks`)

The alpha `@sentry/elysia` SDK supports Elysia 1.4.0+ on Bun or on Node.js 18+ with the `@elysiajs/node` adapter and provides instrumentation independently of `@elysiajs/opentelemetry`. Initialize the SDK before creating the app and wrap the app before registering routes.

```ts
import * as Sentry from '@sentry/elysia';
import { Elysia } from 'elysia';

Sentry.init({ dsn: '___PUBLIC_DSN___' });
Sentry.withElysia(new Elysia()).get('/', () => 'OK').listen(3000);
```

On Node.js, use `new Elysia({ adapter: node() })` with `node` imported from `@elysiajs/node`.

### Elysia error filtering

(`modern-server-frameworks`)

The global error hook captures 5xx errors by default. Override the filter with `Sentry.withElysia(app, { shouldHandleError: ({ set }) => set.status === 503 })`.

## Hono runtime setup and instrumentation

### Hono runtime-specific middleware

(`modern-server-frameworks`)

For Hono 4+, install `@sentry/hono` and the matching version of its runtime peer (`@sentry/cloudflare`, `@sentry/node`, `@sentry/bun`, or `@sentry/deno`), removing `@hono/sentry` and `toucan-js` if migrating from the community middleware. On Bun, Deno, and Cloudflare Workers, register `app.use(sentry(app, options))` before routes, importing `sentry` from the `/bun`, `/deno`, or `/cloudflare` entry of `@sentry/hono`.

### Hono on Node.js

(`modern-server-frameworks`)

Preload an `instrument.mjs` that calls `init()` from `@sentry/hono/node` with `node --import ./instrument.mjs app.js`, then register `app.use(sentry(app))` using the same package entry. Profiling is available on Node.js with `nodeProfilingIntegration()` from `@sentry/profiling-node`.

### Hono Worker bindings

(`modern-server-frameworks`)

Set the Wrangler `nodejs_compat` flag to enable `AsyncLocalStorage`. Pass an options callback to read the DSN from Worker bindings.

```ts
import { sentry } from '@sentry/hono/cloudflare';
import { Hono } from 'hono';

const app = new Hono<{ Bindings: { SENTRY_DSN: string } }>();
app.use(sentry(app, env => ({ dsn: env.SENTRY_DSN })));
app.get('/', () => new Response('OK'));
export default app;
```

### Hono error filtering

(`modern-server-frameworks`)

The default error filter skips exceptions with 3xx or 4xx status codes. Use `shouldHandleError` to customize that filter.

### Hono exception hints

(`10.69.0-10.70.0`)

Exceptions captured by the Hono integration include `hint.originalException`, which is available to `beforeSend`.

### Hono Worker type compatibility

(`2026-09-sentry-javascript-sdks-release-notes`)

In 10.75.1, the Hono SDK accepts `@cloudflare/workers-types` v5 as a peer dependency.

### Automatic Hono instrumentation

(`2026-10-sentry-javascript-sdks-release-notes-1`)

From 11.2.0, Hono request spans use the matched route, middleware gets individual spans, and the SDK captures exceptions thrown by handlers automatically.

### Hono 5

(`2026-11-sentry-javascript-sdks-release-notes-2`)

The SDK supports Hono 5 from 11.18.0 and skips middleware spans for Hono 5 error and not-found handlers.

## Nitro build, startup, and request instrumentation

### Nitro build configuration

(`modern-server-frameworks`)

The beta `@sentry/nitro` SDK requires Nitro `3.0.260415-beta` or newer and Node.js 18.19.0+. Wrap the Nitro config with `withSentryConfig()` from `@sentry/nitro` to register the build module. With Nitro's Vite plugin, pass the wrapped config to `nitro()` from `nitro/vite`.

```ts
// nitro.config.ts
import { withSentryConfig } from '@sentry/nitro';
import { defineNitroConfig } from 'nitro/config';

export default withSentryConfig(defineNitroConfig({}), {
  org: '___ORG_SLUG___',
  project: '___PROJECT_SLUG___',
  authToken: process.env.SENTRY_AUTH_TOKEN,
});
```

### Nitro startup

(`modern-server-frameworks`)

Call `init()` from `@sentry/nitro` in a root `instrument.mjs`. Set `NODE_OPTIONS='--import ./instrument.mjs'` for `nitro dev` and `nitro preview`, or launch production with `node --import ./instrument.mjs .output/server/index.mjs`. The Nitro package re-exports the Node SDK API.

### Nitro request telemetry

(`modern-server-frameworks`)

`withSentryConfig()` enables Nitro's `tracingChannel` option. Middleware spans use `op: 'middleware.nitro'`, and path parameters appear as `url.path.parameter.<key>` attributes. The response's `Server-Timing` header carries `sentry-trace` and `baggage` to continue the server trace in the browser.

### Nitro error filtering

(`modern-server-frameworks`)

The SDK skips 3xx and 4xx `HTTPError`s when capturing errors and marking request spans as failed. To disable the SDK's error hook, pass `enableNitroErrorHandler: false` to `init()`.

### Nitro error capture

(`2026-10-sentry-javascript-sdks-release-notes-1`)

From 10.76.0 and 11.3.0, automatic Nitro error capture runs exclusively through Nitro's `error` hook.

### Nitro integration and request spans

(`2026-10-sentry-javascript-sdks-release-notes-2`)

In 11.9.0, the Nitro integrations merge into `nitroIntegration()`. A request has one `http.server` span with middleware as direct children and `handler` spans for h3 route handlers. Replace filters for the retired `auto.http.nitro.srvx` and `auto.http.nitro.h3` spans with filters for `http.server` or `handler` spans.

### Nitro database span filters

(`2026-11-sentry-javascript-sdks-release-notes-1`)

From 11.14.0, filter db0 spans by database dialect in `db.system.name`. The possible values are `mysql`, `postgresql`, `sqlite`, and `libsql`. For example, `mysql2` and `planetscale` map to `mysql`, and `better-sqlite3` and `cloudflare-d1` map to `sqlite`.

### Nitro server instrumentation

(`2026-11-sentry-javascript-sdks-release-notes-2`)

Nitro adds the `@sentry/nitro/import` preload entry in 11.17.0 and includes the Orchestrion instrumentation plugin in the server build from 11.18.0.

## TanStack Start initialization and middleware

### TanStack Start compatibility

(`2026-11-sentry-javascript-sdks-release-notes-2`)

The stable SDK in 11.16.0 supports `@tanstack/react-start` 1.169.0 and later. From 11.19.0, server function middleware is also traced in builds without Nitro.

### TanStack Start client setup

(`modern-server-frameworks`)

Call `init()` from `@sentry/tanstackstart-react` in `src/instrument.client.ts` and make `import './instrument.client';` the first import in `src/client.tsx`. For browser tracing, add the router integration after creating the router in `src/router.tsx`.

```ts
import * as Sentry from '@sentry/tanstackstart-react';

// Inside getRouter(), after creating the router:
if (!router.isServer) {
  Sentry.addIntegration(Sentry.tanstackRouterBrowserTracingIntegration(router));
}
```

### TanStack Start Vite plugin

(`modern-server-frameworks`)

Import `sentryTanstackStart` from `@sentry/tanstackstart-react/vite` and put it last in the Vite plugin list, after `tanstackStart()` and any other plugins. For production source map uploads, configure it with `sentryTanstackStart({ org, project, authToken: process.env.SENTRY_AUTH_TOKEN })`.

### TanStack Start server entry and preload

(`modern-server-frameworks`)

Call `init()` from `@sentry/tanstackstart-react` in a root `instrument.server.mjs`. In `src/server.ts`, wrap the handler to capture request errors and traces.

```ts
import { wrapFetchWithSentry } from '@sentry/tanstackstart-react';
import handler, { createServerEntry } from '@tanstack/react-start/server-entry';

export default createServerEntry(
  wrapFetchWithSentry({ fetch: (request: Request) => handler.fetch(request) }),
);
```

Preload the initializer for development with `NODE_OPTIONS='--import ./instrument.server.mjs' vite dev`. Copy the initializer into the deployed build output. For a Nitro deployment, start it with `node --import ./.output/server/instrument.server.mjs .output/server/index.mjs`. On deployments such as Vercel or Netlify where startup flags are unavailable, put `import '../instrument.server.mjs';` first in `src/server.ts`. That fallback limits automatic instrumentation to native Node.js APIs such as `fetch` and `http`. Cloudflare deployments require a different setup.

### TanStack Start global error middleware

(`modern-server-frameworks`)

In `src/start.ts`, place the SDK middleware first in each `createStart()` middleware array to capture request and server function errors. Report SSR rendering exceptions separately with `captureException()`.

```ts
import { createStart } from '@tanstack/react-start';
import {
  sentryGlobalFunctionMiddleware,
  sentryGlobalRequestMiddleware,
} from '@sentry/tanstackstart-react';

export const startInstance = createStart(() => ({
  requestMiddleware: [sentryGlobalRequestMiddleware],
  functionMiddleware: [sentryGlobalFunctionMiddleware],
}));
```

### TanStack Start server function attributes

(`2026-11-sentry-javascript-sdks-release-notes-1`)

From 11.15.0, server function middleware creates the spans. Change filename filters to `code.file.path` and remove uses of the old `tanstackstart.function.filename` and `tanstackstart.function.id` attributes.

### TanStack Start managed tunnel

(`2026-09-sentry-javascript-sdks-release-notes`)

From 10.75.3, the managed tunnel route accepts `POST` requests only.

## Effect layers, errors, spans, and logs

### Effect peer dependency

(`2026-10-sentry-javascript-sdks-release-notes-1`)

From 11.3.0, the alpha `@sentry/effect` package requires a stable Effect v4 release.

### Effect layer migration

(`2026-11-sentry-javascript-sdks-release-notes-2`)

In 11.18.0, `@sentry/effect` replaces `effectLayer` with `layer`, `SentryEffectTracer` with `layerTracer`, `SentryEffectLogger` with `layerLogger`, `SentryEffectMetricsLayer` with `layerMetrics`, and `SentryEffectExternalSpanLayer` with `layerExternalSpan`. Provide the tracing and logging layers directly in either Effect v3 or v4. The logging layer preserves existing loggers, including console output.

```ts
import { Layer } from 'effect';
import * as Sentry from '@sentry/effect';

const SentryLayer = Layer.mergeAll(
  Sentry.layer({ dsn: '__DSN__', tracesSampleRate: 1.0 }),
  Sentry.layerTracer,
  Sentry.layerLogger,
  Sentry.layerMetrics,
);
```

### Effect v4 error reporting

(`2026-09-sentry-javascript-sdks-release-notes`)

In 10.75.0, `effectLayer` registers an `ErrorReporter` on Effect v4. Failures reported through `Effect.withErrorReporting`, `ErrorReporter.report`, or the built-in HTTP and RPC reporting boundaries are captured automatically, honoring `ErrorReporter.ignore`, `ErrorReporter.severity`, and `ErrorReporter.attributes`.

### Effect span parenting

(`2026-10-sentry-javascript-sdks-release-notes-1`)

From 11.3.0, using external parents for Effect spans is opt-in, and Effect root spans are isolated.

### Effect log origin

(`10.69.0-10.70.0`)

Logs emitted by `SentryEffectLogger` carry the `sentry.origin` attribute.
