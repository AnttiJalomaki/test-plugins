# Styles, projections, and rendering

## Style loading, editing, and images

### Style layer references

(changelog-part-003)

In 0.26.0, layer references are calculated automatically. Replace user-specified `ref` layers with explicit layer definitions in the style JSON.

### Automatic batching of style edits

(changelog-part-003)

In 0.17.0, remove `map.batch()` and call style setters such as `setFilter()` and `setPaintProperty()` directly. The map batches style mutations and applies them once per frame.

### Style class methods

(changelog-part-003)

In 0.6.0, call `addClass()`, `removeClass()`, `setClasses()`, `hasClass()`, and `getClasses()` on the map. `Style#cascade` becomes private.

### Style specification migration

(changelog-part-003)

Releases 0.3.0, 0.4.0, 0.6.0, and 0.10.0 expect style versions 5, 6, 7, and 8 respectively. Use `gl-style-migrate` to upgrade styles for the target release.

### Transforming a replacement style

(changelog-part-002)

In 3.0.0, `map.setStyle()` can take a `transformStyle` callback that receives the previous and incoming styles and returns the style to apply. It also works on a map created without an initial style.

```js
map.setStyle(nextStyle, {
    transformStyle: (_previous, incoming) => ({...incoming, name: 'Local map'})
});
```

### Transforming the initial style

(2026-10-maplibre-gl-release-notes)

In 6.16.0, pass a `transformStyle` callback to the map constructor to modify the initial style before it is applied. For example, `new maplibregl.Map({container: 'map', style, transformStyle: (_previous, incoming) => ({...incoming, name: 'Local map'})})` sets the incoming style's name.

### Loaded style URL

(2026-09-maplibre-gl-release-notes)

From 6.8.0, `map.getStyleUrl()` returns the URL the style was loaded from, or `null` if the style was supplied as an object.

### Missing style images

(6.0.0)

`styleimagemissing` now only reports a missing image. Register a synchronous or asynchronous callback with `map.setMissingStyleImageResolver(resolveImage)` to supply images on demand.

(migration-v5-v6)

The resolver receives the image ID as a string. For asynchronous loading, call `map.addImage(id, image)` before the resolver's promise settles.

```js
map.setMissingStyleImageResolver(async (id) => {
    const image = await loadImageForId(id);
    map.addImage(id, image);
});
```

(6.4.0)

If the callback registered with `map.setMissingStyleImageResolver()` rejects for one image ID, images successfully resolved for other IDs in the same batch still load.

### WebGL-rendered style images

(6.3.0)

A `StyleImageInterface` can supply `{renderWithWebGL}` as its `data` to draw the image directly on the GPU. Use a WebGL drawing callback for images that update frequently, such as animated icons.

```ts
map.addImage('gpu-icon', {
    width: 32,
    height: 32,
    data: {renderWithWebGL: drawIcon}
});
```

### Sprite images after replacement

(github-releases)

From 6.4.0, replacing a style sprite removes the old sprite's images. Layers that still reference those image IDs need the replacement sprite or application to supply them.

## Global state and property transitions

### Global state in layout expressions

(changelog-part-001)

In 5.7.0, supported layout properties can read map-wide state. For example, set the label size with `map.setLayoutProperty('labels', 'text-size', ['number', ['global-state', 'labelSize'], 14])` and update it with `map.setGlobalStateProperty('labelSize', 18)`.

### Global state in layer visibility

(5.12.0)

A layer's `layout.visibility` can read `global-state`. Update the state to show or hide a layer whose visibility depends on it.

```js
map.setGlobalStateProperty('showRoads', true);
map.setLayoutProperty('roads', 'visibility', [
    'case', ['boolean', ['global-state', 'showRoads']], 'visible', 'none'
]);
map.setGlobalStateProperty('showRoads', false);
```

### Global state in sky, light, and projection

(6.1.0)

Style properties under `sky` and `light`, as well as `projection.type`, can now use `global-state` expressions. For example, a state flag can select the projection.

```js
map.setGlobalStateProperty('useGlobe', true);
map.setProjection({
    type: ['case', ['boolean', ['global-state', 'useGlobe'], false],
        'vertical-perspective', 'mercator']
});
```

### Style state defaults survive serialization

(6.7.0)

Serializing a style now includes its state defaults, preserving them when the serialized style is saved and reloaded.

### Initial style global state

(2026-10-maplibre-gl-release-notes)

