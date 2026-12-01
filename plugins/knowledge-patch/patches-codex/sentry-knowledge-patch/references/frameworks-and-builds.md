# Frameworks, builds, and serverless runtimes

## Framework compatibility and shared build settings

### Framework support floors

(`9.0.0`)

TanStack Router instrumentation requires `1.63.0` or newer. Remix 1.x, SvelteKit 1.x, and Ember 3.x and earlier are no longer supported.

### Framework source-map settings

(`9.0.0`)

Astro, Gatsby, Next.js, SolidStart, and SvelteKit preserve explicit source-map generation settings. Next.js passes `sourcemaps.disable` through to the webpack plugin.

### Source map cleanup in framework builds

(`9.0.0-guide`)

When the SDK enables source map generation, it deletes those maps after upload. Explicitly enabled maps are kept. Set `filesToDeleteAfterUpload` to an array of globs to customize cleanup.

### Bundler plugin versions

(`10.0.0`)

The SDK upgrades its bundler plugins to v4. Account for the new major version if your build pins or overrides those dependencies.

### Bundler externalization warnings

(`10.68.0`)

The build plugin warns when the bundler marks a module targeted by its instrumentation as external. Keep modules you want the plugin to instrument in the bundle.

### Debug IDs with uploads disabled

(`2026-09-sentry-javascript-sdks-release-notes`)

In 10.75.0, the bundler plugins stamp debug IDs on emitted source maps in `disable-upload` mode so the maps retain their IDs for a separate upload step.

### Standalone bundler plugin upgrades

(`2026-10-sentry-javascript-sdks-release-notes-1`)

Starting with 11.8.0, `@sentry/webpack-plugin`, `@sentry/vite-plugin`, `@sentry/rollup-plugin`, and `@sentry/esbuild-plugin` follow the SDK version, re-export the matching `@sentry/bundler-plugins` entry points, and require Node.js 20.19.0 or later. The webpack plugin requires webpack 5.1 or later and retains its `/webpack5` alias.

The plugins use the `sentry` CLI SDK and support self-hosted server versions 26.4.2 or later. Deploys created on Vercel use `VERCEL_TARGET_ENV` for the environment. To retain a legacy name, set `release.deploy.env` explicitly, for example to `'vercel-preview'`.

### Project arrays in framework builds

(`2026-10-sentry-javascript-sdks-release-notes-2`)

In 11.10.0, framework build options accept arrays such as `project: ['web', 'api']`.

### Hidden source maps and cleanup

(`2026-11-sentry-javascript-sdks-release-notes-1`)

From 11.12.0, the Rollup, Vite, webpack, and esbuild plugins enable hidden source maps when the build has none and upload is configured. By default they remove the maps they enabled and keep maps already enabled in the build. Set `sourcemaps.deleteSourcemapsAfterUpload: true` to hide visible maps and remove those too, or `false` to keep all maps. Automatic enablement requires a non-development build with an auth token, org, and project. From 11.13.0, explicit cleanup with `true` also applies when no upload runs.

In 11.15.0, the standalone plugins and shared build options add `sourcemaps.upload`, `sourcemaps.injectDebugIds`, and `sourcemaps.delete` for separate control of those steps. The SvelteKit build integration supports these options too.

### Framework source map controls

(`2026-11-sentry-javascript-sdks-release-notes-2`)

React Router and Remix gain `sourcemaps.upload`, `sourcemaps.injectDebugIds`, and `sourcemaps.delete` in 11.17.0. In React Router, set `sourcemaps.delete: true` to remove maps you enabled yourself, or `release.create: false` to skip release creation.

In 11.18.0, the three source map options reach Astro, Gatsby, Next.js, Nitro, Nuxt, SolidStart, and TanStack Start. Next.js, Remix, SvelteKit, and Gatsby require upload credentials to turn on source maps automatically. In Remix and TanStack Start, an explicit `filesToDeleteAfterUpload` replaces the SDK's default deletion list.

### Browser release injection

(`2026-11-sentry-javascript-sdks-release-notes-1`)

In 11.15.0, the standalone Vite and webpack plugins accept `release: { inject: 'html' }` to put the release in the page and keep it out of chunk hashes. The browser SDK reads it from the `sentry-release` meta tag. Next.js can deliver the release at runtime with `release.inject: false`, and Nuxt supplies it through runtime config.

