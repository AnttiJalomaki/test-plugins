# Camera, Globe, and Terrain

Load the sections relevant to the task. Source-batch labels identify the origin of each item; release-specific statements retain their stated scope.

## Camera methods, composition, and coordinate conventions

### Camera composition and transform access

*Source batch: `6.0.0`.*

`Map` extends `Evented` directly and forwards its public camera methods to a composed `Camera`. Replace direct uses of `map.transform` with public map methods and update code that relied on `transform.getMatrixForModel()`, which was removed.

### Camera options objects

*Source batch: `changelog-part-003`.*

In 0.8.0, replace `setView()` with `jumpTo()` and pass a single options object to `easeTo()` and `flyTo()`. The coordinates for this release still use latitude first.

```js
map.jumpTo({center: [40, -74.5], zoom: 9});
map.easeTo({center: [40, -74.5], zoom: 9, duration: 400});
```

### Longitude-first coordinates

*Source batch: `changelog-part-003`.*

In 0.10.0, swap existing coordinate arrays to `[longitude, latitude]` in camera options, bounds, and image or video source corners. Replace `LatLng` and `LatLngBounds` with `LngLat` and `LngLatBounds`, use `Popup#setLngLat` and `Popup#getLngLat`, and read `event.lngLat`.

### Camera pitch, roll, and field of view

*Source batch: `5.0.0`.*

Raise the map's maximum pitch to use camera angles above 90°. Camera updates accept `roll`, and `setVerticalFieldOfView()` sets the vertical field of view in degrees.

```js
map.setMaxPitch(120);
map.jumpTo({pitch: 100, roll: 10});
map.setVerticalFieldOfView(45);
```

### Explicit `undefined` in camera options

*Source batch: `2026-09-maplibre-gl-release-notes`.*

In 6.9.0, `jumpTo()`, `easeTo()`, and `flyTo()` treat options explicitly set to `undefined` as omitted. Applications can pass through optional values without converting a camera setting to `NaN`.

### Camera options for a geographic anchor

*Source batch: `2026-09-maplibre-gl-release-notes`.*

In 6.11.0, `map.calculateAnchoredCameraOptions()` computes camera options that place a geographic location at a chosen screen position. The call leaves the current view in place.

## Projection selection and geographic limits

### Projection expressions and Vertical Perspective

*Source batch: `5.0.0`.*

The style's `projection.type` accepts expressions. Use `vertical-perspective` as a projection value to control when the globe view transitions to Mercator.

```js
map.setProjection({
    type: ['interpolate', ['linear'], ['zoom'], 10, 'vertical-perspective', 12, 'mercator']
});
```

### Camera constraints after a projection change

*Source batch: `5.16.0`.*

When you change the projection, the map immediately constrains its zoom and center to values valid in the new projection.

### Globe center at the poles

*Source batch: `2026-10-maplibre-gl-release-notes`.*

From 6.13.0, the globe view can center at either pole, reaching ±90° latitude.

### Vertical Perspective above zoom 16

*Source batch: `2026-11-maplibre-gl-release-notes`.*

Version 6.20.0 fixes blank or jagged views in the `vertical-perspective` projection above zoom 16.

### Custom planar projections

*Source batch: `2026-10-maplibre-gl-release-notes`.*

In 6.15.0, experimental `addProjection()` and `removeProjection()` manage custom planar coordinate reference systems with their own quad tile grids. The release includes an `identity` projection and a `{bbox}` tile URL token. Registered projections support the map's `hash` option and can project GeoJSON in workers using a `definition` string and projection handler.

## Globe sky, atmosphere, and camera altitude

### Globe terrain and atmosphere

*Source batch: `5.0.0`.*

The globe supports terrain and a globe atmosphere. The regular sky fades in when the view transitions to Mercator. Fog rendering is disabled when terrain is active on the globe.

### Sky and atmosphere on the globe

*Source batch: `2026-09-maplibre-gl-release-notes`.*

