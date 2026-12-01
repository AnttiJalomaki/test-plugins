# Events and Controls

Load the sections relevant to the task. Source-batch labels identify the origin of each item; release-specific statements retain their stated scope.

## Listener subscriptions and layer-scoped listeners

### Event listener subscriptions

*Source batch: `5.0.0`.*

`map.on()` now returns a `Subscription`. Register each listener in a separate call and use `unsubscribe()` on the returned subscription to remove it.

```js
const subscription = map.on('moveend', onMoveEnd);
map.on('zoomend', onZoomEnd);
subscription.unsubscribe();
```

### Removing individual event listeners

*Source batch: `changelog-part-003`.*

From 0.25.0, pass the original listener to `off()`, for example `map.off('move', onMove)`. The one-argument form that removed all listeners for an event type is gone.

### One-time listeners scoped to a layer

*Source batch: `2026-09-maplibre-gl-release-notes`.*

From 6.11.2, `map.once(type, layerId, listener)` stays registered until the first event that hits the specified layer.

## Typed events and custom event names

### Event classes and typed event maps

*Source batch: `6.0.0`.*

Map events are class instances, and the abstract `Evented<EventType>` base class now infers listener types for `on()`, `once()`, and `off()` from its event map. `Camera` and `Style` use `MapEventType`, sources use `SourceEventType`, and `Marker`, `Popup`, `GeolocateControl`, and `FullscreenControl` have their own event classes and type maps.

### Migrating map event types

*Source batch: `6.0.0`.*

Use `MapBoxZoomEvent` in place of `MapLibreZoomEvent`, and `MapSourceDataEvent | MapStyleDataEvent` in place of `MapDataEvent` for `data`, `dataloading`, and `dataabort`. `MapMovementEvent` covers move, zoom, rotate, pitch, roll, and drag events and their start and end variants, and `MapEventType` now includes the roll events and types `style.load` as `MapStyleLoadEvent`.

### Event identification

*Source batch: `migration-v5-v6`.*

Check the event's `type` field to distinguish event variants in shared handlers, for example `event.type === 'style.load'`.

### Custom map event types

*Source batch: `5.8.0`.*

`MapEventType` is now an interface. Augment the `maplibre-gl` module to give listeners for application-defined events a typed payload.

```ts
import type {Map} from 'maplibre-gl';

declare module 'maplibre-gl' {
    interface MapEventType {
        'app:selection': {featureId: string};
    }
}

function logSelections(map: Map) {
    return map.on('app:selection', (event) => console.log(event.featureId));
}
```

### Checked map event names

*Source batch: `6.3.0`.*

TypeScript now checks event names passed to `map.on()`, `map.once()`, `map.listens()`, and `map.fire()`. Existing custom events can still use an explicit `as any` cast on the event name.

```ts
const eventName = 'app:refresh' as any;
map.on(eventName, () => console.log('Refresh'));
map.fire(eventName);
```

### Feature types in delegated map events

*Source batch: `changelog-part-002`.*

In 3.0.0, the `features` field on `MapLayerMouseEvent` and `MapLayerTouchEvent` is typed as `MapGeoJSONFeature[]`, exposing map-specific fields such as `layer`, `source`, `sourceLayer`, and `state`.

## Errors and loading lifecycle

### Error listener migration

*Source batch: `changelog-part-003`.*

In 0.22.0, replace `map.onError()` with `map.on('error', handler)`. Unhandled `error` events are printed to the console.

### Network failures on the map error event

*Source batch: `5.0.0`.*

Fetch failures such as CORS, DNS, and malformed URLs now surface as an `AJAXError` on the map's `error` event, with request details available on `event.error`.

### Worker script errors

*Source batch: `2026-09-maplibre-gl-release-notes`.*

From 6.11.0, worker script failures fire the map's `error` event. Listen for that event to surface a failure to load or start a worker.

### Canvas source load errors

*Source batch: `2026-10-maplibre-gl-release-notes`.*

From 6.12.0, `CanvasSource` reports load failures through the map's `error` event.

### `style.load` after a style diff

*Source batch: `5.16.0`.*

`map.setStyle()` now emits `style.load` when it applies changes as a diff, including when you pass a style JSON object. Use this event to refresh UI that depends on the loaded style.

```js
map.on('style.load', refreshStyleDependentUI);
map.setStyle(nextStyle);
```

### Data lifecycle events

*Source batch: `changelog-part-003`.*

Version 0.25.0 consolidates the older undocumented lifecycle events into `data` and `dataloading`. In 0.26.0, style and source loads emit `dataloading`.

### Load event without a style

*Source batch: `changelog-part-003`.*