### Bun build source maps

(`2026-10-sentry-javascript-sdks-release-notes-2`)

In 11.10.0, `sentryBunPlugin` from `@sentry/bun/plugin` accepts esbuild plugin options including `org`, `project`, `authToken`, `release`, and `sourcemaps`. When `Bun.build` emits source maps to `outdir`, the plugin injects debug IDs and the release and uploads the maps at build completion. Set `telemetry: false` to opt out of build telemetry.

## Managed tunnels and serverless flushing

### DSN-derived managed tunnel

(`2026-10-sentry-javascript-sdks-release-notes-2`)

In 11.10.0, `tunnel: true` derives a same-origin tunnel path from the browser's DSN. Astro, Nuxt, Nitro, React Router, Remix 3, SolidStart, SvelteKit, and TanStack Start serve it automatically when the server enables the integration.

```ts
// Browser SDK
Sentry.init({ dsn, tunnel: true });

// Server SDK
Sentry.init({ dsn, integrations: [Sentry.serveTunnelIntegration()] });
```

For a different browser DSN, pass `{ allowedDsns: [browserDsn] }` to the integration. For manual routing, use `handleTunnelRequestIfMatched`, such as `app.use((req, res, next) => Sentry.handleTunnelRequestIfMatched(req, res) ?? next())`. The server also exports `isTunnelRequest`, `getTunnelPath`, and `handleTunnelRequest`, whose `request` option is deprecated for removal in v12.

### Runtime interception for managed tunnels

(`2026-11-sentry-javascript-sdks-release-notes-1`)

From 11.12.0, `serveTunnelIntegration()` answers managed tunnel requests before app routing on Node.js, Bun, Deno, Cloudflare Workers, and AWS Lambda. For manual routing, configure `Sentry.serveTunnelIntegration({ intercept: false })` and call `handleTunnelRequestIfMatched`. TanStack Start deprecates `tunnelRoute` in 11.12.0, and Next.js emits its tunnel route handler starting in 11.13.0.

### Serverless telemetry flushing

(`10.0.0`)

React Router automatically flushes telemetry for loaders and actions in serverless environments and for request handlers on Vercel. Next.js also flushes telemetry in route handlers.

### Google Cloud Run detection

(`10.0.0`)

The SDK now recognizes Google Cloud Run as a serverless environment.

## Next.js builds, tunnels, caching, and tracing

### Next.js release names

(`9.0.0`)

The Next.js SDK stops deriving release names from the Next.js build ID. Set the release explicitly if your deployment uses the build ID as its release identifier.

### Next.js source map defaults

(`9.0.0-guide`)

The default webpack settings are `hidden-source-map` for client builds and `source-map` for server builds. Remove the `hideSourceMaps` option and set `sourcemaps.deleteSourcemapsAfterUpload: false` in `withSentryConfig` options if you need to keep client maps that the SDK enables.

### Turbopack source map uploads

(`2026-09-sentry-javascript-sdks-release-notes`)

As of 10.75.0, the Next.js SDK includes only directories containing emitted chunks in Turbopack source map uploads.

### Next.js tree shaking

(`2026-10-sentry-javascript-sdks-release-notes-1`)

From 11.7.0, use the top-level `bundleSizeOptimizations` option in `withSentryConfig` for both webpack and Turbopack. It takes precedence over the deprecated `webpack.treeshake` setting.

### Next.js tunnel matching

(`2026-09-sentry-javascript-sdks-release-notes`)

In 9.47.2 and 10.75.2, the Next.js middleware uses the same tunnel request matching as the tunnel rewrite.

### Next.js tunnel route handler

(`2026-10-sentry-javascript-sdks-release-notes-2`)

In 11.9.0 and 10.77.1, pair `tunnelRoute: '/sentry-tunnel'` with this App Router file to forward only the event payload. The default handler accepts the server SDK's DSN. Use `createSentryTunnelRoute({ allowedDsns })` from the same package subpath to accept other DSNs, and exclude the route from middleware that blocks unauthenticated requests.

```ts
// app/sentry-tunnel/route.ts
export { POST } from '@sentry/nextjs/tunnel';
```

