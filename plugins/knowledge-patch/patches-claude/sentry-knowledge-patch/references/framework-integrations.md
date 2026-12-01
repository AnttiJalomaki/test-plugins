# Framework Integrations

## Elysia

### Elysia setup and error filtering

Source batch: `modern-server-frameworks`.

The alpha `@sentry/elysia` SDK supports Elysia 1.4.0+ on Bun or on Node.js 18+ with the `@elysiajs/node` adapter and provides instrumentation independently of `@elysiajs/opentelemetry`. Initialize the SDK before creating the app and wrap the app before registering routes.

```ts
import * as Sentry from '@sentry/elysia';
import { Elysia } from 'elysia';

Sentry.init({ dsn: '___PUBLIC_DSN___' });
Sentry.withElysia(new Elysia()).get('/', () => 'OK').listen(3000);
```

On Node.js, use `new Elysia({ adapter: node() })` with `node` imported from `@elysiajs/node`.

### Elysia error filtering

Source batch: `modern-server-frameworks`.

The global error hook captures 5xx errors by default. Override the filter with `Sentry.withElysia(app, { shouldHandleError: ({ set }) => set.status === 503 })`.

## Hono

### Hono runtime-specific middleware

Source batch: `modern-server-frameworks`.

For Hono 4+, install `@sentry/hono` and the matching version of its runtime peer (`@sentry/cloudflare`, `@sentry/node`, `@sentry/bun`, or `@sentry/deno`), removing `@hono/sentry` and `toucan-js` if migrating from the community middleware. On Bun, Deno, and Cloudflare Workers, register `app.use(sentry(app, options))` before routes, importing `sentry` from the `/bun`, `/deno`, or `/cloudflare` entry of `@sentry/hono`.

### Hono on Node.js

Source batch: `modern-server-frameworks`.

Preload an `instrument.mjs` that calls `init()` from `@sentry/hono/node` with `node --import ./instrument.mjs app.js`, then register `app.use(sentry(app))` using the same package entry. Profiling is available on Node.js with `nodeProfilingIntegration()` from `@sentry/profiling-node`.

### Hono Worker bindings

Source batch: `modern-server-frameworks`.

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

Source batch: `modern-server-frameworks`.

The default error filter skips exceptions with 3xx or 4xx status codes. Use `shouldHandleError` to customize that filter.

### Hono exception hints

Source batch: `10.69.0-10.70.0`.

Exceptions captured by the Hono integration include `hint.originalException`, which is available to `beforeSend`.

### Hono Worker type compatibility

Source batch: `2026-09-sentry-javascript-sdks-release-notes`.

In 10.75.1, the Hono SDK accepts `@cloudflare/workers-types` v5 as a peer dependency.

### Automatic Hono instrumentation

Source batch: `2026-10-sentry-javascript-sdks-release-notes-1`.

From 11.2.0, Hono request spans use the matched route, middleware gets individual spans, and the SDK captures exceptions thrown by handlers automatically.

### Hono 5

Source batch: `2026-11-sentry-javascript-sdks-release-notes-2`.

The SDK supports Hono 5 from 11.18.0 and skips middleware spans for Hono 5 error and not-found handlers.

## Nitro

### Nitro build configuration

Source batch: `modern-server-frameworks`.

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

Source batch: `modern-server-frameworks`.

Call `init()` from `@sentry/nitro` in a root `instrument.mjs`. Set `NODE_OPTIONS='--import ./instrument.mjs'` for `nitro dev` and `nitro preview`, or launch production with `node --import ./instrument.mjs .output/server/index.mjs`. The Nitro package re-exports the Node SDK API.

### Nitro request telemetry

Source batch: `modern-server-frameworks`.

`withSentryConfig()` enables Nitro's `tracingChannel` option. Middleware spans use `op: 'middleware.nitro'`, and path parameters appear as `url.path.parameter.<key>` attributes. The response's `Server-Timing` header carries `sentry-trace` and `baggage` to continue the server trace in the browser.

### Nitro error filtering

Source batch: `modern-server-frameworks`.

