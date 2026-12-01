# Packaging and runtime

## Distribution and runtime targets

### ESM-only distribution

(6.0.0)

The package ships `maplibre-gl.mjs` as an ES module and drops the `maplibre-gl.js` and `maplibre-gl-csp.js` UMD bundles. Use named or namespace imports and load direct browser imports from a `<script type="module">`.

```js
import * as maplibregl from 'maplibre-gl';
```

### Unminified production build removed

(5.0.0)

Update package or CDN imports of the unminified production bundle to use the standard production entry point (`dist/maplibre-gl.js`).

### Major-version pins for CDN imports

(5-to-v6-migration)

Use an explicit major version in direct CDN imports, such as `maplibre-gl@^6.0.0/dist/maplibre-gl.mjs`. An unversioned v5 script URL or one using `@latest` can return a 404 and leave the map blank once the CDN resolves the URL to v6.

### ES2022 target

(6.0.0)

The build targets ES2022. If you support older runtimes or tooling, transpile the dependency or update the affected tooling.

### JavaScript compatibility

(5.20.0)

Version 5.21.0 adds ES2020 compatibility and removes compatibility code for IE11 and pre-2016 browsers.

### Version access in the 2.x series

(changelog-part-002)

Version 2.0.0 removes the public `version` export. Version 2.3.0 restores access through the named `version` import and `map.version`.

### Removed utility functions

(changelog-part-003)

In 0.27.0, replace calls to `util.inherit`, `util.extendAll`, `util.debounce`, `util.coalesce`, `util.startsWith`, and `util.supportsGeolocation` with application or platform equivalents. The remaining `util` namespace is deprecated in that release.

## Workers and content security

### Worker URL setup for bundlers

(migration-v5-v6)

In a bundled app, call `setWorkerUrl()` once before creating maps. Point it to the emitted or self-hosted `maplibre-gl-worker.mjs` file.

```js
import {setWorkerUrl} from 'maplibre-gl';

setWorkerUrl('/assets/maplibre-gl-worker.mjs');
```

### Module workers and CSP

(6.0.0)

The ESM bundle loads its module worker automatically for CDN usage and preserves module semantics for cross-origin loading. With a direct worker URL, allow that URL in `worker-src` and drop the old `blob:` allowance required by the UMD bundle.

### CSP for cross-origin CDN workers

(migration-v5-v6)

When the browser imports MapLibre from a CDN on another origin, the worker starts from a same-origin Blob URL. Allow `blob:` in the page's `worker-src` directive for that setup.

```text
worker-src 'self' blob:;
```

### CSP for map images

(5-to-v6-migration)

Keep `data:` and `blob:` in `img-src` when migrating your CSP, including when you self-host the worker.

```text
img-src data: blob: 'self';
```

### Self-hosted module layouts

(changelog-part-001)

The v6 main and worker modules share a build chunk. When self-hosting the published modules, deploy the shared chunk alongside them and preserve the relative import paths.

(2026-10-maplibre-gl-release-notes)

In 6.13.0, the worker bundle is self-contained and its default URL includes a versioned `v` query parameter. Remove `maplibre-gl-shared.mjs` and `maplibre-gl-shared-dev.mjs` from deployment copy steps when upgrading to 6.13.0 or later. Both files are empty and deprecated, with removal planned for the next major version.

### Custom worker source migration

(changelog-part-001)

In v4, custom `Source` and `WorkerSource` implementations return promises from asynchronous methods. Register custom source types with the package-level `addSourceType()` and load their worker-side scripts with `importScriptInWorkers()`.

### Requests from imported worker scripts

(5.20.0)

Imported worker scripts can call `makeRequest` from the worker in 5.23.0.

### Custom worker messages

(6.0.0)

A worker actor no longer throws an error when it receives a message type that has no registered handler.

### Undefined properties in worker payloads

(6.0.0)

Worker serialization omits object properties whose value is `undefined`.

### Aborted worker requests

(6.0.0-update-2)

Aborting a pending `Actor.sendAsync()` request rejects its promise with an `AbortError`. Handle that rejection as cancellation in custom worker request code.

### Worker count option

(changelog-part-003)

In 0.20.0, `workerCount` becomes a map constructor option. Version 0.27.0 lowers the default worker count.

## WebGL and map startup

### Context options and startup failures

(5.0.0)

Move `antialias`, `preserveDrawingBuffer`, and `failIfMajorPerformanceCaveat` into `MapOptions.canvasContextAttributes`. Map creation tries WebGL 2 and falls back to WebGL 1 by default. Set `contextType` in the same object to require a specific version.

```js
const map = new maplibregl.Map({
    container: 'map',
    style,
    canvasContextAttributes: {antialias: true, contextType: 'webgl2'}
});
```

(6.0.0)

Map creation requires WebGL 2. Listen for WebGL initialization failures with `map.on('error', handler)`.

(6.7.0)

If WebGL 2 context creation fails, the `Map` constructor throws `GPUInitializationError` synchronously. Wrap the constructor call in `try`/`catch` to handle the startup failure.

### Browser support in 3.0.0

(changelog-part-002)

Version 3.0.0 requires WebGL 2 and drops its public re-export of the browser support helper. Import `mapbox-gl-supported` directly if existing code uses that helper.

### Map startup from local files and sandboxed iframes

(2026-11-maplibre-gl-release-notes)

Version 6.17.0 fixes map startup failures on `file:` pages and in sandboxed iframes.

## Controlling render time

### Deterministic render time

(changelog-part-001)

In 5.10.0, call `setNow(time)` to freeze render time at a caller-selected value and `restoreNow()` to resume the live clock. Use `isTimeFrozen()` to check the clock mode and, from 5.11.0, `now()` to read the current value.
