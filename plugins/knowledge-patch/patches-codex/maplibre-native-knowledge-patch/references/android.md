# Android SDK

## Upgrade requirements, artifacts, and source builds

### Minimum Android SDK 23

*Attribution: `android-12.0.0`.*

Android 12.0.0 raises the minimum SDK from API 21 to API 23. Set the application's `minSdk` to at least `23` before upgrading. [Minimum SDK change](https://github.com/maplibre/maplibre-native/pull/3849)

### Vulkan by default

*Attribution: `android-13.0.0`.*

Starting in Android 13.0.0, `org.maplibre.gl:android-sdk` uses Vulkan. To keep using OpenGL ES, depend on `android-sdk-opengl`.

```kotlin
dependencies {
    implementation("org.maplibre.gl:android-sdk-opengl:13.0.0")
}
```

### Runtime graphics backend selection

*Attribution: `android-13.5.0`.*

Use the `multiBackend` Android flavor to select OpenGL or Vulkan at runtime. [Backend switching](https://github.com/maplibre/maplibre-native/pull/4288)

### Header-only Android Prefab package

Starting in Android 13.5.1, the SDK AAR's Prefab package supplies headers only. Native builds that previously obtained a library binary through Prefab need to link that binary separately. [Prefab change](https://github.com/maplibre/maplibre-native/pull/4483)

### Android ProGuard enum retention

Android 13.4.0 narrows the SDK's ProGuard keep rule for enums. If app code relied on that rule to preserve enums used through reflection, add keep rules for those enums to the app. [Keep rule change](https://github.com/maplibre/maplibre-native/pull/4365)

### Legacy annotation deprecation

The core `org.maplibre.android.annotations` API has been deprecated since 7.0.0, including `Marker`, `Polyline`, `Polygon`, `MarkerOptions`, and `IconFactory`. The API reference directs new annotation code to the separate Android Annotation Plugin. [Annotation API](https://maplibre.org/maplibre-native/android/api/-map-libre%20-native%20-android/org.maplibre.android.annotations/-annotation/index.html)

### Native library loading and local tests

*Attribution: `android-12.0.0`.*

Starting in Android 12.1.0, a failed `System.loadLibrary` call surfaces as an exception during native library loading. [Library loading change](https://github.com/maplibre/maplibre-native/pull/3916)

Android 12.1.3 suppresses `UnsatisfiedLinkError` during local tests. [Local test behavior](https://github.com/maplibre/maplibre-native/pull/3942)

### Debug Maven artifacts

*Attribution: `android-11.8.0`.*

Starting in 11.8.7, Maven Central publishes SDK debug builds with a `-debug` suffix on the artifact ID. Use a debug build to collect diagnostic logs.

```kotlin
dependencies {
    implementation("org.maplibre.gl:android-sdk-vulkan-debug:11.8.7")
}
```

### Android native debug symbols

The Android 13.6.0 release includes separate native debug-symbol archives for the `multiBackend`, `opengl`, and `vulkan` flavors. To symbolicate a crash, choose the archive that matches the SDK flavor and build type, including for release builds. [Release assets](https://github.com/maplibre/maplibre-native/releases/tag/android-v13.6.0)

### NDK for SDK source builds

*Attribution: `android-11.8.0`.*

Android 11.8.8 updates the NDK used to build the SDK to `28.1.13356709`. [Change](https://github.com/maplibre/maplibre-native/pull/3450)

### Android source-build backend flags

For Android source builds, the `opengl` Gradle flavor sets `MLN_WITH_OPENGL=ON` and the `vulkan` flavor sets `MLN_WITH_VULKAN=ON`. The source-build guide lists `opengl` as its default flavor. [Android rendering backends](https://maplibre.org/maplibre-native/docs/book/platforms/android/android-rendering-backends.html)

### Subclassing Java Transform

*Attribution: `android-11.8.0`.*

Android 11.8.6 removes `final` from the Java `Transform` class, allowing subclasses. [Change](https://github.com/maplibre/maplibre-native/pull/3332)

## Synchronous GeoJSON updates

### Synchronous methods, source options, and existing-source overrides

*Attribution: `android-11.8.0`, `android-13.0.0`, `android-13.5.0`.*

Android 11.11.0 exposes synchronous update methods on `GeoJsonSource`. Use them when subsequent code needs the source update to complete before proceeding. [Change](https://github.com/maplibre/maplibre-native/pull/3560)

Android 13.0.0 replaces the separate synchronous update methods with a source-level option. Enable `withSynchronousUpdate(true)` on the `GeoJsonOptions` passed to the constructor, then use the regular source update methods. [Migration](https://github.com/maplibre/maplibre-native/pull/4092)

```kotlin
val source = GeoJsonSource("my-source", GeoJsonOptions().withSynchronousUpdate(true))
```

Android exposes `setOverrideSynchronousUpdate` to change the synchronous update setting on a source that already exists. [Source update override](https://github.com/maplibre/maplibre-native/pull/4366)

## Gestures and location indicators

### Move gesture threshold

*Attribution: `android-11.8.0`.*

Android 11.11.0 changes the default move gesture threshold from zero to a small positive value. A drag must now travel far enough to cross the threshold. [Change](https://github.com/maplibre/maplibre-native/pull/3573)

### Panning toward the horizon

*Attribution: `android-13.0.0`.*

Starting in Android 13.4.0, panning a pitched map clamps the pan offset to the horizon. [Pan clamping](https://github.com/maplibre/maplibre-native/pull/3105)

### Location indicator bearing image order

*Attribution: `android-13.5.0`.*

The Android symbol location indicator can draw its bearing image lower in the image stack so other indicator images can appear above it. [Bearing image order](https://github.com/maplibre/maplibre-native/pull/4408)

### Synchronizing with the animated location puck

*Attribution: `2026-10-maplibre-maplibre-native-release-notes`.*

On Android 13.7.1, read the puck’s current animated position with `LocationComponent.getUserLocation()`. Use `getUserLocationAnimationReferenceTime()` and `getUserLocationAnimationDuration()` to synchronize other graphics with its animation. [Location animation API](https://github.com/maplibre/maplibre-native/pull/4740)

### Public Android location indicator layer

*Attribution: `2026-11-maplibre-maplibre-native-release-notes`.*

Android 13.8.0 makes `LocationIndicatorLayer` and `LocationPropertyFactory` public. Use them to add and style a location indicator directly in the style. [Location indicator API](https://github.com/maplibre/maplibre-native/pull/5026)

## Snapshots and annotation queries

### Hide attribution in snapshots

*Attribution: `android-12.0.0`.*

Starting in Android 12.0.1, the snapshotter can omit attribution from the generated image. [Snapshot attribution](https://github.com/maplibre/maplibre-native/pull/3878)

### Snapshot camera padding

*Attribution: `android-12.0.0`.*

Starting in Android 12.1.0, `MapSnapshotter` supports padding when framing the map in a snapshot. [Snapshot padding](https://github.com/maplibre/maplibre-native/pull/3882)

### Vulkan surface snapshots

*Attribution: `android-13.0.0`.*

Android 13.3.0 adds snapshot support for Vulkan surfaces. Android 13.3.1 corrects surface snapshot timing, and 13.4.0 corrects timing for headless Vulkan snapshots. [Surface snapshots](https://github.com/maplibre/maplibre-native/pull/4314) · [Surface timing fix](https://github.com/maplibre/maplibre-native/pull/4339) · [Headless timing fix](https://github.com/maplibre/maplibre-native/pull/4397)

### Annotation query timeout

*Attribution: `android-12.0.0`.*

Android 12.0.1 adds a timeout to annotation queries, bounding how long a query waits for a result. [Annotation query timeout](https://github.com/maplibre/maplibre-native/pull/3874)

## Renderer lifecycle and diagnostics

### Asynchronous renderer teardown

*Attribution: `android-13.0.0`.*

Android 13.2.0 adds an option to delete the renderer backend asynchronously. When enabled, teardown can continue after deletion is requested. [Renderer deletion option](https://github.com/maplibre/maplibre-native/pull/4287)

### Android Vulkan surface resizing and recovery

*Attribution: `2026-10-maplibre-maplibre-native-release-notes`.*

Vulkan `SurfaceView` resizing in Android 13.5.3 and 13.7.1 returns control to the UI thread before the render thread draws the resized frame. In 13.7.1, failed surface or swapchain rebuilds are retried on the next frame, and a surface lost during presentation is recreated. [Vulkan resize](https://github.com/maplibre/maplibre-native/pull/4705) · [Vulkan recovery](https://github.com/maplibre/maplibre-native/pull/4730)

### Android render error messages

*Attribution: `2026-11-maplibre-maplibre-native-release-notes`.*

In Android 13.8.0, override `MapView.OnRenderErrorListener.onRenderError(String message)` to receive the render error text. Listeners implementing only `onRenderError()` still receive callbacks. [Listener overload](https://github.com/maplibre/maplibre-native/pull/5070)

### Vulkan draw-call totals

*Attribution: `2026-10-maplibre-maplibre-native-release-notes`.*

In Android 13.7.1, `RenderingStats.totalDrawCalls` counts all Vulkan draw calls, including draws beyond the tile clipping masks. [Vulkan draw-call accounting](https://github.com/maplibre/maplibre-native/pull/4719)

## HTTP integration and offline storage

### HTTP packages and on-demand default client

*Attribution: `android-13.0.0`.*

The Android API reference reserves `org.maplibre.android.http` for SDK-internal use. It lists the modular HTTP API under `org.maplibre.android.module.http`. [Internal HTTP package](https://maplibre.org/maplibre-native/android/api/-map-libre%20-native%20-android/org.maplibre.android.http/index.html) · [Modular HTTP package](https://maplibre.org/maplibre-native/android/api/-map-libre%20-native%20-android/org.maplibre.android.module.http/index.html)

Starting in Android 13.4.0, the SDK creates its default `OkHttpClient` on demand. An app that supplies its own client can avoid creating the default client. [HTTP client change](https://github.com/maplibre/maplibre-native/pull/4411)

### Offline region lookup and import

Call `OfflineManager` on the UI thread and handle asynchronous results in its main-thread callbacks. Use `getOfflineRegion` to look up a region by its database ID and `mergeOfflineRegions` to import regions from a second offline database. [OfflineManager API](https://maplibre.org/maplibre-native/android/api/-map-libre%20-native%20-android/org.maplibre.android.offline/-offline-manager/index.html)

### Offline region retention and revalidation

An inactive region can still serve downloaded resources. `OfflineRegion.invalidate` revalidates resources with the server and can reuse unchanged data, while `OfflineRegion.delete` makes the region's resources eligible for eviction. [OfflineRegion API](https://maplibre.org/maplibre-native/android/api/-map-libre%20-native%20-android/org.maplibre.android.offline/-offline-region/index.html)

### Ambient cache controls

Use `setMaximumAmbientCacheSize` to set the limit in bytes or `invalidateAmbientCache` to force revalidation. `clearAmbientCache` preserves resources required by explicit offline regions, and `putResourceWithUrl` can seed the cache with response bytes and HTTP cache metadata. [OfflineManager API](https://maplibre.org/maplibre-native/android/api/-map-libre%20-native%20-android/org.maplibre.android.offline/-offline-manager/index.html)

### Offline database maintenance

Use `packDatabase` to compact the database and `runPackDatabaseAutomatically` to control automatic compaction. `resetDatabase` deletes and reinitializes the offline database. [OfflineManager API](https://maplibre.org/maplibre-native/android/api/-map-libre%20-native%20-android/org.maplibre.android.offline/-offline-manager/index.html)
