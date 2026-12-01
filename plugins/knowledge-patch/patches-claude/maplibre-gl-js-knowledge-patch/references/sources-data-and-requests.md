# Sources, Data, and Requests

Load the sections relevant to the task. Source-batch labels identify the origin of each item; release-specific statements retain their stated scope.

## Source creation, registration, and option precedence

### Source creation and updates

*Source batch: `changelog-part-003`.*

In 0.22.0, the `GeoJSONSource`, `VideoSource`, and `ImageSource` constructors become private. Create these sources with `map.addSource()`, and update GeoJSON with `map.getSource(id).setData(data)`.

### Custom source types in styles

> **Prerelease (`6.0.0-22`):** This guidance may change before stable release.

*Source batch: `6.0.0-22`.*

Styles can load with custom source types registered through `addSourceType` even when the style spec has no schema for those types.

### Source options and TileJSON precedence

*Source batch: `changelog-part-002`.*

From 1.2.0, source options in the style take precedence over the same fields in the referenced TileJSON document.

### Inline sources with canvas elements

*Source batch: `2026-11-maplibre-gl-release-notes`.*

From 6.19.0, `map.addLayer()` accepts an inline canvas source whose `canvas` value is an `HTMLCanvasElement`.

## GeoJSON updates and queued work

### GeoJSON `setData()` signature

*Source batch: `6.0.0`.*

Call `source.setData(data)` with one argument. The `waitForCompletion` flag was removed, and `setData()` no longer returns the source for chaining.

### Awaiting GeoJSON source updates

*Source batch: `5.12.0`.*

Pass the `waitForCompletion` flag as `true` to await completion of a `GeoJSONSource` update.

```js
await source.setData(featureCollection, true);
await source.updateData(diff, true);
```

### Replacing a pending GeoJSON fetch

*Source batch: `changelog-part-002`.*

Starting in 2.2.0, calling `GeoJSONSource.setData(newUrl)` aborts an in-flight GeoJSON request and proceeds with the replacement URL.

### GeoJSON-VT diff updates

*Source batch: `5.20.0`.*

GeoJSON-VT can now update its tile index from a source diff. Version 5.20.2 fixes a GeoJSON-VT issue affecting diffs passed to `updateData()`.

### Queued GeoJSON updates

*Source batch: `2026-10-maplibre-gl-release-notes`.*

From 6.12.0, `setData()` supersedes pending results from earlier URL loads and `updateData()` calls, and removing the source discards its waiting updates. From 6.16.0, when a later `updateData()` call re-adds a feature, an earlier queued edit to that feature does not carry over.

### GeoJSON features without geometry

*Source batch: `2026-10-maplibre-gl-release-notes`.*

From 6.15.0, a feature without coordinates can appear in tiles once `updateData()` supplies coordinates. From 6.16.0, `GeoJSONSource.getBounds()` handles features whose `geometry` is `null`.

### Object-valued GeoJSON properties

*Source batch: `6.0.0`.*

Nested GeoJSON feature properties round-trip as objects. Code that reads the encoded values directly can encounter the `__$json__` prefix used before decoding.

## GeoJSON clustering, IDs, and bounds

### Promoted IDs on clustered sources

*Source batch: `5.0.0`.*

With GeoJSON clustering and `promoteId` enabled, individual points now use the promoted property as their feature ID. Generated clusters use their `cluster_id` as their feature ID.

### GeoJSON cluster radius units

*Source batch: `changelog-part-003`.*

In 0.14.0, `clusterRadius` changes from tile extent units to pixels. Convert existing values when migrating older clustered GeoJSON sources.

### Reading current GeoJSON cluster options

*Source batch: `github-releases`.*

In 6.1.0, `GeoJSONSource.getClusterOptions()` returns the source's current `cluster`, `clusterMaxZoom`, and `clusterRadius` settings.

```js
const {cluster, clusterMaxZoom, clusterRadius} = map.getSource('points').getClusterOptions();
```

