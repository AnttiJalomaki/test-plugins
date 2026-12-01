# Development Server, Globs, and Assets

## Filesystem access, origins, and allowed hosts

### Extended dev server filesystem checks

Source: `2026-11-vite-release-notes`.

Set `server.fs.strict` to `'extended'` to register additional safe module references, including references in HTML. Vite tracks safe module paths per environment, and plugins can register safe modules through `environment.addSafeModule`.

```js
export default { server: { fs: { strict: 'extended' } } }
```

### Dev server filesystem checks

Source: `7.1.0`.

Starting in 7.1.5, HTML files are subject to `server.fs.strict`. Starting in 7.1.11, `server.fs.deny` also applies to matching paths with a trailing slash.

### Expanded dev server file denylist

Source: `8.1`.

The default `server.fs.deny` list blocks more common files from being served by the dev server.

### Build inputs in the dev server file allowlist

Source: `8.1.5-8.2.1`.

Starting in 8.2.0, Vite adds configured build inputs to the dev server's `server.fs.allow` list.

### Default CORS origins

Source: `6.1.0`.

Import `defaultAllowedOrigins` from `vite` to keep Vite's default local origins when adding an origin to the dev server's CORS allowlist.

```ts
import { defaultAllowedOrigins } from 'vite'

export default {
  server: {
    cors: { origin: [defaultAllowedOrigins, 'https://app.example.com'] },
  },
}
```

### Additional allowed hosts from the environment

Source: `github-changelog-part-001`.

Starting in 8.1.0-beta.0, `__VITE_ADDITIONAL_SERVER_ALLOWED_HOSTS` can add multiple hostnames to the dev server's allowlist.

## HTTP, proxying, and WebSockets

### HTTP/2 startup and proxy support

Source: `6.0.1`.

An HTTPS dev server can start in HTTP/2 mode when `server.proxy` is left unset. The default empty proxy configuration no longer blocks HTTP/2 startup.

Source: `github-changelog-part-001`.

Starting in 7.2.0-beta.0, an HTTPS dev server can use HTTP/2 with `server.proxy` configured.

### Asynchronous proxy bypass

Source: `6.1.0`.

A `server.proxy` rule can use an async `bypass(req, res)` callback. If the callback sends the response itself, Vite ends proxy handling without passing the request to the next middleware.

### Dev-server WebSocket configuration

Source: `github-changelog-part-001`.

Starting in 8.1.0-beta.0, configure the dev-server WebSocket under `server.ws`. For example, move `server.hmr.clientPort` to `server.ws.clientPort`.

## Ports, network URLs, and browser opening

### Automatically assigned dev server ports

Source: `8.1.5-8.2.1`.

Starting in 8.2.1, set `server.port` to `0` to let the OS choose a free port.

```sh
vite --port 0
```

### Network URLs for an explicit host

Source: `8.1.5-8.2.1`.

Starting in 8.2.0, the dev server resolves the network interface name when reporting network URLs for an explicitly configured host.

### Host URL used for browser opening

Source: `6.2.0`.

Vite uses the dev server's host URL when opening the browser through `--open` or `server.open`.

### Host URL used for preview browser opening

Source: `6.3.0`.

`vite preview --open` opens the URL matching the configured host. As of 6.3.2, it opens the first available URL if none match the host.

### Dev server URLs in listening callbacks

Source: `7.1.0`.

Vite populates `server.resolvedUrls` before calling other server listening callbacks, so integrations can read the URLs in a `listening` listener.

## Debugging, Devtools, profiling, and shortcuts

### Integrated Devtools and package compatibility

Source: `8`.

Use the `devtools` configuration option to enable Vite Devtools for debugging and analysis through the dev server.

Source: `8.0.1`.

The integrated Devtools require `@vitejs/devtools` 0.1 or later. Upgrade the package if your project uses an older version.

Source: `github-changelog-part-001`.

Vite 8.2.2 accepts `@vitejs/devtools` 0.5.0 in its peer dependency range.

### Browser console forwarding

Source: `8`.

Set `server.forwardConsole` to `true` to see browser console logs and errors in the dev server terminal. Vite also enables forwarding automatically when it detects a coding agent.

```ts
export default {
  server: { forwardConsole: true },
}
```

### Startup mode and environment debugging

Source: `6.2.0`.

The dev server reports its active mode at startup. Run `vite --debug` to include environment-loading diagnostics.

### Named CPU profiles

Source: `github-changelog-part-001`.

In 8.3.0-beta.0, pass a name after `--profile` to name the CPU profile, for example `vite --profile startup`.

### First CPU profile filename

Source: `2026-11-vite-release-notes`.

Vite omits the `-0` suffix from the first CPU profile filename. Update scripts that look for the first profile by its previous filename.

### Dev server CLI shortcuts

Source: `7.2.0`.

Starting in 7.2.3, multiple calls to `bindCLIShortcuts` merge their shortcuts, and 7.2.5 rebinds them after a dev server restart. Vite 7.2.7 fixes support for plugin-registered shortcuts.

### Config incompatibility locations

Source: `8.1.5-8.2.1`.

Starting in 8.2.0, config incompatibility diagnostics include a column number alongside the line number.

### CSP nonce on the error overlay

Source: `7.1.0`.

Starting in 7.1.7, the dev error overlay uses the configured Content Security Policy nonce.

