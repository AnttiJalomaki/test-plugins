# Migrations and Runtime Compatibility

## Runtime, language, and package compatibility

### Deno package distribution

Source batch: `9.0.0`.

The Deno SDK stops publishing to deno.land. Deno applications can import the npm package as `npm:@sentry/deno`.

### Framework support floors

Source batch: `9.0.0`.

TanStack Router instrumentation requires `1.63.0` or newer. Remix 1.x, SvelteKit 1.x, and Ember 3.x and earlier are no longer supported.

### Runtime compatibility

Source batch: `9.0.0-guide`.

The ESM-only Astro, Nuxt, and SvelteKit SDKs require Node.js 18.19.1 or later. The Deno SDK requires Deno 2.0.0 or later.

### Browser version minimums

Source batch: `9.0.0-guide`.

The SDK can ship ES2020 code. The browser minimums are Chrome 80, Edge 80, Safari 14, iOS Safari 14.4, Firefox 74, Opera 67, and Samsung Internet 13.0. Transpile the SDK when targeting older browsers.

### TypeScript support

Source batch: `9.0.0-guide`.

The minimum supported TypeScript version is 5.0.4. The SDK adopts DefinitelyTyped’s two-year support window for TypeScript releases.

### Self-hosted compatibility

Source batch: `10.0.0-guide`.

SDK v10 supports self-hosted server versions `24.4.2` and later.

### npm tag for SDK v10

Source batch: `2026-09-sentry-javascript-sdks-release-notes`.

The v10 packages are published under the `v10` npm dist-tag as of 10.75.3. To install on that release line, use a command such as `npm install @sentry/node@v10`.

## Client lifecycle and public APIs

### Client and core export migrations

Source batches: `9.0.0`, `10.0.0`, `10.0.0-guide`.

Use the `Client` class as the client type. In 9.0.0, the standalone `Client` interface was removed and `BaseClient` was deprecated. In 10.0.0, the core SDK removes `BaseClient`, `hasTracingEnabled()`, and its deprecated logger. Migrate `BaseClient` imports and subclasses to `Client`.

Replace `hasTracingEnabled()` with `hasSpansEnabled()`. Replace the core `logger` export with `debug` and the `Logger` type with `SentryDebugLogger`.

### Utility and type imports

Source batch: `9.0.0-guide`.

Move retained imports from `@sentry/utils` and `@sentry/types` to `@sentry/core`. Publication of `@sentry/utils` ended, and `@sentry/types` is published in v9 as a deprecated package.

### Dropped-event recording

Source batch: `9.0.0`.

`recordDroppedEvent` no longer accepts the event object. Pass the reason and data category, for example `client.recordDroppedEvent('before_send', 'error')`.

### Scope instances

Source batch: `9.0.0-guide`.

APIs typed with `Scope` now require a `Scope` instance. Construct or obtain an SDK scope when migrating code that passed a plain object with the same shape.

### Reinitializing the SDK

Source batch: `2026-10-sentry-javascript-sdks-release-notes-1`.

From 11.5.0, `Sentry.init()` warns when a client is already active and replaces it without closing it. Call `await Sentry.close()` before reinitializing to unbind the old client, after which `getClient()` returns `undefined` and `isInitialized()` returns `false`.

### Client reuse in framework SDKs

Source batch: `2026-10-sentry-javascript-sdks-release-notes-1`.

In 11.5.0, repeated server-side `init()` calls in Next.js and Remix return the existing client, and Cloudflare requests reuse the isolate's cached client only while it is active. Hono on Bun and Deno returns the existing client from repeated calls as of 11.3.0.

### Core client helpers

Source batch: `2026-11-sentry-javascript-sdks-release-notes-2`.

From 11.17.0, `@sentry/core` publicly exports `isClientClosed` and `warnIfClientIsActive` and removes `getActiveClient`.

### Portable server SDK exports

Source batch: `2026-10-sentry-javascript-sdks-release-notes-2`.

In 11.10.0, Node and Bun export `moduleMetadataIntegration`, `instrumentPostgresJsSql`, `instrumentCreateReactAgent`, `awsIntegration`, and the `FlueOptions` type. Deno and Cloudflare export `parameterize` and `instrumentStateGraphCompile`, Bun and Cloudflare export the `Log` and `LogSeverityLevel` types, and Deno exports `fastifyIntegration`.

### Child process and Vercel AI integration names

Source batch: `9.0.0-guide`.

Use `childProcessIntegration()` for child-process breadcrumbs. Update registered integration filters to match `ChildProcess` and `VercelAI`.

## Scope behavior

### Custom scopes passed to `startSpan`

Source batch: `9.0.0-guide`.

`startSpan` clones a supplied scope before running the callback across SDKs. Changes made through `getCurrentScope()` inside the callback stay on the clone. Set tags directly on the supplied scope to keep them after the callback.

## OpenTelemetry dependencies and module loading

### OpenTelemetry dependencies in Node.js

Source batch: `10.0.0-guide`.

SDKs running on Node.js use OpenTelemetry `2.x.x` and `0.20x.x` dependencies. If your application cannot move to OpenTelemetry v2, stay on SDK v9 or use `@sentry/node-core`, which has wider OpenTelemetry peer dependency ranges.

### OpenTelemetry compatibility on SDK v10

Source batch: `2026-10-sentry-javascript-sdks-release-notes-2`.

From 10.77.1, use OpenTelemetry SDK v2 and `@opentelemetry/api` below 1.10.0 (for example `~1.9.1`). The `@sentry/node-core` peer ranges for `@opentelemetry/instrumentation` and `@opentelemetry/exporter-trace-otlp-http` are capped below 0.300.0. Upgrade to SDK v11 for OpenTelemetry SDK v3 and API 1.10.0.

### Custom OpenTelemetry setup

Source batch: `9.0.0`.

Only root spans go through the OpenTelemetry sampling pipeline. With a custom OpenTelemetry setup, the Node SDK's HTTP instrumentation skips span creation by default.

### Custom OpenTelemetry instrumentation registration

Source batch: `9.0.0-guide`.

Pass instrumentation instances in `openTelemetryInstrumentations` when initializing the Node SDK or constructing a custom client. This replaces `addOpenTelemetryInstrumentation`.

### ESM loader hook option

Source batch: `9.0.0-guide`.

`registerEsmLoaderHooks` accepts a boolean or `undefined`. By default the loader wraps modules used by OpenTelemetry instrumentation.

### Deno diagnostics-channel preload

Source batch: `2026-10-sentry-javascript-sdks-release-notes-2`.

In 11.9.0, `@sentry/deno` registers diagnostics-channel injection at `Sentry.init()` for modules loaded afterward. Keep `--preload=npm:@sentry/deno/import` to instrument modules loaded earlier, including static imports in the entry module. On Node.js, use the SDK option `debug: true` for tracing-hook messages.

### Bun runtime module instrumentation

Source batch: `2026-11-sentry-javascript-sdks-release-notes-1`.

From 11.15.0, diagnostics-channel injection for modules loaded through `bun run` requires Bun 1.4.6 or later.
