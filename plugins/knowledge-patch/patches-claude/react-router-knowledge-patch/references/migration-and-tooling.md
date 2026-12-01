# Migration, Packages, and Tooling

## Runtime requirements and package imports

### Runtime and Vite minimums (batch 8.0.0)

React Router 8.0 requires Node 22.22.0+, React 19.2.7+, and Vite 7+ for Framework Mode. It supports all Active LTS Node versions and only the latest minor branch of each Maintenance LTS version, so React Router minor releases can raise the Node minimum for Maintenance LTS.

### ESM-only packages (batch 8.0.0)

React Router's published packages are ESM-only and use ES2022 for their TypeScript `target` and `lib`.

### Removed `react-router-dom` (batch 8.0.0)

Remove `react-router-dom` from your dependencies. Move `RouterProvider` and `HydratedRouter` imports to `react-router/dom` and all other imports from that package to `react-router`.

### Removed Node install entry points (batch 7.6.0)

`@react-router/node` removes its old `install` package exports in 7.6.3. Remove imports of those entry points when upgrading.

### React 19 environment initialization (batch 7.1.0)

`@react-router/dev` and `@react-router/serve` initialize `NODE_ENV` when it is unset for compatibility with React 19.

### Router context on Node 22 (batch 7.1.0)

Starting in 7.1.2, `@react-router/dev` uses Node's `module-sync` server condition when the runtime enables it. This fixes development-time router context errors on Node 22.10.0 and later when a library declares React Router as a peer dependency.

### Router context in CommonJS (7.6.0)