From 6.10.0, the sky is visible in globe view and fades as camera altitude increases. In 6.11.0, the globe atmosphere fades in with altitude and takes over from the sky in views from space.

### Camera altitude on spherical projections

*Source batch: `2026-09-maplibre-gl-release-notes`.*

From 6.8.0, `map.getCameraAltitude()` returns altitude measured relative to the sphere on `globe` and `vertical-perspective`, where the method could previously return `NaN`.

## Projection, unprojection, and feature queries

### Globe unprojection at the horizon

*Source batch: `5.4.0`.*

On the globe, `map.unproject()` clamps screen points beyond the visible globe to the horizon. An off-globe screen point can therefore return a longitude and latitude on the horizon.

### Projecting locations behind the camera

*Source batch: `2026-09-maplibre-gl-release-notes`.*

From 6.9.1, `map.project()` returns a point outside the viewport for a location behind the camera. The point is on the side where the location left the screen, which also moves associated DOM markers and popups off-screen.

### Rendered feature queries at the antimeridian

*Source batch: `5.4.0`.*

On the globe, `map.queryRenderedFeatures()` now accounts for the antimeridian when the view crosses it.

### Querying extrusion walls and roofs on the globe

*Source batch: `2026-11-maplibre-gl-release-notes`.*

From 6.18.0, `map.queryRenderedFeatures()` can hit the walls and roofs of `fill-extrusion` features in globe view.

### Synchronous feature queries

*Source batch: `changelog-part-003`.*

In 0.16.0, replace `featuresAt()` and `featuresIn()` with `queryRenderedFeatures()`, which returns features with geometry directly, takes a `layers` array, and accounts for rendered line widths and circle radii. Use a screen-space box for a wider search in place of the old `radius` option, or `querySourceFeatures()` to query tiles independently of the style.

```js
const features = map.queryRenderedFeatures([[90, 90], [110, 110]], {
    layers: ['roads']
});
```

## Bounds construction, fitting, padding, and constraints

### Bounds around a coordinate

*Source batch: `changelog-part-002`.*

For the 3.0.0 migration, replace `point.toBounds(radius)` with `LngLatBounds.fromLngLat(point, radius)`.

### Bounds that cross the antimeridian

*Source batch: `changelog-part-003`.*

In 0.23.0, the bounds constructor preserves its southwest and northeast argument order. Supply the two corners in that order to represent a span that crosses the antimeridian.

### Bounds intersection at edges and across all longitudes

*Source batch: `5.12.0`.*

`LngLatBounds.intersects()` returns `true` when bounds touch at an edge or corner. Bounds spanning at least 360° cover every longitude for this test, so intersection depends on whether the latitude ranges overlap or touch.

### Maximum zoom when fitting globe bounds

*Source batch: `5.20.0`.*

In 5.22.0, `map.fitBounds(bounds, {maxZoom: 12})` honors the zoom cap in the `vertical-perspective` projection.

### Globe bounds with excessive padding

*Source batch: `2026-09-maplibre-gl-release-notes`.*

In 6.11.2, `cameraForBounds()` warns and returns `undefined` when padding exceeds the viewport on a globe map. In the same case, `fitBounds()` skips the camera move without throwing.

### Absolute padding when fitting bounds

*Source batch: `2026-10-maplibre-gl-release-notes`.*

In 6.12.0, pass `absolutePadding: true` to `cameraForBounds()` or `fitBounds()` to use the supplied `padding` as the total persistent padding. For example, `map.fitBounds(bounds, {padding: 32, absolutePadding: true})` uses 32 pixels of padding on each side regardless of the current padding.

### Camera bounds on one axis

*Source batch: `2026-10-maplibre-gl-release-notes`.*

From 6.12.0, maximum bounds constrain the padded viewport, so it can pan all the way to the bounds edges. From 6.16.0, `map.setMaxBounds()` can constrain latitude or longitude independently.

### Camera events and full longitude spans with maximum bounds

