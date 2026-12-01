# Nitro, server runtime, and deployment

## Server handlers, runtime imports, and request context

### Client disconnect cancellation

*Source: `2026-10-nuxt-release-notes`.*

In 4.6.3, Nitro aborts the portable request when the client disconnects. Use the request's abort signal to cancel work tied to that request.

### Forwarded request protocol

*Source: `2026-11-nuxt-release-notes`.*

In Nuxt 4.6.4, Nitro trusts `X-Forwarded-Proto` only when explicitly opted in. Set up that opt-in if your deployment relies on the header to identify the original scheme behind a trusted proxy.

### h3 imports through Nuxt

*Source: `4.4.0`.*

Use `nuxt/h3` to import h3 APIs through Nuxt's server integration, for example `import { defineEventHandler } from 'nuxt/h3'`. Nuxt 4.4.6 exposes the named h3 exports statically.

### h3 type auto-imports

*Source: `4.3.0`.*

Nitro includes h3 types in its server auto-imports, making them available in server code through the generated declarations.

### Headers in response hooks

*Source: `2026-10-nuxt-release-notes`.*

From 4.6.2, `render:response` listeners receive the response headers.

### Legacy Nitro handler response methods

*Source: `2026-11-nuxt-release-notes`.*

In 4.7.1, in-process Nitro handlers can call `event.node.res.write()` and `event.node.res.end()`.

### Matched route in legacy Nitro handlers

*Source: `2026-11-nuxt-release-notes`.*

Nuxt 4.7.1 exposes `matchedRoute.path` to legacy Nitro handlers so they can read the matched route pattern.

### Nitro auto-imports with Nuxt 5 compatibility

*Source: `2026-10-nuxt-release-notes`.*

