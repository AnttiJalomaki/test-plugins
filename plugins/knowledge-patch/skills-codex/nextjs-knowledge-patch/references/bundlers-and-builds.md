# Bundlers and Builds

## Bundler selection and compiler behavior

### Webpack deprecation and removal plan
Version boundary: Deprecated in 16.6.0-canary.25

Selecting webpack emits a deprecation warning. Next.js 17 will remove webpack support in early 2027, leaving Turbopack as the sole bundler, and Next.js 16 LTS is extended through late 2028.

Source: <https://github.com/vercel/next.js/releases>, <https://nextjs.org/blog>

### Experimental Rspack adapter
Version boundary: Added in 15.3.0

The Rspack team’s experimental `next-rspack` adapter gives Next.js apps an alternative bundler when they need near-exact Webpack API compatibility and cannot yet move to Turbopack.

Source: <https://nextjs.org/blog/next-15-3>

### Automatic Babel configuration in Turbopack
Version boundary: Changed in 16.0.0

Turbopack automatically enables Babel when it finds a Babel configuration file.

Source: <https://nextjs.org/blog/next-16>

### Web Worker origin
Version boundary: Changed in 16.2

Turbopack Web Workers now have the app’s origin, so relative `fetch()` requests and `importScripts()` calls can resolve from worker code, including in libraries that load WASM.

Source: <https://nextjs.org/blog/next-16-2-turbopack>

### Tree shaking for destructured dynamic imports
Version boundary: Added in 16.2

Turbopack can remove unused exports when you destructure a dynamic import, for example `const { cat } = await import('./lib')`.

Source: <https://nextjs.org/blog/next-16-2-turbopack>

### Experimental Rust React Compiler
Version boundary: Added in 16.3.0

Enable both the React Compiler and Turbopack's experimental native implementation in `next.config.ts`.

```ts
export default {
  reactCompiler: true,
  experimental: { turbopackRustReactCompiler: true },
}
```

Source: <https://nextjs.org/blog/next-16-3-turbopack>

### Server minification in Turbopack
Version boundary: Added in 16.4.0

Turbopack honors `experimental.serverMinification`. To disable minification for the server build, set `export default { experimental: { serverMinification: false } }`.

Source: <https://github.com/vercel/next.js/releases/tag/v16.4.0>

### Export mangling in Turbopack production builds
Version boundary: Changed in 16.4.0-canary.11

Turbopack mangles exported names by default in production builds.

Source: <https://github.com/vercel/next.js/releases>

### Turbopack root certificates on Linux
Version boundary: Changed in 16.6.0-canary.21

On Linux, Turbopack uses its bundled root certificates only when the system certificate store is empty.

Source: <https://github.com/vercel/next.js/releases>

## Turbopack filesystem caching and development updates

### Default Turbopack filesystem cache in development
Version boundary: Changed in 16.1.0

Turbopack’s filesystem cache is stable and enabled by default for `next dev`. It keeps compiler artifacts on disk across development server restarts.

Source: <https://nextjs.org/blog/next-16-1>

### Server Fast Refresh in Turbopack
Version boundary: Changed in 16.2

Turbopack enables Fast Refresh for server code by default during development. Proxy and Route Handlers still use the previous reload system.

Source: <https://nextjs.org/blog/next-16-2-turbopack>

### Turbopack development memory eviction
Version boundary: Changed in 16.3.0

Development memory eviction defaults to `'full'` and requires Turbopack's development filesystem cache. To disable eviction while diagnosing cache or development performance, use `export default { experimental: { turbopackMemoryEviction: false } }` in `next.config.ts`.

Source: <https://nextjs.org/blog/next-16-3-turbopack>

### Turbopack filesystem cache for builds
Version boundary: Added in 16.3.0

Opt into persistent caching for Turbopack's `next build` with `export default { experimental: { turbopackFileSystemCacheForBuild: true } }` in `next.config.ts`. CI can reuse the cache by carrying the generated `.next` directory between runs.