## Experimental bundled development

### Experimental bundled dev mode

Source: `8.1`.

Enable browser-side bundling during development with `vite --experimental-bundle` or `experimental.bundledDev: true`. Third-party plugins may require changes to work in this mode.

```js
export default {
  experimental: { bundledDev: true },
}
```

### Bundled development for SSR

Source: `2026-11-vite-release-notes`.

Experimental bundled development now supports SSR environments when `experimental.bundledDev` is enabled.

### Rolldown watcher options

Source: `github-changelog-part-001`.

In 8.3.0-beta.0, bundled development accepts Rolldown watcher options through `server.watch`.

### Worker hot updates in bundled dev

Source: `8.1.5-8.2.1`.

Starting in 8.2.0, bundled dev supports updates to worker files that are accepted through HMR.

### Page reloads in bundled dev

Source: `8.1.5-8.2.1`.

Starting in 8.2.0, bundled dev issues a single page reload after a rebuild completes.

### Bundled dev build errors in the terminal

Source: `8.1.5-8.2.1`.

Starting in 8.2.0, bundled dev prints build errors to the terminal when an HMR update fails.

### Circular imports in bundled HMR

Source: `github-changelog-part-001`.

In 8.2.2, bundled development propagates hot updates through circular imports that previously caused a page reload.

## Hot updates and stylesheet retries

### HMR dependency resolution

Source: `github-changelog-part-001`.

Vite 8 removes the fallback for resolving dependencies passed to `import.meta.hot.accept()`. Use the same specifier in the import and the accept call, such as `import './dep.js'` with `import.meta.hot.accept('./dep.js', callback)`.

### HMR prune callbacks

Source: `7.1.0`.

Starting in 7.1.7, Vite waits for `import.meta.hot.prune` callbacks to finish before processing other hot updates. Pruning also covers imports removed by modules without their own HMR handling.

### HMR event type hints

Source: `6.3.0`.

TypeScript offers HMR event hints when registering listeners with `import.meta.hot.on()`.

### Retrying CSS preloads

Source: `2026-11-vite-release-notes`.

If a CSS preload fails, retrying the import can retry the failed stylesheet request.

## Asset imports, URLs, and globs

### JPEG XL assets

Source: `6.1.0`.

Vite recognizes `.jxl` files as assets, so they can be imported without adding them to `assetsInclude`.

### Cursor assets

Source: `github-changelog-part-002`.

Vite 6 treats `.cur` files as assets, so `import cursorUrl from './pointer.cur'` works with the default asset configuration.

### Asset URL types with inlining disabled

Source: `github-changelog-part-001`.

Vite 6.2.1 adds a client type declaration for imports such as `import url from './logo.svg?url&no-inline'`. It also warns on `.json?inline` and `.json?no-inline` imports.

### Multiline asset URLs

Source: `7.1.0`.

Starting in 7.1.3, Vite recognizes asset URL expressions split across lines.

```js
const logoUrl = new URL(
  './logo.svg',
  import.meta.url,
)
```

### Case-insensitive glob matching

Source: `8.1`.

Pass `caseSensitive: false` to `import.meta.glob` to match filenames regardless of case, including during hot updates.

```js
const modules = import.meta.glob('./dir/module*.js', { caseSensitive: false })
```

## HTML asset attributes

### Asset sources in HTML elements and attributes

Source: `8.1`.

Use `html.additionalAssetSources` to tell Vite which additional HTML attributes contain asset URLs. The keys are element names, and each `srcAttributes` array lists the attributes to process on that element.

```js
export default {
  html: {
    additionalAssetSources: {
      'html-import': { srcAttributes: ['src'] },
      img: { srcAttributes: ['data-src-dark'] },
    },
  },
}
```

Source: `8.1.0`.

When configuring a single asset attribute for an element in `html.additionalAssetSources`, pass its name as a string to `srcAttributes`.

```js
export default {
  html: {
    additionalAssetSources: {
      'html-import': { srcAttributes: 'src' },
    },
  },
}
```

## Worker constructors and bundles

### Dynamic worker options and template literals

Source: `6.1.0`.

A worker constructor can use runtime values for options such as `name` while keeping the worker type statically detectable.

```ts
export function createWorker(name: string) {
  return new Worker(new URL('./worker.js', import.meta.url), {
    type: 'module',
    name,
  })
}
```

Source: `6.2.0`.

Template literals with substitutions now work in dynamic worker options, for example `` name: `worker-${id}` ``.

### Worker URL query parameters

Source: `github-changelog-part-001`.

Vite 8.3.0-beta.0 preserves the query string on worker URLs such as `new URL('./worker.js?mode=demo', import.meta.url)` passed to `new Worker()`.

### Worker build target and defines

Source: `github-changelog-part-001`.

Starting in 8.0.12, worker bundling honors `build.target` and applies configured `define` replacements during transformation.

### CommonJS JSON imports in workers

Source: `8.0.1`.

In worker bundles, `require('./data.json')` returns the parsed JSON value directly.

### Global `Worker` type

Source: `7.0.1`.

Vite's type declarations now provide a global `Worker` interface that TypeScript can use as a type for worker instances.

## Preview WebAssembly responses

### WebAssembly compression in preview

Source: `2026-11-vite-release-notes`.

`vite preview` supports serving compressed `.wasm` responses.