With a rewrite-only tunnel, browser requests default to `credentials: 'omit'`. If deployment protection requires same-origin cookies, set `transportOptions: { fetchOptions: { credentials: 'same-origin' } }` in browser initialization. With span streaming enabled, the server drops spans for tunnel requests.

### Next.js middleware tracing

(`10.69.0-10.70.0`)

The Next.js SDK's middleware wrappers no longer create tracing spans.

### Next.js cache span correlation across instances

(`2026-10-sentry-javascript-sdks-release-notes-1`; `2026-10-sentry-javascript-sdks-release-notes-2`)

From 11.3.0, a `cache.get` hit for `"use cache"` links to the `cache.put` span that filled the entry with `sentry.link.type: 'cache_origin'`. From 11.5.0, the fill span includes `code.file.path`.

From 11.9.0, a `"use cache"` hit can link to its fill span across server instances.

### Next.js prerender trace propagation

(`2026-10-sentry-javascript-sdks-release-notes-2`)

From 11.9.0, prerendered pages, including ISR pages, omit trace meta tags. With `cacheComponents`, page-load tracing can wait for trace context in the streamed part of the document. For a custom OpenTelemetry setup, register `NextSentryPropagator` in place of `SentryPropagator` and pass the tracer provider to `markPrerendersOnTracerProvider`.

### Cached page-load traces

(`2026-11-sentry-javascript-sdks-release-notes-1`)

From 11.11.0, Next.js marks cached pageloads with `page.server_rendering.type` set to `static` for fully cached pages or `partially_static` when some content renders for the current request. The pageload retains its connection to the current request and also links to the sampled request that filled the cache, when available. In 11.13.0, Next.js sends trace context in the document response's `Server-Timing` header.

From 11.13.0, Nuxt cached or prerendered pages, including `swr` and `isr` routes, and SvelteKit prerendered or Vercel ISR pages start new pageload traces with `page.server_rendering.type: static`. They link to the request that rendered the page if it was sampled. SvelteKit omits the attribute on `ssr = false` routes. Astro adds prerendered pageload marking in 11.15.0.

### Next.js Pages Router trace continuation

(`2026-11-sentry-javascript-sdks-release-notes-2`)

From 11.21.0, Pages Router pageload spans continue the trace from injected trace meta tags.

### Next.js on Cloudflare Workers

(`2026-10-sentry-javascript-sdks-release-notes-1`)

From 11.6.0, wrap the Worker entry with `withSentry` from `@sentry/nextjs/cloudflare` to get Next.js server spans on Workers. For OpenNext, wrap the generated handler.

```ts
import { withSentry } from '@sentry/nextjs/cloudflare';
import handler from './.open-next/worker.js';

export default withSentry(
  env => ({ dsn: env.SENTRY_DSN, tracesSampleRate: 1.0 }),
  handler,
);
```

## React and React Router

### React error boundary callback types

(`9.0.0-guide`)

`componentStack` is a `string` in `ErrorBoundary`'s `onError` and `onReset` callbacks. In `onUnmount` it is `string | null`, with `null` indicating that no error was thrown.

### React Router instrumentation default

(`10.68.0`)

The React Router SDK now uses React Router's instrumentation API by default.

### React Router source map disable option

(`10.69.0-10.70.0`)

The React Router Vite plugin honors `sourcemaps.disable` when `unstable_sentryVitePluginOptions` is also set.

### React Router nonce and Worker support

(`2026-10-sentry-javascript-sdks-release-notes-1`)

From 11.2.0, `createSentryHandleRequest` supports request-scoped CSP nonces. From 11.5.0, the React Router SDK's Cloudflare entry exports `createSentryServerInstrumentation`.

### React Router Web Streams rendering

(`2026-10-sentry-javascript-sdks-release-notes-2`)

From 11.10.0, `createSentryHandleRequest` supports `renderToReadableStream`.

## Remix instrumentation and builds

### Remix server instrumentation

(`9.0.0-guide`)

Remove the `autoInstrumentRemix` option. The SDK now enables this instrumentation automatically.

### Remix source map uploads

(`10.0.0`)

A Sentry CLI failure during source map upload no longer fails the Remix build.

### Remix 3 package support

(`2026-09-sentry-javascript-sdks-release-notes`)

In 11.1.0, the Remix SDK adds export subpaths and optional peer dependencies for Remix 3.

### Remix 3 server instrumentation

