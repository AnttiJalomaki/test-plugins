# Build systems, tooling, and types

## Builders, bundlers, and output assets

### Builder upgrades

*Source: `4.5`.*

Nuxt 4.5 uses Vite 8 with Rolldown, so check custom Vite plugins and config for compatibility. The `builder: 'rspack'` option now uses Rspack 2 and an Rsbuild middleware dev server, which can affect custom Rspack configuration.

### Deprecated Vite hooks

*Source: `4.2.0`.*

The Nuxt hooks `vite:extend`, `vite:extendConfig`, and `vite:configResolved` are deprecated as part of the Vite Environment API transition.

### Opting into the Vite Environment API

*Source: `4.2-announcement`.*

Enable the experimental Vite Environment API in `nuxt.config.ts` to run multiple environments through one Vite development server.

```ts
export default defineNuxtConfig({
  experimental: { viteEnvironmentApi: true },
})
```

### Vite dependency optimization in the server environment

*Source: `4.2.0`.*

Nuxt clears the shared `vite.optimizeDeps.include` list for Vite’s server environment. Packages listed there are opted into client-side prebundling only.

### Entry import maps

*Source: `3.19.0`.*

Set `experimental.entryImportMap: true` to let Vite-built client chunks refer to entry chunks through an import map, so an entry filename changing between builds does not invalidate their references. In 3.19.3, mapped URLs preserve the configured `app.cdnURL`.

*Source: `4.1-announcement`.*

Nuxt 4.1 enables Vite entry import maps by default and automatically disables them if `vite.build.target` includes a browser without native import map support. To opt out explicitly, set `experimental.entryImportMap` to `false` in `nuxt.config.ts`.

### Experimental Rspack builder

*Source: `3.14.0`.*

Install `@nuxt/rspack-builder` and select it in `nuxt.config.ts` to build the app with Rspack.

```ts
export default defineNuxtConfig({
  builder: 'rspack',
})
```

### Experimental Rolldown support

*Source: `3.19.0`.*

With the Vite builder, override the `vite` dependency with an alias to `rolldown-vite` to try the experimental bundler.

```json
{
  "overrides": { "vite": "npm:rolldown-vite@^7" }
}
```

### Rolldown peer dependency

*Source: `4.5.2`.*

Nuxt now declares `rolldown` as a peer dependency so it can share Vite’s copy.

### Custom public asset prefixes

*Source: `3.11.0`.*

Vite builds now resolve public assets registered in `nitro.publicAssets` under their configured URL prefixes.

### Disabling built-in PostCSS plugins

*Source: `3.19.0`.*

Set `postcss.plugins.cssnano` or `postcss.plugins.autoprefixer` to `false` in `nuxt.config.ts` to disable the corresponding built-in plugin.

### Hash-only client chunk names

*Source: `3.11.0`.*

Client JavaScript now defaults to `_nuxt/[hash].js`. Set both Rollup output patterns in the Vite client configuration to restore names in the filenames.

```ts
export default defineNuxtConfig({
  vite: {
    $client: {
      build: {
        rollupOptions: {
          output: {
            chunkFileNames: '_nuxt/[name].[hash].js',
            entryFileNames: '_nuxt/[name].[hash].js',
          },
        },
      },
    },
  },
})
```

### Node.js built-ins in browser code

*Source: `3.10.0`.*

Experimental browser polyfills support both `node:` and bare built-in imports. If a dependency expects `Buffer` or `process` as globals, assign the imported values to `globalThis` in a client-only plugin.

```ts
import { Buffer } from 'node:buffer'
import process from 'node:process'
```

### Optional Vite bundle visualizer

*Source: `4.4.0`.*

The Vite builder declares `rollup-plugin-visualizer` as an optional peer dependency. Install it explicitly for Vite bundle analysis when your package manager leaves optional peers uninstalled.

### Proxy variables in the builder

*Source: `4.5`.*

The builder environment honors the system `HTTP_PROXY` and `HTTPS_PROXY` variables.

### Resolved environment name

*Source: `4.5`.*

`import.meta.envName` exposes the Nuxt environment selected by `--envName` or the resolved default in Vite, webpack, and Rspack builds. Branch on it with expressions such as `import.meta.envName === 'staging'`.

