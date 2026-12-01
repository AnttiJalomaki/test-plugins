# Migrations and runtime compatibility

## Core imports and client APIs

### Client, tracing, and debug export migrations

(`9.0.0`; `10.0.0`; `10.0.0-guide`)

Use the `Client` class as the client type. In 9.0.0, the standalone `Client` interface was removed and `BaseClient` was deprecated. In 10.0.0, `BaseClient` is removed: migrate its imports and subclasses to `Client`. Replace the removed `hasTracingEnabled()` with `hasSpansEnabled()`, the removed core `logger` export with `debug`, and the `Logger` type with `SentryDebugLogger` (10.0.0-guide).

### Utility and type imports

(`9.0.0-guide`)

Move retained imports from `@sentry/utils` and `@sentry/types` to `@sentry/core`. Publication of `@sentry/utils` ended, and `@sentry/types` is published in v9 as a deprecated package.

### Dropped-event recording

(`9.0.0`)

`recordDroppedEvent` no longer accepts the event object. Pass the reason and data category, for example `client.recordDroppedEvent('before_send', 'error')`.

### Core client helpers

(`2026-11-sentry-javascript-sdks-release-notes-2`)

From 11.17.0, `@sentry/core` publicly exports `isClientClosed` and `warnIfClientIsActive` and removes `getActiveClient`.

### Child process and Vercel AI integration names

(`9.0.0-guide`)

Use `childProcessIntegration()` for child-process breadcrumbs. Update registered integration filters to match `ChildProcess` and `VercelAI`.

## Runtime, language, and dependency compatibility

### Runtime compatibility

(`9.0.0-guide`)

The ESM-only Astro, Nuxt, and SvelteKit SDKs require Node.js 18.19.1 or later. The Deno SDK requires Deno 2.0.0 or later.

### Browser version minimums

(`9.0.0-guide`)

The SDK can ship ES2020 code. The browser minimums are Chrome 80, Edge 80, Safari 14, iOS Safari 14.4, Firefox 74, Opera 67, and Samsung Internet 13.0. Transpile the SDK when targeting older browsers.

### TypeScript support

(`9.0.0-guide`)

The minimum supported TypeScript version is 5.0.4. The SDK adopts DefinitelyTyped’s two-year support window for TypeScript releases.

### Deno package distribution

(`9.0.0`)

The Deno SDK stops publishing to deno.land. Deno applications can import the npm package as `npm:@sentry/deno`.

### OpenTelemetry dependencies in Node.js

(`10.0.0-guide`)

SDKs running on Node.js use OpenTelemetry `2.x.x` and `0.20x.x` dependencies. If your application cannot move to OpenTelemetry v2, stay on SDK v9 or use `@sentry/node-core`, which has wider OpenTelemetry peer dependency ranges.

### OpenTelemetry compatibility on SDK v10

(`2026-10-sentry-javascript-sdks-release-notes-2`)

From 10.77.1, use OpenTelemetry SDK v2 and `@opentelemetry/api` below 1.10.0 (for example `~1.9.1`). The `@sentry/node-core` peer ranges for `@opentelemetry/instrumentation` and `@opentelemetry/exporter-trace-otlp-http` are capped below 0.300.0. Upgrade to SDK v11 for OpenTelemetry SDK v3 and API 1.10.0.

### Self-hosted compatibility

(`10.0.0-guide`)

SDK v10 supports self-hosted server versions `24.4.2` and later.

### npm tag for SDK v10

(`2026-09-sentry-javascript-sdks-release-notes`)

The v10 packages are published under the `v10` npm dist-tag as of 10.75.3. To install on that release line, use a command such as `npm install @sentry/node@v10`.

## Instrumentation registration and module loading

### Custom OpenTelemetry instrumentation registration

(`9.0.0-guide`)

Pass instrumentation instances in `openTelemetryInstrumentations` when initializing the Node SDK or constructing a custom client. This replaces `addOpenTelemetryInstrumentation`.

### ESM loader hook option

(`9.0.0-guide`)