Source: <https://nextjs.org/blog/next-16-3-turbopack>

### Default Turbopack build filesystem caching
Version boundary: Changed in 16.3

Turbopack enables filesystem caching by default for `next build`.

Source: <https://nextjs.org/blog/next-16-3>

### Turbopack HMR for layout imports
Version boundary: Changed in 16.3.1

Turbopack hot module replacement now works for dynamic imports evaluated from layouts.

Source: <https://github.com/vercel/next.js/releases/tag/v16.3.1>

### Turbopack reload after missed startup CSS updates
Version boundary: Changed in 16.4.4

During development, Turbopack reloads the page if it misses a CSS update at startup.

Source: <https://github.com/vercel/next.js/releases/tag/v16.4.4>

## Module resolution and loaders

### Automatic server externalization of `htmlrewriter`
Version boundary: Changed in 15.4.0

Next.js treats `htmlrewriter` as a server external by default, so server builds leave the package outside the bundle.

Source: <https://nextjs.org/blog/next-15-4>

### Transitive `serverExternalPackages` in Turbopack
Version boundary: Changed in 16.1.0

Turbopack can now resolve a transitive dependency listed in `serverExternalPackages` and leave it unbundled. For example, if a library depends on `sqlite`, the app can leave `sqlite` transitive and list it directly in `next.config.ts`.

```ts
export default {
  serverExternalPackages: ['sqlite'],
}
```

Source: <https://nextjs.org/blog/next-16-1>

### Turbopack loaders on individual imports
Version boundary: Added in 16.2

Use import attributes `turbopackLoader`, `turbopackLoaderOptions` (a JSON string), `turbopackAs`, and `turbopackModuleType` for per-import loader configuration. Prefer `turbopack.rules` in `next.config.ts` when possible for portability.

```js
import value from './data.js' with {
  turbopackLoader: 'string-replace-loader',
  turbopackLoaderOptions: '{"search":"PLACEHOLDER","replace":"replaced value"}',
}
```

Source: <https://nextjs.org/blog/next-16-2-turbopack>

### Turbopack glob imports
Version boundary: Added in 16.3.0