The CommonJS entry `react-router/dom` shares its copy of React Router with `react-router`. Upgrade to 7.6.0 or later within v7 if hooks imported from `react-router` fail to see the context from the CommonJS DOM `RouterProvider`. [CommonJS export](https://github.com/remix-run/react-router/pull/13497)

## Vite and TypeScript compatibility

### Stable Vite support in Remix v2 (batch 7.0-guide)

Remix v2.7 is the first release with stable Vite support, so you can switch to Vite while still on Remix v2.

### Vite 6 support (batch 7.1.0)

Framework Mode supports Vite 6 starting in React Router 7.1.0.

### Vite 7 support (batch 7.6.0)

`@react-router/dev` supports Vite 7 starting in 7.6.3.

### Vite 8 support (batch 7.14.0)

Framework Mode supports Vite 8 starting in React Router 7.14.0. [Vite 8 support](https://github.com/remix-run/react-router/pull/14876)

### TypeScript module resolution in 7.0.2 (batch 7.0.0)

`@react-router/dev` 7.0.2 supports the TypeScript `moduleResolution` settings `Node16` and `NodeNext`.

### TypeScript 6 support in 7.14.1 (batch 7.14.0)

The `@react-router/dev` peer dependency range includes TypeScript 6 starting in 7.14.1. [TypeScript peer range](https://github.com/remix-run/react-router/pull/14935)

### TypeScript 7 compatibility (8.3.0)

`@react-router/dev`, `@react-router/fs-routes`, `@react-router/remix-routes-option-adapter`, and the Architect, Cloudflare, Express, and Node adapters accept TypeScript 7 in their peer dependency ranges. [TypeScript peer ranges](https://github.com/remix-run/react-router/pull/15317)

## Server adapters and deployment

### Cloudflare development proxy import (batch 7.0.0)

Replace Remix's `cloudflareDevProxyVitePlugin` with `cloudflareDevProxy` from `@react-router/dev/vite/cloudflare`.

### Cloudflare development plugin (batch 8.0.0)

Replace `@react-router/dev/vite/cloudflare` with `@cloudflare/vite-plugin`. `@react-router/dev` dropped Wrangler 3 peer support. [Cloudflare Vite plugin](https://developers.cloudflare.com/workers/vite-plugin/)

### Wrangler 4 compatibility (batch 7.5.0)

The optional `wrangler` peer dependency of `@react-router/dev` now accepts Wrangler 4.

### Cloudflare adapter peer dependency (7.6.3)

`@react-router/cloudflare` removes `tsup` from its peer dependencies, so apps only need to keep it if their own tooling uses it. [Cloudflare peer dependencies](https://github.com/remix-run/react-router/pull/13757)

### Express 5 adapter support (batch 7.3.0)

The `@react-router/express` peer dependency range now includes Express 5.

### Express adapter peer range (batch 8.0.0)

`@react-router/express` requires `express` in the range `^4.22.2 || ^5`.

### API Gateway request hosts in Architect (batch 7.18.0)

Set `useRequestContextDomainName: true` in `@react-router/architect`'s `createRequestHandler` to derive the request URL host from API Gateway's `requestContext.domainName`. This behavior is slated to become the default in v8. [Architect adapter option](https://github.com/remix-run/react-router/pull/15185)

```ts
import { createRequestHandler } from "@react-router/architect";
import * as build from "./build/server/index.js";

export const handler = createRequestHandler({
  build,
  useRequestContextDomainName: true,
});
```

### Architect request host (batch 8.0.0)

Remove `useRequestContextDomainName` from `@react-router/architect`'s `createRequestHandler` options. The adapter now uses API Gateway's `requestContext.domainName` by default.

### Forwarded host ports in Express (batch 7.18.0)

When Express trusts the upstream proxy through its `trust proxy` setting, `@react-router/express` can use the port from `X-Forwarded-Host` when constructing the request URL. [Express request host handling](https://github.com/remix-run/react-router/pull/15185)

### Cloudflare Workers starter template (batch 7.0-announcement)

The `cloudflare-d1` starter for new Framework Mode apps includes a deployment pipeline for Cloudflare Workers. [Template](https://github.com/remix-run/react-router-templates/tree/main/cloudflare-d1)

## Scaffolding and CLI

### Scaffolding behind a proxy (batch 8.0.0)

`create-react-router` now uses native `fetch`, which removes the CLI's previous `HTTPS_PROXY` support.

### Deno package manager for scaffolding (batch 7.7.0)

`create-react-router` can detect Deno 2.0.5 and later as the package manager. With older versions of Deno, select it explicitly with `--package-manager deno`.

```sh
deno run -A npm:create-react-router@7.7.0 my-app --package-manager deno
```

### `nub` package manager support (batch 8.2.0)

`create-react-router` and `@react-router/dev` detect `nub` for dependency installation during project scaffolding and framework setup, respectively.

### Agent skill installation during scaffolding (batch 8.1.0)

`create-react-router` offers to copy the React Router agent skill to `.agents/skills/react-router`. The interactive prompt defaults to yes, and `--yes` and non-interactive runs include the skill by default. Pass `--no-agent-skills` to skip it.

```sh
npx create-react-router@8.1.0 my-app --no-agent-skills
```

### JavaScript entry file generation (8.3.1)

`react-router reveal --no-typescript` uses prebuilt JavaScript entry files and no longer requires Prettier at runtime. The flag is deprecated and slated for removal in v9. [Reveal CLI change](https://github.com/remix-run/react-router/pull/15373)

### CLI project root and mode (batch 7.6.0)

With `--config` or `-c`, the CLI defaults the project root to the Vite config's directory when no root is explicitly supplied. The root can use a `package.json` in an ancestor directory. `--mode` now sets `import.meta.env.MODE` in `routes.ts`, overriding the default of `"development"` for `dev` and `typegen --watch`, or `"production"` for other commands.

### Node development export condition (8.3.0)

`react-router dev` restarts under Node with `--conditions=development` if that condition is missing, enabling resolution of packages' `development` conditional exports. [Dev CLI change](https://github.com/remix-run/react-router/pull/15291)

### Bundled Markdown documentation (batch 7.17.0)

The `react-router` package ships Markdown docs in `node_modules/react-router/docs` for offline use. The bundle excludes generated API reference docs (`api/`), community content (`community/`), and tutorials (`tutorials/`). [Bundled docs](https://github.com/remix-run/react-router/pull/15121)

## Build manifests, hooks, and server formats

### Build manifest migration (batch 7.0.0)

Replace the Remix Vite plugin's `manifest` option with `buildEnd({ buildManifest })` in `react-router.config.ts`. The hook's `reactRouterConfig` argument drops `publicPath`, and Vite manifests, when enabled, are written to `build/client/.vite/manifest.json` and `build/server/.vite/manifest.json`.

```ts
import type { Config } from "@react-router/dev/config";
import { writeFile } from "node:fs/promises";

export default {
  async buildEnd({ buildManifest }) {
    await writeFile("build/manifest.json", JSON.stringify(buildManifest, null, 2));
  },
} satisfies Config;
```

### Vite config in the build hook

Read the resolved Vite configuration from the `viteConfig` property of the `buildEnd` callback's argument, for example to locate the project with `viteConfig.root`. [Build hook](https://reactrouter.com/api/framework-conventions/react-router.config.ts#buildend)

### Build completion after prerendering (batch 8.1.0)

The `buildEnd` hook in `react-router.config.ts` runs after prerendering completes, so it can process the generated files.

### CommonJS server build output in v7.14

In React Router 7.14, set `serverModuleFormat: "cjs"` in `react-router.config.ts` to emit a CommonJS server build. The default build format is `"esm"`. [Server module format](https://reactrouter.com/api/framework-conventions/react-router.config.ts#servermoduleformat)

### Types for the virtual server build (batch 7.4.0)

`@react-router/dev` generates types for `virtual:react-router/server-build`, so a custom server can import the virtual build with TypeScript checking. Use 7.4.1 if your TypeScript config sets `moduleDetection` to `"force"`.

## Vite environments and dependency resolution

### Vite Environment API opt-in (batch 7.2.0)

Set `future.unstable_viteEnvironmentApi: true` in `react-router.config.ts` to opt in to experimental Vite Environment API support.

### Stable Vite Environment API flag (batch 7.10.0)

In `react-router.config.ts`, replace `future.unstable_viteEnvironmentApi` with `future.v8_viteEnvironmentApi`.

### Vite Environment API and prerendering (batch 8.0.0)

Remove `future.v8_viteEnvironmentApi` and `future.unstable_previewServerPrerendering`. Framework Mode always uses the Vite Environment API, and builds prerender through the Vite preview server.

### Custom Vite SSR environments (batch 7.3.0)

With `future.unstable_viteEnvironmentApi` enabled, another Vite plugin can provide a custom `Vite.DevEnvironment` for `ssr`.

### Vite SSR environment plugin order (unstable) (batch 7.4.0)

With `future.unstable_viteEnvironmentApi` enabled, a Vite plugin that overrides the default SSR environment can appear before or after the React Router plugin.

### External Vite server environments (batch 7.18.0)

With `future.v8_viteEnvironmentApi: true`, the Framework Mode build hooks process only the app's own server build. Additional server environments registered by plugins such as Nitro are skipped. [Vite environment build hooks](https://github.com/remix-run/react-router/pull/14883)

### Vite server resolution condition (batch 8.1.0)

Framework Mode adds the `"node"` Vite server condition only when the app declares a Node server adapter dependency. This keeps Node-specific package exports from being selected by default on other SSR runtimes.

### Vite resolution for external SSR packages (7.7.0)

`@react-router/dev` stops enabling the `module` condition in Vite's `externalConditions` for external SSR dependencies. This affects which exports are selected for packages such as Emotion. [External resolution conditions](https://github.com/remix-run/react-router/pull/13871)

### Package resolution with a custom server entry (7.6.3)

`@react-router/dev` skips its `package.json` resolution checks when the app provides a custom `entry.server.jsx` or `entry.server.tsx`. [Custom server entry resolution](https://github.com/remix-run/react-router/pull/13744)

### SSR dependency discovery in Vite (7.3.0, unstable)

With `future.unstable_viteEnvironmentApi` enabled, React Router populates `optimizeDeps.entries` and `optimizeDeps.include` for the SSR environment when `environments.ssr.optimizeDeps.noDiscovery` is set to `false` in the Vite config. [SSR dependency optimization](https://github.com/remix-run/react-router/pull/13007)

### Vite watch settings in development (batch 7.18.0)

`@react-router/dev` now applies Vite's `server.watch` settings to the child compiler in development, so configured watch exclusions apply there too. [Vite watch settings](https://github.com/remix-run/react-router/pull/15178)

### Vite Rolldown options (batch 8.2.0)

On Vite 8 and later, `@react-router/dev` detects user-supplied `rolldownOptions` in the Vite config.

### Critical CSS transforms in development (7.6.0)

React Router extracts critical CSS through Vite's client environment during development. Apply any Vite plugin transforms needed for the inline styles in that environment. [Critical CSS extraction](https://github.com/remix-run/react-router/pull/13503)

## Build assets and serving files

### Custom Vite client output (7.3.0)

Framework Mode honors a custom Vite `build.assetsDir` and client `build.rollupOptions.output.entryFileNames`. For example, put the browser entry files under `static/`. [Asset directory](https://github.com/remix-run/react-router/pull/13077) · [Client entry names](https://github.com/remix-run/react-router/pull/13098)

```ts
// vite.config.ts
import { reactRouter } from "@react-router/dev/vite";
import { defineConfig } from "vite";

export default defineConfig({
  plugins: [reactRouter()],
  build: {
    assetsDir: "static",
    rollupOptions: {
      output: { entryFileNames: "static/[name]-[hash].js" },
    },
  },
});
```

### Vite client asset directory fallback (7.6.0, unstable)

With `future.unstable_viteEnvironmentApi` enabled, React Router uses Vite's `environments.client.build.assetsDir` for the client build and falls back to `build.assetsDir` when the client environment has no override. [Asset directory resolution](https://github.com/remix-run/react-router/pull/13491)

### Server build assets (batch 7.6.0)

Starting in 7.6.1, React Router retains assets in the server build when `build.ssrEmitAssets` is enabled in the Vite config.

### Static files in `@react-router/serve` (batch 7.0.0)

`@react-router/serve` sends prerendered `.data` files with `Content-Type: text/x-turbo`. Its one-year immutable cache policy applies to `build/client/assets`, while prerendered HTML and data use the ordinary static-file policy.

### Serving Windows builds on Linux (batch 7.16.0)

`react-router-serve` normalizes path separators in `assetsBuildDirectory`, allowing a server build produced on Windows to serve `/assets/*` when deployed to Linux. [Asset directory normalization](https://github.com/remix-run/react-router/pull/14982)

### Static well-known URLs (8.3.1)

The bundled `@react-router/serve` server moved to Express 5 in v8. Starting in 8.3.1, it serves `/.well-known/*` directly from the client build directory, so a file at `build/client/.well-known/assetlinks.json` is available at `/.well-known/assetlinks.json`. [Static serving change](https://github.com/remix-run/react-router/pull/15340)

### Framework Mode production preview (batch 7.11.0)

After building a Framework Mode app, run `npx vite preview` to preview the production build locally. [Vite preview](https://vite.dev/guide/cli#vite-preview)

### Production preview with SSR disabled (7.12.0)

For a Framework Mode app with `ssr: false`, `vite preview` skips the React Router SSR middleware and serves the SPA build through Vite. [SPA preview behavior](https://github.com/remix-run/react-router/pull/14673)

## Default server entries and streams

### Bot detection in the default server entry (batch 7.0.0)

Upgrade `isbot@3` to `isbot@5` when relying on the built-in server entry. Existing `isbot@4` or `isbot@5` installations and custom `entry.server.tsx` files can keep their current version.

### Default server handling of HEAD requests (batch 7.9.0)

In 7.9.6, the default `entry.server.tsx` short-circuits document `HEAD` requests before React renders the response stream.

### Web Streams default server entry (batch 8.2.0)

When a Framework Mode app has no custom `entry.server.tsx`, its default entry uses `renderToPipeableStream` if the app depends on `@react-router/node`, `@react-router/express`, or `@react-router/serve`, and `renderToReadableStream` otherwise. Apps without those dependencies can remove a custom entry that exists solely to enable Web Streams.

### Web Streams opt-in for Node (unstable) (batch 8.2.0)

Set `future.unstable_enableNodeReadableStream` in `react-router.config.ts` to select `renderToReadableStream` for the default Node server entry. The flag applies only when the app has no custom `entry.server.tsx`.

```ts
import type { Config } from "@react-router/dev/config";

export default {
  future: { unstable_enableNodeReadableStream: true },
} satisfies Config;
```

### Node stream write failures (batch 7.16.0)

In `@react-router/node`, `writeReadableStreamToWritable` and `writeAsyncIterableToWritable` now wait for `drain` when the destination signals backpressure. Their promises reject if the writable errors or closes mid-stream. [Writable stream handling](https://github.com/remix-run/react-router/pull/15071)