In 6.14.0, pass `globalState` when constructing a map or setting its style to override defaults for the supplied style state keys. For example, `new maplibregl.Map({container: 'map', style, globalState: {showRoads: false}})` initializes `showRoads` before the style is displayed.

### Transitions driven by global state

(2026-09-maplibre-gl-release-notes)

From 6.11.0, a transitionable paint, light, or sky property that reads `global-state` animates from its prior value when the state changes.

### Paint transitions between different array lengths

(6.1.0)

A paint property can transition between array values of different lengths without throwing an error.

### Updates during running style transitions

(2026-09-maplibre-gl-release-notes)

From 6.9.1, setting one paint, light, or sky property leaves unrelated transitions alone. The `idle` event no longer waits for transitions created solely by unchanged properties.

### Spherical light position transitions

> **Prerelease (`6.0.0-22`):** This guidance may change before stable release.

(6.0.0-22)

Light `position` transitions now interpolate in spherical coordinates. When only the angles change, the light stays at the same distance throughout the transition.

### Sky transition updates

(2026-09-maplibre-gl-release-notes)

Version 6.11.0 fixes silent failures in `map.setSky()` when an update includes a `-transition` key.

## Projections, atmosphere, and custom layers

### Projection expressions and Vertical Perspective

(5.0.0)

The style's `projection.type` accepts expressions. Use `vertical-perspective` as a projection value to control when the globe view transitions to Mercator.

```js
map.setProjection({
    type: ['interpolate', ['linear'], ['zoom'], 10, 'vertical-perspective', 12, 'mercator']
});
```

### Custom planar projections

(2026-10-maplibre-gl-release-notes)

In 6.15.0, experimental `addProjection()` and `removeProjection()` manage custom planar coordinate reference systems with their own quad tile grids. The release includes an `identity` projection and a `{bbox}` tile URL token. Registered projections support the map's `hash` option and can project GeoJSON in workers using a `definition` string and projection handler.

### Vertical Perspective above zoom 16

(2026-11-maplibre-gl-release-notes)

Version 6.20.0 fixes blank or jagged views in the `vertical-perspective` projection above zoom 16.

### Globe terrain and atmosphere

(5.0.0)

The globe supports terrain and a globe atmosphere. The regular sky fades in when the view transitions to Mercator. Fog rendering is disabled when terrain is active on the globe.

### Sky and atmosphere on the globe

(2026-09-maplibre-gl-release-notes)

From 6.10.0, the sky is visible in globe view and fades as camera altitude increases. In 6.11.0, the globe atmosphere fades in with altitude and takes over from the sky in views from space.

### Custom shader pragma

(6.0.0)

Replace `#pragma mapbox` with `#pragma maplibre` in custom shaders that use these directives.

### Mercator custom-layer matrices

(5.0.0)

Custom layers on Mercator now receive untranslated matrices. Use the terrain altitude in the model transform when positioning an object on the terrain surface.

### Projection data for custom layers

(6.0.0)

Custom layers can access `getProjectionData` on the render arguments to obtain projection data for their drawing code.

### Live globe transitions in custom layers

(6.1.0-6.4.1)

`CustomRenderMethodInput.defaultProjectionData.projectionTransition` now reports the live transition between globe and Mercator. Custom layers can use this value to ease their geometry in sync with the rest of the map.

### Custom layers on terrain

(2026-10-maplibre-gl-release-notes)

In 6.13.0, the experimental `CustomLayerInterface.renderToTerrainTile` hook lets a custom layer drape its drawing over terrain, with `terrainTileRevision` to signal that the tile drawing changed. The `prerender` options expose `renderTerrainHeightMap` for placing objects on terrain on the GPU.

### Custom layer visibility

(5.16.0)

`map.setLayoutProperty()` now applies `visibility` changes to custom layers. Set the value to `'none'` to hide a custom layer and `'visible'` to show it again.

```js
map.setLayoutProperty('custom-overlay', 'visibility', 'none');
```

### Terrain skirts on transparent maps

(6.0.0)

Set `terrainSkirtLength` in the map constructor to control the vertical edges of terrain tiles that can show through on a transparent background.

## Expressions, colors, and feature geometry

### Multi-geometry filters

(5.0.0)

The `geometry-type` expression keeps returning the base geometry type for multi-geometries. For example, `['==', ['geometry-type'], 'Polygon']` also matches `MultiPolygon` features.

### Feature ID in legacy filters

(changelog-part-003)