In 0.14.2, the map emits `load` even when constructed without an initial style. In 0.14.3, tile responses with a Not Found status also allow `load` to fire.

### Load and idle after a tile failure

*Source batch: `2026-10-maplibre-gl-release-notes`.*

In 6.14.0, a failed tile with a status other than 404 can settle without blocking `load` and `idle` indefinitely. In 6.15.0, both events also wait for other pending tiles to finish after a tile fails.

### Tile request cancellation

*Source batch: `changelog-part-002`.*

Starting in 2.1.2, canceled tile requests emit `dataabort` and `sourcedataabort`. In 3.0.0, zooming in across multiple levels can cancel requests for tiles that have yet to load.

## Geolocation tracking and bounds

### Camera behavior when following geolocation

*Source batch: `changelog-part-002`.*

In 0.39.0, `GeolocateControl` replaces `watchPosition` with `trackUserLocation` and uses the reported accuracy to fit the view. Control the maximum zoom with `fitBoundsOptions.maxZoom`, which defaults to 15. When tracking is active, moving the camera puts the control into the background state, where it stops following the user.

### Geolocation outside maximum bounds

*Source batch: `5.8.0`.*

`GeolocateControl` requires `trackUserLocation: true` to emit `outofmaxbounds` when the reported location falls outside the map's maximum bounds.

### Zoom during geolocation tracking

*Source batch: `2026-10-maplibre-gl-release-notes`.*

In 6.12.0, use `new GeolocateControl({trackUserLocation: true, zoomToUserAccuracy: false})` to follow position updates without adjusting the zoom to match the reported accuracy.

## Marker interaction, accessibility, and visibility

### Marker click events

*Source batch: `changelog-part-001`.*

Starting in 5.18.0, subscribe to marker clicks with `marker.on('click', handler)`.

### Default marker accessibility roles

*Source batch: `6.1.0`.*

Default markers use `role="img"` when non-interactive and switch to `role="button"` when they become interactive.

### Keyboard movement for default draggable markers

*Source batch: `6.4.0`.*

A default marker created with `{draggable: true}` can receive keyboard focus. While focused, the arrow keys move it by 1 pixel per press, or 10 pixels with Shift. For a custom marker element, the application manages focus and keyboard interaction.

### Draggable marker cursor on non-interactive maps

*Source batch: `github-releases`.*

From 6.1.0, a marker configured with `draggable: true` shows a grab cursor even if the map was created with `interactive: false`.

### Marker drag longitude on the globe

*Source batch: `5.4.0`.*

Dragging a marker on the globe now corrects the spurious ±360° offset that could appear in its reported longitude.

### Marker opacity and covered styling

*Source batch: `5.20.0`.*

In 5.23.0, `Marker` opacity values accept numbers as well as strings, including `{opacity: 1, opacityWhenCovered: 0.3}` in the constructor options. The marker element gets the `maplibregl-marker-covered` CSS class while terrain or the globe covers it.

## Popup placement and occlusion

### Popup edge padding

*Source batch: `5.16.0`.*

Pass `padding` to the `Popup` constructor to keep the popup away from the edges of the map container.

```js
const popup = new maplibregl.Popup({
    padding: {top: 16, right: 16, bottom: 16, left: 16}
});
```

### Popup opacity when hidden by the globe

*Source batch: `changelog-part-001`.*

Set `new Popup({locationOccludedOpacity: 0.3})` to keep a popup partially visible when its location is behind the globe. Version 5.6.1 restores normal opacity when the location comes back into view.

## Navigation, fullscreen, box selection, and touch menus

### Zoom-out control honors viewport constraints

*Source batch: `6.7.0`.*

`NavigationControl` disables its zoom-out button when viewport constraints prevent further zooming out.

### CSS fullscreen control

*Source batch: `changelog-part-001`.*

In 5.18.0, `new FullscreenControl({pseudo: true})` forces CSS fullscreen even when the browser's native fullscreen API is available.

### Custom box-zoom completion

*Source batch: `5.20.0`.*

Set `boxZoom.boxZoomEnd` in the map options to choose the action that runs when the user completes a Shift-drag box selection.

```js
const map = new maplibregl.Map({
    container: 'map',
    style,
    boxZoom: {boxZoomEnd: onBoxSelection}
});
```

### Touch context menus

*Source batch: `2026-09-maplibre-gl-release-notes`.*

In 6.11.0, a touch long press fires the map's `contextmenu` event. Existing handlers for that event can also receive touch interactions.

### Open compact attribution by default

*Source batch: `changelog-part-002`.*

Starting in 2.1.2, compact attribution opens by default. Allow space for the expanded attribution when positioning other controls.
