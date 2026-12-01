# Documents, Interactions, and Text

## Document scenes and I/O

### Document scene ordering

Place `DocumentGroup` before `WindowGroup` in `App.body` when the app declares both. This opts the app into SwiftUI's document-based architecture.

### Document creation sources (swiftui-2026)

Give each launch-scene `NewDocumentButton` a `DocumentCreationSource` with its own ID. SwiftUI passes the selected source through the `DocumentGroup` creation context so the initializer can start the corresponding flow.

```swift
DocumentGroupLaunchScene("Create a Page") {
    NewDocumentButton("Blank Page", source: DocumentCreationSource(id: "blank"))
    NewDocumentButton("From Photo", source: DocumentCreationSource(id: "photo"))
}
DocumentGroup { document in
    PageEditor(document: document)
} { configuration, context in
    PageDocument(configuration: configuration, context: context)
}
```

### Snapshot-based document I/O (swiftui-2026)

Use an `@Observable` model in `DocumentGroup` and conform it to `WritableDocument` to declare supported formats, supply `@MainActor func snapshot(contentType: UTType) async throws -> sending Snapshot`, and select a `DocumentWriter` using `configuration.contentType` in `writer(configuration:)`. The writer gets a destination URL, an optional previous snapshot for incremental writes, and Foundation `Subprogress` for reporting progress.

For reading, `ReadableDocument` declares its supported formats and applies the snapshot returned by a `DocumentReader`.

```swift
struct DataWriter: DocumentWriter {
    nonisolated func write(
        snapshot: sending Data, to destination: URL,
        previous: sending Data?, progress: consuming Subprogress
    ) async throws {
        try snapshot.write(to: destination)
    }
}
```

### URL-based document access

A `ReadableDocument` can read directly from the file URL, which lets it use URL-based frameworks or work with large files. Use `URLDocumentConfiguration` to get the file URL and last modification date and to coordinate additional file access.

### File-wrapper document adapters

Use `FileWrapperDocumentReader` and `FileWrapperDocumentWriter` when a `ReadableDocument` or `WritableDocument` uses file wrappers for its I/O.

### Exporting writable documents

Pass a `WritableDocument` to `fileExporter(isPresented:document:contentType:defaultFilename:onCompletion:onCancellation:)` to export it to disk in the requested content type.

## Dragging and reordering collections

### Multi-item drags and drop-to-delete (swiftui-2025)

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

Apply `.dragPreviewsFormation(.stack)` to the drag container on macOS to stack the previews for a multi-item drag.

### Reordering in lists, grids, and custom containers (swiftui-2026)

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

## Gestures, hover, and keyboard input

### Gesture input sources

Use `GestureInputKinds` when initializing gestures such as `DragGesture`, `LongPressGesture`, or `TapGesture` to restrict recognition to selected inputs, such as direct touch, indirect touch, stylus, or pointer.

### Gestures on window activation

Apply `.allowsWindowActivationEvents(true)` to let gestures receive the input event that activates their containing window.

### Gesture velocity in animations

Set `Transaction.tracksVelocity` on gesture-driven updates to track velocity for the handoff to an animation. Read `DragGesture.Value.velocity` if you need the velocity directly.

### Hover effects that activate together

Share a `HoverEffectGroup` across related views by passing it to each view's `hoverEffect(in:isEnabled:body:)` modifier.

### Modifier-key alternates

Use `modifierKeyAlternate(_:_:)` to replace a view while specified modifier keys are held. Observe the flags directly with `onModifierKeysChanged(mask:initial:_:)`.

## Controls, dialogs, and presentations

### Swipe actions outside List (swiftui-2026)

Attach `.swipeActions { DeleteButton() }` to each row in a custom layout and apply `.swipeActionsContainer()` to its enclosing `ScrollView` to coordinate the rows' swipe actions.

### Item-bound dialogs and alerts (swiftui-2026)

Set an optional state item to a value to present `.confirmationDialog("Delete?", item: $pendingItem) { item in DeleteButton(item) }`. The `.alert` overload takes the same `item:` binding and passes the item to its actions closure.

### Error-backed alerts

Present an alert directly from an optional error with `alert(error:actions:)` or `alert(error:actions:message:)`. SwiftUI uses the error to supply the title and passes it to the content closures.

### Cross-fade sheet transition

Choose the `crossFade` sheet transition to fade the sheet in over the presenting content.

### Slider tick marks

`Slider` automatically shows tick marks when you provide a `step`.

```swift
Slider(value: $volume, in: 0...10, step: 1)
```

## Text editing and search tokens

### Rich-text formatting rules

Use `AttributedTextFormattingDefinition` to define how attributed text can be styled in a particular editing context.

### Find navigation in editable views

Use `FindContext` to create a find navigator in views that support text editing.

### Text field completions

Add completion choices with `textInputSuggestions(_:)` and mark each choice with the text it should insert using `textInputCompletion(_:)`. The label can include details beyond the inserted value.

```swift
TextField("City", text: $city)
    .textInputSuggestions {
        Text("Paris, France").textInputCompletion("Paris")
    }
```

### Editable search tokens

Pass a binding to `editableTokens:` in `searchable(text:editableTokens:isPresented:placement:prompt:token:)`. The `token` closure receives a binding to the individual token so its view can edit it.