Starting in 0.22.0, use `$id` in a legacy filter to match a GeoJSON or vector tile feature's ID, for example `['==', '$id', 42]`.

### Categorical functions inferred from strings

(changelog-part-003)

In 0.27.0, string inputs select the `categorical` type automatically for legacy style functions.

```js
map.setPaintProperty('districts', 'fill-color', {
    property: 'zone',
    stops: [['park', '#26723b'], ['school', '#396aa3']]
});
```

### Converting null to text

(changelog-part-002)

From 0.45.0, `['to-string', null]` evaluates to an empty string. Use an explicit fallback when a label should display text for a null value.

### HSL color syntax

(changelog-part-002)

In 3.0.0, update fractional saturation and lightness values such as `hsl(110, 0.7, 0.055)` to CSS percentages, for example `hsl(110, 70%, 5.5%)`.

### Oklab and Oklch colors

(2026-11-maplibre-gl-release-notes)

In 6.19.0, styles accept CSS `oklab()` and `oklch()` color strings. Use `interpolate-oklab` or `interpolate-oklch` to interpolate between color stops in the corresponding color space.

```js
map.setPaintProperty('parks', 'fill-color', [
    'interpolate-oklch', ['linear'], ['zoom'],
    8, 'oklch(0.8 0.1 140)',
    14, 'oklch(0.55 0.15 140)'
]);
```

### Circle layer geometry

(changelog-part-003)

In 0.14.0, circle layers draw every geometry node, including nodes in polygon inner rings. Use a geometry-type filter when the layer should show only points.

## Lines, fills, and compositing

### Data-driven dash patterns

(5.8.0)

`line-dasharray` can use feature properties to select a dash pattern. Wrap each array returned by a `match` expression in `literal`.

```js
map.setPaintProperty('roads', 'line-dasharray', [
    'match', ['get', 'class'],
    'secondary', ['literal', [2, 1]],
    ['literal', [4, 2]]
]);
```

### Gradients on dashed lines

(changelog-part-001)

Starting in 5.9.0, a line layer can use `line-gradient` and `line-dasharray` together. With a GeoJSON source configured with `lineMetrics: true`, apply both paint properties to the same layer.

```js
map.setPaintProperty('route', 'line-gradient', [
    'interpolate', ['linear'], ['line-progress'], 0, 'blue', 1, 'red'
]);
map.setPaintProperty('route', 'line-dasharray', [2, 1]);
```

### Patterned lines and dashes

(changelog-part-002)

From 1.8.0, `line-pattern` takes precedence over `line-dasharray` when both paint properties are set.

### Data-driven line geometry

(5.20.0)

In 5.22.0, the line layout properties `line-cap`, `line-miter-limit`, and `line-round-limit` accept per-feature expressions.

```js
map.setLayoutProperty('roads', 'line-cap', [
    'match', ['get', 'class'], 'path', 'round', 'butt'
]);
```

### Line offset direction

(changelog-part-003)

Version 0.12.1 reverses the direction of `line-offset`, so negate existing offsets to preserve their side. Version 0.21.0 also rewinds inner rings of GeoJSON polygons to follow the vector tile v2 convention, which can reverse offsets along those rings.

### Whole-layer and stroke opacity

(6.0.0)

`fill-layer-opacity` and `line-layer-opacity` apply opacity to the composited layer. Use `line-layer-opacity` to keep overlapping lines from darkening at their intersections.

```js
map.setPaintProperty('roads', 'line-layer-opacity', 0.5);
```

(6.0.0-update-2)

Overlapping strokes still compound opacity from `line-opacity` and alpha in `line-color`. The prerelease change to `line-opacity` was reverted for 6.0.0.

### Layer blend modes

(2026-11-maplibre-gl-release-notes)

In 6.18.0, the `fill-layer-blend`, `line-layer-blend`, and `raster-layer-blend` paint properties control how each rendered layer blends with layers below it. Version 6.20.0 completes support for the W3C blend modes.

```js
map.setPaintProperty('parks', 'fill-layer-blend', 'multiply');
```

### Recolorable fill patterns

(2026-09-maplibre-gl-release-notes)

In 6.8.0, a `fill-pattern` can use a signed-distance-field image. Set `fill-color` to control its foreground color.

```js
map.addImage('hatch', hatchImage, {sdf: true});
map.setPaintProperty('parks', 'fill-pattern', 'hatch');
map.setPaintProperty('parks', 'fill-color', '#236c4b');
```

## Extrusions and rounded corners