The SDK skips 3xx and 4xx `HTTPError`s when capturing errors and marking request spans as failed. To disable the SDK's error hook, pass `enableNitroErrorHandler: false` to `init()`.

### Nitro error capture

Source batch: `2026-10-sentry-javascript-sdks-release-notes-1`.

From 10.76.0 and 11.3.0, automatic Nitro error capture runs exclusively through Nitro's `error` hook.

### Nitro integration and request spans

Source batch: `2026-10-sentry-javascript-sdks-release-notes-2`.

In 11.9.0, the Nitro integrations merge into `nitroIntegration()`. A request has one `http.server` span with middleware as direct children and `handler` spans for h3 route handlers. Replace filters for the retired `auto.http.nitro.srvx` and `auto.http.nitro.h3` spans with filters for `http.server` or `handler` spans.

### Nitro server instrumentation

Source batch: `2026-11-sentry-javascript-sdks-release-notes-2`.

Nitro adds the `@sentry/nitro/import` preload entry in 11.17.0 and includes the Orchestrion instrumentation plugin in the server build from 11.18.0.

## TanStack Start

### TanStack Start client setup

Source batch: `modern-server-frameworks`.

Call `init()` from `@sentry/tanstackstart-react` in `src/instrument.client.ts` and make `import './instrument.client';` the first import in `src/client.tsx`. For browser tracing, add the router integration after creating the router in `src/router.tsx`.

```ts
import * as Sentry from '@sentry/tanstackstart-react';

// Inside getRouter(), after creating the router:
if (!router.isServer) {
  Sentry.addIntegration(Sentry.tanstackRouterBrowserTracingIntegration(router));
}
```

### TanStack Start server entry and preload

Source batch: `modern-server-frameworks`.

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

Source batch: `modern-server-frameworks`.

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

### TanStack Start compatibility

Source batch: `2026-11-sentry-javascript-sdks-release-notes-2`.

The stable SDK in 11.16.0 supports `@tanstack/react-start` 1.169.0 and later. From 11.19.0, server function middleware is also traced in builds without Nitro.

### TanStack Start server function attributes

Source batch: `2026-11-sentry-javascript-sdks-release-notes-1`.

From 11.15.0, server function middleware creates the spans. Change filename filters to `code.file.path` and remove uses of the old `tanstackstart.function.filename` and `tanstackstart.function.id` attributes.

## Next.js

### Next.js middleware tracing

Source batch: `10.69.0-10.70.0`.

The Next.js SDK's middleware wrappers no longer create tracing spans.

### Next.js cache span correlation

Source batch: `2026-10-sentry-javascript-sdks-release-notes-1`.

From 11.3.0, a `cache.get` hit for `"use cache"` links to the `cache.put` span that filled the entry with `sentry.link.type: 'cache_origin'`. From 11.5.0, the fill span includes `code.file.path`.

### Next.js on Cloudflare Workers

Source batch: `2026-10-sentry-javascript-sdks-release-notes-1`.

From 11.6.0, wrap the Worker entry with `withSentry` from `@sentry/nextjs/cloudflare` to get Next.js server spans on Workers. For OpenNext, wrap the generated handler.

```ts
import { withSentry } from '@sentry/nextjs/cloudflare';
import handler from './.open-next/worker.js';

export default withSentry(
  env => ({ dsn: env.SENTRY_DSN, tracesSampleRate: 1.0 }),
  handler,
);
```

### Next.js prerender trace propagation

Source batch: `2026-10-sentry-javascript-sdks-release-notes-2`.

From 11.9.0, prerendered pages, including ISR pages, omit trace meta tags. With `cacheComponents`, page-load tracing can wait for trace context in the streamed part of the document. For a custom OpenTelemetry setup, register `NextSentryPropagator` in place of `SentryPropagator` and pass the tracer provider to `markPrerendersOnTracerProvider`.

### Next.js cache links across instances

Source batch: `2026-10-sentry-javascript-sdks-release-notes-2`.

From 11.9.0, a `"use cache"` hit can link to its fill span across server instances.

### Next.js Pages Router trace continuation

Source batch: `2026-11-sentry-javascript-sdks-release-notes-2`.

