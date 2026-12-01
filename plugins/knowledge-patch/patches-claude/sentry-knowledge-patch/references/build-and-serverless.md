# Build, Source Maps, and Serverless Deployments

## Source map generation, upload, and cleanup

### Framework source map settings and cleanup

Source batch: `9.0.0`.

Astro, Gatsby, Next.js, SolidStart, and SvelteKit preserve explicit source-map generation settings. Next.js passes `sourcemaps.disable` through to the webpack plugin.

Source batch: `9.0.0-guide`.

When the SDK enables source map generation, it deletes those maps after upload. Explicitly enabled maps are kept. Set `filesToDeleteAfterUpload` to an array of globs to customize cleanup.

### Bundler plugin versions

Source batch: `10.0.0`.

The SDK upgrades its bundler plugins to v4. Account for the new major version if your build pins or overrides those dependencies.

### Bundler externalization warnings

Source batch: `10.68.0`.

The build plugin warns when the bundler marks a module targeted by its instrumentation as external. Keep modules you want the plugin to instrument in the bundle.

### Debug IDs with uploads disabled

Source batch: `2026-09-sentry-javascript-sdks-release-notes`.

In 10.75.0, the bundler plugins stamp debug IDs on emitted source maps in `disable-upload` mode so the maps retain their IDs for a separate upload step.

### Standalone bundler plugin upgrades

Source batch: `2026-10-sentry-javascript-sdks-release-notes-1`.

Starting with 11.8.0, `@sentry/webpack-plugin`, `@sentry/vite-plugin`, `@sentry/rollup-plugin`, and `@sentry/esbuild-plugin` follow the SDK version, re-export the matching `@sentry/bundler-plugins` entry points, and require Node.js 20.19.0 or later. The webpack plugin requires webpack 5.1 or later and retains its `/webpack5` alias.

The plugins use the `sentry` CLI SDK and support self-hosted server versions 26.4.2 or later. Deploys created on Vercel use `VERCEL_TARGET_ENV` for the environment. To retain a legacy name, set `release.deploy.env` explicitly, for example to `'vercel-preview'`.

### Bun build source maps

Source batch: `2026-10-sentry-javascript-sdks-release-notes-2`.

In 11.10.0, `sentryBunPlugin` from `@sentry/bun/plugin` accepts esbuild plugin options including `org`, `project`, `authToken`, `release`, and `sourcemaps`. When `Bun.build` emits source maps to `outdir`, the plugin injects debug IDs and the release and uploads the maps at build completion. Set `telemetry: false` to opt out of build telemetry.

### Project arrays in framework builds

Source batch: `2026-10-sentry-javascript-sdks-release-notes-2`.

In 11.10.0, framework build options accept arrays such as `project: ['web', 'api']`.

### Hidden source maps and cleanup

Source batch: `2026-11-sentry-javascript-sdks-release-notes-1`.

From 11.12.0, the Rollup, Vite, webpack, and esbuild plugins enable hidden source maps when the build has none and upload is configured. By default they remove the maps they enabled and keep maps already enabled in the build. Set `sourcemaps.deleteSourcemapsAfterUpload: true` to hide visible maps and remove those too, or `false` to keep all maps. Automatic enablement requires a non-development build with an auth token, org, and project. From 11.13.0, explicit cleanup with `true` also applies when no upload runs.

In 11.15.0, the standalone plugins and shared build options add `sourcemaps.upload`, `sourcemaps.injectDebugIds`, and `sourcemaps.delete` for separate control of those steps. The SvelteKit build integration supports these options too.

### Framework source map controls

Source batch: `2026-11-sentry-javascript-sdks-release-notes-2`.

React Router and Remix gain `sourcemaps.upload`, `sourcemaps.injectDebugIds`, and `sourcemaps.delete` in 11.17.0. In React Router, set `sourcemaps.delete: true` to remove maps you enabled yourself, or `release.create: false` to skip release creation.

In 11.18.0, the three source map options reach Astro, Gatsby, Next.js, Nitro, Nuxt, SolidStart, and TanStack Start. Next.js, Remix, SvelteKit, and Gatsby require upload credentials to turn on source maps automatically. In Remix and TanStack Start, an explicit `filesToDeleteAfterUpload` replaces the SDK's default deletion list.

## Framework build configuration

### Next.js source map defaults

Source batch: `9.0.0-guide`.

The default webpack settings are `hidden-source-map` for client builds and `source-map` for server builds. Remove the `hideSourceMaps` option and set `sourcemaps.deleteSourcemapsAfterUpload: false` in `withSentryConfig` options if you need to keep client maps that the SDK enables.

### Nuxt source-map options

Source batch: `9.0.0`.

`SourceMapsOptions` in the Nuxt SDK accepts `silent`, `errorHandler`, and `release`.

### Remix source map uploads

Source batch: `10.0.0`.

A Sentry CLI failure during source map upload no longer fails the Remix build.

### React Router source map disable option

Source batch: `10.69.0-10.70.0`.

The React Router Vite plugin honors `sourcemaps.disable` when `unstable_sentryVitePluginOptions` is also set.

### Turbopack source map uploads

Source batch: `2026-09-sentry-javascript-sdks-release-notes`.

As of 10.75.0, the Next.js SDK includes only directories containing emitted chunks in Turbopack source map uploads.

### Next.js tree shaking

Source batch: `2026-10-sentry-javascript-sdks-release-notes-1`.

From 11.7.0, use the top-level `bundleSizeOptimizations` option in `withSentryConfig` for both webpack and Turbopack. It takes precedence over the deprecated `webpack.treeshake` setting.

### TanStack Start Vite plugin

Source batch: `modern-server-frameworks`.

