# Styles, Sources, and Interoperability

## Root support tables and version-specific global state

### Root properties and pitch range

Check the Android and iOS SDK Support columns for each property and expression in a shared style. Both Native columns list the root properties `centerAltitude`, `roll`, and `state` and the global-state functionality as unsupported, and document a `pitch` range of 0–60°. [Root properties](https://maplibre.org/maplibre-style-spec/root/) · [Expressions](https://maplibre.org/maplibre-style-spec/expressions/)

### Global style state and expression-driven visibility

*Attribution: `2026-10-maplibre-maplibre-native-release-notes`.*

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

## PMTiles, packaged assets, and resource requests

### PMTiles support and XYZ metadata

*Attribution: `android-11.8.0`, `ios-6.10.0`, `node-6.1.0`.*

Android 11.8.0 supports PMTiles archives. Node 6.1.0 can render styles that use PMTiles archives as tile sources. iOS 6.10.0 supports PMTiles through the `pmtiles://` URL scheme. Starting in Android 11.8.8 and iOS 6.14.0, PMTiles metadata always reports the XYZ tile scheme. [PMTiles support](https://github.com/maplibre/maplibre-native/pull/2882) · [XYZ metadata](https://github.com/maplibre/maplibre-native/pull/3403)

```json
{
  "type": "vector",
  "url": "pmtiles://https://example.com/tiles.pmtiles"
}
```

### PMTiles ambient caching

*Attribution: `android-13.0.0`.*

Starting in Android 13.3.0, PMTiles sources can use the SDK's ambient cache for resources fetched during normal map use. [PMTiles caching](https://github.com/maplibre/maplibre-native/pull/4290)

### PMTiles metadata errors

*Attribution: `android-13.0.0`.*

Starting in Android 13.4.0, a failure to decompress PMTiles metadata is reported as an error response. [Metadata error handling](https://github.com/maplibre/maplibre-native/pull/4399)

### PMTiles tile compression

If compressed tiles from a PMTiles archive fail to load on an earlier Node release, try 6.4.1, which updates how PMTiles tile compression is handled. [Compression fix](https://github.com/maplibre/maplibre-native/pull/4159)

### PMTiles packaged in an Android APK

*Attribution: `2026-10-maplibre-maplibre-native-release-notes`.*

On Android 13.7.1, put a PMTiles archive in the APK’s `assets/` directory and reference it with a `pmtiles://asset://` source URL. [Packaged PMTiles support](https://github.com/maplibre/maplibre-native/pull/4602)

```json
{
  "type": "vector",
  "url": "pmtiles://asset://offline/tiles.pmtiles"
}
```

### Byte-range reads for packaged assets

*Attribution: `android-11.8.0`, `ios-6.10.0`.*

Starting in 11.8.8, the Android asset file source supports reading byte ranges from packaged assets, which makes it possible to read parts of an archive without loading the entire file.

Starting in iOS 6.14.0, `AssetFileSource` can read byte ranges from packaged assets. [Range requests](https://github.com/maplibre/maplibre-native/pull/3404)

### Android asset file URIs

*Attribution: `2026-10-maplibre-maplibre-native-release-notes`.*

Android 13.7.1 accepts APK asset URIs such as `file:///android_asset/styles/offline.json`, including URIs returned by Compose Multiplatform’s `Res.getUri()`. [Android asset URI support](https://github.com/maplibre/maplibre-native/pull/4501)

### Literal percent signs in local resource paths

*Attribution: `2026-11-maplibre-maplibre-native-release-notes`.*

Android 13.8.0 and iOS 7.1.0 preserve a `%` that is not followed by two hexadecimal digits in `file://` and `mbtiles://` URLs, as in `file:///data/100%.json`. Android applies the same rule to `asset://` URLs. [Local URL decoding](https://github.com/maplibre/maplibre-native/pull/4926)

### Local file request errors

*Attribution: `2026-11-maplibre-maplibre-native-release-notes`.*

In Android 13.8.0 and iOS 7.1.0, failed `file://` requests for missing files or unreadable directories report `Cannot find file <path>` or `Cannot read directory <path>`. On Android this also applies to `asset://` requests. [Local request errors](https://github.com/maplibre/maplibre-native/pull/4930)

### Expired HTTP rate-limit headers

*Attribution: `2026-11-maplibre-maplibre-native-release-notes`.*

Android 13.8.0 and iOS 7.1.0 retry a rate-limited resource request immediately if the time specified by `Retry-After` or `X-RateLimit-Reset` has already passed. [Rate-limit retries](https://github.com/maplibre/maplibre-native/pull/4923)

## Vector, raster, GeoJSON, and image sources

### MLT vector tiles

*Attribution: `android-12.0.0`, `ios-6.20.0`.*

Android 12.1.0 and iOS 6.20.0 support reading MapLibre Tile (MLT)-format tiles in vector tile sources. [MLT support](https://github.com/maplibre/maplibre-native/pull/3246)

### FastPFOR-encoded MLT tiles

*Attribution: `android-13.0.0`.*

Android 13.4.0 can read MapLibre Tile (MLT) vector tiles that use FastPFOR encodings. [FastPFOR support](https://github.com/maplibre/maplibre-native/pull/4146)

### Binary vector tile delivery

*Attribution: `android-13.5.0`.*

The native core exposes `CustomVectorSource` for supplying vector tiles as binary data. [Binary tile source](https://github.com/maplibre/maplibre-native/pull/4377)

### Minimum points per GeoJSON cluster

*Attribution: `android-11.8.0`, `ios-6.15.0`.*

Android 11.12.0 and iOS 6.17.0 add the `clusterMinPoints` option on GeoJSON sources. It sets the minimum number of points needed to form a cluster. [Clustering option](https://github.com/maplibre/maplibre-native/pull/3601)

### Raster DEM encoding overrides

*Attribution: `android-11.8.0`, `ios-6.15.0`.*

Android 11.13.1 and iOS 6.18.1 fix `raster-dem` sources to honor the encoding override specified in style JSON. [Encoding override fix](https://github.com/maplibre/maplibre-native/pull/3570)

### Raster DEM zoom selection

*Attribution: `2026-10-maplibre-maplibre-native-release-notes`.*

Android 13.7.1 and iOS 7.0.0 select `raster-dem` tiles at the rounded zoom level, matching ordinary raster sources. [DEM zoom selection](https://github.com/maplibre/maplibre-native/pull/4650)

### Raster TileJSON zoom overrides and validation

*Attribution: `2026-11-maplibre-maplibre-native-release-notes`.*

In Android 13.8.0, inline `minzoom` and `maxzoom` on a `raster` or `raster-dem` source with a `url` take precedence over the values in TileJSON. Invalid zoom bounds now reject the source, as does an invalid `encoding` on a `raster-dem` source. [Raster source validation](https://github.com/maplibre/maplibre-native/pull/4557)

### Canvas and video sources on iOS

The iOS SDK lists style sources of type `canvas` and `video` as unsupported. [iOS style authoring guide](https://maplibre.org/maplibre-native/ios/latest/documentation/maplibre-native-for-ios/for_style_authors/)

### Image sources across world copies

On `main`, `ImageSource` overlays now render across wrapped copies of the world. [ImageSource rendering change](https://github.com/maplibre/maplibre-native/pull/4508)

### Cancelled custom geometry requests

*Attribution: `2026-11-maplibre-maplibre-native-release-notes`.*

In Android 13.8.0 and iOS 7.1.0, custom geometry source callbacks are skipped for tiles whose requests have already been cancelled. [Tile cancellation](https://github.com/maplibre/maplibre-native/pull/4815)

## Feature state and runtime style updates

### Feature-state APIs

*Attribution: `android-13.0.0`, `2026-09-maplibre-maplibre-native-release-notes`.*

Android 13.4.0 adds feature state. Use it to change how individual features are styled without replacing source data. [Feature state](https://github.com/maplibre/maplibre-native/pull/4219)

iOS 6.30.0 exposes a feature-state API so apps can change the styling of individual features without replacing source data. [Feature-state API](https://github.com/maplibre/maplibre-native/pull/4420)

The 5.0.0 Node release exposes feature-state APIs for rendering styles that depend on per-feature state. [Feature-state support](https://github.com/mapbox/mapbox-gl-native/pull/15480)

### Complete vector-tile feature-state updates

*Attribution: `android-11.8.0`, `ios-6.15.0`.*

Android 11.10.2 and iOS 6.15.0 fix incomplete application of feature-state updates to vector-tile layers. [Feature-state fix](https://github.com/maplibre/maplibre-native/pull/3406)

### Repainting feature-state-driven symbols

*Attribution: `android-13.5.0`.*

Changing feature state now repaints symbols whose paint properties depend on that state. [Symbol repaint behavior](https://github.com/maplibre/maplibre-native/pull/4445)

### Loading style JSON cancels pending requests

*Attribution: `android-12.0.0`, `ios-6.20.0`.*

Starting in Android 12.3.0 and iOS 6.22.0, loading a style from JSON cancels a pending style request. [Style request cancellation](https://github.com/maplibre/maplibre-native/pull/3989)

### Replacing a style image by name

*Attribution: `2026-11-maplibre-maplibre-native-release-notes`.*

Android 13.8.0 and iOS 7.1.0 display the new image when you replace a style image under the same name, including when a GeoJSON source is updated synchronously. [Image replacement](https://github.com/maplibre/maplibre-native/pull/4543)

### Rendering after source and image changes

*Attribution: `2026-11-maplibre-maplibre-native-release-notes`.*

In Android 13.8.0 and iOS 7.1.0, the renderer picks up a source added after a layer already references it. Removing a source or style image also triggers a renderer update without another style change. [Style update behavior](https://github.com/maplibre/maplibre-native/pull/4676)

### Runtime transition updates

*Attribution: `2026-10-maplibre-maplibre-native-release-notes`.*

Android 13.7.1 and iOS 7.0.0 apply changes to layer and style transition options at runtime. On Android this includes calls such as `setFillColorTransition()` and `Style.setTransition()`. [Transition updates](https://github.com/maplibre/maplibre-native/pull/4677)

## Expression and color compatibility

### iOS style and tile compatibility

Use iOS SDK 6.28.0 or later when your style requires rounded fill extrusions or your MLT tiles use FastPFOR. Use 6.29.0 or later for styles that rely on `split`, `join`, Unicode string expression behavior, or alpha in HSL colors. [iOS 6.28.0](https://github.com/maplibre/maplibre-native/releases/tag/ios-v6.28.0) · [iOS 6.29.0](https://github.com/maplibre/maplibre-native/releases/tag/ios-v6.29.0)

### Split and join expressions

*Attribution: `android-13.5.0`.*

Style expressions can use `split` to turn a delimited string into an array and `join` to combine an array of strings using a separator. [Expression support](https://github.com/maplibre/maplibre-native/pull/4463)

### Unicode string expressions

*Attribution: `android-13.5.0`.*

String expressions now operate on Unicode text. When working with multibyte text, string lengths and positions can differ from counts and offsets in UTF-8 bytes. [Unicode behavior](https://github.com/maplibre/maplibre-native/pull/4344)

### Alpha in HSL colors

*Attribution: `android-13.5.0`.*

HSL style colors can include an alpha component to control opacity. [HSL alpha support](https://github.com/maplibre/maplibre-native/pull/4435)

### Semiliteral expression

*Attribution: `2026-09-maplibre-maplibre-native-release-notes`.*

Native core and the mobile SDKs add the `semiliteral` expression. Styles using it require iOS 6.31.0 or later on iOS. [Expression support](https://github.com/maplibre/maplibre-native/pull/4604)

### LAB and HCL color interpolation

*Attribution: `2026-10-maplibre-maplibre-native-release-notes`.*

Android 13.7.1 and iOS 7.0.0 support `interpolate-lab` and `interpolate-hcl` for color ramps. On Android, use style JSON or pass the JSON expression to `Expression.raw()`. [Color interpolation support](https://github.com/maplibre/maplibre-native/pull/4668)

```json
{
  "fill-color": ["interpolate-hcl", ["linear"], ["zoom"], 5, "#3b4cc0", 12, "#b40426"]
}
```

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

### Nested values in Android literal expressions

*Attribution: `2026-10-maplibre-maplibre-native-release-notes`.*

In Android 13.7.1, converting a JSON expression to an Android `Expression` supports nested arrays and objects inside `literal`, as in `["literal", {"route": {"stops": [1, 2]}}]`. [Nested literal conversion](https://github.com/maplibre/maplibre-native/pull/4604)

### Default values for failed zoom expressions

*Attribution: `2026-10-maplibre-maplibre-native-release-notes`.*

In Android 13.7.1, a zoom-dependent property expression that fails to evaluate falls back to the property’s default in the style specification. [Expression fallback](https://github.com/maplibre/maplibre-native/pull/4516)

### Invalid UTF-8 in style expressions

*Attribution: `2026-10-maplibre-maplibre-native-release-notes`.*

In Android 13.7.1, a `collator` comparison against invalid UTF-8 yields an expression evaluation error. The release also handles malformed UTF-8 locale strings in `collator` and `number-format` without crashing. [Invalid UTF-8 handling](https://github.com/maplibre/maplibre-native/pull/4745)

### Whole-number RGB channels in style values

*Attribution: `2026-11-maplibre-maplibre-native-release-notes`.*

Android 13.8.0 color property getters serialize RGB channels as integers on the 0–255 scale. iOS 7.1.0 rounds RGB channels to that scale when serializing an `MLNColor` used in a style value or expression. [Color serialization](https://github.com/maplibre/maplibre-native/pull/4967)

### Style parse error context

*Attribution: `android-13.5.0`.*

Style parse errors identify the affected layer or property in log output. [Parse error logging](https://github.com/maplibre/maplibre-native/pull/4292)

## Layer appearance, patterns, and zoom limits

### Color-relief support and visibility above fill layers

*Attribution: `ios-6.20.0`, `android-13.0.0`, `ios-6.25.0`.*

iOS 6.24.0 adds support for color-relief layers, which map elevation values to colors. [Color-relief support](https://github.com/maplibre/maplibre-native/pull/3965)

Android 13.0.0 adds support for the `color-relief` layer type. Android 13.0.1 fixes color-relief and hillshade layers disappearing above fill layers on Vulkan. [Layer support](https://github.com/maplibre/maplibre-native/pull/3965) · [Vulkan rendering fix](https://github.com/maplibre/maplibre-native/pull/4166)

Starting in iOS 6.25.0, color-relief and hillshade layers remain visible on Metal when placed above fill layers in the style. [Rendering fix](https://github.com/maplibre/maplibre-native/pull/4166)

The Node binding supports the `color-relief` layer type starting in 6.4.0. For styles that place color-relief or hillshade above fill layers on macOS Metal, 6.4.1 fixes those layers disappearing. [Layer support](https://github.com/maplibre/maplibre-native/pull/3965) · [Rendering fix](https://github.com/maplibre/maplibre-native/pull/4166)

### Rounded fill extrusions

*Attribution: `android-13.0.0`.*

Android 13.4.0 adds a fill-extrusion style property for rounding building corners. [Rounded corners](https://github.com/maplibre/maplibre-native/pull/4343)

### Rounded polygon fills

*Attribution: `2026-11-maplibre-maplibre-native-release-notes`.*

Android 13.8.0 and iOS 7.1.0 add `fill-rounded-corner-distance` on `fill` layers. The distance is in meters along each edge from the corner to where the curve starts. In native code, use Android’s `PropertyFactory.fillRoundedCornerDistance()` or iOS’s `MLNFillStyleLayer.fillRoundedCornerDistance`. [Rounded polygon fills](https://github.com/maplibre/maplibre-native/pull/4670)

```json
{
  "paint": {
    "fill-rounded-corner-distance": 10
  }
}
```

### SDF fill pattern tinting

*Attribution: `2026-10-maplibre-maplibre-native-release-notes`.*

On Android 13.7.1 and iOS 7.0.0, set `fill-pattern` to an SDF image and use `fill-color` to tint it. On Android, the tint can be data-driven. [SDF fill support](https://github.com/maplibre/maplibre-native/pull/4551)

### Line pattern sizing

*Attribution: `2026-10-maplibre-maplibre-native-release-notes`.*

Android 13.7.1 and iOS 7.0.0 match MapLibre GL JS’s `line-pattern` image sizing. Recheck sprite dimensions if you scaled images to compensate for the previous enlargement and stretching along the line. [Line pattern sizing change](https://github.com/maplibre/maplibre-native/pull/4726)

### Gradients on dashed lines

*Attribution: `2026-10-maplibre-maplibre-native-release-notes`, `2026-11-maplibre-maplibre-native-release-notes`.*

On iOS 7.0.0, a line using both `line-gradient` and `line-dasharray` renders with the gradient. Android 13.8.0 renders the dashes using `line-gradient` when a layer sets both properties. [Dashed gradient rendering](https://github.com/maplibre/maplibre-native/pull/4725)

### Exclusive upper zoom limit

*Attribution: `2026-11-maplibre-maplibre-native-release-notes`.*

In Android 13.8.0 and iOS 7.1.0, background, raster, hillshade, color-relief, and custom layers are hidden at the exact upper zoom limit set by `maxzoom` in style JSON or `maximumZoomLevel` on iOS. [Layer zoom limits](https://github.com/maplibre/maplibre-native/pull/4766)

### Icon offsets on pitched maps

*Attribution: `android-13.0.0`.*

Android 13.1.0 disables icon scaling with offsets, changing how offset icons appear when the map is pitched. [Icon scaling change](https://github.com/maplibre/maplibre-native/pull/3928)

### Sprite text-fit properties

*Attribution: `node-6.1.0`.*

Sprite entries support `textFitWidth` and `textFitHeight` to control how icons fit text along each axis. [Sprite text-fit properties](https://maplibre.org/maplibre-style-spec/sprite/#text-fit-properties)

## Glyphs, fonts, and label layout

### Glyph URLs in shared styles

Supply a `glyphs` URL for labels on Native Android and iOS, where omitting the URL to select local fonts is documented as unsupported. For styles shared with GL JS, its support column lists the root `font-faces` property as unsupported. [Glyphs and font faces](https://maplibre.org/maplibre-style-spec/root/)

### Font faces, text shaping, and fallback

*Attribution: `android-11.8.0`, `ios-6.15.0`.*

Android 11.13.0 and iOS 6.18.0 support the style's `font-faces` property for text shaping and font fallback using HarfBuzz. Starting in 6.2.0, the Node binding supports the root `font-faces` property for text shaping and font fallback. [Style spec](https://maplibre.org/maplibre-style-spec/font-faces/) · [Node font support](https://github.com/maplibre/maplibre-native/pull/3611)

### Local CJK glyph resolution

Android 13.4.0 and iOS 6.28.0 render locally generated CJK glyphs at twice the previous texture resolution, which can sharpen labels drawn with local CJK fonts. [Glyph rendering change](https://github.com/maplibre/maplibre-native/pull/4304)

### Upright digits and short codes in CJK labels

*Attribution: `2026-09-maplibre-maplibre-native-release-notes`.*

Android 13.6.1 and iOS 6.30.0 keep digits and short codes upright in CJK line labels. [Label orientation change](https://github.com/maplibre/maplibre-native/pull/4566)

### Label wrapping at opening parentheses

*Attribution: `2026-09-maplibre-maplibre-native-release-notes`.*

In Android 13.6.1 and iOS 6.30.0, a line break at an opening parenthesis places the parenthesis at the start of the next line. [Label wrapping change](https://github.com/maplibre/maplibre-native/pull/4553)

### Failed glyph ranges

*Attribution: `2026-11-maplibre-maplibre-native-release-notes`.*

If a glyph range request fails, Android 13.8.0 and iOS 7.1.0 render the tile with the glyphs available. The SDK retries the range when another tile needs it. [Glyph loading and retry](https://github.com/maplibre/maplibre-native/pull/4837)
