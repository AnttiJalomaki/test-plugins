# Style and interoperability

## Shared-style support and SDK compatibility

### Root properties and pitch range

Check the Android and iOS SDK Support columns for each property and expression in a shared style. Both Native columns list the root properties `centerAltitude`, `roll`, and `state` and the global-state functionality as unsupported, and document a `pitch` range of 0–60°. [Root properties](https://maplibre.org/maplibre-style-spec/root/) · [Expressions](https://maplibre.org/maplibre-style-spec/expressions/)

For the release-specific camera roll guidance, see [Android](android.md#camera-roll-on-android) and [iOS](ios.md#camera-roll). For the root `state` property and `global-state` expression in Android 13.7.1 and iOS 7.0.0, see [global style state](#global-style-state-and-expression-driven-visibility). The support-column statement above describes the documentation columns.

### Glyph URLs in shared styles

Supply a `glyphs` URL for labels on Native Android and iOS, where omitting the URL to select local fonts is documented as unsupported. For styles shared with GL JS, its support column lists the root `font-faces` property as unsupported. [Glyphs and font faces](https://maplibre.org/maplibre-style-spec/root/)

### Canvas and video sources on iOS

The iOS SDK lists style sources of type `canvas` and `video` as unsupported. [iOS style authoring guide](https://maplibre.org/maplibre-native/ios/latest/documentation/maplibre-native-for-ios/for_style_authors/)

### iOS style and tile compatibility

Use iOS SDK 6.28.0 or later when your style requires rounded fill extrusions or your MLT tiles use FastPFOR. Use 6.29.0 or later for styles that rely on `split`, `join`, Unicode string expression behavior, or alpha in HSL colors. [iOS 6.28.0](https://github.com/maplibre/maplibre-native/releases/tag/ios-v6.28.0) · [iOS 6.29.0](https://github.com/maplibre/maplibre-native/releases/tag/ios-v6.29.0)

## Source updates, feature state, and tile selection

Batch attribution: `android-11.8.0`, `ios-6.15.0`, `android-13.0.0`, `2026-09-maplibre-maplibre-native-release-notes`, `android-13.5.0`, `android-12.0.0`, `ios-6.20.0`, `2026-10-maplibre-maplibre-native-release-notes`, `2026-11-maplibre-maplibre-native-release-notes`.

### Minimum points per GeoJSON cluster

Android 11.12.0 and iOS 6.17.0 support `clusterMinPoints` on GeoJSON sources. It sets the minimum number of points needed to form a cluster. [Change](https://github.com/maplibre/maplibre-native/pull/3601)

### Complete vector-tile feature-state updates

Android 11.10.2 and iOS 6.15.0 fix incomplete application of feature-state updates to vector-tile layers. [Fix](https://github.com/maplibre/maplibre-native/pull/3406)

### Feature-state APIs

Android 13.4.0 and iOS 6.30.0 expose feature-state APIs to change how individual features are styled without replacing source data. The Node 5.0.0 release exposes feature-state APIs for rendering styles that depend on per-feature state. [Feature state](https://github.com/maplibre/maplibre-native/pull/4219) · [Feature-state API](https://github.com/maplibre/maplibre-native/pull/4420) · [Feature-state support](https://github.com/mapbox/mapbox-gl-native/pull/15480)

### Repainting feature-state-driven symbols (android-13.5.0)

Changing feature state now repaints symbols whose paint properties depend on that state. [Symbol repaint behavior](https://github.com/maplibre/maplibre-native/pull/4445)

### Style JSON cancels pending style requests

Starting in Android 12.3.0 and iOS 6.22.0, loading a style from JSON cancels a pending style request. [Style request cancellation](https://github.com/maplibre/maplibre-native/pull/3989)

### MLT vector tiles and FastPFOR

Vector tile sources can read MapLibre Tile (MLT) format starting in Android 12.1.0 and iOS 6.20.0. Android 13.4.0 also reads MLT vector tiles that use FastPFOR encodings. [MLT support](https://github.com/maplibre/maplibre-native/pull/3246) · [FastPFOR support](https://github.com/maplibre/maplibre-native/pull/4146)

### Raster DEM encoding overrides

Android 11.13.1 and iOS 6.18.1 fix `raster-dem` sources to honor the encoding override specified in style JSON. [Fix](https://github.com/maplibre/maplibre-native/pull/3570)

### Raster DEM zoom selection

Android 13.7.1 and iOS 7.0.0 select `raster-dem` tiles at the rounded zoom level, matching ordinary raster sources. [DEM zoom selection](https://github.com/maplibre/maplibre-native/pull/4650)

### Raster TileJSON zoom overrides and validation

In Android 13.8.0, inline `minzoom` and `maxzoom` on a `raster` or `raster-dem` source with a `url` take precedence over the values in TileJSON. Invalid zoom bounds now reject the source, as does an invalid `encoding` on a `raster-dem` source. [Raster source validation](https://github.com/maplibre/maplibre-native/pull/4557)

### Tile level-of-detail and idle-map updates

Android 11.10.0 adds controls for tile level-of-detail selection. [Tile LOD controls](https://github.com/maplibre/maplibre-native/pull/2958)

In Android 13.8.0, `MapLibreMap.setPrefetchZoomDelta()` and the `setTileLod…()` setters take effect even when the map is idle. In iOS 7.1.0, this also applies to `MLNMapView.prefetchesTiles` and the `tileLod…` properties. [Tile settings updates](https://github.com/maplibre/maplibre-native/pull/4678)

## Global state, expressions, and colors

Batch attribution: `2026-10-maplibre-maplibre-native-release-notes`, `2026-09-maplibre-maplibre-native-release-notes`, `android-13.5.0`, `2026-11-maplibre-maplibre-native-release-notes`.

### Global style state and expression-driven visibility

Android 13.7.1 and iOS 7.0.0 support the root `state` property and the `global-state` expression. Android exposes `setGlobalStateProperty()` and `getGlobalState()` on `Style` and `MapSnapshotter`, plus `Expression.globalState()`. iOS exposes `-[MLNStyle setGlobalStateValue:forProperty:]` and `MLNStyle.globalState`. On Android, you can also set layer visibility with `PropertyFactory.visibility(Expression)` and read it with `Layer.getVisibilityExpression()`. [Global state and visibility](https://github.com/maplibre/maplibre-native/pull/4516)

```json
{
  "version": 8,
  "sources": {},
  "state": { "show-background": { "default": true } },
  "layers": [{
    "id": "background",
    "type": "background",
    "layout": {
      "visibility": ["case", ["global-state", "show-background"], "visible", "none"]
    }
  }]
}
```

### Semiliteral expression

Native core and the mobile SDKs add the `semiliteral` expression. Styles using it require iOS 6.31.0 or later on iOS. [Expression support](https://github.com/maplibre/maplibre-native/pull/4604)

### Split and join expressions (android-13.5.0)

Style expressions can use `split` to turn a delimited string into an array and `join` to combine an array of strings using a separator. [Expression support](https://github.com/maplibre/maplibre-native/pull/4463)

### Unicode string expressions (android-13.5.0)

String expressions now operate on Unicode text. When working with multibyte text, string lengths and positions can differ from counts and offsets in UTF-8 bytes. [Unicode behavior](https://github.com/maplibre/maplibre-native/pull/4344)

### Alpha in HSL colors (android-13.5.0)

HSL style colors can include an alpha component to control opacity. [HSL alpha support](https://github.com/maplibre/maplibre-native/pull/4435)

### LAB and HCL color interpolation

Android 13.7.1 and iOS 7.0.0 support `interpolate-lab` and `interpolate-hcl` for color ramps. On Android, use style JSON or pass the JSON expression to `Expression.raw()`. [Color interpolation support](https://github.com/maplibre/maplibre-native/pull/4668)

```json
{
  "fill-color": ["interpolate-hcl", ["linear"], ["zoom"], 5, "#3b4cc0", 12, "#b40426"]
}
```

### Nested values in Android literal expressions

In Android 13.7.1, converting a JSON expression to an Android `Expression` supports nested arrays and objects inside `literal`, as in `["literal", {"route": {"stops": [1, 2]}}]`. [Nested literal conversion](https://github.com/maplibre/maplibre-native/pull/4604)

### Default values for failed zoom expressions

In Android 13.7.1, a zoom-dependent property expression that fails to evaluate falls back to the property’s default in the style specification. [Expression fallback](https://github.com/maplibre/maplibre-native/pull/4516)

### Invalid UTF-8 in style expressions

In Android 13.7.1, a `collator` comparison against invalid UTF-8 yields an expression evaluation error. The release also handles malformed UTF-8 locale strings in `collator` and `number-format` without crashing. [Invalid UTF-8 handling](https://github.com/maplibre/maplibre-native/pull/4745)

### Compound conditions in iOS case expressions

iOS 7.1.0 serializes `NSCompoundPredicate` conditions in multi-condition `case` expressions. An `all`, `any`, or `!` condition can now be used in those expressions. [Compound predicate serialization](https://github.com/maplibre/maplibre-native/issues/4872)

### Whole-number RGB channels in style values

Android 13.8.0 color property getters serialize RGB channels as integers on the 0–255 scale. iOS 7.1.0 rounds RGB channels to that scale when serializing an `MLNColor` used in a style value or expression. [Color serialization](https://github.com/maplibre/maplibre-native/pull/4967)

### Android zoom interpolation

For an Android `FillLayer`, pass the zoom input and `Expression.stop` values to `Expression.interpolate`, wrapping the Android color integers with `Expression.color`. The SDK sends the result to the Native core parser, so the operator must be supported by the core shipped with the app. [Native expression guide](https://maplibre.org/maplibre-native/docs/book/design/expressions.html)

```java
import android.graphics.Color;
import org.maplibre.android.style.expressions.Expression;
import org.maplibre.android.style.layers.FillLayer;
import org.maplibre.android.style.layers.PropertyFactory;

class ZoomColors {
    static void apply(FillLayer layer) {
        layer.setProperties(PropertyFactory.fillColor(Expression.interpolate(
            Expression.exponential(0.5f), Expression.zoom(),
            Expression.stop(1.0f, Expression.color(Color.RED)),
            Expression.stop(5.0f, Expression.color(Color.BLUE))
        )));
    }
}
```

## Layer rendering, patterns, and image updates

Batch attribution: `ios-6.20.0`, `android-13.0.0`, `ios-6.25.0`, `2026-11-maplibre-maplibre-native-release-notes`, `2026-10-maplibre-maplibre-native-release-notes`, `node-6.1.0`.

### Color-relief layers and ordering above fills

The `color-relief` layer type maps elevation values to colors. Support starts in iOS 6.24.0, Android 13.0.0, and Node 6.4.0. Color-relief and hillshade layers remain visible above fill layers with the fixes in Android 13.0.1 on Vulkan, iOS 6.25.0 on Metal, and Node 6.4.1 on macOS Metal. [Color-relief support](https://github.com/maplibre/maplibre-native/pull/3965) · [Vulkan rendering fix](https://github.com/maplibre/maplibre-native/pull/4166)

### Rounded fill extrusions

Android 13.4.0 adds a fill-extrusion style property for rounding building corners. [Rounded corners](https://github.com/maplibre/maplibre-native/pull/4343)

### Rounded polygon fills

Android 13.8.0 and iOS 7.1.0 add `fill-rounded-corner-distance` on `fill` layers. The distance is in meters along each edge from the corner to where the curve starts. In native code, use Android’s `PropertyFactory.fillRoundedCornerDistance()` or iOS’s `MLNFillStyleLayer.fillRoundedCornerDistance`. [Rounded polygon fills](https://github.com/maplibre/maplibre-native/pull/4670)

```json
{
  "paint": {
    "fill-rounded-corner-distance": 10
  }
}
```

### SDF fill pattern tinting

On Android 13.7.1 and iOS 7.0.0, set `fill-pattern` to an SDF image and use `fill-color` to tint it. On Android, the tint can be data-driven. [SDF fill support](https://github.com/maplibre/maplibre-native/pull/4551)

### Line pattern sizing

Android 13.7.1 and iOS 7.0.0 match MapLibre GL JS’s `line-pattern` image sizing. Recheck sprite dimensions if you scaled images to compensate for the previous enlargement and stretching along the line. [Line pattern sizing change](https://github.com/maplibre/maplibre-native/pull/4726)

### Gradients on dashed lines

iOS 7.0.0 and Android 13.8.0 render dashed lines with the gradient when a layer sets both `line-gradient` and `line-dasharray`. [Dashed gradient rendering](https://github.com/maplibre/maplibre-native/pull/4725)

### Runtime transition updates

Android 13.7.1 and iOS 7.0.0 apply changes to layer and style transition options at runtime. On Android this includes calls such as `setFillColorTransition()` and `Style.setTransition()`. [Transition updates](https://github.com/maplibre/maplibre-native/pull/4677)

### Exclusive upper zoom limit

In Android 13.8.0 and iOS 7.1.0, background, raster, hillshade, color-relief, and custom layers are hidden at the exact upper zoom limit set by `maxzoom` in style JSON or `maximumZoomLevel` on iOS. [Layer zoom limits](https://github.com/maplibre/maplibre-native/pull/4766)

### Replacing a style image by name

Android 13.8.0 and iOS 7.1.0 display the new image when you replace a style image under the same name, including when a GeoJSON source is updated synchronously. [Image replacement](https://github.com/maplibre/maplibre-native/pull/4543)

### Rendering after source and image changes

In Android 13.8.0 and iOS 7.1.0, the renderer picks up a source added after a layer already references it. Removing a source or style image also triggers a renderer update without another style change. [Style update behavior](https://github.com/maplibre/maplibre-native/pull/4676)

### Sprite text-fit properties (node-6.1.0)

Sprite entries support `textFitWidth` and `textFitHeight` to control how icons fit text along each axis. [Sprite text-fit properties](https://maplibre.org/maplibre-style-spec/sprite/#text-fit-properties)

### Image sources across world copies

On `main`, `ImageSource` overlays now render across wrapped copies of the world. [ImageSource rendering change](https://github.com/maplibre/maplibre-native/pull/4508)

### Screen coordinates across the antimeridian

Android 13.8.0 and iOS 7.1.0 report a wrapped camera longitude after pinch-zooming across the antimeridian. Android’s `Projection.toScreenLocation()` and iOS’s `-[MLNMapView convertCoordinate:toPointToView:]` also project onto the visible world copy during a fling or fly-to across it. [Coordinate wrapping](https://github.com/maplibre/maplibre-native/pull/4746) · [Animated crossings](https://github.com/maplibre/maplibre-native/pull/4776)

## Fonts, label layout, and glyph requests

Batch attribution: `android-11.8.0`, `ios-6.15.0`, `2026-09-maplibre-maplibre-native-release-notes`, `2026-11-maplibre-maplibre-native-release-notes`, `android-13.0.0`.

### Font faces, text shaping, and fallback

Android 11.13.0 and iOS 6.18.0 support the style's `font-faces` property, including HarfBuzz text shaping and font fallback. Node 6.2.0 supports the root `font-faces` property for text shaping and font fallback. [Style spec](https://maplibre.org/maplibre-style-spec/font-faces/) · [Font support](https://github.com/maplibre/maplibre-native/pull/3611)

### Local CJK glyph resolution

Android 13.4.0 and iOS 6.28.0 render locally generated CJK glyphs at twice the previous texture resolution, which can sharpen labels drawn with local CJK fonts. [Glyph rendering change](https://github.com/maplibre/maplibre-native/pull/4304)

### Upright digits and short codes in CJK labels

Android 13.6.1 and iOS 6.30.0 keep digits and short codes upright in CJK line labels. [Label orientation change](https://github.com/maplibre/maplibre-native/pull/4566)

### Label wrapping at opening parentheses

In Android 13.6.1 and iOS 6.30.0, a line break at an opening parenthesis places the parenthesis at the start of the next line. [Label wrapping change](https://github.com/maplibre/maplibre-native/pull/4553)

### Failed glyph ranges

If a glyph range request fails, Android 13.8.0 and iOS 7.1.0 render the tile with the glyphs available. The SDK retries the range when another tile needs it. [Glyph loading and retry](https://github.com/maplibre/maplibre-native/pull/4837)

### Icon offsets on pitched maps

Android 13.1.0 disables icon scaling with offsets, changing how offset icons appear when the map is pitched. [Icon scaling change](https://github.com/maplibre/maplibre-native/pull/3928)

## Typed iOS style authoring

### Runtime source options

When using inline tile URL templates, set `scheme` with `MLNTileSourceOptionTileCoordinateSystem` and `bounds` with `MLNTileSourceOptionCoordinateBounds`. For `MLNShapeSource`, the option keys for `clusterMaxZoom` and `lineMetrics` are `MLNShapeSourceOptionMaximumZoomLevelForClustering` and `MLNShapeSourceOptionLineDistanceMetrics`. [Style authoring guide](https://maplibre.org/maplibre-native/ios/latest/documentation/maplibre-native-for-ios/for_style_authors/)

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

### Image corners and padding order

Give `MLNImageSource` a counterclockwise `MLNCoordinateQuad` when translating clockwise corners from style JSON. For array-valued padding constants, use `NSValue(uiEdgeInsets:)` with `UIEdgeInsets(top:left:bottom:right:)` and reorder the JSON values from top, right, bottom, left. [Style authoring guide](https://maplibre.org/maplibre-native/ios/latest/documentation/maplibre-native-for-ios/for_style_authors/)

### Formatted symbol text

When formatting parts of `MLNSymbolStyleLayer.text`, use the Swift attribute keys `.fontNamesAttribute`, `.fontScaleAttribute`, and `.fontColorAttribute` for `text-font`, `font-scale`, and `text-color`. [Style authoring guide](https://maplibre.org/maplibre-native/ios/latest/documentation/maplibre-native-for-ios/for_style_authors/)