### Turning on GeoJSON clustering

*Source batch: `2026-10-maplibre-gl-release-notes`.*

From 6.12.0, after enabling clustering with `setClusterOptions()`, `updateData()` refreshes clusters even on tiles the diff did not touch.

### GeoJSON cluster counts at the antimeridian

*Source batch: `2026-11-maplibre-gl-release-notes`.*

From 6.20.0, clusters at the antimeridian are drawn and counted once.

## Vector encodings, sparse sources, and tile detail

### MapLibre Tiles vector sources

*Source batch: `5.12.0`.*

Set `encoding: 'mlt'` on a vector source whose tiles use MapLibre Tiles encoding.

```js
map.addSource('roads', {
    type: 'vector',
    encoding: 'mlt',
    tiles: ['https://tiles.example.org/{z}/{x}/{y}.mlt']
});
```

### MapLibre Tiles request negotiation

*Source batch: `2026-10-maplibre-gl-release-notes`.*

From 6.16.0, MapLibre Tiles requests include an `Accept` header based on the client's MLT capabilities.

### Sparse vector sources

*Source batch: `2026-11-maplibre-gl-release-notes`.*

In 6.17.0, set the experimental `sparse: true` option on a vector source to fill in missing tiles by slicing an ancestor tile.

```js
map.addSource('roads', {
    type: 'vector',
    tiles: ['https://example.com/roads/{z}/{x}/{y}.pbf'],
    sparse: true
});
```

### Public tile level-of-detail control

*Source batch: `5.4.0`.*

Applications can now tune the level of detail of the tiles the map loads through the public API.

### Vector-tile slicing above the source zoom range

*Source batch: `5.12.0`.*

Set the experimental `experimentalZoomLevelsToOverscale` map option to control how many overzoom levels use slicing versus scaling. A value of 4 or less can prevent Safari crashes in some high-zoom views.

```js
const map = new maplibregl.Map({
    container: 'map',
    style,
    experimentalZoomLevelsToOverscale: 4
});
```

### Tile overscaling default

*Source batch: `6.0.0`.*

The map option `zoomLevelsToOverscale` now defaults to `4`, which can change `queryRenderedFeatures()` results and polygon center label placement. Set `zoomLevelsToOverscale: undefined` to restore the previous behavior.

### Globe tile detail

*Source batch: `6.6.0`.*

Globe tile selection now uses the distance from the camera itself, so the tile zoom levels loaded for an existing view can change to more closely match the requested zoom.

### Vector tile source URL changes

*Source batch: `5.20.0`.*

`VectorTileSource.setUrl()` and `setTiles()` now clear previously loaded tiles when you change the source endpoint.

## Raster tiles, DEM decoding, and empty responses

### Raster DEM source validation

> **Prerelease (`6.0.0-22`):** This guidance may change before stable release.

*Source batch: `6.0.0-22`.*

`map.addSource()` now validates `raster-dem` source definitions.

### RGB values in raster DEM tiles

*Source batch: `6.4.0`.*

Raster DEM decoding disables browser color management to preserve the RGB values used to calculate elevation, including in Firefox with `gfx.color_management.mode = 1`.

### Raw alpha in raster tiles

*Source batch: `6.0.0`.*

Call `rasterSource.setPremultiplyAlpha(false)` on a `RasterTileSource` to preserve raw RGBA values when the alpha channel carries data.

### Raster source updates after tile errors

*Source batch: `6.1.0`.*

`RasterTileSource.setTiles()` and `setUrl()` can change the raster endpoint even when the source holds errored tiles.

### Empty raster and elevation tiles

*Source batch: `changelog-part-001`.*

On `main`, an empty tile response such as HTTP 204 supplies no data. An empty raster tile is transparent, and an empty `raster-dem` tile loads without elevation.

### Empty tiles in sparse tilesets

*Source batch: `changelog-part-002`.*

Starting in 0.48.0, tiles returning HTTP 404 are treated as renderable empty tiles. This prevents duplicate features in sparse tilesets.