Import `sentryTanstackStart` from `@sentry/tanstackstart-react/vite` and put it last in the Vite plugin list, after `tanstackStart()` and any other plugins. For production source map uploads, configure it with `sentryTanstackStart({ org, project, authToken: process.env.SENTRY_AUTH_TOKEN })`.

## Release names and injection

### Next.js release names

Source batch: `9.0.0`.

The Next.js SDK stops deriving release names from the Next.js build ID. Set the release explicitly if your deployment uses the build ID as its release identifier.

### Browser release injection

Source batch: `2026-11-sentry-javascript-sdks-release-notes-1`.

In 11.15.0, the standalone Vite and webpack plugins accept `release: { inject: 'html' }` to put the release in the page and keep it out of chunk hashes. The browser SDK reads it from the `sentry-release` meta tag. Next.js can deliver the release at runtime with `release.inject: false`, and Nuxt supplies it through runtime config.

## Cloudflare Vite deployment

### Cloudflare Vite auto-instrumentation

Source batch: `10.68.0`.

Add the plugin from `@sentry/cloudflare/vite` to your Vite build to instrument the Worker entry and exported Durable Object, WorkerEntrypoint, and Workflow classes. The plugin reads the Wrangler configuration to resolve the SDK options module.

### Cloudflare Vite configuration path

Source batch: `10.69.0-10.70.0`.

Set `wranglerConfigPath` in the options passed to the Cloudflare Vite plugin to select a Wrangler configuration explicitly.

```js
{ wranglerConfigPath: './wrangler.staging.toml' }
```

### Cloudflare Worker re-exports

Source batch: `2026-09-sentry-javascript-sdks-release-notes`.

From 10.74.0, Cloudflare auto-instrumentation covers classes re-exported from the Worker entry module.

## Managed tunnels and routing

### Next.js tunnel matching

Source batch: `2026-09-sentry-javascript-sdks-release-notes`.

In 9.47.2 and 10.75.2, the Next.js middleware uses the same tunnel request matching as the tunnel rewrite.

### TanStack Start managed tunnel

Source batch: `2026-09-sentry-javascript-sdks-release-notes`.

From 10.75.3, the managed tunnel route accepts `POST` requests only.

### Next.js tunnel route handler

Source batch: `2026-10-sentry-javascript-sdks-release-notes-2`.

In 11.9.0 and 10.77.1, pair `tunnelRoute: '/sentry-tunnel'` with this App Router file to forward only the event payload. The default handler accepts the server SDK's DSN. Use `createSentryTunnelRoute({ allowedDsns })` from the same package subpath to accept other DSNs, and exclude the route from middleware that blocks unauthenticated requests.

```ts
// app/sentry-tunnel/route.ts
export { POST } from '@sentry/nextjs/tunnel';
```

With a rewrite-only tunnel, browser requests default to `credentials: 'omit'`. If deployment protection requires same-origin cookies, set `transportOptions: { fetchOptions: { credentials: 'same-origin' } }` in browser initialization. With span streaming enabled, the server drops spans for tunnel requests.

### DSN-derived managed tunnel

Source batch: `2026-10-sentry-javascript-sdks-release-notes-2`.

In 11.10.0, `tunnel: true` derives a same-origin tunnel path from the browser's DSN. Astro, Nuxt, Nitro, React Router, Remix 3, SolidStart, SvelteKit, and TanStack Start serve it automatically when the server enables the integration.

```ts
// Browser SDK
Sentry.init({ dsn, tunnel: true });

// Server SDK
Sentry.init({ dsn, integrations: [Sentry.serveTunnelIntegration()] });
```

For a different browser DSN, pass `{ allowedDsns: [browserDsn] }` to the integration. For manual routing, use `handleTunnelRequestIfMatched`, such as `app.use((req, res, next) => Sentry.handleTunnelRequestIfMatched(req, res) ?? next())`. The server also exports `isTunnelRequest`, `getTunnelPath`, and `handleTunnelRequest`, whose `request` option is deprecated for removal in v12.

### Runtime interception for managed tunnels

Source batch: `2026-11-sentry-javascript-sdks-release-notes-1`.

From 11.12.0, `serveTunnelIntegration()` answers managed tunnel requests before app routing on Node.js, Bun, Deno, Cloudflare Workers, and AWS Lambda. For manual routing, configure `Sentry.serveTunnelIntegration({ intercept: false })` and call `handleTunnelRequestIfMatched`. TanStack Start deprecates `tunnelRoute` in 11.12.0, and Next.js emits its tunnel route handler starting in 11.13.0.

## Lambda and serverless telemetry

### AWS Lambda layer name

Source batch: `9.0.0`.

Use `SentryNodeServerlessSDKv9` as the layer name when updating AWS Lambda layer references for SDK v9.

### AWS Lambda layer

Source batch: `10.0.0`.

Use `SentryNodeServerlessSDKv10` in Lambda layer references for SDK v10. The same layer supports both ESM and CommonJS handlers.

### Serverless telemetry flushing

Source batch: `10.0.0`.

React Router automatically flushes telemetry for loaders and actions in serverless environments and for request handlers on Vercel. Next.js also flushes telemetry in route handlers.

### Google Cloud Run detection

Source batch: `10.0.0`.

The SDK now recognizes Google Cloud Run as a serverless environment.

### AWS Lambda HTTP instrumentation

Source batch: `2026-11-sentry-javascript-sdks-release-notes-1`.

In 11.11.0, the Node SDK adds `awsLambdaWebIntegration()` for Lambda Web Functions. In 11.13.0, the Lambda SDK adds HTTP request and response attributes to `function.aws` spans and skips static asset and preflight invocations by default. From 11.15.0, the Lambda extension stays enabled when `http_proxy` is set and sends its envelopes through that proxy.