From 11.21.0, Pages Router pageload spans continue the trace from injected trace meta tags.

## Nuxt

### Nuxt module toggle

Source batch: `9.0.0`.

Set `sentry.enabled` to `false` in the Nuxt config to disable the SDK module.

```ts
export default defineNuxtConfig({
  modules: ['@sentry/nuxt/module'],
  sentry: { enabled: false },
});
```

### Nuxt Vite server initialization

Source batch: `2026-10-sentry-javascript-sdks-release-notes-2`.

In 11.10.0, Node.js production builds with Nuxt 4.6's experimental `server: { builder: 'vite' }` auto-load `sentry.server.config` for request tracing and supported database instrumentation.

### Nuxt server configuration and errors

Source batch: `2026-11-sentry-javascript-sdks-release-notes-2`.

From 11.18.0, configure the SDK for Cloudflare in `sentry.cloudflare.config.ts`. The SDK also captures errors caught by `<NuxtErrorBoundary>` during server-side rendering.

## Vue, Nuxt, and Pinia components

### Vue and Nuxt component tracing

Source batch: `9.0.0`.

Configure Vue tracing through `vueIntegration({ tracingOptions: … })`. Vue and Nuxt omit component `"update"` spans by default, so include `'update'` in the hooks for components whose updates you want to trace.

```js
Sentry.vueIntegration({
  tracingOptions: { trackComponents: true, hooks: ['update'] },
});
```

### Pinia breadcrumbs

Source batch: `9.0.0`.

Pinia breadcrumbs now include state from all stores, so a breadcrumb can include state from stores other than the one that changed.

### Vue error handling

Source batch: `9.0.0-guide`.

Remove `logErrors` from `vueIntegration()`. Errors go to your Vue error handler when one is configured and are rethrown otherwise.

### Pinia state transformer input

Source batch: `9.0.0-guide`.

In Vue’s `createSentryPiniaPlugin()` and Nuxt’s `piniaIntegration()`, `stateTransformer` receives an object keyed by store ID. Update the transformer to select and redact fields within each store’s state.

### Vue and Nuxt UI spans without mixins

Source batch: `2026-10-sentry-javascript-sdks-release-notes-1`.

From 10.76.0, the Vue and Nuxt SDKs record their default UI spans even when Options API mixins are unavailable.

## Svelte and SvelteKit

### Svelte and SvelteKit defaults

Source batch: `9.0.0`.

Svelte component update tracking is disabled by default. SvelteKit injects the fetch proxy script only for versions below 2.16.0 and removed the `fetchProxyScriptNonce` option.

### SvelteKit fetch proxy CSP

Source batch: `9.0.0-guide`.

If your version of SvelteKit still needs the SDK’s fetch proxy script, allow the script with a CSP hash or disable script injection.

### SvelteKit worker metrics

Source batch: `10.69.0-10.70.0`.

The SvelteKit SDK's worker entry point exports `metrics`.

### SvelteKit 3 error handling and dependencies

Source batch: `2026-09-sentry-javascript-sdks-release-notes`.

`handleErrorWithSentry` handles SvelteKit 3 error kinds in 10.74.0, which also reads the Cloudflare execution context from `platform.ctx`. In 11.1.0, SvelteKit 3 resolves `@opentelemetry/api` through the SDK.

### Stable SvelteKit 3 support

Source batch: `2026-10-sentry-javascript-sdks-release-notes-1`.

11.4.0 adds support for stable SvelteKit 3. Source map uploads for SvelteKit 3 are fixed in 11.6.0 and 10.76.2.

### Console logs in SvelteKit Workers

Source batch: `2026-10-sentry-javascript-sdks-release-notes-1`.

The SvelteKit SDK's Worker entry exports `consoleLoggingIntegration` from 11.5.0 and 10.76.1.

## Solid and SolidStart

### SolidStart server initialization

Source batch: `9.0.0`.

SolidStart defaults to preloading its server initializer with Node's `--import`. Set `autoInjectServerSentry: 'experimental_dynamic-import'` to opt into dynamic import. The SDK removed the `sentrySolidStartVite` export.