(`2026-10-sentry-javascript-sdks-release-notes-1`)

From 11.2.0, start the app with `--import @sentry/remix/v3/node` in place of `--import remix/node-tsx`. The SDK enriches each `fetch-router` request's `http.server` span with the matched `http.route`, response status, and a low-cardinality name.

### Remix 3 browser SDK and source maps

(`2026-10-sentry-javascript-sdks-release-notes-1`)

11.3.0 adds a bundled browser entry, component render error capture, and source map uploads with debug IDs injected by the asset server. Remix 3 integration is marked alpha in 11.3.0, and 11.4.0 aligns its dependencies with Remix 3.0.0.

### Remix 3 page tracing

(`2026-10-sentry-javascript-sdks-release-notes-1`)

From 11.5.0, browser page-load and navigation spans use parameterized route names, and the server reports the matched route on HTML responses. From 11.6.0, the server trace propagates to page-load spans.

## Vue, Nuxt, and Pinia

### Nuxt module toggle

(`9.0.0`)

Set `sentry.enabled` to `false` in the Nuxt config to disable the SDK module.

```ts
export default defineNuxtConfig({
  modules: ['@sentry/nuxt/module'],
  sentry: { enabled: false },
});
```

### Nuxt source-map options

(`9.0.0`)

`SourceMapsOptions` in the Nuxt SDK accepts `silent`, `errorHandler`, and `release`.

### Vue and Nuxt component tracing

(`9.0.0`)

Configure Vue tracing through `vueIntegration({ tracingOptions: … })`. Vue and Nuxt omit component `"update"` spans by default, so include `'update'` in the hooks for components whose updates you want to trace.

```js
Sentry.vueIntegration({
  tracingOptions: { trackComponents: true, hooks: ['update'] },
});
```

### Vue and Nuxt UI spans without mixins

(`2026-10-sentry-javascript-sdks-release-notes-1`)

From 10.76.0, the Vue and Nuxt SDKs record their default UI spans even when Options API mixins are unavailable.

### Pinia breadcrumbs

(`9.0.0`)

Pinia breadcrumbs now include state from all stores, so a breadcrumb can include state from stores other than the one that changed.

### Pinia state transformer input

(`9.0.0-guide`)

In Vue’s `createSentryPiniaPlugin()` and Nuxt’s `piniaIntegration()`, `stateTransformer` receives an object keyed by store ID. Update the transformer to select and redact fields within each store’s state.

### Vue error handling

(`9.0.0-guide`)

Remove `logErrors` from `vueIntegration()`. Errors go to your Vue error handler when one is configured and are rethrown otherwise.

### Nuxt Vite server initialization

(`2026-10-sentry-javascript-sdks-release-notes-2`)

In 11.10.0, Node.js production builds with Nuxt 4.6's experimental `server: { builder: 'vite' }` auto-load `sentry.server.config` for request tracing and supported database instrumentation.

### Nuxt server configuration and errors

(`2026-11-sentry-javascript-sdks-release-notes-2`)

From 11.18.0, configure the SDK for Cloudflare in `sentry.cloudflare.config.ts`. The SDK also captures errors caught by `<NuxtErrorBoundary>` during server-side rendering.

## Svelte and SvelteKit

### Svelte updates and SvelteKit fetch proxy CSP

(`9.0.0`; `9.0.0-guide`)

Svelte component update tracking is disabled by default. SvelteKit injects the fetch proxy script only for versions below 2.16.0 and removed the `fetchProxyScriptNonce` option.

If your version of SvelteKit still needs the SDK’s fetch proxy script, allow the script with a CSP hash or disable script injection.

### SvelteKit 3 error handling and dependencies

(`2026-09-sentry-javascript-sdks-release-notes`)

`handleErrorWithSentry` handles SvelteKit 3 error kinds in 10.74.0, which also reads the Cloudflare execution context from `platform.ctx`. In 11.1.0, SvelteKit 3 resolves `@opentelemetry/api` through the SDK.

### Stable SvelteKit 3 support

(`2026-10-sentry-javascript-sdks-release-notes-1`)

11.4.0 adds support for stable SvelteKit 3. Source map uploads for SvelteKit 3 are fixed in 11.6.0 and 10.76.2.

### SvelteKit worker metrics

(`10.69.0-10.70.0`)