*Source batch: `2026-11-maplibre-gl-release-notes`.*

From 6.18.0, `map.setMaxBounds()` dispatches the corresponding move and zoom events when the new bounds adjust the camera. From 6.19.0, the bounds can span a full 360° of longitude.

### Custom camera constraints

*Source batch: `changelog-part-001`.*

In 5.10.0, the map constructor accepts a `transformConstrain` callback of type `TransformConstrainFunction` to replace the built-in center and zoom constraints.

### Camera transforms after zoom-limit changes

*Source batch: `5.12.0`.*

`map.setMinZoom()` and `map.setMaxZoom()` now invoke `transformCameraUpdate`, so the callback can adjust the resulting zoom when either limit changes.

### Initial camera settings with zoom or pitch limits

*Source batch: `6.6.0`.*

The map uses the style's initial `center`, `zoom`, `bearing`, `pitch`, and `roll` when you set `minZoom` or `minPitch` in the map constructor.

## Zoom snapping and reduced motion

### Zoom snapping for interactive inputs

*Source batch: `changelog-part-001`.*

In 5.17.0, `zoomSnap: 1` in the map constructor snaps keyboard, wheel, zoom-button, double-click, and double-tap zooms to whole levels. Set a fractional increment to snap to a finer grid.

### Zoom snapping in camera methods

*Source batch: `5.20.0`.*

In 5.22.0, `fitBounds()` and `fitScreenCoordinates()` snap zoom down to keep the requested area visible. `jumpTo()`, `easeTo()`, and `flyTo()` snap to the nearest increment set by `zoomSnap`.

### Reduced motion per map

*Source batch: `5.12.0`.*

Set `reduceMotion: true` in the map constructor options to enable reduced motion for that map.

### Reduced-motion fly destinations

*Source batch: `2026-10-maplibre-gl-release-notes`.*

From 6.14.0, `flyTo()` honors `offset` and `around` under `prefers-reduced-motion`, so the reduced-motion and animated paths land at the same camera.

## Rotation, pinch, and globe gesture anchoring

### Drag rotation pivot

*Source batch: `5.0.0`.*

Dragging to rotate now pivots around the center of the viewport.

### Drag rotation and pitch sensitivity

*Source batch: `6.1.0`.*

Set `rotateSpeed` and `pitchSpeed` in the map constructor to control how many degrees the bearing and pitch change per pixel of drag, respectively.

```js
const map = new maplibregl.Map({
    container: 'map',
    style,
    rotateSpeed: 0.6,
    pitchSpeed: 0.3
});
```

### Drag rotation around the pointer or center

*Source batch: `2026-10-maplibre-gl-release-notes`.*

In 6.15.0, set `dragRotate: {around: 'pointer'}` to rotate and tilt around the point under the pointer. Replace the deprecated `aroundCenter` option with `dragRotate: {around: 'center', movement: 'circular'}` or use `movement: 'linear'` for linear drag motion.

### Bearing around an offset

*Source batch: `changelog-part-003`.*

In 0.2.2, `setBearing()` drops its second argument. Use `rotateTo()` with an `offset` and `duration: 0` to rotate instantly around a point other than the map center.

### Pinch zoom speed and sensitivity

*Source batch: `5.20.0`.*

In 5.23.0, call `map.touchZoomRotate.setZoomRate(rate)` to adjust pinch zoom speed and `map.touchZoomRotate.setZoomThreshold(threshold)` to adjust how much pinch movement starts zooming.

### Touch rotation handler

*Source batch: `changelog-part-003`.*

In 0.12.1, the `TouchZoomRotate` handler replaces `Pinch` and lets applications disable touch rotation independently of pinch zoom.

### Ctrl-drag with rotation disabled

*Source batch: `2026-11-maplibre-gl-release-notes`.*

From 6.19.0, Ctrl-drag pans the map when `dragRotate` is disabled.

### Terrain gesture anchoring

*Source batch: `6.3.0`.*