Turbopack's Vite-compatible `import.meta.glob('./posts/*.mdx')` returns an object keyed by matched paths with async module loaders as values. Pass `{ eager: true }` as the second argument to import the matches immediately. This API requires Turbopack and is unavailable with `--webpack`.

Source: <https://nextjs.org/blog/next-16-3-turbopack>

### Turbopack module resolution
Version boundary: Added in 16.3.0

Turbopack recognizes the `module-sync` package export condition.

Source: <https://nextjs.org/blog/next-16-3-turbopack>

### Ignoring imports in Turbopack aliases
Version boundary: Added in 16.4.0

Turbopack accepts `false` as a `resolveAlias` value to ignore a module, as in `export default { turbopack: { resolveAlias: { 'optional-package': false } } }`.

Source: <https://github.com/vercel/next.js/releases/tag/v16.4.0>

### Text modules in Turbopack rules
Version boundary: Added in 16.4.0

Set `type: 'text'` on a rule to import matched files as text, for example `export default { turbopack: { rules: { '*.txt': { type: 'text', loaders: [] } } } }`.

Source: <https://github.com/vercel/next.js/releases/tag/v16.4.0>

### Project-rooted imports in Turbopack
Version boundary: Added in 16.4.0

Turbopack resolves imports that start with `/` from the project directory, as in `import config from '/src/config'`. Rooted patterns also work with `import.meta.glob('/src/posts/*.mdx')`.

Source: <https://github.com/vercel/next.js/releases/tag/v16.4.0>

### Webpack loader compatibility in Turbopack
Version boundary: Added in 16.4.0

Webpack loaders running in Turbopack can use `this.resolve`, `this.target`, and `this.mode`. They can read dependencies across filesystem roots, and Turbopack tracks their build dependency files and directories.

Source: <https://github.com/vercel/next.js/releases/tag/v16.4.0>

### Additional roots in Turbopack
Version boundary: Added in 16.4.0

Turbopack can use additional filesystem roots through its `additionalRoots` setting. Deployment adapters support additional roots, and `import.meta.url` works in modules within them.

Source: <https://github.com/vercel/next.js/releases/tag/v16.4.0>

### Queries and fragments in Turbopack imports
Version boundary: Changed in 16.6.0-canary.25

Turbopack preserves import queries and fragments during directory resolution and when resolving through a package's `main` or `exports` fields.

Source: <https://github.com/vercel/next.js/releases>

### Loader emission of asset references
Version boundary: Added in 16.6.0-canary.24

Webpack loaders running in Turbopack can call `this.emitFile()` with sources that reference output assets.

Source: <https://github.com/vercel/next.js/releases>

## Build adapters and deployment

### Alpha build adapters
Version boundary: Added in 16.0.0

A build adapter can modify Next.js configuration or process build output. Load an adapter with the alpha `experimental.adapterPath` option.

```js
// next.config.js
module.exports = {
  experimental: { adapterPath: require.resolve('./my-adapter.js') },
}
```

Source: <https://nextjs.org/blog/next-16>

### Build adapter stability
Version boundary: Changed in 16.2.0

The `adapterPath` build adapter API is now stable.

Source: <https://nextjs.org/blog/next-16-2>

### Immutable static asset reuse
Version boundary: Added in 16.3

Reuse of immutable static assets across deployments is opt-in.

Source: <https://nextjs.org/blog/next-16-3>

### Pages Router styles in adapter builds
Version boundary: Changed in 16.3.1

Adapter builds again include `styled-jsx` styles when server-rendering Pages Router pages.

Source: <https://github.com/vercel/next.js/releases/tag/v16.3.1>

### Server file tracing for standalone adapter builds
Version boundary: Changed in 16.3.5

Next.js emits whole-app server file traces when a build uses both `output: 'standalone'` and a build adapter.

Source: <https://github.com/vercel/next.js/releases/tag/v16.3.5>

### Explicit build IDs
Version boundary: Changed in 16.4.0

Next.js honors an explicitly configured `generateBuildId` even when a `deploymentId` is set.

Source: <https://github.com/vercel/next.js/releases/tag/v16.4.0>

### Route collapsing in deployment adapters
Version boundary: Changed in 16.4.0-canary.17

Next.js enables route collapsing by default for deployment adapters.

Source: <https://github.com/vercel/next.js/releases>

## Build and static export output

### Concurrent development and builds
Version boundary: Changed in 16.0.0

Separate output directories let `next dev` and `next build` run concurrently in the same project. Lockfiles prevent multiple instances of the same command from running in that project.

Source: <https://nextjs.org/blog/next-16>

### Immutable assets in static exports
Version boundary: Added in 16.4.0

Immutable static assets are supported when the app is built with `output: 'export'`.

Source: <https://github.com/vercel/next.js/releases/tag/v16.4.0>

### Static export directories
Version boundary: Changed in 16.4.0

Static exports preserve the configured output directories.

Source: <https://github.com/vercel/next.js/releases/tag/v16.4.0>

### Build output and static serving roots
Version boundary: Changed in 16.6.0-canary.21

Next.js rejects a `distDir` that overlaps a served static root.

Source: <https://github.com/vercel/next.js/releases>

## Subresource Integrity

### Subresource Integrity in Turbopack
Version boundary: Added in 16.2

Set `experimental.sri.algorithm` to generate JavaScript integrity hashes at build time with Turbopack, allowing browsers to verify scripts for a hash-based Content Security Policy.

```js
// next.config.js
module.exports = { experimental: { sri: { algorithm: 'sha256' } } }
```

Source: <https://nextjs.org/blog/next-16-2-turbopack>
