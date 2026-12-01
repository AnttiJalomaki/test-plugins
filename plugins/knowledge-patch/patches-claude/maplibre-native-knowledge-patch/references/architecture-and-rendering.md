# Architecture and rendering

## Native interfaces, build tooling, and release policy

### Core C++ namespace and include paths

Use `mln::` in place of `mbgl::` when building against Android 13.5.1 or iOS 6.29.0. Update core include paths from `mbgl/` to `mln/` when building against Android 13.6.0 or iOS 6.29.0. [Namespace rename](https://github.com/maplibre/maplibre-native/pull/4487) · [Directory rename](https://github.com/maplibre/maplibre-native/pull/4511)

### Source build tooling

CMake covers Android through Gradle as well as iOS, Linux, Windows, macOS, Node, and Qt. Bazel also supports iOS and several core desktop targets. [Platform documentation](https://maplibre.org/maplibre-native/docs/book/platforms/)

### C++ exception handling in the macOS amalgam archive

The macOS amalgam build at core tag `core-be3f03b86ec5dffc9ecb09ba1478fac84e9f66d0` preserves the run-time type information needed by callers that catch C++ exceptions by type. [Core release](https://github.com/maplibre/maplibre-native/releases/tag/core-be3f03b86ec5dffc9ecb09ba1478fac84e9f66d0)

### C++23 database file source header

The `expected-lite` dependency update restores C++23 compatibility for consumers that include `database_file_source.hpp`. [C++23 compatibility change](https://github.com/maplibre/maplibre-native/pull/4474)

### Generate the iOS Xcode project

To develop the iOS SDK from source, initialize the repository's submodules and install Bazelisk. This checkout pins Bazel 8.6.0 in `.bazelversion`. Run the following from the repository root to generate and open the project with Metal. [iOS contributor setup](https://github.com/maplibre/maplibre-native#ios-1) · [Bazel version pin](https://github.com/maplibre/maplibre-native/pull/4053)

```sh
bazel run //platform/ios:xcodeproj --@rules_xcodeproj//xcodeproj:extra_common_flags="--//:renderer=metal"
xed platform/ios/MapLibre.xcodeproj
```

### Google Test in Bazel builds

Bazel test builds resolve Google Test through `bazel_dep`, so a checkout with the vendored dependencies still needs the Google Test module in its Bazel dependency cache for offline builds. [Google Test dependency change](https://github.com/maplibre/maplibre-native/pull/3801)

### External wgpu library in CMake builds

The CMake presets support linking an externally supplied `wgpu` library when building the WebGPU backend. [CMake presets](https://github.com/maplibre/maplibre-native/blob/main/CMakePresets.json) · [External wgpu linking](https://github.com/maplibre/maplibre-native/pull/4272)

### Android and iOS backports

The Android and iOS SDKs have no LTS releases or fixed release schedule. To backport a fix or feature, open an issue requesting a branch from the target release, then submit a pull request against that branch (for example, `android-10.x.x`) with the change and a changelog entry. [Release policy](https://maplibre.org/maplibre-native/docs/book/release-policy.html#backporting)

### Compose Multiplatform support

As of August 2025, MapLibre Compose supports Android and iOS, with partial support for desktop and web. [Platform support](https://github.com/maplibre/maplibre-native#compose-multiplatform) · [MapLibre Compose](https://github.com/maplibre/maplibre-compose)

## Backend selection, threading, and observers

### Native backend availability

The standalone Linux and Windows targets support OpenGL ES 3. Linux also supports Vulkan, and macOS has a CMake Vulkan build through MoltenVK. The iOS SDK defaults to Metal and selects its backend at compile time through CMake or Bazel. [Platform support](https://maplibre.org/maplibre-native/docs/book/platforms/) · [iOS rendering backends](https://maplibre.org/maplibre-native/docs/book/platforms/ios/ios-rendering-backends.html)

### Android source-build backend flags

For Android source builds, the `opengl` Gradle flavor sets `MLN_WITH_OPENGL=ON` and the `vulkan` flavor sets `MLN_WITH_VULKAN=ON`. The source-build guide lists `opengl` as its default flavor. [Android rendering backends](https://maplibre.org/maplibre-native/docs/book/platforms/android/android-rendering-backends.html)

### Android OpenGL render thread

The Android OpenGL render loop runs on a dedicated thread. If a custom layer draws from state owned by the Android view, pass an immutable snapshot of that state to the render thread. [Android rendering data flow](https://maplibre.org/maplibre-native/docs/book/design/android-map-rendering-data-flow.html)

### Map and rendering observers

Map observers receive style loading, idle, camera, and map-level render lifecycle events. Use a rendering observer for events from the frame rendering loop. [Architecture guide](https://maplibre.org/maplibre-native/docs/book/design/ten-thousand-foot-view.html#observers)

### Vector-tile symbol readiness

Supplying vector-tile data starts preparation, and symbol layout completes once the required glyphs and style images are available. The worker can merge data and style updates for the same tile while it is busy, so intermediate states may be skipped. [Geometry tile worker](https://maplibre.org/maplibre-native/docs/book/design/geometry-tile-worker.html)

## Custom layer registration and rendering

Batch attribution: `2026-10-maplibre-maplibre-native-release-notes`, `2026-11-maplibre-maplibre-native-release-notes`.

### Experimental C API for custom style layers

Android 13.7.1 and iOS 7.0.0 offer an experimental C API in `plugin_api.h` for registering custom style layer types via `mln_plugin_register_v1`. On Android, choose `android-sdk-with-plugin-api`, `android-sdk-opengl-with-plugin-api`, `android-sdk-vulkan-with-plugin-api`, or `android-sdk-vulkan-opengl-with-plugin-api` for your renderer configuration. Each also comes with a `-debug` suffix. On iOS, use the `MapLibre` product from the separate `maplibre/maplibre-ios-with-plugin-api` Swift package. [Plugin API](https://github.com/maplibre/maplibre-native/pull/4612) · [Android artifacts](https://github.com/maplibre/maplibre-native/pull/4770) · [iOS package](https://github.com/maplibre/maplibre-ios-with-plugin-api)

### Android plug-in layer filters, transitions, and depth

In Android 13.8.0, plug-in layer filters can read `global-state`, and property changes take effect immediately unless the property opts in to transitions. Plug-in drawables with read-write depth are depth-tested when the plug-in layer sits above a `fill-extrusion` layer. [Global state](https://github.com/maplibre/maplibre-native/pull/4807) · [Transitions](https://github.com/maplibre/maplibre-native/pull/4808) · [Depth testing](https://github.com/maplibre/maplibre-native/pull/4820)

## Vector data and resource requests

Batch attribution: `android-13.5.0`, `2026-11-maplibre-maplibre-native-release-notes`.

### Binary vector tile delivery (android-13.5.0)

The native core exposes `CustomVectorSource` for supplying vector tiles as binary data. [Binary tile source](https://github.com/maplibre/maplibre-native/pull/4377)

### Cancelled custom geometry requests

In Android 13.8.0 and iOS 7.1.0, custom geometry source callbacks are skipped for tiles whose requests have already been cancelled. [Tile cancellation](https://github.com/maplibre/maplibre-native/pull/4815)

### Local file request errors

In Android 13.8.0 and iOS 7.1.0, failed `file://` requests for missing files or unreadable directories report `Cannot find file <path>` or `Cannot read directory <path>`. On Android this also applies to `asset://` requests. [Local request errors](https://github.com/maplibre/maplibre-native/pull/4930)

### Literal percent signs in local resource paths

Android 13.8.0 and iOS 7.1.0 preserve a `%` that is not followed by two hexadecimal digits in `file://` and `mbtiles://` URLs, as in `file:///data/100%.json`. Android applies the same rule to `asset://` URLs. [Local URL decoding](https://github.com/maplibre/maplibre-native/pull/4926)

### Expired HTTP rate-limit headers

Android 13.8.0 and iOS 7.1.0 retry a rate-limited resource request immediately if the time specified by `Retry-After` or `X-RateLimit-Reset` has already passed. [Rate-limit retries](https://github.com/maplibre/maplibre-native/pull/4923)

## Rendering diagnostics and symbol checks

Batch attribution: `2026-10-maplibre-maplibre-native-release-notes`, `2026-11-maplibre-maplibre-native-release-notes`, `android-13.5.0`.

### Per-frame rendered feature data

On Android 13.7.1, enable `MapLibreMapOptions.featureInfoEnabled(true)` or set `app:maplibre_featureInfoEnabled="true"`. Read per-layer features and screen positions with `RenderingStats.getRenderedFeatures()` in `OnDidFinishRenderingFrameWithStatsListener`, or query counts with `MapLibreMap.getRenderedFeatureCount()`. On iOS 7.0.0, set `MLNMapOptions.featureInfoEnabled`, then use `MLNRenderingStats.frameRenderedFeatures` for per-layer features and bounds or `-[MLNMapView renderedFeatureCountForFeatureID:LayerID:SourceID:]` for counts. [Rendered feature introspection](https://github.com/maplibre/maplibre-native/pull/4460)

### Opt-in symbol guard checks

Android 13.8.0 and iOS 7.1.0 disable symbol guard checks by default. To enable them, set `MLN_SYMBOL_GUARDS=1` before the first map loads. [Symbol guard configuration](https://github.com/maplibre/maplibre-native/pull/4871)

### Style parse error context (android-13.5.0)

Style parse errors identify the affected layer or property in log output. [Parse error logging](https://github.com/maplibre/maplibre-native/pull/4292)