The SvelteKit SDK's worker entry point exports `metrics`.

### Console logs in SvelteKit Workers

(`2026-10-sentry-javascript-sdks-release-notes-1`)

The SvelteKit SDK's Worker entry exports `consoleLoggingIntegration` from 11.5.0 and 10.76.1.

## Astro, Gatsby, Solid, and SolidStart

### Astro route parameterization

(`10.0.0`)

The Astro SDK uses parameterized routes for Astro 5 server requests and for client-side routes, grouping concrete URLs under their route patterns.

### Astro on Bun and Deno

(`2026-11-sentry-javascript-sdks-release-notes-2`)

From 11.18.0, Astro uses the corresponding runtime's integrations when running on Bun or Deno.

### Gatsby React 19 compatibility

(`10.69.0-10.70.0`)

The Gatsby SDK's React peer dependency range includes React 19.

### SolidStart server initialization

(`9.0.0`)

SolidStart defaults to preloading its server initializer with Node's `--import`. Set `autoInjectServerSentry: 'experimental_dynamic-import'` to opt into dynamic import. The SDK removed the `sentrySolidStartVite` export.

### Solid Router v1 support

(`10.69.0-10.70.0`)

The Solid and SolidStart SDKs support `@solidjs/router` v1.

### Solid 2 SDK and router entry points

(`2026-11-sentry-javascript-sdks-release-notes-1`; `2026-11-sentry-javascript-sdks-release-notes-2`)

11.15.0 adds a Solid 2 SDK entry with error boundary capture and tracing support for Solid Router 2.

Use `@sentry/solid/solid2` for the alpha SDK and `@sentry/solid/solid2/solidrouter` for Solid Router 2 tracing. In 11.16.0, server spans use the matched route and the server trace continues in browser pageloads. Cloudflare Workers support arrives in 11.17.0, with pageload trace continuation in 11.18.0. Starting in 11.19.0, Solid 2 observe records from the build produce spans.

## Cloudflare build and entry-point instrumentation

### Cloudflare Vite auto-instrumentation

(`10.68.0`)

Add the plugin from `@sentry/cloudflare/vite` to your Vite build to instrument the Worker entry and exported Durable Object, WorkerEntrypoint, and Workflow classes. The plugin reads the Wrangler configuration to resolve the SDK options module.

### Cloudflare Vite configuration path

(`10.69.0-10.70.0`)

Set `wranglerConfigPath` in the options passed to the Cloudflare Vite plugin to select a Wrangler configuration explicitly.

```js
{ wranglerConfigPath: './wrangler.staging.toml' }
```

### Cloudflare Worker re-exports

(`2026-09-sentry-javascript-sdks-release-notes`)

From 10.74.0, Cloudflare auto-instrumentation covers classes re-exported from the Worker entry module.

### Cloudflare Worker entry points

(`2026-11-sentry-javascript-sdks-release-notes-2`)

The Cloudflare Vite plugin can instrument a Wrangler `main` entry supplied as a virtual module by another Vite plugin from 11.16.0. From 11.18.0, Cloudflare instrumentation also wraps Worker entry points accessed through `ctx.exports`.

### Cloudflare channel integration options

(`2026-10-sentry-javascript-sdks-release-notes-2`)

In 11.10.0, import channel integrations from `@sentry/cloudflare` to override the defaults used for packages instrumented with the Cloudflare Vite plugin. For example, put `Sentry.openAIIntegration({ recordInputs: false, recordOutputs: false })` in the Worker SDK's `integrations` array to disable input and output recording.

### Cloudflare request entry point

(`2026-09-sentry-javascript-sdks-release-notes`)

In 11.1.0, `httpServerIntegration` can be imported from `@sentry/cloudflare/request`.

### Cloudflare local event forwarding

(`10.69.0-10.70.0`)

The Cloudflare SDK supports forwarding local development events to Spotlight through its Spotlight integration.

### Cloudflare cache client

(`2026-11-sentry-javascript-sdks-release-notes-1`)

The Cloudflare SDK deprecates the `cacheClient` option in 11.14.0.

## Cloudflare Durable Objects, Workflows, and Agents

### Cloudflare workflows and Durable Objects

(`10.0.0`)

Workflow instrumentation accepts instance IDs in formats other than UUIDs. Instrumented Durable Object methods that are synchronous keep their synchronous return behavior.

