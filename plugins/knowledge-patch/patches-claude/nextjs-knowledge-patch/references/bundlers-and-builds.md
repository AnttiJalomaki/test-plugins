# Bundlers and Builds

## Bundler configuration and production builds

### Stable Turbopack configuration (15.3.0)

Move Turbopack settings from `experimental.turbo` to the top-level `turbopack` key in `next.config.ts`. The old key remains supported through 15.x. This example assumes `@svgr/webpack` is installed.

```ts
export default {
  turbopack: {
    rules: {
      '*.svg': { loaders: ['@svgr/webpack'], as: '*.js' },
    },
  },
}
```

### Alpha Turbopack builds (15.3.0)

Version 15.3 adds an opt-in alpha for Turbopack production builds.

```sh
next build --turbopack
```

### Experimental Rspack adapter (15.3.0)

The community-maintained `next-rspack` adapter lets Next.js projects try Rspack while retaining near-compatible Webpack APIs. [Example project](https://github.com/vercel/next.js/tree/canary/examples/with-rspack)

### Route export validation in Turbopack builds (15.5.0)

Turbopack builds now type-check exports from pages, layouts, and Route Handlers. An invalid route option such as an unsupported `dynamic` value can fail `next build --turbopack`.

### Automatic Babel configuration in Turbopack (16.0.0)

Turbopack enables Babel automatically when it finds a Babel configuration file.

### Experimental Rust React Compiler (16.3.0)

Enable React Compiler and select the native Rust integration in Turbopack.

```ts
export default {
  reactCompiler: true,
  experimental: { turbopackRustReactCompiler: true },
}
```

### Server minification in Turbopack (2026-10-next-release-notes)

Set `experimental.serverMinification` to `false` to disable server minification in a Turbopack build.

### Build path exclusions (2026-10-next-release-notes)

For `next build --debug-build-paths`, prefix exclusions with `!` and include `src/` in patterns for files under that directory.

### Explicit build IDs (2026-10-next-release-notes)

An explicit `generateBuildId` determines the build ID even when `deploymentId` is configured.

## Filesystem caches and development behavior

### Default Turbopack filesystem cache for development (16.1.0)

The Turbopack filesystem cache is stable and enabled by default for `next dev`. Restarting the development server can reuse the on-disk cache.

### Turbopack build filesystem cache (16.3)

The Turbopack filesystem cache is now enabled by default for `next build`.

### Persistent Turbopack build cache (16.3.0)

Set `experimental.turbopackFileSystemCacheForBuild: true` for Turbopack production builds. Restore the generated `.next` directory between CI runs to reuse the cache.

### Turbopack development memory eviction (16.3)

Turbopack enables memory eviction by default during `next dev`. [Memory eviction configuration](https://nextjs.org/docs/app/api-reference/config/next-config-js/turbopackMemoryEviction)

### Development and build output locks (16.0.0)

`next dev` and `next build` use separate output directories and can run concurrently in the same project. A lock prevents multiple instances of the same command from running in that project.

### Server Fast Refresh in Turbopack (16.2-guide)

Turbopack now enables Server Fast Refresh by default in development, so unedited server modules can retain state across edits. Edits to Proxy and Route Handlers reload the affected import chain.

### Turbopack reload after missed startup CSS updates (2026-11-next-release-notes)

In 16.4.4, Turbopack reloads the page when it misses a CSS update during startup so the browser picks up the new styles. [16.4.4 release notes](https://github.com/vercel/next.js/releases/tag/v16.4.4)

## Imports, loaders, and package resolution

### Transitive `serverExternalPackages` in Turbopack (16.1.0)

Turbopack can externalize a package listed in `serverExternalPackages` even when it is installed only through another dependency. You can remove a direct dependency declaration added solely to make externalization work.

```ts
// next.config.ts
export default {
  serverExternalPackages: ['sqlite'],
}
```

### Automatic server externalization of `htmlrewriter` (15.4.0)

Next.js now leaves `htmlrewriter` out of the server bundle automatically, so you can omit it from `serverExternalPackages`.

### Per-import Turbopack loaders (16.2-guide)

Configure a loader for one import with `with` attributes. `turbopackLoaderOptions` takes a JSON string, and the attributes also support `turbopackAs` and `turbopackModuleType`.

```ts
import text from './data.txt' with {
  turbopackLoader: 'raw-loader',
  turbopackAs: '*.js',
}
```

### Webpack loader compatibility in Turbopack (2026-10-next-release-notes)

Webpack-compatible loaders running under Turbopack can call `this.resolve()` and read `this.target` and `this.mode`.

### Text modules in Turbopack rules (2026-10-next-release-notes)

Set `type: 'text'` in a Turbopack rule to import matching files as strings.

```ts
export default { turbopack: { rules: { '*.txt': { type: 'text' } } } }
```

### Ignoring imports in Turbopack aliases (2026-10-next-release-notes)

Set an entry under `turbopack.resolveAlias` to `false` to ignore matching module requests.

```ts
export default {
  turbopack: { resolveAlias: { 'optional-package': false } },
}
```

### Glob imports in Turbopack (16.3.0)

Turbopack’s Vite-compatible `import.meta.glob()` returns an object keyed by matching paths, with async module loaders by default. Pass `{ eager: true }` to import the matches immediately.

```ts
const posts = import.meta.glob('./posts/*.mdx', { eager: true })
```

### Project-rooted imports in Turbopack (2026-10-next-release-notes)

An import such as `/src/lib/config` resolves from the project directory. Turbopack also supports `/`-rooted and `../` patterns in `import.meta.glob()`.

### Tree shaking destructured dynamic imports (16.2-guide)

Turbopack now removes unused exports when you destructure the result of a dynamic import.

```ts
const { cat } = await import('./lib')
```

### Synchronous module export condition (16.3.0)

Turbopack now supports the `module-sync` condition in a package’s `exports` map.

### Web Worker origin in Turbopack (16.2-guide)

Turbopack workers now expose the app’s origin in `location.origin`, allowing relative `fetch()` and `importScripts()` calls to resolve on that origin.

### Additional roots in Turbopack (2026-10-next-release-notes)

Turbopack and deployment adapters support `additionalRoots` for files outside the primary project root. [Deployment adapter support](https://github.com/vercel/next.js/pull/99015)

## Adapters and exported output

### Stable build adapters (16.2.0)

Build adapters graduated from alpha to stable. [`adapterPath` configuration reference](https://nextjs.org/docs/app/api-reference/config/next-config-js/adapterPath)

### Alpha build adapter configuration (16.0.0)

Set `experimental.adapterPath` to the resolved path of a custom adapter that modifies build configuration or processes build output.

```js
// next.config.js
module.exports = {
  experimental: { adapterPath: require.resolve('./my-adapter.js') },
}
```

### Default route collapsing for build adapters (release-catalogs)

Build adapters receive collapsed route entries by default in `16.4.0-canary.17`. [Route collapsing](https://github.com/vercel/next.js/pull/98218)

### Server file tracing for standalone adapter builds (2026-09-next-release-notes)

Next.js 16.3.5 emits whole-app server file traces when `output: 'standalone'` is used with a build adapter. Adapters can use the traces to package the standalone server. [16.3.5 release notes](https://github.com/vercel/next.js/releases/tag/v16.3.5)

### Immutable assets across deployments (16.3)

Deployment adapters can opt in to reusing immutable static assets across deployments. [Immutable static assets for adapters](https://nextjs.org/docs/app/api-reference/adapters/immutable-static-assets)

### Immutable assets in static exports (2026-10-next-release-notes)

`output: 'export'` now supports immutable static assets.

### Static export directories (2026-10-next-release-notes)

Static export preserves the configured output directories.