### Raster tile size and retina requests

*Source batch: `changelog-part-003`.*

From 0.14.2, set `tileSize: 512` on a raster source to use 512-pixel tiles in place of requesting a separate retina variant.

### Raster tile fade on reload

*Source batch: `github-releases`.*

From 6.4.0, raster tiles that have already faded in retain their opacity on reload, including reloads triggered by a projection change.

## Image sources and warping

### Image sources that start empty

*Source batch: `6.7.0`.*

Omit `url` when adding an image source to defer loading. The source starts empty without making a network request, and you can populate it later with `updateImage()`.

```js
map.addSource('overlay', {
    type: 'image',
    coordinates: [[-80, 40], [-79, 40], [-79, 39], [-80, 39]]
});

// When the image is ready to load:
map.getSource('overlay').updateImage({url: '/images/overlay.png'});
```

### Update an image source with a decoded image

*Source batch: `6.1.0`.*

Pass `{image}` to `ImageSource.updateImage()` to replace the source image without a network request. It accepts an `HTMLImageElement`, `HTMLCanvasElement`, `ImageBitmap`, or `ImageData`.

```js
map.getSource('overlay').updateImage({image: canvas});
```

### Projective rendering for image sources

*Source batch: `6.3.0`.*

Image sources render with the correct projective mapping when their four corners form a non-parallelogram, such as a trapezoid.

### Experimental image warp control

*Source batch: `6.5.0`.*

Call `ImageSource.setWarp()` with `'auto'`, `'perspective'`, or `'flat'` to control how an image overlay is warped. Read the setting with `ImageSource.getWarp()`.

```js
const overlay = map.getSource('overlay');
overlay.setWarp('flat');
console.log(overlay.getWarp());
```

### Image sources at the antimeridian with terrain

*Source batch: `5.16.0`.*

Image sources can cross the antimeridian with terrain enabled without being clipped at ±180° longitude.

## Request transforms, headers, and cancellation

### Asynchronous request transforms

*Source batch: `5.20.0`.*

`map.setTransformRequest()` accepts async callbacks in 5.21.0, so a transform can resolve a request URL asynchronously.

```js
map.setTransformRequest(async (url) => ({url: await resolveRequestUrl(url)}));
```

### Resetting a request transform in TypeScript

*Source batch: `changelog-part-001`.*

From 5.6.2, `map.setTransformRequest(null)` type-checks when clearing a custom request transform.

### Referrer policy for tiles

*Source batch: `5.20.0`.*

In 5.21.0, a request transform can return `{url, referrerPolicy: 'no-referrer'}` for a tile request to omit its `Referer` header.

### WebP image requests

*Source batch: `5.20.0`.*

Starting in 5.21.0, image requests always send `Accept: image/webp`.

### Internal request cancellation

*Source batch: `5.12.0`.*

Changing a TileJSON URL while its request is in flight can cancel the old request. The map now handles the resulting `AbortError` internally, preventing an unhandled promise rejection.

### Cancellation during asynchronous request transforms

*Source batch: `6.4.0`.*

Image and raster tile loads can be canceled while awaiting an async `transformRequest` callback. This preserves the replacement supplied to `ImageSource.updateImage()` when an older image load is canceled, and prevents a canceled raster tile request from reaching the network.

## Custom protocol response data

### Empty custom-protocol binary responses

*Source batch: `5.20.0`.*

In 5.23.0, a successful custom-protocol request for binary data converts a `null` or `undefined` payload to an empty `ArrayBuffer`.

### Decoded images from custom protocols

*Source batch: `2026-09-maplibre-gl-release-notes`.*

In 6.11.0, `addProtocol()` is typed to let an image handler return an `ImageBitmap` or `HTMLImageElement` as its response `data`. A handler that already has the pixels can hand them directly to the map.

```js
addProtocol('decoded', async () => ({data: await createImageBitmap(imageBlob)}));
```