### Cloudflare Agents instrumentation

(`10.69.0-10.70.0`)

`instrumentAgentWithSentry` instruments `Agent` classes from the `agents` SDK like Durable Objects and adds spans for `@callable` RPC methods. The Cloudflare Vite plugin instruments Agents automatically.

### Agent conversation correlation

(`10.69.0-10.70.0`)

Agent instrumentation derives `conversationId` from the agent name independently of the session name, sets it on the `onRequest` path, and rotates it when chat is cleared. Agent class names are recorded in `gen_ai.agent.name`.

### Durable Object storage span filtering

(`10.69.0-10.70.0`)

The Cloudflare SDK filters framework-internal Durable Object storage spans, including `CREATE INDEX` and SQLite upserts for `cf_`-prefixed tables. It also skips `cf:`-prefixed Durable Objects.

### Durable Object isolation scopes

(`10.69.0-10.70.0`)

Instrumented Durable Object methods fork the isolation scope for each call, so changes to isolation-scope data stay within that call.

### Durable Object constructor scope

(`2026-10-sentry-javascript-sdks-release-notes-1`)

From 11.3.0, Durable Object constructors and the work they start, such as a `blockConcurrencyWhile` callback, have their own isolation scope. Use `initialScope` for static data and set per-instance tags, users, and context in each `fetch`, RPC, or `alarm` handler.

### Durable Object RPC telemetry

(`2026-09-sentry-javascript-sdks-release-notes`)

From 10.75.1, the Cloudflare SDK captures telemetry for Durable Object RPC calls without an incoming trace.

### Durable Object jurisdiction namespaces

(`2026-09-sentry-javascript-sdks-release-notes`)

From 10.75.1, Cloudflare instrumentation covers namespaces returned by `jurisdiction()`.

## Cloudflare request, queue, and invocation telemetry

### Cloudflare binding and streaming telemetry

(`2026-10-sentry-javascript-sdks-release-notes-2`)

11.9.0 adds `isStreamingResponse` for custom streaming response detection and recognizes streamed React Server Components. 11.10.0 adds Workers KV binding instrumentation.

### Cloudflare request attributes and errors

(`2026-11-sentry-javascript-sdks-release-notes-1`)

In 11.11.0, incoming Worker spans collect `client.address` from `CF-Connecting-IP` or another forwarding header by default. Set `dataCollection: { userInfo: false }` to omit the address. Request spans include response headers, including individual `Set-Cookie` values, and events include response status and retain the request method and URL without `AsyncLocalStorage`.

A failure in a streamed response source marks the span failed and captures the error unless `captureErrors: false` is set. From 11.13.0, the Cloudflare SDK also instruments `trace` and `tailStream` handlers.

### Cloudflare Queue trace propagation

(`2026-11-sentry-javascript-sdks-release-notes-1`)

In 11.12.0, list producer bindings by name or regular expression in `queueTracePropagationBindings`. The SDK adds trace data to plain-object message bodies, removes it before the consumer handler runs, and links the `queue.process` span to each producer trace in the batch.

```ts
export default Sentry.withSentry(
  env => ({ dsn: env.SENTRY_DSN, queueTracePropagationBindings: ['BILLING_QUEUE', /^JOBS_/] }),
  handler,
);
```

### Cloudflare invocation trace IDs

(`2026-11-sentry-javascript-sdks-release-notes-1`)

From 11.13.0, with Workers Observability enabled and workerd 1.20261009.1 or later, errors and logs inherit the invocation's Cloudflare trace ID when the SDK has neither `tracesSampleRate` nor `tracesSampler`. This covers fetch, scheduled, queue, and email handlers and `WorkerEntrypoint` RPC. An incoming SDK trace takes precedence. The Cloudflare span named by `parent_span_id` is available in the SDK's backend when Workers traces are exported there.

### Cloudflare browser trace continuation

(`2026-11-sentry-javascript-sdks-release-notes-2`)

From 11.18.0, the Cloudflare SDK sends trace context to the browser in the `Server-Timing` response header.

## AWS Lambda instrumentation

### AWS Lambda layer names and handler formats

(`9.0.0`; `10.0.0`)

Use `SentryNodeServerlessSDKv9` as the layer name when updating AWS Lambda layer references for SDK v9.