`registerEsmLoaderHooks` accepts a boolean or `undefined`. By default the loader wraps modules used by OpenTelemetry instrumentation.

### Deno diagnostics-channel preload

(`2026-10-sentry-javascript-sdks-release-notes-2`)

In 11.9.0, `@sentry/deno` registers diagnostics-channel injection at `Sentry.init()` for modules loaded afterward. Keep `--preload=npm:@sentry/deno/import` to instrument modules loaded earlier, including static imports in the entry module. On Node.js, use the SDK option `debug: true` for tracing-hook messages.

### Bun runtime module instrumentation

(`2026-11-sentry-javascript-sdks-release-notes-1`)

From 11.15.0, diagnostics-channel injection for modules loaded through `bun run` requires Bun 1.4.6 or later.

### Portable server SDK exports

(`2026-10-sentry-javascript-sdks-release-notes-2`)

In 11.10.0, Node and Bun export `moduleMetadataIntegration`, `instrumentPostgresJsSql`, `instrumentCreateReactAgent`, `awsIntegration`, and the `FlueOptions` type. Deno and Cloudflare export `parameterize` and `instrumentStateGraphCompile`, Bun and Cloudflare export the `Log` and `LogSeverityLevel` types, and Deno exports `fastifyIntegration`.

## Scope instances and client lifetime

### Scope instances

(`9.0.0-guide`)

APIs typed with `Scope` now require a `Scope` instance. Construct or obtain an SDK scope when migrating code that passed a plain object with the same shape.

### Custom scopes passed to `startSpan`

(`9.0.0-guide`)

`startSpan` clones a supplied scope before running the callback across SDKs. Changes made through `getCurrentScope()` inside the callback stay on the clone. Set tags directly on the supplied scope to keep them after the callback.

### Reinitializing the SDK

(`2026-10-sentry-javascript-sdks-release-notes-1`)

From 11.5.0, `Sentry.init()` warns when a client is already active and replaces it without closing it. Call `await Sentry.close()` before reinitializing to unbind the old client, after which `getClient()` returns `undefined` and `isInitialized()` returns `false`.

### Client reuse in framework SDKs

(`2026-10-sentry-javascript-sdks-release-notes-1`)

In 11.5.0, repeated server-side `init()` calls in Next.js and Remix return the existing client, and Cloudflare requests reuse the isolate's cached client only while it is active. Hono on Bun and Deno returns the existing client from repeated calls as of 11.3.0.

## Session collection and release health

### Session scope

(`9.0.0`)

The SDK always reads the current session from the isolation scope. A session attached only to a local scope is ignored by session tracking.

### Node.js session collection

(`9.0.0`)

The Node SDK collects request sessions through HTTP instrumentation and provides `processSessionIntegration()` for process sessions.

### Session tracking controls

(`9.0.0-guide`)

Replace `autoSessionTracking` with integration settings. To disable tracking in browsers, remove `browserSessionIntegration()` from the default integrations. In Node.js, set `trackIncomingRequestsAsSessions: false` on `httpIntegration()` to disable request sessions.

### Node.js release health sessions

(`2026-10-sentry-javascript-sdks-release-notes-1`)

From 11.7.0, the Node SDK drops the process session when it records the first request session. Scripts, CLIs, and workers without request sessions keep the process session, as do servers configured with `httpServerIntegration({ sessions: false })`.

### Deno and Bun request sessions

(`2026-10-sentry-javascript-sdks-release-notes-2`)

`denoServeIntegration()` in 11.9.0 and `bunServerIntegration()` in 11.10.0 record a session for each request and send the aggregates when `release` is set. Pass `sessions: false` to turn off request sessions or set `sessionFlushingDelayMS` to change the aggregation delay.

### Deno client reports

(`2026-11-sentry-javascript-sdks-release-notes-2`)

The Deno SDK sends client reports for dropped telemetry starting in 11.16.0.

## Worker thread exceptions

### Node.js worker threads

(`9.0.0`)

The Node SDK can capture exceptions from `worker_threads`. The `processThreadBreadcrumbIntegration` integration was removed.