### Solid Router v1 support

Source batch: `10.69.0-10.70.0`.

The Solid and SolidStart SDKs support `@solidjs/router` v1.

### Solid 2 support and entry points

Source batch: `2026-11-sentry-javascript-sdks-release-notes-1`.

11.15.0 adds a Solid 2 SDK entry with error boundary capture and tracing support for Solid Router 2.

Source batch: `2026-11-sentry-javascript-sdks-release-notes-2`.

Use `@sentry/solid/solid2` for the alpha SDK and `@sentry/solid/solid2/solidrouter` for Solid Router 2 tracing. In 11.16.0, server spans use the matched route and the server trace continues in browser pageloads. Cloudflare Workers support arrives in 11.17.0, with pageload trace continuation in 11.18.0. Starting in 11.19.0, Solid 2 observe records from the build produce spans.

## React and React Router

### React error boundary callback types

Source batch: `9.0.0-guide`.

`componentStack` is a `string` in `ErrorBoundary`'s `onError` and `onReset` callbacks. In `onUnmount` it is `string | null`, with `null` indicating that no error was thrown.

### React Router instrumentation default

Source batch: `10.68.0`.

The React Router SDK now uses React Router's instrumentation API by default.

### React Router nonce and Worker support

Source batch: `2026-10-sentry-javascript-sdks-release-notes-1`.

From 11.2.0, `createSentryHandleRequest` supports request-scoped CSP nonces. From 11.5.0, the React Router SDK's Cloudflare entry exports `createSentryServerInstrumentation`.

### React Router Web Streams rendering

Source batch: `2026-10-sentry-javascript-sdks-release-notes-2`.

From 11.10.0, `createSentryHandleRequest` supports `renderToReadableStream`.

## Remix

### Remix server instrumentation

Source batch: `9.0.0-guide`.

Remove the `autoInstrumentRemix` option. The SDK now enables this instrumentation automatically.

### Remix 3 package support

Source batch: `2026-09-sentry-javascript-sdks-release-notes`.

In 11.1.0, the Remix SDK adds export subpaths and optional peer dependencies for Remix 3.

### Remix 3 server instrumentation

Source batch: `2026-10-sentry-javascript-sdks-release-notes-1`.

From 11.2.0, start the app with `--import @sentry/remix/v3/node` in place of `--import remix/node-tsx`. The SDK enriches each `fetch-router` request's `http.server` span with the matched `http.route`, response status, and a low-cardinality name.

### Remix 3 browser SDK and source maps

Source batch: `2026-10-sentry-javascript-sdks-release-notes-1`.

11.3.0 adds a bundled browser entry, component render error capture, and source map uploads with debug IDs injected by the asset server. Remix 3 integration is marked alpha in 11.3.0, and 11.4.0 aligns its dependencies with Remix 3.0.0.

### Remix 3 page tracing

Source batch: `2026-10-sentry-javascript-sdks-release-notes-1`.

From 11.5.0, browser page-load and navigation spans use parameterized route names, and the server reports the matched route on HTML responses. From 11.6.0, the server trace propagates to page-load spans.

## Astro and Gatsby

### Astro route parameterization

Source batch: `10.0.0`.

The Astro SDK uses parameterized routes for Astro 5 server requests and for client-side routes, grouping concrete URLs under their route patterns.

### Astro on Bun and Deno

Source batch: `2026-11-sentry-javascript-sdks-release-notes-2`.

From 11.18.0, Astro uses the corresponding runtime's integrations when running on Bun or Deno.

### Gatsby React 19 compatibility

Source batch: `10.69.0-10.70.0`.

The Gatsby SDK's React peer dependency range includes React 19.

## NestJS

### NestJS integration migration

Source batch: `9.0.0`.

Import `nestIntegration` from `@sentry/nestjs`. Remove references to `setupNestErrorHandler`, `@WithSentry`, `SentryService`, `SentryTracingInterceptor`, `SentryGlobalGraphQLFilter`, and `SentryGlobalGenericFilter`.

### NestJS WebSocket errors

Source batch: `10.68.0`.

