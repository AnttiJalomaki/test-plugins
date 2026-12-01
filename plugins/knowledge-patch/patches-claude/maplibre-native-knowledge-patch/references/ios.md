# iOS and Darwin

## Installation, framework exports, and migrations

Batch attribution: `2026-10-maplibre-maplibre-native-release-notes`, `ios-6.20.0`, `ios-6.25.0`, `ios-6.10.0`.

### iOS 15.5 deployment target

Set the app’s minimum deployment target to iOS 15.5 or later when upgrading to iOS SDK 7.0.0. [Deployment target change](https://github.com/maplibre/maplibre-native/pull/4648)

### iOS umbrella header and SDK version

In iOS 7.0.0, replace imports of `Mapbox.h` with `MapLibre.h` in Objective-C and use `import MapLibre` in Swift. Read `CFBundleShortVersionString` from the framework bundle to get the SDK version at runtime. [Header migration](https://github.com/maplibre/maplibre-native/pull/4731)

```objc
#import <MapLibre/MapLibre.h>

NSString *MapLibreSDKVersion(void) {
    return [NSBundle bundleForClass:[MLNMapView class]]
        .infoDictionary[@"CFBundleShortVersionString"];
}
```

### Swift Package distribution

In Xcode's Add Package Dependencies dialog, use `https://github.com/maplibre/maplibre-gl-native-distribution` and import `MapLibre` in the app target. A default-initialized `MLNMapView()` loads the Demotiles style. [Getting started](https://maplibre.org/maplibre-native/ios/latest/documentation/maplibre-native-for-ios/gettingstarted/)

### Static XCFramework

The iOS 6.21.1 GitHub release includes a static XCFramework for apps that link the SDK statically.

### iOS dynamic framework debug symbols

In iOS 7.0.0, get device and simulator debug symbols from the dynamic XCFramework. Update symbol upload jobs that fetched the former standalone ZIP. [Debug symbol packaging](https://github.com/maplibre/maplibre-native/pull/4698)

### Metal backend resource export

iOS 7.0.0 exports `MLNBackendResource` from the dynamic framework when built with Metal. [Framework exports](https://github.com/maplibre/maplibre-native/pull/4731)

### Exported scale bar class

iOS 6.25.0 exports `MLNScaleBar`, so apps can link against the class. [Scale bar export](https://github.com/maplibre/maplibre-native/pull/4198)

### HarfBuzz symbol visibility

Starting in iOS 6.26.1, Apple builds hide the SDK's vendored HarfBuzz symbols. Apps that call HarfBuzz directly need to link HarfBuzz themselves. [Symbol visibility change](https://github.com/maplibre/maplibre-native/pull/4263)

### Legacy renderer removal

iOS 6.13.0 removes the legacy renderer from the source tree and build files. Published iOS releases have used the drawable renderer since 6.0.0. [Renderer removal](https://github.com/maplibre/maplibre-native/pull/3384)

## Style loading, source construction, and attribution

Batch attribution: `ios-6.10.0`, `ios-6.20.0`, `ios-6.15.0`.

### Map view initialization with style JSON

Starting in iOS 6.13.0, an app can pass style JSON directly when initializing an `MLNMapView`. [Style JSON initializer](https://github.com/maplibre/maplibre-native/pull/3240)

### Vector tile source string initializer

iOS 6.11.0 adds an `NSString` initializer to `MLNVectorTileSource` for callers that already have the source URL as a string. [Initializer](https://github.com/maplibre/maplibre-native/pull/3163)

### Runtime content after a style change

Setting `MLNMapView.styleURL` replaces the style graph, so reinstall your sources, style images, and layers in `MLNMapViewDelegate.mapView(_:didFinishLoading:)` on each load. Annotations belong to the map view and follow its overlay lifecycle. [Style API](https://maplibre.org/maplibre-native/ios/latest/documentation/maplibre/mlnstyle/) · [Getting started](https://maplibre.org/maplibre-native/ios/latest/documentation/maplibre-native-for-ios/gettingstarted/)

### Synchronous GeoJSON updates on iOS

Starting in iOS 6.22.0, apps can update a GeoJSON source synchronously when subsequent code needs to wait for the update to complete. [Synchronous updates](https://github.com/maplibre/maplibre-native/pull/3968)

### Source attribution HTML

Read the source’s attribution markup from `MLNSource.attributionHtmlString` starting in iOS 6.15.0. iOS 6.16.0 corrects the property’s nullability annotation. [Attribution property](https://github.com/maplibre/maplibre-native/pull/3502) · [Nullability correction](https://github.com/maplibre/maplibre-native/pull/3551)

### Hide attribution on iOS

iOS 6.21.0 adds support for hiding attribution. [Attribution visibility](https://github.com/maplibre/maplibre-native/pull/3952)

## Camera behavior and snapshots

Batch attribution: `ios-6.10.0`, `ios-6.15.0`, `ios-6.20.0`, `2026-09-maplibre-maplibre-native-release-notes`.

### Maximum camera bounds

iOS 6.10.0 lets an app constrain the map camera to maximum geographic bounds. [Camera bounds](https://github.com/maplibre/maplibre-native/pull/2475)

### Quick-zoom direction

iOS 6.16.0 adds an option to reverse the quick-zoom gesture’s direction. [Quick-zoom option](https://github.com/maplibre/maplibre-native/pull/3587)

### Navigation camera animation duration

Starting in iOS 6.18.0, navigation can vary the duration of camera animations dynamically. [Camera animation change](https://github.com/maplibre/maplibre-native/pull/3568)

### Configurable north snapping

iOS 6.20.0 lets an app set how close the map bearing must be to north for a rotate gesture to snap it to north. [North-snap threshold](https://github.com/maplibre/maplibre-native/pull/3914)

### Camera roll

iOS 6.23.0 adds basic support for setting the camera's roll.

### Minimum pitch with camera padding

In iOS 6.30.0, the upper pitch limit computed with camera padding is clamped to at least the configured minimum pitch. [Pitch limit change](https://github.com/maplibre/maplibre-native/pull/4576)

### Heading compensation in window scenes

iOS 6.30.0 uses the window scene’s interface orientation for heading compensation. [Heading compensation change](https://github.com/maplibre/maplibre-native/pull/4548)

### Frustum offset on iOS

Starting in iOS 6.21.0, set a frustum offset to omit rendering at the edges of the screen. [Frustum offset](https://github.com/maplibre/maplibre-native/pull/3676)

### Snapshotter annotations

Starting in iOS 6.21.0, apps can supply extra annotations to the snapshotter for inclusion in the generated image. [Snapshotter annotations](https://github.com/maplibre/maplibre-native/pull/3963)

## Tile archives, networking, and offline storage

Batch attribution: `ios-6.10.0`, `ios-6.20.0`, `ios-6.25.0`, `2026-10-maplibre-maplibre-native-release-notes`, `2026-11-maplibre-maplibre-native-release-notes`.

### PMTiles sources

iOS 6.10.0 supports PMTiles archives through the `pmtiles://` URL scheme. Starting in 6.14.0, PMTiles metadata always reports the XYZ tile scheme. [PMTiles support](https://github.com/maplibre/maplibre-native/pull/2882) · [XYZ metadata](https://github.com/maplibre/maplibre-native/pull/3403)

```json
{
  "type": "vector",
  "url": "pmtiles://https://example.com/tiles.pmtiles"
}
```

### Byte-range reads for packaged assets

Starting in iOS 6.14.0, `AssetFileSource` can read byte ranges from packaged assets. [Range requests](https://github.com/maplibre/maplibre-native/pull/3404)

### Network delegate methods

iOS 6.20.0 adds methods to the network delegate for apps that hook into SDK networking. [Network delegate change](https://github.com/maplibre/maplibre-native/pull/3917)

### Network response delegate callbacks

Starting in iOS 6.28.0, `MLNNetworkConfiguration` forwards `didReceiveResponse` to its delegate, so apps that hook into SDK networking can receive response callbacks. [Delegate forwarding fix](https://github.com/maplibre/maplibre-native/pull/4393)

### Offline pack region identifiers

Starting in iOS 6.25.0, apps can read the underlying offline region ID directly from an `MLNOfflinePack` property. [Offline region ID](https://github.com/maplibre/maplibre-native/pull/4161)

### Offline pack metadata and imports

Pass opaque app metadata as the context to `MLNOfflineStorage`’s `addPackForRegion:withContext:completionHandler:` to store it with the pack. After importing an offline database from a file or URL, call `reloadPacks` and use the refreshed `packs` collection. [Offline storage API](https://maplibre.org/maplibre-native/ios/latest/documentation/maplibre/mlnofflinestorage/) · [Offline pack API](https://maplibre.org/maplibre-native/ios/latest/documentation/maplibre/mlnofflinepack/)

### Preload and clear the ambient cache

Use `MLNOfflineStorage`’s `preloadData` to seed a URL response with data, modification and expiration dates, an ETag, and a revalidation flag. `clearAmbientCacheWithCompletionHandler:` preserves resources required by offline packs. [Offline storage header](https://github.com/maplibre/maplibre-native/blob/main/platform/darwin/src/MLNOfflineStorage.h)

### Offline pack invalidation completion

On iOS 7.0.0, `invalidatePack` completes after its database operation finishes and propagates any database error to the caller. [Offline invalidation completion](https://github.com/maplibre/maplibre-native/pull/4760)

### In-memory offline database reset

On iOS 7.0.0, resetting an in-memory offline database preserves a disk file with the same name. [In-memory reset behavior](https://github.com/maplibre/maplibre-native/pull/4720)

### Volatile sources on iOS

Set `source.isVolatile = true` on an `MLNSource` in iOS 7.1.0 to keep its tiles out of the on-disk ambient cache. [Volatile sources](https://github.com/maplibre/maplibre-native/issues/4843)

## Custom drawing and plug-in layers

Batch attribution: `2026-09-maplibre-maplibre-native-release-notes`, `ios-6.10.0`, `ios-6.15.0`, `ios-6.25.0`.

### Custom drawable layer API removal

iOS 6.31.0 removes the `CustomDrawableLayer` API. Apps using it need to update their custom layer code before upgrading. [API removal](https://github.com/maplibre/maplibre-native/pull/4611)

### Swift custom style layers

Starting in iOS 6.11.0, apps can define custom style layers directly in Swift. [Swift custom layers](https://github.com/maplibre/maplibre-native/pull/3154)

### Custom drawable interface and drawing context

iOS 6.12.0 introduces version 3 of the custom drawable layer interface for application-provided drawables. [Custom drawable layers](https://github.com/maplibre/maplibre-native/pull/3210)

Starting in iOS 6.16.0, custom drawables can draw polylines specified in geographic coordinates. [Geographic polylines](https://github.com/maplibre/maplibre-native/pull/3547)

Starting in iOS 6.17.0, the drawing context provides `nearClippedProjMatrix` for custom drawing that needs near-plane clipping. [Drawing context change](https://github.com/maplibre/maplibre-native/pull/3599)

### Near-clipped projection for custom style layers

iOS 6.28.0 adds `nearClippedProjectionMatrix` to `MLNCustomStyleLayer` for custom drawing that needs near-plane clipping. [Projection matrix](https://github.com/maplibre/maplibre-native/pull/4364)

### Explicit repaint requests

iOS 6.11.0 exposes a method to request a repaint. Use it when custom rendering changes and the map needs to redraw. [Repaint method](https://github.com/maplibre/maplibre-native/pull/3182)

### Headless Metal texture access

Starting in iOS 6.26.1, native callers can access the render texture from the headless Metal backend. [Texture access](https://github.com/maplibre/maplibre-native/pull/4267)

### Runtime Metal plug-in layers and capabilities

Starting in iOS 6.16.0, apps can supply custom map layers through runtime plug-ins. [Plug-in layer documentation](https://maplibre.org/maplibre-native/ios/latest/documentation/maplibre-native-for-ios/pluginlayers)

Register an `MLNPluginLayer` subclass on the map view before a style uses its type, and override the class method `+layerCapabilities` with the matching `layerID` and typed paint defaults. On the iOS Metal renderer, the parser instantiates the registered class, passes initialization values from `properties`, and supports expressions in the declared `paint` values. [Plug-in layer guide](https://maplibre.org/maplibre-native/ios/latest/documentation/maplibre-native-for-ios/pluginlayers/)

```objc
+ (MLNPluginLayerCapabilities *)layerCapabilities {
    MLNPluginLayerCapabilities *capabilities = [[MLNPluginLayerCapabilities alloc] init];
    capabilities.layerID = @"plugin-layer-metal-rendering";
    capabilities.requiresPass3D = YES;
    capabilities.layerProperties = @[
        [MLNPluginLayerProperty propertyWithName:@"scale"
                                   propertyType:MLNPluginLayerPropertyTypeSingleFloat
                                   defaultValue:@(1.0)]
    ];
    return capabilities;
}
```

```json
{
  "id": "triangle",
  "type": "plugin-layer-metal-rendering",
  "properties": { "offset-x": -300 },
  "paint": { "scale": ["interpolate", ["linear"], ["zoom"], 5, 0.5, 15, 3] }
}
```

### glTF model plug-in configuration

After registering the example glTF plug-in, set `properties.model-source-resource` to the model manifest and control model size with `paint.scale`. [glTF plug-in](https://github.com/AtlasProgramming/maplibre-gltf-models-plugin)

```json
{
  "id": "model-layer",
  "type": "hudhud::gltf-model-layer",
  "properties": { "model-source-resource": "models.json" },
  "paint": { "scale": 1.0 }
}
```

## Observers, diagnostics, and glyph verification

Batch attribution: `ios-6.10.0`, `ios-6.25.0`, `2026-09-maplibre-maplibre-native-release-notes`, `ios-6.15.0`.

### Observer hooks

iOS and macOS gain observer hooks in the iOS 6.12.0 release batch. [Observer hooks](https://github.com/maplibre/maplibre-native/pull/3245)

### Source-change event

iOS 6.13.0 adds the missing `sourceDidChange` event so observers can receive source-change notifications. [Source-change event](https://github.com/maplibre/maplibre-native/pull/3421)

### Layer observer notifications for source changes

Starting in iOS 6.28.0, a native layer observer is notified when the layer's source ID or source-layer changes. [Layer observer fix](https://github.com/maplibre/maplibre-native/pull/4372)

### Graphics backend event name

iOS 6.30.0 renames the `OpenGL` event to `GraphicsBackend`. Update any event filters that match the old name. [Event rename](https://github.com/maplibre/maplibre-native/pull/4515)

### Action journal

iOS 6.15.0 adds an action journal for collecting map diagnostics. iOS 6.18.0 adds rendering information reports to `ActionJournal`. [iOS action journal example](https://maplibre.org/maplibre-native/ios/latest/documentation/maplibre-native-for-ios/actionjournalexample) · [Rendering reports](https://github.com/maplibre/maplibre-native/pull/3545)

### Rendering statistics HUD

iOS 6.15.0 adds a HUD for displaying map rendering statistics in the app. [Rendering statistics HUD](https://maplibre.org/maplibre-native/ios/latest/documentation/maplibre-native-for-ios/renderingstatisticshud)

### Glyph loading after upgrade

When upgrading to iOS 6.14.0, verify that glyphs load correctly in your styles after the switch to a dynamic texture atlas. [Texture atlas change](https://github.com/maplibre/maplibre-native/pull/3198)