### Extrusion layer migration

(changelog-part-003)

In 0.27.0, move the 0.26.0 `fill-extrude-height` and `fill-extrude-base` properties from the `fill` layer to a dedicated `fill-extrusion` layer. Set the renamed `fill-extrusion-height` and `fill-extrusion-base` paint properties in meters. Negative heights clamp to zero.

```json
{
  "id": "buildings",
  "type": "fill-extrusion",
  "source": "buildings",
  "paint": {"fill-extrusion-height": 12, "fill-extrusion-base": 0}
}
```

### Rounded fill-extrusion corners

(6.2.0)

Set the `fill-extrusion-rounded-corner-distance` layout property to round corners with arcs that extend the specified distance in meters along the adjacent edges. Rounding applies to turns of at least 5°, caps the distance at 20% of each adjacent edge's length, and is off by default (`0`).

```js
map.setLayoutProperty('buildings', 'fill-extrusion-rounded-corner-distance', 2);
```

### Rounded extrusion corners at tile boundaries

(6.4.0)

With `fill-extrusion-rounded-corner-distance` enabled, corners created by tile clipping stay sharp.

### Data-driven extrusion opacity

(2026-11-maplibre-gl-release-notes)

In 6.20.0, `fill-extrusion-opacity` accepts data expressions so extrusion opacity can vary by feature.

```js
map.setPaintProperty('buildings', 'fill-extrusion-opacity',
    ['case', ['==', ['get', 'status'], 'planned'], 0.35, 1]);
```

## Raster, hillshade, and color relief rendering

### Resampling for raster-derived layers

(5.20.0)

Use the `raster-resampling`, `hillshade-resampling`, and `color-relief-resampling` paint properties to control how their layers sample tiles. Version 5.20.1 fixes the application of `raster-resampling: nearest`.

### Pitch threshold for raster filtering

(changelog-part-001)

In 5.19.0, `anisotropicFilterPitch` sets the camera pitch in degrees above which all raster layers use anisotropic filtering. The default is 20°.

### Elevation color relief layers

(changelog-part-001)

In 5.6.0, a layer with `type: 'color-relief'` can render a Terrain-RGB `raster-dem` source with colors based on elevation.

### Custom DEMs in color relief layers

(2026-10-maplibre-gl-release-notes)

From 6.12.0, `color-relief` works with a `custom` DEM encoding that sets any of `redFactor`, `greenFactor`, or `blueFactor` to zero.

### Appearance of 512-pixel hillshade tiles

(changelog-part-001)

In 5.5.0, hillshade rendering corrects for DEM tile size. Existing hillshade styles using 512×512 tiles can look different after upgrading.

### Raster tile fade on reload

(github-releases)

From 6.4.0, raster tiles that have already faded in retain their opacity on reload, including reloads triggered by a projection change.

## Symbol placement and formatted labels

### Symbol icon offsets

(6.0.0)

Icon offsets no longer scale with icon size. Check symbol placement in styles that combine `icon-offset` and `icon-size`.

### Scaling text-fitted icons

(2026-11-maplibre-gl-release-notes)

From 6.18.0, `icon-size` scales text-fitted icons and `icon-text-fit-padding` applies independently of that scale.

### Sprite text-fit metadata

(changelog-part-001)

Starting in 4.2.0, a sprite entry can specify `textFitWidth` and `textFitHeight` to control how the image fits text along each axis.

### Asymmetric icon padding

(changelog-part-002)

Starting in 2.2.0, `icon-padding` can set individual sides in top, right, bottom, left order, for example `map.setLayoutProperty('places', 'icon-padding', [2, 8, 2, 8])`.

### Symbol overlap properties

(changelog-part-002)

In 2.1.0, the `icon-overlap` and `text-overlap` layout properties replace the deprecated `icon-allow-overlap` and `text-allow-overlap`. For example, permit labels to overlap with `map.setLayoutProperty('labels', 'text-overlap', 'always')`.

### Height offsets for symbols

(6.6.0)

Set `symbol-height-offset` on a symbol layer to raise its icons and text. `symbol-height-anchor` defaults to `'ground'`, which measures the offset from the terrain surface. Use `'absolute'` to measure from the zero-elevation datum.

```js
map.setLayoutProperty('labels', 'symbol-height-offset', 20);
map.setLayoutProperty('labels', 'symbol-height-anchor', 'absolute');
```

### Elevated symbols above the globe horizon

(changelog-part-001)