Use `SentryNodeServerlessSDKv10` in Lambda layer references for SDK v10. The same layer supports both ESM and CommonJS handlers.

### AWS Lambda HTTP instrumentation

(`2026-11-sentry-javascript-sdks-release-notes-1`)

In 11.11.0, the Node SDK adds `awsLambdaWebIntegration()` for Lambda Web Functions. In 11.13.0, the Lambda SDK adds HTTP request and response attributes to `function.aws` spans and skips static asset and preflight invocations by default. From 11.15.0, the Lambda extension stays enabled when `http_proxy` is set and sends its envelopes through that proxy.

## NestJS migration and request errors

### NestJS integration migration

(`9.0.0`)

Import `nestIntegration` from `@sentry/nestjs`. Remove references to `setupNestErrorHandler`, `@WithSentry`, `SentryService`, `SentryTracingInterceptor`, `SentryGlobalGraphQLFilter`, and `SentryGlobalGenericFilter`.

### NestJS WebSocket errors

(`10.68.0`)

`SentryGlobalFilter` now captures WebSocket errors alongside the other errors it handles.

### NestJS MCP tool errors

(`2026-11-sentry-javascript-sdks-release-notes-2`)

From 11.16.0, `SentryGlobalFilter` captures tool errors from `@nestjs/mcp`.

### NestJS WebSocket traces

(`2026-11-sentry-javascript-sdks-release-notes-2`)

From 11.20.0 on NestJS 12 or later, each message handled by a WebSocket gateway starts its own trace with a `websocket` span named `WS <namespace> <pattern>`.

## Cron monitoring and background jobs

### NestJS cron monitors

(`2026-11-sentry-javascript-sdks-release-notes-1`)

From 11.11.0, opt in to check-ins for every `@Cron()` method with `Sentry.nestIntegration({ monitorCronJobs: true, excludeCronJobs: ['cleanup'] })`. Each monitored job creates a billed monitor. When a method also has `@SentryCron`, it reports once using the decorator's slug and options. The SDK can derive monitor config from `@Cron`.

### Node.js cron monitors

(`2026-11-sentry-javascript-sdks-release-notes-1`)

In 11.11.0, add `Sentry.cronJobIntegration({ excludeJobs: ['cleanup'] })` to `integrations` to monitor named `CronJob` instances from `cron` 4.3 or later. Each name becomes a monitor slug. The SDK also adds `nodeCronIntegration()` for `node-cron` and `nodeScheduleIntegration()` for `node-schedule`. Migrate from `Sentry.cron.instrumentCron` and `Sentry.cron.instrumentNodeCron` to their corresponding integrations.

### Cron schedule conversion

(`2026-11-sentry-javascript-sdks-release-notes-1`)

From 11.14.0, `Sentry.cron.instrumentCron`, `instrumentNodeCron`, and `instrumentNodeSchedule` use the server's time zone when the job supplies none. For schedules monitors cannot represent exactly, such as per-second schedules, the wrapper omits the monitor config and preserves the schedule configured on the monitor.

### Cloudflare Cron Trigger monitoring

(`2026-10-sentry-javascript-sdks-release-notes-1`)

From 11.7.0, opt in with `cronTriggersIntegration()` to send check-ins and create a monitor on the first run using the trigger schedule. The `monitorSlug` callback can return a slug, settings such as `{ monitorSlug: 'daily-report', maxRuntime: 30 }`, or `undefined` to skip a trigger.

```ts
// src/instrument.server.ts with the Cloudflare Vite plugin
import * as Sentry from '@sentry/cloudflare';

export default Sentry.defineCloudflareOptions(env => ({
  dsn: env.SENTRY_DSN,
  integrations: [
    Sentry.cronTriggersIntegration({
      monitorSlug: cron => cron === '30 9 * * MON-FRI' ? 'daily-report' : undefined,
    }),
  ],
}));
```

Pass the integration to `Sentry.withSentry` when deploying directly with Wrangler. Omitting `monitorSlug` derives the slug from the cron expression.

### BullMQ job errors

(`2026-11-sentry-javascript-sdks-release-notes-1`)

11.11.0 adds BullMQ instrumentation to the Node SDK, and 11.13.0 captures the original job error on failure. In 11.15.0, the Deno SDK exports BullMQ, cron, Pino, and Winston instrumentation.