Drags and pinches with a moving midpoint use the elevation under the gesture to keep the grabbed terrain point under the pointer or fingers.

### Globe zoom anchoring

*Source batch: `6.3.0`.*

Scroll-wheel and two-finger pinch zoom keep the location under the gesture fixed when the globe is small on screen.

### Globe panning across poles and past the horizon

*Source batch: `6.4.0`.*

Drag direction stays consistent at every latitude, including across the poles. Panning slows near the visible edge of the globe and continues when the pointer moves beyond it, while preserving the map bearing.

### Globe panning at minimum zoom

*Source batch: `6.5.0`.*

Panning away from a pole while the globe is at its minimum zoom no longer causes the map to zoom in.

### Globe drags starting outside the visible globe

*Source batch: `6.5.0`.*

A drag that starts in the empty space around the globe now pans the map in the expected direction.

## Terrain configuration, elevation sampling, and camera movement

### Terrain configuration validation

> **Prerelease (`6.0.0-22`):** This guidance may change before stable release.

*Source batch: `6.0.0-22`.*

`map.setTerrain()` now validates the terrain configuration passed to it.

### Terrain object and below-sea-level elevation

*Source batch: `changelog-part-002`.*

In 3.0.0, the runtime terrain object moves from `map.style.terrain` to `map.terrain`. Terrain can represent areas below sea level, so remove workarounds that relied on `elevationOffset`.

### Terrain elevation

*Source batch: `5.0.0`.*

`map.queryTerrainElevation(lngLat)` now returns the actual terrain altitude at the supplied coordinate. Subtract the altitude at your reference point if you need a relative height.

### Terrain elevation sampling

*Source batch: `5.12.0`.*

`map.queryTerrainElevation()` now uses higher-zoom terrain tiles when available, so the returned elevation can reflect finer terrain data.

### Terrain coordinate picking

*Source batch: `6.6.0`.*

Picking coordinates on terrain now uses the full resolution of the elevation tiles.

### Projection and elevation match rendered terrain

*Source batch: `6.7.0`.*

With terrain enabled, `map.project()` and `map.queryTerrainElevation()` use elevations consistent with the rendered terrain surface, including when a different DEM zoom level is available.

### Holding elevation during a camera animation

*Source batch: `changelog-part-002`.*

In 3.0.0, pass `freezeElevation: true` to keep the camera target elevation fixed during a terrain animation, for example `map.flyTo({center: destination, freezeElevation: true})`.

### Camera elevation at the end of terrain gestures

*Source batch: `6.7.0`.*

At the end of a pan or zoom gesture on terrain, the camera uses the rendered surface elevation at the map center to avoid a visible jump.

### Terrain elevation during camera animations

*Source batch: `2026-09-maplibre-gl-release-notes`.*

With terrain enabled, 6.11.2 eases center elevation during `easeTo()` and `flyTo()`. This removes the elevation jump from holding the initial value until the animation ends.

### Center elevation with terrain enabled

*Source batch: `2026-10-maplibre-gl-release-notes`.*

From 6.12.0, `jumpTo()`, `easeTo()`, and `flyTo()` honor `centerClampedToGround: false` when setting the center elevation. From 6.15.0, these calls avoid dropping the camera to sea level while terrain under the new center loads.

### Terrain skirts on transparent maps

*Source batch: `6.0.0`.*

Set `terrainSkirtLength` in the map constructor to control the vertical edges of terrain tiles that can show through on a transparent background.

## Camera state in URL hashes

### Pitch in map links

*Source batch: `changelog-part-003`.*

From 0.24.0, the URL hash includes pitch when hash syncing is enabled, so a shared link can restore a tilted view.

### URL hash parsing

*Source batch: `6.0.0`.*

The map's `hash` option now uses `URLSearchParams`. Encoded camera hashes such as `#10%2F3.00%2F-1.00` are accepted, and a bare fragment entry such as `#foo` normalizes to `#foo=`.
