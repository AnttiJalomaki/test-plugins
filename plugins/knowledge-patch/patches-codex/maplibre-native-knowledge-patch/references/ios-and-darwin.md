# iOS and Darwin SDK

## Deployment, framework packaging, and linking

### iOS 15.5 deployment target

*Attribution: `2026-10-maplibre-maplibre-native-release-notes`.*

Set the app’s minimum deployment target to iOS 15.5 or later when upgrading to iOS SDK 7.0.0. [Deployment target change](https://github.com/maplibre/maplibre-native/pull/4648)

### iOS umbrella header and SDK version

*Attribution: `2026-10-maplibre-maplibre-native-release-notes`.*

In iOS 7.0.0, replace imports of `Mapbox.h` with `MapLibre.h` in Objective-C and use `import MapLibre` in Swift. Read `CFBundleShortVersionString` from the framework bundle to get the SDK version at runtime. [Header migration](https://github.com/maplibre/maplibre-native/pull/4731)

```objc
#import <MapLibre/MapLibre.h>

NSString *MapLibreSDKVersion(void) {
    return [NSBundle bundleForClass:[MLNMapView class]]
        .infoDictionary[@"CFBundleShortVersionString"];
}
```

### iOS dynamic framework debug symbols

*Attribution: `2026-10-maplibre-maplibre-native-release-notes`.*

In iOS 7.0.0, get device and simulator debug symbols from the dynamic XCFramework. Update symbol upload jobs that fetched the former standalone ZIP. [Debug symbol packaging](https://github.com/maplibre/maplibre-native/pull/4698)

### Metal backend resource export

*Attribution: `2026-10-maplibre-maplibre-native-release-notes`.*

iOS 7.0.0 exports `MLNBackendResource` from the dynamic framework when built with Metal. [Framework exports](https://github.com/maplibre/maplibre-native/pull/4731)

### Static XCFramework

*Attribution: `ios-6.20.0`.*

The iOS 6.21.1 GitHub release includes a static XCFramework for apps that link the SDK statically.

### Swift Package distribution

In Xcode's Add Package Dependencies dialog, use `https://github.com/maplibre/maplibre-gl-native-distribution` and import `MapLibre` in the app target. A default-initialized `MLNMapView()` loads the Demotiles style. [Getting started](https://maplibre.org/maplibre-native/ios/latest/documentation/maplibre-native-for-ios/gettingstarted/)

### HarfBuzz symbol visibility

*Attribution: `ios-6.25.0`.*

Starting in iOS 6.26.1, Apple builds hide the SDK's vendored HarfBuzz symbols. Apps that call HarfBuzz directly need to link HarfBuzz themselves. [Symbol visibility change](https://github.com/maplibre/maplibre-native/pull/4263)

### Exported scale bar class

*Attribution: `ios-6.25.0`.*

iOS 6.25.0 exports `MLNScaleBar`, so apps can link against the class. [Scale bar export](https://github.com/maplibre/maplibre-native/pull/4198)

### Glyph loading after upgrade

*Attribution: `ios-6.10.0`.*

When upgrading to iOS 6.14.0, verify that glyphs load correctly in your styles after the switch to a dynamic texture atlas. [Texture atlas change](https://github.com/maplibre/maplibre-native/pull/3198)

## Custom layers and Metal drawing

### Custom drawable layer interface and removal

*Attribution: `2026-09-maplibre-maplibre-native-release-notes`, `ios-6.10.0`.*

iOS 6.31.0 removes the `CustomDrawableLayer` API. Apps using it need to update their custom layer code before upgrading. [API removal](https://github.com/maplibre/maplibre-native/pull/4611)

iOS 6.12.0 introduces version 3 of the custom drawable layer interface for application-provided drawables. [Custom drawable layers](https://github.com/maplibre/maplibre-native/pull/3210)

### Swift custom style layers

*Attribution: `ios-6.10.0`.*

Starting in iOS 6.11.0, apps can define custom style layers directly in Swift. [Swift custom layers](https://github.com/maplibre/maplibre-native/pull/3154)

### Explicit repaint requests

*Attribution: `ios-6.10.0`.*

iOS 6.11.0 exposes a method to request a repaint. Use it when custom rendering changes and the map needs to redraw. [Repaint method](https://github.com/maplibre/maplibre-native/pull/3182)

### Runtime plug-in layers

*Attribution: `ios-6.15.0`.*

Starting in iOS 6.16.0, apps can supply custom map layers through runtime plug-ins. [Plug-in layer documentation](https://maplibre.org/maplibre-native/ios/latest/documentation/maplibre-native-for-ios/pluginlayers)

### Geographic polylines in custom drawables

*Attribution: `ios-6.15.0`.*

Starting in iOS 6.16.0, custom drawables can draw polylines specified in geographic coordinates. [Geographic polylines](https://github.com/maplibre/maplibre-native/pull/3547)

### Near-plane clipping for custom drawing

*Attribution: `ios-6.15.0`.*

Starting in iOS 6.17.0, the drawing context provides `nearClippedProjMatrix` for custom drawing that needs near-plane clipping. [Drawing context change](https://github.com/maplibre/maplibre-native/pull/3599)

### Near-clipped projection for custom style layers

*Attribution: `ios-6.25.0`.*

iOS 6.28.0 adds `nearClippedProjectionMatrix` to `MLNCustomStyleLayer` for custom drawing that needs near-plane clipping. [Projection matrix](https://github.com/maplibre/maplibre-native/pull/4364)

### Metal plug-in layer capabilities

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

### Headless Metal texture access

*Attribution: `ios-6.25.0`.*

Starting in iOS 6.26.1, native callers can access the render texture from the headless Metal backend. [Texture access](https://github.com/maplibre/maplibre-native/pull/4267)

## Style loading and runtime sources

### Runtime content after a style change

Setting `MLNMapView.styleURL` replaces the style graph, so reinstall your sources, style images, and layers in `MLNMapViewDelegate.mapView(_:didFinishLoading:)` on each load. Annotations belong to the map view and follow its overlay lifecycle. [Style API](https://maplibre.org/maplibre-native/ios/latest/documentation/maplibre/mlnstyle/) · [Getting started](https://maplibre.org/maplibre-native/ios/latest/documentation/maplibre-native-for-ios/gettingstarted/)

### Map view initialization with style JSON

*Attribution: `ios-6.10.0`.*

Starting in iOS 6.13.0, an app can pass style JSON directly when initializing an `MLNMapView`. [Style JSON initializer](https://github.com/maplibre/maplibre-native/pull/3240)

### Vector tile source string initializer

*Attribution: `ios-6.10.0`.*

iOS 6.11.0 adds an `NSString` initializer to `MLNVectorTileSource` for callers that already have the source URL as a string. [Initializer](https://github.com/maplibre/maplibre-native/pull/3163)

### Synchronous GeoJSON updates on iOS

*Attribution: `ios-6.20.0`.*

Starting in iOS 6.22.0, apps can update a GeoJSON source synchronously when subsequent code needs to wait for the update to complete. [Synchronous updates](https://github.com/maplibre/maplibre-native/pull/3968)

### Runtime source options

When using inline tile URL templates, set `scheme` with `MLNTileSourceOptionTileCoordinateSystem` and `bounds` with `MLNTileSourceOptionCoordinateBounds`. For `MLNShapeSource`, the option keys for `clusterMaxZoom` and `lineMetrics` are `MLNShapeSourceOptionMaximumZoomLevelForClustering` and `MLNShapeSourceOptionLineDistanceMetrics`. [Style authoring guide](https://maplibre.org/maplibre-native/ios/latest/documentation/maplibre-native-for-ios/for_style_authors/)

## Typed layers, expressions, and text

### Typed layer property names

Some style JSON keys map to different Swift property names on their typed layers. On symbols, `icon-image` maps to `iconImageName`, `icon-size` to `iconScale`, `text-field` to `text`, and `text-size` to `textFontSize`. Other mappings include `circle-pitch-scale` to `circleScaleAlignment`, `fill-antialias` to `isFillAntialiased`, `line-dasharray` to `lineDashPattern`, and `raster-resampling` to `rasterResamplingMode`. [Style authoring guide](https://maplibre.org/maplibre-native/ios/latest/documentation/maplibre-native-for-ios/for_style_authors/)

### Style expressions and predicates

Set paint and layout values with `NSExpression`, boxing offset and translation vectors in `NSValue(cgVector:)`. Set `MLNVectorStyleLayer.predicate` with an `NSPredicate` and use `key != nil` for the style JSON `has` test. [Style authoring guide](https://maplibre.org/maplibre-native/ios/latest/documentation/maplibre-native-for-ios/for_style_authors/)

```swift
import MapLibre
import UIKit

func styleRoads(_ layer: MLNLineStyleLayer) {
    layer.lineTranslation = NSExpression(
        forConstantValue: NSValue(cgVector: CGVector(dx: 2, dy: 4))
    )
    layer.predicate = NSPredicate(format: "kind != nil AND kind IN {'primary', 'secondary'}")
}
```

### Compound conditions in iOS case expressions

*Attribution: `2026-11-maplibre-maplibre-native-release-notes`.*

iOS 7.1.0 serializes `NSCompoundPredicate` conditions in multi-condition `case` expressions. An `all`, `any`, or `!` condition can now be used in those expressions. [Compound predicate serialization](https://github.com/maplibre/maplibre-native/issues/4872)

### Image corners and padding order

Give `MLNImageSource` a counterclockwise `MLNCoordinateQuad` when translating clockwise corners from style JSON. For array-valued padding constants, use `NSValue(uiEdgeInsets:)` with `UIEdgeInsets(top:left:bottom:right:)` and reorder the JSON values from top, right, bottom, left. [Style authoring guide](https://maplibre.org/maplibre-native/ios/latest/documentation/maplibre-native-for-ios/for_style_authors/)

### Formatted symbol text

When formatting parts of `MLNSymbolStyleLayer.text`, use the Swift attribute keys `.fontNamesAttribute`, `.fontScaleAttribute`, and `.fontColorAttribute` for `text-font`, `font-scale`, and `text-color`. [Style authoring guide](https://maplibre.org/maplibre-native/ios/latest/documentation/maplibre-native-for-ios/for_style_authors/)

## Camera controls and orientation

### Maximum camera bounds

*Attribution: `ios-6.10.0`.*

iOS 6.10.0 lets an app constrain the map camera to maximum geographic bounds. [Camera bounds](https://github.com/maplibre/maplibre-native/pull/2475)

### Quick-zoom direction

*Attribution: `ios-6.15.0`.*

iOS 6.16.0 adds an option to reverse the quick-zoom gesture’s direction. [Quick-zoom option](https://github.com/maplibre/maplibre-native/pull/3587)

### Configurable north snapping

*Attribution: `ios-6.20.0`.*

iOS 6.20.0 lets an app set how close the map bearing must be to north for a rotate gesture to snap it to north. [North-snap threshold](https://github.com/maplibre/maplibre-native/pull/3914)

### Navigation camera animation duration

*Attribution: `ios-6.15.0`.*

Starting in iOS 6.18.0, navigation can vary the duration of camera animations dynamically. [Camera animation change](https://github.com/maplibre/maplibre-native/pull/3568)

### Minimum pitch with camera padding

*Attribution: `2026-09-maplibre-maplibre-native-release-notes`.*

In iOS 6.30.0, the upper pitch limit computed with camera padding is clamped to at least the configured minimum pitch. [Pitch limit change](https://github.com/maplibre/maplibre-native/pull/4576)

### Heading compensation in window scenes

*Attribution: `2026-09-maplibre-maplibre-native-release-notes`.*

iOS 6.30.0 uses the window scene’s interface orientation for heading compensation. [Heading compensation change](https://github.com/maplibre/maplibre-native/pull/4548)

## Attribution and snapshot annotations

### Source attribution HTML

*Attribution: `ios-6.15.0`.*

Read the source’s attribution markup from `MLNSource.attributionHtmlString` starting in iOS 6.15.0. iOS 6.16.0 corrects the property’s nullability annotation. [Attribution property](https://github.com/maplibre/maplibre-native/pull/3502) · [Nullability correction](https://github.com/maplibre/maplibre-native/pull/3551)

### Hide attribution on iOS

*Attribution: `ios-6.20.0`.*

iOS 6.21.0 adds support for hiding attribution. [Attribution visibility](https://github.com/maplibre/maplibre-native/pull/3952)

### Snapshotter annotations

*Attribution: `ios-6.20.0`.*

Starting in iOS 6.21.0, apps can supply extra annotations to the snapshotter for inclusion in the generated image. [Snapshotter annotations](https://github.com/maplibre/maplibre-native/pull/3963)

## Observers, networking, and diagnostics

### Observer hooks

*Attribution: `ios-6.10.0`.*

iOS and macOS gain observer hooks in the iOS 6.12.0 release batch. [Observer hooks](https://github.com/maplibre/maplibre-native/pull/3245)

### Source-change event

*Attribution: `ios-6.10.0`.*

iOS 6.13.0 adds the missing `sourceDidChange` event so observers can receive source-change notifications. [Source-change event](https://github.com/maplibre/maplibre-native/pull/3421)

### Layer observer notifications for source changes

*Attribution: `ios-6.25.0`.*

Starting in iOS 6.28.0, a native layer observer is notified when the layer's source ID or source-layer changes. [Layer observer fix](https://github.com/maplibre/maplibre-native/pull/4372)

### Graphics backend event name

*Attribution: `2026-09-maplibre-maplibre-native-release-notes`.*

iOS 6.30.0 renames the `OpenGL` event to `GraphicsBackend`. Update any event filters that match the old name. [Event rename](https://github.com/maplibre/maplibre-native/pull/4515)

### Network delegate methods

*Attribution: `ios-6.20.0`.*

iOS 6.20.0 adds methods to the network delegate for apps that hook into SDK networking. [Network delegate change](https://github.com/maplibre/maplibre-native/pull/3917)

### Network response delegate callbacks

*Attribution: `ios-6.25.0`.*

Starting in iOS 6.28.0, `MLNNetworkConfiguration` forwards `didReceiveResponse` to its delegate, so apps that hook into SDK networking can receive response callbacks. [Delegate forwarding fix](https://github.com/maplibre/maplibre-native/pull/4393)

### Rendering statistics HUD

*Attribution: `ios-6.15.0`.*

iOS 6.15.0 adds a HUD for displaying map rendering statistics in the app. [Rendering statistics HUD](https://maplibre.org/maplibre-native/ios/latest/documentation/maplibre-native-for-ios/renderingstatisticshud)

## Offline packs and ambient caching

### Offline pack region identifiers

*Attribution: `ios-6.25.0`.*

Starting in iOS 6.25.0, apps can read the underlying offline region ID directly from an `MLNOfflinePack` property. [Offline region ID](https://github.com/maplibre/maplibre-native/pull/4161)

### Offline pack metadata and imports

Pass opaque app metadata as the context to `MLNOfflineStorage`’s `addPackForRegion:withContext:completionHandler:` to store it with the pack. After importing an offline database from a file or URL, call `reloadPacks` and use the refreshed `packs` collection. [Offline storage API](https://maplibre.org/maplibre-native/ios/latest/documentation/maplibre/mlnofflinestorage/) · [Offline pack API](https://maplibre.org/maplibre-native/ios/latest/documentation/maplibre/mlnofflinepack/)

### Preload and clear the ambient cache

Use `MLNOfflineStorage`’s `preloadData` to seed a URL response with data, modification and expiration dates, an ETag, and a revalidation flag. `clearAmbientCacheWithCompletionHandler:` preserves resources required by offline packs. [Offline storage header](https://github.com/maplibre/maplibre-native/blob/main/platform/darwin/src/MLNOfflineStorage.h)

### Volatile sources on iOS

*Attribution: `2026-11-maplibre-maplibre-native-release-notes`.*

Set `source.isVolatile = true` on an `MLNSource` in iOS 7.1.0 to keep its tiles out of the on-disk ambient cache. [Volatile sources](https://github.com/maplibre/maplibre-native/issues/4843)

### Offline pack invalidation completion

*Attribution: `2026-10-maplibre-maplibre-native-release-notes`.*

On iOS 7.0.0, `invalidatePack` completes after its database operation finishes and propagates any database error to the caller. [Offline invalidation completion](https://github.com/maplibre/maplibre-native/pull/4760)

### In-memory offline database reset

*Attribution: `2026-10-maplibre-maplibre-native-release-notes`.*

On iOS 7.0.0, resetting an in-memory offline database preserves a disk file with the same name. [In-memory reset behavior](https://github.com/maplibre/maplibre-native/pull/4720)
