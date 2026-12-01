# Build and Deployment

## Bundler configuration and optimizer behavior

### Vite 8 and Rolldown chunk groups (v2 beta.40)

Qwik requires Vite 8 and Rolldown. Migrate custom `output.manualChunks` rules to `output.codeSplitting.groups`. The plugin uses Rolldown’s `codeSplitting.includeDependenciesRecursively` setting for its chunking behavior.

### Vite 7 (v1.16)

Qwik updates its Vite integration to Vite 7.

### Plugin transform ordering (v1.8)

Qwik splits code during the transform phase and lets Rollup group the resulting QRL segments. Other Vite or Rollup plugins, such as CSS-in-JS plugins, can transform source code before Qwik runs.

### Import attributes (v1.8)

The optimizer accepts `import ... with` syntax, such as `import data from './data.json' with { type: 'json' }`.

### Library files and `fileFilter` (v1.8)

`qwikVite()` always processes `.qwik.js`, `.qwik.mjs`, and `.qwik.cjs` files, even when a custom `fileFilter` excludes them. This lets the optimizer process QRLs shipped by libraries.

### Vite lint default (v1.13)

The Qwik Vite plugin defaults `lint` to `false`. To run linting through the plugin, set `qwikVite({ lint: true })`.

## Asset locations and output directories

### Built asset paths (v2 beta.38)

Set the bundler’s `output.assetFileNames` to relocate built assets. Qwik’s handling of Vite’s `build.assetsDir` was removed.

### Built asset filenames (v1.8)

Builds emit assets under `assets/hash-name.ext` by default. Use that directory when configuring static asset hosting.

### Output directories and the public base URL (v2 beta.6–12)

The Vite `base` setting leaves the default client output at `dist/`. Set Vite’s `build.outDir` or `qwikVite({ client: { outDir: 'dist/client' }, ssr: { outDir: 'dist/server' } })` to move it. Server chunks are emitted under their own `build/` subdirectory.

## Manifests and client build freshness

### Client build manifest (v2 beta.12 and beta.35–36)

Import `getClientManifest` from `@qwik.dev/core` to read the client manifest, replacing imports from `@qwik-client-manifest`. When an SSR build needs a nonstandard manifest location, set it with `qwikVite({ ssr: { manifestInputPath: 'dist/client/q-manifest.json' } })`.

### Build manifests and assets (v1.14–1.15)

The server has built-in client manifest support from v1.14, so you can drop manual `manifest` plumbing from the SSR entry. In v1.15, `q-manifest.json` lists generated assets and the preload bundle graph is emitted as a build asset.

### Checking client build freshness (v1.16.1)

Run `qwik check-client` to verify that the client bundle is up to date.

## Build environments, dependencies, and development updates

### Multi-environment Vite builds (v2 beta.28)

Use `vite build --app` to build multiple Vite environments together. Router adapters with a separate Vite configuration still need their own `build.server` run.

### SSR dependency bundling (v2 beta.9–33)

When the Vite plugin reports a Qwik library as external, add it to `ssr.noExternal`, for example `ssr: { noExternal: ['my-qwik-library'] }`. The plugin checks this during build. Its dependency auto-detection reads `package.json` files upward from the Vite root, including workspace-root dependencies in a monorepo.

### Server-only modules (v2 beta.37)

The client build rejects server-only modules. Keep imports of those modules in server code.

### Client-only setup (v2 beta.10)

Run `qwik add csr` to configure a client-only Qwik app.

### State-preserving HMR (v2 beta.28)

Vite dev updates can preserve component state, so development SSR sends component state for HMR. Use `qwikVite({ devTools: { hmr: false } })` for full-page reloads.

## SSR delivery and request context

### Inline loader option (v1.15–1.17)

SSR loads the Qwik loader as a separate bundle by default starting in v1.15. From v1.17, pass `qwikLoader: 'inline'` to `renderToStream` to embed it in the document.

### SSR nonces with strict CSP (v1.16)

SSR applies the nonce in the additional places needed to support a Content Security Policy that uses `strict-dynamic`.

### Locale context across awaits (v2 beta.12)

`withLocale()` retains the request’s locale across asynchronous work on servers with `AsyncLocalStorage`.

## Module preloads and service worker retirement

### Module preloading and service worker retirement (v1.14–1.16)

Qwik preloads bundles with `modulepreload`. Keep an existing `<ServiceWorkerRegister />` or `<PrefetchServiceWorker />` in the app so it unregisters the legacy worker and, from v1.16, removes the associated caches. Serve content-hashed files under `build/` and `assets/` with `Cache-Control: public, max-age=31536000, immutable` and adapt the cache rule if you customize filenames.

### Custom service workers (v1.14–1.16.1)

From v1.16.1, Qwik City preserves a service worker with custom logic. To retire a prefetch-only worker, remove the `service-worker.ts` files and keep `<ServiceWorkerRegister />` mounted while returning users still need the old worker removed. To scaffold a worker for offline support or custom caching, run `npm run qwik add service-worker`.

### Removed service worker export (v2 beta.41)

Remove imports from `@qwik.dev/router/service-worker`. `setupServiceWorker` has no effect in v2.

### Removed SSR preload options (v2 beta.33)

Remove `preloads.ssrPreloadProbability`, `preloads.preloadProbability`, `preloads.debug`, and the legacy service worker `prefetchStrategy` from `renderToStream` options.

### Idle preload limits (v1.14–1.16)

Set `preload: { maxIdlePreloads: 5 }` in the v1 SSR render options to limit simultaneous idle preload links. The limit is constant in v1.16.1, which deprecates the preload probability threshold.

### Module preload fetch priority (v1.10)

The SSR prefetch strategy accepts `linkFetchPriority` to control the fetch priority of the `modulepreload` links it emits.

### Preload debug logging (v1.14)

Enable preload diagnostics in the SSR entry with `preload.debug`.

```tsx
return renderToStream(<Root />, {
  ...opts,
  preload: { ...opts.preload, debug: true },
});
```

## Static generation and server fallback

### Programmatic static generation (v2 beta.29–38)

Beta.29 adds `server/run-ssg.js` to rerun prerendering. Starting in beta.38, switch custom SSG builds from Vite’s `build()` to `createBuilder().buildApp()` to run the dedicated SSG environment.

### Static generation and caught errors (v2 beta.43)

Static generation marks a route as failed when `<ErrorBoundary>` catches during prerendering, even if the boundary renders a fallback.

### Prerendered URLs and trailing slashes (v2 beta.43)

Prerendered routes redirect requests to the configured trailing-slash form. This applies both when the URL is missing a required slash and when it includes an unwanted one.

### Prerendered routes in the server build (v2 beta.38)

Production SSR omits routes that are fully prerendered and require no server code. If a prerendered route has no static file for a loader request, that request falls through to SSR.
