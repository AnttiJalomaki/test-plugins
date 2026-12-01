# Architecture and Rendering

## Core C++ integration

### Core C++ namespace and include paths

Use `mln::` in place of `mbgl::` when building against Android 13.5.1 or iOS 6.29.0. Update core include paths from `mbgl/` to `mln/` when building against Android 13.6.0 or iOS 6.29.0. [Namespace rename](https://github.com/maplibre/maplibre-native/pull/4487) · [Directory rename](https://github.com/maplibre/maplibre-native/pull/4511)

### C++ exception handling in the macOS amalgam archive

The macOS amalgam build at core tag `core-be3f03b86ec5dffc9ecb09ba1478fac84e9f66d0` preserves the run-time type information needed by callers that catch C++ exceptions by type. [Core release](https://github.com/maplibre/maplibre-native/releases/tag/core-be3f03b86ec5dffc9ecb09ba1478fac84e9f66d0)

### C++23 database file source header

The `expected-lite` dependency update restores C++23 compatibility for consumers that include `database_file_source.hpp`. [C++23 compatibility change](https://github.com/maplibre/maplibre-native/pull/4474)

## Graphics backends and renderer migration

### Native backend availability

The standalone Linux and Windows targets support OpenGL ES 3. Linux also supports Vulkan, and macOS has a CMake Vulkan build through MoltenVK. The iOS SDK defaults to Metal and selects its backend at compile time through CMake or Bazel. [Platform support](https://maplibre.org/maplibre-native/docs/book/platforms/) · [iOS rendering backends](https://maplibre.org/maplibre-native/docs/book/platforms/ios/ios-rendering-backends.html)

### Graphics backends in 6.0.0

The 6.0.0 Node release switches macOS rendering to Metal and Windows and Linux rendering to OpenGL ES 3.0. [Node 6.0.0 changelog](https://github.com/maplibre/maplibre-native/blob/main/platform/node/CHANGELOG.md#600)

### Legacy renderer removal on iOS and Node

*Attribution: `ios-6.10.0`, `node-6.1.0`.*

iOS 6.13.0 removes the legacy renderer from the source tree and build files. Published iOS releases have used the drawable renderer since 6.0.0. [Renderer removal](https://github.com/maplibre/maplibre-native/pull/3384)

Node 6.1.0 Linux and Windows builds switch to the drawable renderer. This release removes the legacy renderer. [Renderer change](https://github.com/maplibre/maplibre-native/pull/3384)

## Custom rendering and plug-in interfaces

### Experimental C API for custom style layers

*Attribution: `2026-10-maplibre-maplibre-native-release-notes`.*

Android 13.7.1 and iOS 7.0.0 offer an experimental C API in `plugin_api.h` for registering custom style layer types via `mln_plugin_register_v1`. On Android, choose `android-sdk-with-plugin-api`, `android-sdk-opengl-with-plugin-api`, `android-sdk-vulkan-with-plugin-api`, or `android-sdk-vulkan-opengl-with-plugin-api` for your renderer configuration. Each also comes with a `-debug` suffix. On iOS, use the `MapLibre` product from the separate `maplibre/maplibre-ios-with-plugin-api` Swift package. [Plugin API](https://github.com/maplibre/maplibre-native/pull/4612) · [Android artifacts](https://github.com/maplibre/maplibre-native/pull/4770) · [iOS package](https://github.com/maplibre/maplibre-ios-with-plugin-api)

### Vulkan custom layers

*Attribution: `android-13.0.0`.*

Android 13.4.0 adds Vulkan support for custom layers, so Android custom layer implementations can target the backend used by the default artifact. [Vulkan custom layers](https://github.com/maplibre/maplibre-native/pull/4348)

### Android plug-in layer filters, transitions, and depth

*Attribution: `2026-11-maplibre-maplibre-native-release-notes`.*

In Android 13.8.0, plug-in layer filters can read `global-state`, and property changes take effect immediately unless the property opts in to transitions. Plug-in drawables with read-write depth are depth-tested when the plug-in layer sits above a `fill-extrusion` layer. [Global state](https://github.com/maplibre/maplibre-native/pull/4807) · [Transitions](https://github.com/maplibre/maplibre-native/pull/4808) · [Depth testing](https://github.com/maplibre/maplibre-native/pull/4820)

### Android OpenGL render thread

The Android OpenGL render loop runs on a dedicated thread. If a custom layer draws from state owned by the Android view, pass an immutable snapshot of that state to the render thread. [Android rendering data flow](https://maplibre.org/maplibre-native/docs/book/design/android-map-rendering-data-flow.html)

## Observers, frame diagnostics, and tile preparation

### Map and rendering observers

Map observers receive style loading, idle, camera, and map-level render lifecycle events. Use a rendering observer for events from the frame rendering loop. [Architecture guide](https://maplibre.org/maplibre-native/docs/book/design/ten-thousand-foot-view.html#observers)

### Action journals and rendering reports

*Attribution: `android-11.8.0`, `ios-6.15.0`.*

Android 11.10.0 adds an action journal for collecting map diagnostics. [Android action journal example](https://maplibre.org/maplibre-native/android/examples/observability/action-journal/)

iOS 6.15.0 adds an action journal for collecting map diagnostics. iOS 6.18.0 adds rendering information reports to `ActionJournal`. [iOS action journal example](https://maplibre.org/maplibre-native/ios/latest/documentation/maplibre-native-for-ios/actionjournalexample) · [Rendering reports](https://github.com/maplibre/maplibre-native/pull/3545)

### Per-frame rendered feature data

*Attribution: `2026-10-maplibre-maplibre-native-release-notes`.*

On Android 13.7.1, enable `MapLibreMapOptions.featureInfoEnabled(true)` or set `app:maplibre_featureInfoEnabled="true"`. Read per-layer features and screen positions with `RenderingStats.getRenderedFeatures()` in `OnDidFinishRenderingFrameWithStatsListener`, or query counts with `MapLibreMap.getRenderedFeatureCount()`. On iOS 7.0.0, set `MLNMapOptions.featureInfoEnabled`, then use `MLNRenderingStats.frameRenderedFeatures` for per-layer features and bounds or `-[MLNMapView renderedFeatureCountForFeatureID:LayerID:SourceID:]` for counts. [Rendered feature introspection](https://github.com/maplibre/maplibre-native/pull/4460)

### Opt-in symbol guard checks

*Attribution: `2026-11-maplibre-maplibre-native-release-notes`.*

Android 13.8.0 and iOS 7.1.0 disable symbol guard checks by default. To enable them, set `MLN_SYMBOL_GUARDS=1` before the first map loads. [Symbol guard configuration](https://github.com/maplibre/maplibre-native/pull/4871)

### Vector-tile symbol readiness

Supplying vector-tile data starts preparation, and symbol layout completes once the required glyphs and style images are available. The worker can merge data and style updates for the same tile while it is busy, so intermediate states may be skipped. [Geometry tile worker](https://maplibre.org/maplibre-native/docs/book/design/geometry-tile-worker.html)

### Tile level-of-detail controls

*Attribution: `android-11.8.0`.*

Android 11.10.0 adds controls for tile level-of-detail selection. [Tile LOD controls](https://github.com/maplibre/maplibre-native/pull/2958)

### Tile settings on an idle map

*Attribution: `2026-11-maplibre-maplibre-native-release-notes`.*

In Android 13.8.0, `MapLibreMap.setPrefetchZoomDelta()` and the `setTileLod…()` setters take effect even when the map is idle. In iOS 7.1.0, this also applies to `MLNMapView.prefetchesTiles` and the `tileLod…` properties. [Tile settings updates](https://github.com/maplibre/maplibre-native/pull/4678)

## Camera rendering and world coordinates

### Frustum offsets

*Attribution: `android-12.0.0`, `ios-6.20.0`.*

Android 12.2.0 and iOS 6.21.0 add configurable frustum offsets to omit rendering at the edges of the screen. [Frustum offset](https://github.com/maplibre/maplibre-native/pull/3676)

### Camera roll APIs

*Attribution: `android-13.0.0`, `ios-6.20.0`.*

Android 13.0.0 adds support for setting camera roll. iOS 6.23.0 adds basic support for setting the camera's roll. [Android camera roll](https://github.com/maplibre/maplibre-native/pull/3011)

### Screen coordinates across the antimeridian

*Attribution: `2026-11-maplibre-maplibre-native-release-notes`.*

Android 13.8.0 and iOS 7.1.0 report a wrapped camera longitude after pinch-zooming across the antimeridian. Android’s `Projection.toScreenLocation()` and iOS’s `-[MLNMapView convertCoordinate:toPointToView:]` also project onto the visible world copy during a fling or fly-to across it. [Coordinate wrapping](https://github.com/maplibre/maplibre-native/pull/4746) · [Animated crossings](https://github.com/maplibre/maplibre-native/pull/4776)

## Source builds and dependencies

### Source build tooling

CMake covers Android through Gradle as well as iOS, Linux, Windows, macOS, Node, and Qt. Bazel also supports iOS and several core desktop targets. [Platform documentation](https://maplibre.org/maplibre-native/docs/book/platforms/)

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

## Platform integration and backports

### Compose Multiplatform support

As of August 2025, MapLibre Compose supports Android and iOS, with partial support for desktop and web. [Platform support](https://github.com/maplibre/maplibre-native#compose-multiplatform) · [MapLibre Compose](https://github.com/maplibre/maplibre-compose)

### Android and iOS backports

The Android and iOS SDKs have no LTS releases or fixed release schedule. To backport a fix or feature, open an issue requesting a branch from the target release, then submit a pull request against that branch (for example, `android-10.x.x`) with the change and a changelog entry. [Release policy](https://maplibre.org/maplibre-native/docs/book/release-policy.html#backporting)