## TypeScript projects and module resolution

### `.data` excluded from type checking

*Source: `3.17-announcement`.*

Nuxt now excludes the `.data` directory from type checking.

### Context-specific TypeScript projects

*Source: `4.0.0`.*

Maintain a single `tsconfig.json` at the project root. Nuxt generates separate TypeScript projects for app code, server code, `shared/`, and build-time code so each context gets its own types.

### Experimental decorators

*Source: `3.16-announcement`.*

Enable decorator syntax in `nuxt.config.ts`.

```ts
export default defineNuxtConfig({
  experimental: { decorators: true },
})
```

### Generated TypeScript module setting

*Source: `3.12.0`.*

With a local TypeScript 5.4 installation, the generated `tsconfig.json` sets `module` to `'preserve'`.

### Indexed-access checks in Nitro

*Source: `3.21.0`.*

Nitro's server TypeScript config now enables `noUncheckedIndexedAccess`, so unchecked lookups can include `undefined` in their inferred types. To opt out, set `nitro.typescript.tsConfig.compilerOptions.noUncheckedIndexedAccess` to `false`.

### Legacy TypeScript project exclusions

*Source: `4.4.0`.*

Nuxt 4.4.6 honors `typescript.tsConfig.exclude` in the legacy generated `.nuxt/tsconfig.json`. Nuxt 4.4.7 keeps Node-context files in that project.

### Nitro types with NodeNext

*Source: `2026-10-nuxt-release-notes`.*

In 4.6.1, `nitropack/types` declarations resolve with TypeScript's `NodeNext` module resolution.

### Node and shared TypeScript projects

*Source: `4.4.0`.*

The 4.4.7 docs list `typescript.nodeTsConfig` and `typescript.sharedTsConfig` for configuring their respective generated projects.

```ts
export default defineNuxtConfig({
  typescript: {
    sharedTsConfig: { compilerOptions: { noUnusedLocals: true } },
  },
})
```

### Type checking server code from layers

*Source: `3.20.0`.*

In 3.20.2, the generated `.nuxt/tsconfig.server.json` includes each layer’s server directory.

### TypeScript bundler resolution

*Source: `3.10.0`.*

The generated TypeScript configuration now uses `bundler` module resolution by default. If a dependency has incompatible package metadata, opt out in `nuxt.config.ts`.

```ts
export default defineNuxtConfig({
  future: { typescriptBundlerResolution: false },
})
```

### TypeScript imports with arbitrary extensions

*Source: `3.21.0`.*

Nuxt Kit and Nitro now enable `allowArbitraryExtensions` in the generated TypeScript configuration, allowing imports of files with nonstandard extensions when matching declarations are available.

## Type declarations and editor tooling

### Auto-import types for shared code

*Source: `4.3.0`.*

Nuxt generates auto-import declarations for the `shared/` TypeScript context. In 4.3.1, names that resolve to different imports in the app and server are excluded from those declarations. Use an explicit import for such names in `shared/`.

### CLI type-checker selection

*Source: `4.5`.*

`nuxt typecheck` detects Golar when it is installed or a `golar.config.*` file exists. Select a checker explicitly with `nuxt typecheck --checker=golar` or `nuxt typecheck --checker=vue-tsc`. The CLI can also offer to install missing `vue-tsc` and `typescript` packages.

### Development server handler events

*Source: `2026-10-nuxt-release-notes`.*