`SentryGlobalFilter` now captures WebSocket errors alongside the other errors it handles.

### NestJS cron monitors

Source batch: `2026-11-sentry-javascript-sdks-release-notes-1`.

From 11.11.0, opt in to check-ins for every `@Cron()` method with `Sentry.nestIntegration({ monitorCronJobs: true, excludeCronJobs: ['cleanup'] })`. Each monitored job creates a billed monitor. When a method also has `@SentryCron`, it reports once using the decorator's slug and options. The SDK can derive monitor config from `@Cron`.

### NestJS MCP tool errors

Source batch: `2026-11-sentry-javascript-sdks-release-notes-2`.

From 11.16.0, `SentryGlobalFilter` captures tool errors from `@nestjs/mcp`.

### NestJS WebSocket traces

Source batch: `2026-11-sentry-javascript-sdks-release-notes-2`.

From 11.20.0 on NestJS 12 or later, each message handled by a WebSocket gateway starts its own trace with a `websocket` span named `WS <namespace> <pattern>`.

## Fastify

### Fastify error filtering

Source batch: `10.0.0`.

Pass `shouldHandleError` to `fastifyIntegration()` to control which errors it captures. This example captures only `TypeError` instances through the integration.

```js
Sentry.init({
  integrations: [
    Sentry.fastifyIntegration({ shouldHandleError: (error) => error instanceof TypeError }),
  ],
});
```

## Effect

### Effect log origin

Source batch: `10.69.0-10.70.0`.

Logs emitted by `SentryEffectLogger` carry the `sentry.origin` attribute.

### Effect v4 error reporting

Source batch: `2026-09-sentry-javascript-sdks-release-notes`.

In 10.75.0, `effectLayer` registers an `ErrorReporter` on Effect v4. Failures reported through `Effect.withErrorReporting`, `ErrorReporter.report`, or the built-in HTTP and RPC reporting boundaries are captured automatically, honoring `ErrorReporter.ignore`, `ErrorReporter.severity`, and `ErrorReporter.attributes`.

### Effect peer dependency

Source batch: `2026-10-sentry-javascript-sdks-release-notes-1`.

From 11.3.0, the alpha `@sentry/effect` package requires a stable Effect v4 release.

### Effect span parenting

Source batch: `2026-10-sentry-javascript-sdks-release-notes-1`.

From 11.3.0, using external parents for Effect spans is opt-in, and Effect root spans are isolated.

### Effect layer migration

Source batch: `2026-11-sentry-javascript-sdks-release-notes-2`.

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

## Cloudflare Workers, Agents, and Durable Objects

### Cloudflare workflows and Durable Objects

Source batch: `10.0.0`.

Workflow instrumentation accepts instance IDs in formats other than UUIDs. Instrumented Durable Object methods that are synchronous keep their synchronous return behavior.

### Cloudflare Agents instrumentation

Source batch: `10.69.0-10.70.0`.

`instrumentAgentWithSentry` instruments `Agent` classes from the `agents` SDK like Durable Objects and adds spans for `@callable` RPC methods. The Cloudflare Vite plugin instruments Agents automatically.

### Agent conversation correlation

Source batch: `10.69.0-10.70.0`.

Agent instrumentation derives `conversationId` from the agent name independently of the session name, sets it on the `onRequest` path, and rotates it when chat is cleared. Agent class names are recorded in `gen_ai.agent.name`.

### Cloudflare local event forwarding

Source batch: `10.69.0-10.70.0`.

The Cloudflare SDK supports forwarding local development events to Spotlight through its Spotlight integration.

### Durable Object storage span filtering

Source batch: `10.69.0-10.70.0`.

The Cloudflare SDK filters framework-internal Durable Object storage spans, including `CREATE INDEX` and SQLite upserts for `cf_`-prefixed tables. It also skips `cf:`-prefixed Durable Objects.

### Durable Object isolation scopes

Source batch: `10.69.0-10.70.0`.

Instrumented Durable Object methods fork the isolation scope for each call, so changes to isolation-scope data stay within that call.

### Durable Object RPC telemetry

Source batch: `2026-09-sentry-javascript-sdks-release-notes`.