With Nuxt 5 compatibility enabled, set `nitroAutoImports` to `true` to restore the h3 and Nitro presets. From 4.6.2, turning it off disables those two presets and leaves other server auto-imports available. [Configuration documentation](https://github.com/nuxt/nuxt/commit/7499a445b)

### Nitro v2 middleware compatibility

*Source: `2026-11-nuxt-release-notes`.*

Nuxt 4.7.1 mounts Nitro v2 middleware at `/` for all paths. A v2 handler entry with `middleware: true` may omit `route`.

### Server-directory imports

*Source: `3.21.0`.*

Use `#server` inside server code, as in `import { formatReport } from '#server/utils/reports'`. Nuxt blocks imports through this alias in client and shared code.

### Server-side test flag

*Source: `4.5`.*

From 4.5.2, Nitro server code can use `if (import.meta.test)` for test-only branches.

### Streaming request bodies in `nuxt/server`

*Source: `2026-11-nuxt-release-notes`.*

From 4.6.4, a `nuxt/server` handler receives the request body as a stream, so it can process the body as it arrives.

## Route caching, proxies, and request security

### Cache eligibility for Nitro routes

*Source: `2026-11-nuxt-release-notes`.*

With Nitropack 2.13.6 in Nuxt 4.6.4, `cache`, `swr`, and `isr` route rules cache only `GET` and `HEAD` requests. Responses containing `Set-Cookie` or marked `Cache-Control: private` or `no-store` are excluded from storage.

### SWR for Nitro v2 cached functions

*Source: `2026-11-nuxt-release-notes`.*

The Nitro v2 compatibility layer in 4.7.1 defaults cached functions to `swr: true`, preserving the Nitro v2 default. Set `swr: false` if callers should wait for a fresh result when a cached value expires.

### Wildcard proxy and redirect targets

*Source: `2026-11-nuxt-release-notes`.*

Nitropack 2.13.6 rejects requests when a wildcard `proxy` or `redirect` rule resolves to a target outside the rule's scope. Nuxt 4.6.4 also preserves the original case of the matched wildcard tail in case-insensitive Nitro route rules. [Release notes](https://github.com/nuxt/nuxt/releases/tag/v4.6.4)

## Prerendering and deployment output

### Invalid prerender routes are skipped

*Source: `nitro-2.13.2`.*

Nitro marks invalid prerender routes as skipped and writes no output for routes with `..` or routes whose output would fall outside the public directory.

### Prerender routes and assets

*Source: `2026-11-nuxt-release-notes`.*

In 4.7.1, the Nitro v3 builder prerenders the routes listed in `generate.routes`. Nitro copies public assets before prerendering and skips the SPA index fallback if `/` was prerendered. [Route generation change](https://github.com/nuxt/nuxt/commit/cbc600324)

### Vercel ISR error response bodies

*Source: `nitro-2.13.2`.*

The Vercel preset now includes types and documentation for `isr.exposeErrBody`. Set `isr: { exposeErrBody: true }` to expose ISR error response bodies.

## Nitro 3 dependency bundling and Vite integration

### Bundler configuration

> **Prerelease (`nitro-3-release-feeds`):** This guidance may change before stable release.

Use `rolldownConfig` for direct Rolldown build settings. The April beta removes Nitro's custom `moduleSideEffects` configuration.

### Dependency bundling and tracing

> **Prerelease (`nitro-3-release-feeds`):** This guidance may change before stable release.

Nitro 3 bundles production dependencies by default and traces known native or incompatible packages into `.output/server/node_modules`. List other installed packages that need to stay outside the bundle in `traceDeps`, which also supports full-trace mode and custom trace options.

```ts
// nitro.config.ts
export default {
  traceDeps: ['my-native-addon'],
}
```

### Native WebAssembly

> **Prerelease (`nitro-3-release-feeds`):** This guidance may change before stable release.

Native WASM support is enabled by default.

### React Server Components

> **Prerelease (`nitro-3-release-feeds`):** This guidance may change before stable release.

Use `@vitejs/plugin-rsc` alongside the Nitro Vite plugin to build React Server Components. Nitro's Vite integration automatically registers server consumer environments as Nitro services.

### Removed dependency settings and imports

> **Prerelease (`nitro-3-release-feeds`):** This guidance may change before stable release.

Remove `nodeModulesDirs` from Nitro configuration and import dependencies directly from their packages when migrating from `nitro/deps/*` subpaths.

### Server entry and renderer

> **Prerelease (`nitro-3-release-feeds`):** This guidance may change before stable release.

Use `serverEntry` to point Nitro at a custom server entry. Nitro can also resolve the entry from `serverDir`, and `renderer: false` disables the renderer.

### TypeScript path aliases in Vite

> **Prerelease (`nitro-3-release-feeds`):** This guidance may change before stable release.

The April beta removes Nitro's `experimental.tsconfigPaths` option. With Rolldown-powered Vite, enable Vite's own resolution of aliases from `tsconfig.json`.

```ts
// vite.config.ts
import { defineConfig } from 'vite'
import { nitro } from 'nitro/vite'

export default defineConfig({
  plugins: [nitro({ serverDir: './server' })],
  resolve: { tsconfigPaths: true },
})
```

### Vite environment selection

> **Prerelease (`nitro-3-release-feeds`):** This guidance may change before stable release.

Nitro's Vite integration uses Vite's `mode` when loading environment files. Nitro also applies its `$production` and `$development` config layers when `NODE_ENV` is unset.

### Vite public assets and routes

> **Prerelease (`nitro-3-release-feeds`):** This guidance may change before stable release.

Nitro's Vite integration defaults `build.copyPublicDir` to `false`. In development, explicit Nitro routes can handle paths with asset-like file extensions, and extensions in query strings are ignored when identifying asset requests.

## Nitro 3 runtime, tasks, caching, and diagnostics

### Bundled documentation

> **Prerelease (`nitro-3-release-feeds`):** This guidance may change before stable release.

Run `nitro docs` to access the documentation bundled with Nitro.

### Cache invalidation and keys

> **Prerelease (`nitro-3-release-feeds`):** This guidance may change before stable release.

Use `handler.invalidate()` on a cached handler to evict its cached entry, and `handler.resolveKey()` to resolve its cache key. The cache also supports multiple tiers.

### Nitro tracing channels

> **Prerelease (`nitro-3-release-feeds`):** This guidance may change before stable release.

Nitro has experimental tracing channels for request spans and storage operations through `unstorage`. Route handlers participate in the request tracing.

### Route-level basic authentication

> **Prerelease (`nitro-3-release-feeds`):** This guidance may change before stable release.

Set the `basicAuth` route rule on paths that require HTTP Basic authentication. Nitro runs this rule before other route rules. [Configuration](https://github.com/nitrojs/nitro/pull/4049)

### Scheduled tasks and task context

> **Prerelease (`nitro-3-release-feeds`):** This guidance may change before stable release.

Vercel and Cloudflare presets integrate with Nitro's scheduled tasks, and scheduled tasks also run in Vite development. Tasks can be run through the Nitro CLI, and their context exposes `req` and `waitUntil` for request-backed execution.

### Swagger UI configuration

> **Prerelease (`nitro-3-release-feeds`):** This guidance may change before stable release.

Nitro's OpenAPI support accepts Swagger UI configuration for customizing the generated API documentation UI. [Configuration](https://github.com/nitrojs/nitro/pull/4185)

### Zero SWR duration

> **Prerelease (`nitro-3-release-feeds`):** This guidance may change before stable release.

A route rule can use `swr: 0` as a valid cache value.

### Zstandard public asset compression

> **Prerelease (`nitro-3-release-feeds`):** This guidance may change before stable release.

Use `compressPublicAssets: { zstd: true }` to generate Zstandard-compressed versions of public assets during the build.

## Nitro 3 deployment presets and commands

### Client IP on deployment presets

> **Prerelease (`nitro-3-release-feeds`):** This guidance may change before stable release.

Use `req.ip` to read the client IP on Vercel, Netlify, Cloudflare, and Deno Deploy presets.

### Cloudflare Worker exports and bindings

> **Prerelease (`nitro-3-release-feeds`):** This guidance may change before stable release.

Use `exports.cloudflare.ts` for named Worker exports. Nitro 3 changes how handlers access Cloudflare environment bindings and attaches Cloudflare context to requests. [Binding migration](https://github.com/nitrojs/nitro/pull/4064)

### Deployment presets

> **Prerelease (`nitro-3-release-feeds`):** This guidance may change before stable release.

Use the `edgeone-pages` preset for EdgeOne Pages Build Output API v3 or the `zephyr` preset for Zephyr Cloud. The Vercel and AWS Amplify presets support Node.js 24.

### Fallback deployment preset

> **Prerelease (`nitro-3-release-feeds`):** This guidance may change before stable release.

Use `defaultPreset` to set the fallback when no preset is selected or detected.

```ts
// nitro.config.ts
export default { defaultPreset: 'edgeone-pages' }
```

### Netlify preset configuration

> **Prerelease (`nitro-3-release-feeds`):** This guidance may change before stable release.

Use the `netlify.config` namespace for Netlify deployment options.

### Preview and deployment commands

> **Prerelease (`nitro-3-release-feeds`):** This guidance may change before stable release.

Run `nitro preview` to preview a build and `nitro deploy` to use the deployment command for the target preset. Framework integrations can supply custom preview and deploy commands.

### Vercel CDN proxy rules

> **Prerelease (`nitro-3-release-feeds`):** This guidance may change before stable release.

The Vercel preset implements `proxy` route rules as CDN rewrites.

### Vercel function overrides

> **Prerelease (`nitro-3-release-feeds`):** This guidance may change before stable release.

Override function settings on individual routes when an endpoint needs different memory or timeout limits from the preset defaults. [Configuration](https://github.com/nitrojs/nitro/pull/4124)

### Vercel Queues

> **Prerelease (`nitro-3-release-feeds`):** This guidance may change before stable release.

The Vercel preset supports queues for asynchronous message processing, including local development. [Queue setup](https://nitro.build/deploy/providers/vercel#queues)

### Vercel skew protection

> **Prerelease (`nitro-3-release-feeds`):** This guidance may change before stable release.

The Vercel preset supports skew protection, and Nitro exposes the deployment identifier in `manifest.deploymentId`.
