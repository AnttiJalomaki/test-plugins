# Runtime and Migration

Load the sections relevant to the task. Source-batch labels identify the origin of each item; release-specific statements retain their stated scope.

## Distribution, imports, and JavaScript targets

### ESM-only distribution

*Source batch: `6.0.0`.*

The package ships `maplibre-gl.mjs` as an ES module and drops the `maplibre-gl.js` and `maplibre-gl-csp.js` UMD bundles. Use named or namespace imports and load direct browser imports from a `<script type="module">`.

```js
import * as maplibregl from 'maplibre-gl';
```

### Major-version pins for CDN imports

*Source batch: `5-to-v6-migration`.*

Use an explicit major version in direct CDN imports, such as `maplibre-gl@^6.0.0/dist/maplibre-gl.mjs`. An unversioned v5 script URL or one using `@latest` can return a 404 and leave the map blank once the CDN resolves the URL to v6.

### Unminified production build removed

*Source batch: `5.0.0`.*

Update package or CDN imports of the unminified production bundle to use the standard production entry point (`dist/maplibre-gl.js`).

### ES2022 target

*Source batch: `6.0.0`.*

The build targets ES2022. If you support older runtimes or tooling, transpile the dependency or update the affected tooling.

### JavaScript compatibility

*Source batch: `5.20.0`.*

Version 5.21.0 adds ES2020 compatibility and removes compatibility code for IE11 and pre-2016 browsers.

### Version access in the 2.x series

*Source batch: `changelog-part-002`.*

Version 2.0.0 removes the public `version` export. Version 2.3.0 restores access through the named `version` import and `map.version`.

## WebGL context creation and startup errors

### WebGL context options

*Source batch: `5.0.0`.*

Move `antialias`, `preserveDrawingBuffer`, and `failIfMajorPerformanceCaveat` into `MapOptions.canvasContextAttributes`. Map creation tries WebGL 2 and falls back to WebGL 1 by default. Set `contextType` in the same object to require a specific version.

```js
const map = new maplibregl.Map({
    container: 'map',
    style,
    canvasContextAttributes: {antialias: true, contextType: 'webgl2'}
});
```

### WebGL 2 requirement

*Source batch: `6.0.0`.*

Map creation requires WebGL 2. Listen for WebGL initialization failures with `map.on('error', handler)`.

### WebGL initialization errors

*Source batch: `6.7.0`.*

If WebGL 2 context creation fails, the `Map` constructor throws `GPUInitializationError` synchronously. Wrap the constructor call in `try`/`catch` to handle the startup failure.

### Browser support in 3.0.0

*Source batch: `changelog-part-002`.*

Version 3.0.0 requires WebGL 2 and drops its public re-export of the browser support helper. Import `mapbox-gl-supported` directly if existing code uses that helper.

## Worker deployment and content security policy

### Worker URL setup for bundlers

*Source batch: `migration-v5-v6`.*

In a bundled app, call `setWorkerUrl()` once before creating maps. Point it to the emitted or self-hosted `maplibre-gl-worker.mjs` file.

```js
import {setWorkerUrl} from 'maplibre-gl';

setWorkerUrl('/assets/maplibre-gl-worker.mjs');
```

### Module workers and CSP

*Source batch: `6.0.0`.*

The ESM bundle loads its module worker automatically for CDN usage and preserves module semantics for cross-origin loading. With a direct worker URL, allow that URL in `worker-src` and drop the old `blob:` allowance required by the UMD bundle.

### CSP for cross-origin CDN workers

*Source batch: `migration-v5-v6`.*

When the browser imports MapLibre from a CDN on another origin, the worker starts from a same-origin Blob URL. Allow `blob:` in the page's `worker-src` directive for that setup.

```text
worker-src 'self' blob:;
```

### CSP for map images

*Source batch: `5-to-v6-migration`.*

Keep `data:` and `blob:` in `img-src` when migrating your CSP, including when you self-host the worker.

```text
img-src data: blob: 'self';
```

### Shared module for the main bundle and worker

*Source batch: `changelog-part-001`.*

The v6 main and worker modules share a build chunk. When self-hosting the published modules, deploy the shared chunk alongside them and preserve the relative import paths.

### Self-hosted worker bundles

*Source batch: `2026-10-maplibre-gl-release-notes`.*

In 6.13.0, the worker bundle is self-contained and its default URL includes a versioned `v` query parameter. Remove `maplibre-gl-shared.mjs` and `maplibre-gl-shared-dev.mjs` from deployment copy steps when upgrading to 6.13.0 or later. Both files are empty and deprecated, with removal planned for the next major version.

## Custom workers, messages, and cancellation

### Custom worker source migration

*Source batch: `changelog-part-001`.*

In v4, custom `Source` and `WorkerSource` implementations return promises from asynchronous methods. Register custom source types with the package-level `addSourceType()` and load their worker-side scripts with `importScriptInWorkers()`.

### Requests from imported worker scripts

*Source batch: `5.20.0`.*

Imported worker scripts can call `makeRequest` from the worker in 5.23.0.

### Custom worker messages

*Source batch: `6.0.0`.*

A worker actor no longer throws an error when it receives a message type that has no registered handler.