On `main`, globe occlusion tests the line of sight to the elevated symbol. A symbol raised with `symbol-height-offset` can stay visible when the ground beneath it is beyond the horizon.

### Polygon label placement

(changelog-part-003)

In 0.23.0, polygon labels move to the point inside the polygon farthest from its edges. This can move labels when upgrading styles with irregularly shaped polygons.

### Symbol fade on startup

(changelog-part-002)

Version 3.0.0 forces `fadeDuration` to zero until the first `idle` event. The configured fade duration takes effect after that event.

### Trigger symbol placement

(6.7.0)

Call `Style#triggerSymbolPlacement()` when an external change moves symbols in a way the map cannot detect. This requests fresh symbol placement even when the map's usual placement inputs are unchanged.

### Vertical alignment within formatted labels

(changelog-part-001)

In 5.1.0, a section of a `format` expression can set `vertical-align`, for example `['format', 'Site', {}, '1', {'vertical-align': 'top'}]`.

### Control characters in formatted labels

(5.16.0)

Labels produced by `format` expressions now hide leading and trailing control characters.

### Viewport-aligned glyphs on a line

(changelog-part-002)

The 2.1.8 release series adds `text-rotation-alignment: 'viewport-glyph'`. Use it with line placement to position glyphs along the line while keeping each glyph aligned to the screen's horizontal axis.

### Upright numbers and codes in vertical labels

(6.7.0)

In vertical line labels, numbers such as `21` and short uppercase codes such as `A1` stay upright.

### Symbol rendering on iOS 15

(2026-11-maplibre-gl-release-notes)

Version 6.17.0 restores symbol-layer text and icons on iOS 15.

## Fonts, shaping, and glyphs

### RTL text plugin compatibility

(5.0.0)

This version fixes loading version 0.3.0 of the RTL text plugin.

### Built-in shaping for RTL and complex scripts

(2026-09-maplibre-gl-release-notes)

From 6.9.0, Arabic and Hebrew labels render without loading an RTL text plugin. `setRTLTextPlugin()` and `getRTLTextPluginStatus()` are deprecated, and shaping improves for complex scripts such as Devanagari, Khmer, and Burmese.

### Style font faces

(6.7.0)

Use the style's `font-faces` property to configure fonts for complex-script labels such as Devanagari, Khmer, Burmese, and Hebrew. Read or set the configuration at runtime with `map.getFontFaces()` and `map.setFontFaces()`.

### Font faces in vertical labels

(2026-10-maplibre-gl-release-notes)

In 6.15.0, vertical labels rendered through `font-faces` use the font's OpenType `vert` forms. From 6.16.0, characters covered by `font-faces` keep those glyphs after the corresponding PBF range downloads from the style's `glyphs` URL.

### Word wrapping for labels without spaces

(6.7.0)

Thai, Khmer, Burmese, Lao, Tibetan, Javanese, and Balinese labels can now wrap at word boundaries. This applies to every style, including styles without `font-faces`.

### Local font stacks and missing glyphs

(changelog-part-001)

Starting in 5.11.0, a style without a root `glyphs` URL renders labels locally and treats `text-font` as a font fallback list, for example `['Noto Sans', 'sans-serif']`. With a glyph URL configured, a missing glyph file or character also triggers a local rendering attempt.

### Local ideograph fallback with custom font stacks

(2026-11-maplibre-gl-release-notes)

From 6.20.0, `localIdeographFontFamily` works as a fallback with custom font stacks.

### Glyphs beyond U+FFFF

(5.12.0)

Labels can include Unicode characters above U+FFFF. If you serve your own glyph PBFs, provide the supplementary-plane ranges needed by your labels because the map can now request them.

### Multiple glyph variants

(2026-09-maplibre-gl-release-notes)

In 6.11.2, glyph requests, caches, and atlases distinguish multiple variants of a glyph, allowing them to render on the same map.

### Chinese glyph variants in local rendering

(changelog-part-001)

Starting in 5.7.0, locally generated glyphs use the document language to select Chinese glyph variants. Set the page language, for example `<html lang="zh-Hant">` for Traditional Chinese.

### Web fonts for local glyphs

(6.0.0-update-2)

When generating glyphs locally from a CSS web font, the renderer waits for the font to load before rasterizing it.

## Rendering debug controls

### Debug property names

(changelog-part-003)

In 0.16.0, replace `map.debug` with `map.showTileBoundaries` and `map.collisionDebug` with `map.showCollisionBoxes`.