In 4.6.1, the `nuxt` dev-server handler variant is typed and receives a `RequestEvent`. [Dev server handler documentation](https://github.com/nuxt/nuxt/commit/7c36a1352)

### Experimental TypeScript plugins

*Source: `4.2-announcement`.*

Set `experimental.typescriptPlugin` to `true` to have Nuxt install and configure `@dxup/nuxt` for component renames and editor navigation to dynamic imports, Nitro routes, runtime config, and auto-imports. In VS Code, run **TypeScript: Select TypeScript Version** and choose **Use Workspace Version**.

```ts
export default defineNuxtConfig({
  experimental: { typescriptPlugin: true },
})
```

### Fetch typing

*Source: `2026-10-nuxt-release-notes`.*

Nuxt 4.6.1 types the global `$fetch` with Nuxt's `TypedFetch`. Fetch calls with an explicit response type accept any `baseURL`.

### Nuxt end-to-end test configuration

*Source: `release-catalogs`.*

Keep `defineVitestProject` out of the configuration for Nuxt end-to-end tests. [Testing guide update](https://github.com/nuxt/nuxt/pull/35926)

### Vue type augmentation compatibility

*Source: `3.13.0`.*

Nuxt now augments `vue` directly. If a dependency still augments `@vue/runtime-core` and causes type errors with Vue Router, add this compatibility declaration at the project root.

```ts
// declarations.d.ts
import type {
  ComponentCustomOptions as VueComponentCustomOptions,
  ComponentCustomProperties as VueComponentCustomProperties,
} from 'vue'

declare module '@vue/runtime-core' {
  interface ComponentCustomOptions extends VueComponentCustomOptions {}
  interface ComponentCustomProperties extends VueComponentCustomProperties {}
}
```

## Development servers, watches, and file discovery

### Chrome DevTools workspace editing

*Source: `3.18.0`.*

During development, edits saved in a Chrome DevTools workspace can write back to the Nuxt project's source files.

*Source: `release-catalogs`.*

From 4.5.1 and 3.21.10, the Chrome DevTools workspace endpoint requires a loopback connection. Open the development app locally when using workspace edits to save source files.

### Default ignore patterns

*Source: `4.3.0`.*

Nuxt 4.3.1 adds `.direnv/` and `vendor/` to its default ignore patterns for file discovery.

### Development server host allowlist

*Source: `2026-11-nuxt-release-notes`.*

Webpack and Rspack dev servers reject unexpected `Host` headers in 4.6.4, matching Vite's behavior. Add custom hostnames or tunnel hostnames to `devServer.allowedHosts`. [Configuration change](https://github.com/nuxt/nuxt/commit/3e1c7964e)

```ts
export default defineNuxtConfig({
  devServer: { allowedHosts: ['preview.example.com'] },
})
```

### External component directories in development

*Source: `release-catalogs`.*

Nuxt 4.5.1 and 3.21.10 watch configured component directories outside the project during development.

### Hot reload for generated files and page metadata

*Source: `3.15.0`.*

Nuxt hot-reloads its virtual files, including generated routes and plugins, and updates to page metadata inside `definePageMeta`.

### Reloading local layer configuration

*Source: `4.5`.*

The dev server reloads when a local layer's `nuxt.config` changes.

### Server files in builder watches

*Source: `3.21.0`.*

In 3.21.1, changes under `server/` also fire the `builder:watch` hook during development.

### Shared Vite file watcher

*Source: `4.5`.*

Set `experimental.watcher: 'builder'` to reuse Vite's watcher for Nuxt. This is the default with `future.compatibilityVersion: 5`.

### Vite development request timeout

*Source: `3.19.0`.*

Set `vite.viteNode.requestTimeout` in milliseconds to give slow Vite Node requests more time during development.

```ts
export default defineNuxtConfig({
  vite: { viteNode: { requestTimeout: 120_000 } },
})
```

### Vite proxy rules in development

*Source: `3.20.0`.*

Nuxt 3.20.1 applies `vite.server.proxy` rules in Vite’s development middleware.

```ts
export default defineNuxtConfig({
  vite: {
    server: {
      proxy: { '/backend': 'http://localhost:8080' },
    },
  },
})
```

### Vite serving paths and layer assets

*Source: `2026-11-nuxt-release-notes`.*

The Vite server in 4.7.1 serves and renders requests relative to `app.baseURL`. When Nitro is disabled, Vite resolves public assets from layer directories.

### Vue declaration files in source scans

*Source: `3.20.0`.*

Nuxt 3.20.2 skips `.d.vue.ts` declaration files during source discovery.

### Workspace directory discovery

*Source: `2026-11-nuxt-release-notes`.*

If `workspaceDir` is unset, Nuxt 4.6.4 widens it beyond `rootDir` only to a declared workspace root or the nearest Git repository root. Set `workspaceDir` explicitly if your project needs a different directory.

### Workspace-relative Vite cache

*Source: `3.21.9`.*

Nuxt now resolves Vite's default cache directory from the workspace root.

### Wrangler directory discovery

*Source: `2026-10-nuxt-release-notes`.*

Nuxt 4.6.1 adds `.wrangler/` to its default ignore patterns.

## Diagnostics, profiling, and documentation tools

### Automatic source maps for Nitro errors

*Source: `3.16-announcement`.*

Nitro now applies source maps when rendering errors with default Node options.

### Build profiling

*Source: `4.4-announcement`.*

Run `nuxt build --profile` to record timings and memory changes for build phases, modules, and bundler plugins. It writes `.nuxt/perf-trace.json`, `.nuxt/perf-report.json`, and `nuxt-build.cpuprofile`. Use `--profile=verbose` to print timing breakdowns in the console.

### Configuration tracing in Nuxt DevTools

*Source: `3.16-announcement`.*

Nuxt DevTools v2 can inspect the resolved Nuxt configuration and show how individual modules changed it.

### Data fetching in route middleware

*Source: `3.13.0`.*

Nuxt now suppresses the development warning for data-fetching composables called in route middleware.

### Import protection diagnostics

*Source: `4.4.0`.*

When Nuxt blocks an import across a runtime boundary, the diagnostic shows the import chain, the offending source line, and suggestions for resolving the import.

### Nuxt framework documentation integrations

*Source: `release-catalogs`.*

The Nuxt framework docs expose an MCP server with tools for querying the documentation and publish an `llms.txt` index. [Nuxt MCP guide](https://nuxt.com/blog/building-nuxt-mcp)

### Nuxt hook timings in browser DevTools

*Source: `3.15.0`.*

In development, record a trace in the Performance panel of a Chromium-based browser to see Nuxt hook timings.

### Original Vue source locations in server stack traces

*Source: `3.13.0`.*

With `node --enable-source-maps`, server stack traces can resolve to the original Vue source files after the Nitro build.

### Raw documentation package

*Source: `3.17-announcement`.*

Install `@nuxt/docs` to access the Markdown and YAML source files used to build the documentation site.

### Request-scoped SSR logs

*Source: `3.11.0`.*

Development SSR logs associated with a request appear in the browser console. Set `features.devLogs` to `false` to disable forwarding or to `'silent'` to handle logs through the `dev:ssr-logs` hook in Nuxt or Nitro.

```ts
export default defineNuxtConfig({
  features: { devLogs: 'silent' },
})
```

### Selective debug categories

*Source: `3.16-announcement`.*

Pass a `debug` object to select categories from `templates`, `modules`, `watchers`, `hooks.client`, `hooks.server`, `nitro`, `router`, and `hydration`. Set `debug: true` to enable them all.

```ts
export default defineNuxtConfig({
  debug: { watchers: true, hooks: { server: true } },
})
```

### Server and development diagnostics

*Source: `3.10.0`.*

Calling `setInterval` on the server now throws. In development, Nuxt warns about data-fetching composable misuse, such as calls outside setup or a plugin, and warns when the Vue Router integration runs without `<NuxtPage />`.

### SSR tracing channels

*Source: `4.5`.*

Set top-level `tracingChannel: true` or `tracingChannel: { nuxt: true }` in `nuxt.config.ts` to publish diagnostics-channel traces for `nuxt.render`, `nuxt.island`, `nuxt.data`, and `nuxt.plugin`. Channel names and payloads may change.

### Stable diagnostic codes

*Source: `4.5`.*

Nuxt build and runtime diagnostics now carry searchable codes, such as `NUXT_E1001` for calling a composable outside a Nuxt context. Production builds strip the explanatory text and retain the code.

### Technical error overlay in development

*Source: `4.2-announcement`.*

During development, Nuxt displays a toggleable technical overlay with stack traces alongside your custom error page.

*Source: `4.3-announcement`.*

Drag the development error overlay to a corner, where it snaps to the screen edges, or minimize it to a pill button. Its position and minimized state persist across page reloads.

### Vite dependency prebundling diagnostics

*Source: `4.4-announcement`.*

When Vite discovers new dependencies during development and reloads the page, Nuxt prints a `nuxt.config.ts` snippet that opts them into prebundling. Startup warnings flag unresolvable entries.
