# Interaction, Spatial Layout, and Charts

## Dragging, reordering, and swipe actions

### Multi-item drags and drop-to-delete

*Source: `swiftui-2025`.*

Mark each draggable child with its ID, then supply the selection and a resolver on the container. SwiftUI asks for the payloads lazily at the drop, and on macOS you can opt into deletion and remove the reported IDs when the session ends with `.delete`.

```swift
ScrollView {
    LazyVStack {
        ForEach(photos) { photo in
            PhotoThumbnail(photo: photo).draggable(containerItemID: photo.id)
        }
    }
}
.dragContainer(for: Photo.self, selection: selectedPhotoIDs) { ids in
    ids.compactMap { id in photos.first { $0.id == id } }
}
.dragConfiguration(DragConfiguration(allowMove: false, allowDelete: true))
.onDragSessionUpdated { session in
    if session.phase == .ended(.delete) {
        deletePhotos(session.draggedItemIDs(for: Photo.ID.self))
    }
}
```

### Stacked drag previews

*Source: `wwdc25-whats-new`.*

Apply `.dragPreviewsFormation(.stack)` to the drag container on macOS to stack the previews for a multi-item drag.

### Reordering in lists, grids, and custom containers

*Source: `swiftui-2026`.*

Mark the `ForEach` with `.reorderable()` and update the underlying collection from the `ReorderDifference` delivered to `.reorderContainer(for:)`. The same pattern works on watchOS, with single-collection moves placing the source IDs before the destination ID or at the end.

```swift
import OrderedCollections

LazyVGrid(columns: [GridItem(.adaptive(minimum: 80))]) {
    ForEach(stickers) { sticker in StickerView(sticker: sticker) }
        .reorderable()
}
.reorderContainer(for: Sticker.self) { difference in
    var order = OrderedDictionary(uniqueKeys: stickers.map(\.id), values: stickers)
    let offset: Int? = switch difference.destination.position {
    case .before(let id): order.keys.firstIndex(of: id)
    case .end: nil
    }
    order.move(keys: difference.sources, to: offset ?? stickers.endIndex)
    stickers = order.values.elements
}
```

### Swipe actions outside List

*Source: `swiftui-2026`.*

Attach `.swipeActions { DeleteButton() }` to each row in a custom layout and apply `.swipeActionsContainer()` to its enclosing `ScrollView` to coordinate the rows' swipe actions.

## Gesture input, animation, and hover

### Gesture input sources

*Source: `swiftui-updates`.*

Use `GestureInputKinds` when initializing gestures such as `DragGesture`, `LongPressGesture`, or `TapGesture` to restrict recognition to selected inputs, such as direct touch, indirect touch, stylus, or pointer.

### Gesture velocity in animations

*Source: `swiftui-updates`.*

Set `Transaction.tracksVelocity` on gesture-driven updates to track velocity for the handoff to an animation. Read `DragGesture.Value.velocity` if you need the velocity directly.

### Hover effects that activate together

*Source: `swiftui-updates`.*

Share a `HoverEffectGroup` across related views by passing it to each view's `hoverEffect(in:isEnabled:body:)` modifier.

### Gestures on window activation

*Source: `swiftui-updates`.*

Apply `.allowsWindowActivationEvents(true)` to let gestures receive the input event that activates their containing window.

### Modifier-key alternates

*Source: `swiftui-updates`.*

Use `modifierKeyAlternate(_:_:)` to replace a view while specified modifier keys are held. Observe the flags directly with `onModifierKeysChanged(mask:initial:_:)`.

## Spatial layout and measurement

### Volumetric overlays and alignment

*Source: `swiftui-2025`.*

On visionOS, `VStackLayout().depthAlignment(.center)` aligns children along the depth axis. Position an overlay in three dimensions by passing an `Alignment3D` value to `Model3D(named: "Map").spatialOverlay(alignment: sunAlignment) { Model3D(named: "Sun") }`.

### Overlapping spatial layout

*Source: `framework-updates`.*

Use `SpatialContainer` to align overlapping views in three dimensions.

### Volumetric aspect ratio and rotation

*Source: `framework-updates`.*

Use `aspectRatio3D(_:contentMode:)` to size volumetric content to a three-dimensional aspect ratio and `rotation3DLayout(_:)` to rotate content as part of layout.

### Depth spacing in ZStack

*Source: `swiftui-updates`.*

On visionOS, supply `spacing:` to set the distance between a stack's children along the depth axis.

```swift
ZStack(alignment: .center, spacing: 16) {
    Text("One")
    Text("Two")
}
```

### Depth-aware ornament anchors

*Source: `swiftui-updates`.*

Pass a `UnitPoint3D` to `OrnamentAttachmentAnchor.scene(_:)` to position a volume's ornament along its depth as well as its height and width.

### Physical distances in spatial views

*Source: `swiftui-updates`.*

Use `PhysicalMetricsConverter` to translate between display points and physical distances on visionOS.

## Spatial interaction and presentation

### Manipulation and surface snapping

*Source: `swiftui-2025`.*

Apply `.manipulable()` to a model view and read `@Environment(\.surfaceSnappingInfo)` to react to the surface it snaps to. For example, show a pedestal only when `snappingInfo.classification == .table`.

### Popovers anchored to RealityKit entities

*Source: `swiftui-2025`.*

Set a `PresentationComponent` on a child entity to anchor a SwiftUI popover in a `RealityView`. Given an existing `parent` entity and a SwiftUI `isPresented` state value, configure the anchor when building the scene:

```swift
let anchor = Entity()
parent.addChild(anchor)
anchor.components[PresentationComponent.self] = PresentationComponent(
    isPresented: $isPresented,
    configuration: .popover(arrowEdge: .bottom),
    content: Text("Details")
)
```

### Observation for RealityKit entities

*Source: `wwdc25-whats-new`.*

RealityKit entities conform to `Observable`, so SwiftUI views can observe changes to entities they depend on.

### Immersive passthrough tint and dimming

*Source: `swiftui-updates`.*

In an immersive space, pass `SurroundingsEffect.colorMultiply(_:)` or `SurroundingsEffect.dim(intensity:)` to `preferredSurroundingsEffect(_:)` to tint or dim passthrough.

## Three-dimensional charts

### Function surfaces in three-dimensional charts

*Source: `swiftui-2025`.*

Use `SurfacePlot` inside `Chart3D` to compute z from x and y. Set the depth domain independently with `chartZScale(domain:)`.

```swift
import Charts
import SwiftUI

Chart3D {
    SurfacePlot(x: "x", y: "y", z: "z") { x, y in sin(x) * cos(y) }
}
.chartXScale(domain: -3 ... 3)
.chartYScale(domain: -3 ... 3)
.chartZScale(domain: -1 ... 1)
```
