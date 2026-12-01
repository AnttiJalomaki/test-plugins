# Events, types, and errors

## Listener registration and event types

### Event listener subscriptions

(5.0.0)

`map.on()` now returns a `Subscription`. Register each listener in a separate call and use `unsubscribe()` on the returned subscription to remove it.

```js
const subscription = map.on('moveend', onMoveEnd);
map.on('zoomend', onZoomEnd);
subscription.unsubscribe();
```

### Removing individual event listeners

(changelog-part-003)

From 0.25.0, pass the original listener to `off()`, for example `map.off('move', onMove)`. The one-argument form that removed all listeners for an event type is gone.

### Custom map event types

(5.8.0)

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

### Event classes and typed event maps

(6.0.0)

Map events are class instances, and the abstract `Evented<EventType>` base class now infers listener types for `on()`, `once()`, and `off()` from its event map. `Camera` and `Style` use `MapEventType`, sources use `SourceEventType`, and `Marker`, `Popup`, `GeolocateControl`, and `FullscreenControl` have their own event classes and type maps.

### Migrating map event types

(6.0.0)

Use `MapBoxZoomEvent` in place of `MapLibreZoomEvent`, and `MapSourceDataEvent | MapStyleDataEvent` in place of `MapDataEvent` for `data`, `dataloading`, and `dataabort`. `MapMovementEvent` covers move, zoom, rotate, pitch, roll, and drag events and their start and end variants, and `MapEventType` now includes the roll events and types `style.load` as `MapStyleLoadEvent`.

### Event identification

(migration-v5-v6)

Check the event's `type` field to distinguish event variants in shared handlers, for example `event.type === 'style.load'`.

### Checked map event names

(6.3.0)

TypeScript now checks event names passed to `map.on()`, `map.once()`, `map.listens()`, and `map.fire()`. Existing custom events can still use an explicit `as any` cast on the event name.

```ts
const eventName = 'app:refresh' as any;
map.on(eventName, () => console.log('Refresh'));
map.fire(eventName);
```

### Feature types in delegated map events

(changelog-part-002)

In 3.0.0, the `features` field on `MapLayerMouseEvent` and `MapLayerTouchEvent` is typed as `MapGeoJSONFeature[]`, exposing map-specific fields such as `layer`, `source`, `sourceLayer`, and `state`.

## Lifecycle events and failures

### `style.load` after a style diff

(5.16.0)

`map.setStyle()` now emits `style.load` when it applies changes as a diff, including when you pass a style JSON object. Use this event to refresh UI that depends on the loaded style.

```js
map.on('style.load', refreshStyleDependentUI);
map.setStyle(nextStyle);
```

### One-time listeners scoped to a layer

(2026-09-maplibre-gl-release-notes)

From 6.11.2, `map.once(type, layerId, listener)` stays registered until the first event that hits the specified layer.

### Touch context menus

(2026-09-maplibre-gl-release-notes)

In 6.11.0, a touch long press fires the map's `contextmenu` event. Existing handlers for that event can also receive touch interactions.

### Data lifecycle events

(changelog-part-003)

Version 0.25.0 consolidates the older undocumented lifecycle events into `data` and `dataloading`. In 0.26.0, style and source loads emit `dataloading`.

### Load event without a style

(changelog-part-003)

In 0.14.2, the map emits `load` even when constructed without an initial style. In 0.14.3, tile responses with a Not Found status also allow `load` to fire.

### Load and idle after a tile failure

(2026-10-maplibre-gl-release-notes)

In 6.14.0, a failed tile with a status other than 404 can settle without blocking `load` and `idle` indefinitely. In 6.15.0, both events also wait for other pending tiles to finish after a tile fails.

### Error listener migration

(changelog-part-003)

In 0.22.0, replace `map.onError()` with `map.on('error', handler)`. Unhandled `error` events are printed to the console.

### Network failures on the map error event

(5.0.0)

Fetch failures such as CORS, DNS, and malformed URLs now surface as an `AJAXError` on the map's `error` event, with request details available on `event.error`.

### Canvas source load errors

(2026-10-maplibre-gl-release-notes)

From 6.12.0, `CanvasSource` reports load failures through the map's `error` event.

### Worker script errors

(2026-09-maplibre-gl-release-notes)

From 6.11.0, worker script failures fire the map's `error` event. Listen for that event to surface a failure to load or start a worker.

## Style types and validation

### Typed paint and layout properties

(6.0.0)

The `getLayoutProperty()`, `setLayoutProperty()`, `getPaintProperty()`, and `setPaintProperty()` TypeScript signatures use the actual property types. Update callers that relied on unrestricted property names or values.

### TypeScript style types in 2.0.0

(changelog-part-002)

Use `StyleSpecification`, `LayerSpecification`, and `SourceSpecification` where code used `Style`, `AnyLayer`, and `AnySourceData`. Source configuration types use the `*SourceSpecification` names. For layer properties, use indexed types such as `SymbolLayerSpecification['layout']` or `FillLayerSpecification['paint']`.

### Style validation at map construction

(changelog-part-002)

In 3.0.0, pass `validateStyle: false` in the map constructor options to disable style validation.

### Style validation warnings

> **Prerelease (`6.0.0-22`):** This guidance may change before stable release.

(6.0.0-22)

Style loading continues after logging a validation warning, including when a filter mixes legacy and expression syntax.

### Style paths in runtime warnings

> **Prerelease (`6.0.0-22`):** This guidance may change before stable release.

(6.0.0-22)

Runtime style warnings identify the offending location in the style, such as `layers[3].paint.line-color` or `layers[3].filter`.

### Warning severity in standalone style validation

(github-releases)

The style-spec dependency in 6.0.0 moves to version 25, which can throw an error with warning severity for legacy expressions. Code that calls the validator directly should account for that severity when handling validation errors.
