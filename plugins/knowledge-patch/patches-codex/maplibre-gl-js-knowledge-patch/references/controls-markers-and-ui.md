# Controls, markers, and UI

## Markers and interaction

### Marker drag longitude on the globe

(5.4.0)

Dragging a marker on the globe now corrects the spurious ±360° offset that could appear in its reported longitude.

### Marker opacity and covered styling

(5.20.0)

In 5.23.0, `Marker` opacity values accept numbers as well as strings, including `{opacity: 1, opacityWhenCovered: 0.3}` in the constructor options. The marker element gets the `maplibregl-marker-covered` CSS class while terrain or the globe covers it.

### Default marker accessibility roles

(6.1.0)

Default markers use `role="img"` when non-interactive and switch to `role="button"` when they become interactive.

### Keyboard movement for default draggable markers

(6.4.0)

A default marker created with `{draggable: true}` can receive keyboard focus. While focused, the arrow keys move it by 1 pixel per press, or 10 pixels with Shift. For a custom marker element, the application manages focus and keyboard interaction.

### Draggable marker cursor on non-interactive maps

(github-releases)

From 6.1.0, a marker configured with `draggable: true` shows a grab cursor even if the map was created with `interactive: false`.

### Marker click events

(changelog-part-001)

Starting in 5.18.0, subscribe to marker clicks with `marker.on('click', handler)`.

## Popups and occlusion

### Popup edge padding

(5.16.0)

Pass `padding` to the `Popup` constructor to keep the popup away from the edges of the map container.

```js
const popup = new maplibregl.Popup({
    padding: {top: 16, right: 16, bottom: 16, left: 16}
});
```

### Popup opacity when hidden by the globe

(changelog-part-001)

Set `new Popup({locationOccludedOpacity: 0.3})` to keep a popup partially visible when its location is behind the globe. Version 5.6.1 restores normal opacity when the location comes back into view.

## Controls and geolocation

### Control class migration

(changelog-part-003)

Version 0.26.0 adds the `Control` suffix to built-in control class names, such as `NavigationControl` in place of `Navigation`. In 0.27.0, the base `Control` class is removed, so custom controls passed to `map.addControl()` must implement the control interface directly.

### CSS fullscreen control

(changelog-part-001)

In 5.18.0, `new FullscreenControl({pseudo: true})` forces CSS fullscreen even when the browser's native fullscreen API is available.

### Zoom-out control honors viewport constraints

(6.7.0)

`NavigationControl` disables its zoom-out button when viewport constraints prevent further zooming out.

### Camera behavior when following geolocation

(changelog-part-002)

In 0.39.0, `GeolocateControl` replaces `watchPosition` with `trackUserLocation` and uses the reported accuracy to fit the view. Control the maximum zoom with `fitBoundsOptions.maxZoom`, which defaults to 15. When tracking is active, moving the camera puts the control into the background state, where it stops following the user.

### Geolocation outside maximum bounds

(5.8.0)

`GeolocateControl` requires `trackUserLocation: true` to emit `outofmaxbounds` when the reported location falls outside the map's maximum bounds.

### Zoom during geolocation tracking

(2026-10-maplibre-gl-release-notes)

In 6.12.0, use `new GeolocateControl({trackUserLocation: true, zoomToUserAccuracy: false})` to follow position updates without adjusting the zoom to match the reported accuracy.

### Open compact attribution by default

(changelog-part-002)

Starting in 2.1.2, compact attribution opens by default. Allow space for the expanded attribution when positioning other controls.

## Containers, canvas, and CSS

### Legacy CSS selectors

(changelog-part-002)

Version 3.0.0 removes the deprecated `mapboxgl-` classes. Update custom stylesheets and DOM selectors to use the `maplibregl-` prefix.

### Resizing with the map container

(changelog-part-002)

In 3.0.0, the map automatically resizes when its container changes size. For these `resize` events, `originalEvent` carries `ResizeObserverEntry` data. Creating the observer alone does not emit an initial `resize`.

### Map containers from another window

(changelog-part-001)

Starting in 5.17.0, pass a container element from a popup window or a same-origin iframe directly to the `Map` constructor.

### Map canvas size limit

(changelog-part-001)

Starting in 3.2.0, set `maxCanvasSize: [width, height]` in the map constructor to cap the canvas dimensions. The default is `[4096, 4096]` and the map can lower the cap when it reaches the device's GL limits.

### Map pixel ratio

(changelog-part-002)

Starting in 2.1.0, set `pixelRatio` in the map constructor to override the device pixel ratio. Change it on an existing map with `map.setPixelRatio(1)`.

### Canvas and container accessors

(changelog-part-003)

In 0.7.0, replace direct reads of `map.canvas` and `map.container` with `map.getCanvas()` and `map.getContainer()`.

## HTML sanitization and Trusted Types

### Consecutive unsafe HTML attributes

(6.1.0-6.4.1)

`DOM.sanitize` now removes each unsafe attribute when several appear consecutively on the same element. Inline event handlers that previously survived in this case are stripped.

### Allowed attribution HTML

(2026-09-maplibre-gl-release-notes)

From 6.11.1, attribution sanitization preserves only allowed HTML tags and attributes, so custom attribution markup can be stripped even if it rendered in earlier versions.

### Attribution sanitization in 5.x

(2026-11-maplibre-gl-release-notes)

Version 5.24.1 brings attribution HTML allowlisting to the 5.x series and sanitizes each attribution separately before joining them. An unclosed disallowed tag in one attribution no longer erases the other credits.

### Trusted Types policy

(2026-11-maplibre-gl-release-notes)

In 6.19.0, use `setTrustedTypesPolicy` to configure the library's policy on pages that enforce Trusted Types.