From 10.75.1, the Cloudflare SDK captures telemetry for Durable Object RPC calls without an incoming trace.

### Durable Object jurisdiction namespaces

Source batch: `2026-09-sentry-javascript-sdks-release-notes`.

From 10.75.1, Cloudflare instrumentation covers namespaces returned by `jurisdiction()`.

### Cloudflare request entry point

Source batch: `2026-09-sentry-javascript-sdks-release-notes`.

In 11.1.0, `httpServerIntegration` can be imported from `@sentry/cloudflare/request`.

### Durable Object constructor scope

Source batch: `2026-10-sentry-javascript-sdks-release-notes-1`.

From 11.3.0, Durable Object constructors and the work they start, such as a `blockConcurrencyWhile` callback, have their own isolation scope. Use `initialScope` for static data and set per-instance tags, users, and context in each `fetch`, RPC, or `alarm` handler.

### Cloudflare channel integration options

Source batch: `2026-10-sentry-javascript-sdks-release-notes-2`.

In 11.10.0, import channel integrations from `@sentry/cloudflare` to override the defaults used for packages instrumented with the Cloudflare Vite plugin. For example, put `Sentry.openAIIntegration({ recordInputs: false, recordOutputs: false })` in the Worker SDK's `integrations` array to disable input and output recording.

### Cloudflare binding and streaming telemetry

Source batch: `2026-10-sentry-javascript-sdks-release-notes-2`.

11.9.0 adds `isStreamingResponse` for custom streaming response detection and recognizes streamed React Server Components. 11.10.0 adds Workers KV binding instrumentation.

### Cloudflare request attributes and errors

Source batch: `2026-11-sentry-javascript-sdks-release-notes-1`.

In 11.11.0, incoming Worker spans collect `client.address` from `CF-Connecting-IP` or another forwarding header by default. Set `dataCollection: { userInfo: false }` to omit the address. Request spans include response headers, including individual `Set-Cookie` values, and events include response status and retain the request method and URL without `AsyncLocalStorage`.

A failure in a streamed response source marks the span failed and captures the error unless `captureErrors: false` is set. From 11.13.0, the Cloudflare SDK also instruments `trace` and `tailStream` handlers.

### Cloudflare Queue trace propagation

Source batch: `2026-11-sentry-javascript-sdks-release-notes-1`.

In 11.12.0, list producer bindings by name or regular expression in `queueTracePropagationBindings`. The SDK adds trace data to plain-object message bodies, removes it before the consumer handler runs, and links the `queue.process` span to each producer trace in the batch.

```ts
export default Sentry.withSentry(
  env => ({ dsn: env.SENTRY_DSN, queueTracePropagationBindings: ['BILLING_QUEUE', /^JOBS_/] }),
  handler,
);
```

### Cloudflare invocation trace IDs

Source batch: `2026-11-sentry-javascript-sdks-release-notes-1`.

From 11.13.0, with Workers Observability enabled and workerd 1.20261009.1 or later, errors and logs inherit the invocation's Cloudflare trace ID when the SDK has neither `tracesSampleRate` nor `tracesSampler`. This covers fetch, scheduled, queue, and email handlers and `WorkerEntrypoint` RPC. An incoming SDK trace takes precedence. The Cloudflare span named by `parent_span_id` is available in the SDK's backend when Workers traces are exported there.

### Cloudflare cache client

Source batch: `2026-11-sentry-javascript-sdks-release-notes-1`.

The Cloudflare SDK deprecates the `cacheClient` option in 11.14.0.

### Cloudflare Worker entry points

Source batch: `2026-11-sentry-javascript-sdks-release-notes-2`.

The Cloudflare Vite plugin can instrument a Wrangler `main` entry supplied as a virtual module by another Vite plugin from 11.16.0. From 11.18.0, Cloudflare instrumentation also wraps Worker entry points accessed through `ctx.exports`.

### Cloudflare browser trace continuation

Source batch: `2026-11-sentry-javascript-sdks-release-notes-2`.

From 11.18.0, the Cloudflare SDK sends trace context to the browser in the `Server-Timing` response header.