### Undefined properties in worker payloads

*Source batch: `6.0.0`.*

Worker serialization omits object properties whose value is `undefined`.

### Aborted worker requests

*Source batch: `6.0.0-update-2`.*

Aborting a pending `Actor.sendAsync()` request rejects its promise with an `AbortError`. Handle that rejection as cancellation in custom worker request code.

### Worker count option

*Source batch: `changelog-part-003`.*

In 0.20.0, `workerCount` becomes a map constructor option. Version 0.27.0 lowers the default worker count.

## Map containers, resizing, and canvas limits

### Map containers from another window

*Source batch: `changelog-part-001`.*

Starting in 5.17.0, pass a container element from a popup window or a same-origin iframe directly to the `Map` constructor.

### Resizing with the map container

*Source batch: `changelog-part-002`.*

In 3.0.0, the map automatically resizes when its container changes size. For these `resize` events, `originalEvent` carries `ResizeObserverEntry` data. Creating the observer alone does not emit an initial `resize`.

### Map canvas size limit

*Source batch: `changelog-part-001`.*

Starting in 3.2.0, set `maxCanvasSize: [width, height]` in the map constructor to cap the canvas dimensions. The default is `[4096, 4096]` and the map can lower the cap when it reaches the device's GL limits.

### Map pixel ratio

*Source batch: `changelog-part-002`.*

Starting in 2.1.0, set `pixelRatio` in the map constructor to override the device pixel ratio. Change it on an existing map with `map.setPixelRatio(1)`.

### Map startup from local files and sandboxed iframes

*Source batch: `2026-11-maplibre-gl-release-notes`.*

Version 6.17.0 fixes map startup failures on `file:` pages and in sandboxed iframes.

### Symbol rendering on iOS 15

*Source batch: `2026-11-maplibre-gl-release-notes`.*

Version 6.17.0 restores symbol-layer text and icons on iOS 15.

## HTML sanitization and Trusted Types

### Trusted Types policy

*Source batch: `2026-11-maplibre-gl-release-notes`.*

In 6.19.0, use `setTrustedTypesPolicy` to configure the library's policy on pages that enforce Trusted Types.

### Consecutive unsafe HTML attributes

*Source batch: `6.1.0-6.4.1`.*

`DOM.sanitize` now removes each unsafe attribute when several appear consecutively on the same element. Inline event handlers that previously survived in this case are stripped.

### Allowed attribution HTML

*Source batch: `2026-09-maplibre-gl-release-notes`.*

From 6.11.1, attribution sanitization preserves only allowed HTML tags and attributes, so custom attribution markup can be stripped even if it rendered in earlier versions.

### Attribution sanitization in 5.x

*Source batch: `2026-11-maplibre-gl-release-notes`.*

Version 5.24.1 brings attribution HTML allowlisting to the 5.x series and sanitizes each attribution separately before joining them. An unclosed disallowed tag in one attribution no longer erases the other credits.

## Legacy types, classes, utilities, and accessors

### TypeScript style types in 2.0.0

*Source batch: `changelog-part-002`.*

Use `StyleSpecification`, `LayerSpecification`, and `SourceSpecification` where code used `Style`, `AnyLayer`, and `AnySourceData`. Source configuration types use the `*SourceSpecification` names. For layer properties, use indexed types such as `SymbolLayerSpecification['layout']` or `FillLayerSpecification['paint']`.

### Legacy CSS selectors

*Source batch: `changelog-part-002`.*

Version 3.0.0 removes the deprecated `mapboxgl-` classes. Update custom stylesheets and DOM selectors to use the `maplibregl-` prefix.

### Control class migration

*Source batch: `changelog-part-003`.*

Version 0.26.0 adds the `Control` suffix to built-in control class names, such as `NavigationControl` in place of `Navigation`. In 0.27.0, the base `Control` class is removed, so custom controls passed to `map.addControl()` must implement the control interface directly.

### Removed utility functions

*Source batch: `changelog-part-003`.*

In 0.27.0, replace calls to `util.inherit`, `util.extendAll`, `util.debounce`, `util.coalesce`, `util.startsWith`, and `util.supportsGeolocation` with application or platform equivalents. The remaining `util` namespace is deprecated in that release.

### Debug property names

*Source batch: `changelog-part-003`.*

In 0.16.0, replace `map.debug` with `map.showTileBoundaries` and `map.collisionDebug` with `map.showCollisionBoxes`.

### Canvas and container accessors

*Source batch: `changelog-part-003`.*

In 0.7.0, replace direct reads of `map.canvas` and `map.container` with `map.getCanvas()` and `map.getContainer()`.

### Style specification migration

*Source batch: `changelog-part-003`.*

Releases 0.3.0, 0.4.0, 0.6.0, and 0.10.0 expect style versions 5, 6, 7, and 8 respectively. Use `gl-style-migrate` to upgrade styles for the target release.

## Controlling render time

### Deterministic render time

*Source batch: `changelog-part-001`.*

In 5.10.0, call `setNow(time)` to freeze render time at a caller-selected value and `restoreNow()` to resume the live clock. Use `isTimeFrozen()` to check the clock mode and, from 5.11.0, `now()` to read the current value.
