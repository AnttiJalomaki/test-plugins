# Documents, Web Content, Images, and Text

## Document scenes and creation

### Document scene ordering

*Source: `wwdc26-whats-new`.*

Place `DocumentGroup` before `WindowGroup` in `App.body` when the app declares both. This opts the app into SwiftUI's document-based architecture.

### Document creation sources

*Source: `swiftui-2026`.*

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

## Reading, writing, and exporting documents

### Snapshot-based document I/O

*Source: `swiftui-2026`.*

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

*Source: `framework-updates`.*

A `ReadableDocument` can read directly from the file URL, which lets it use URL-based frameworks or work with large files. Use `URLDocumentConfiguration` to get the file URL and last modification date and to coordinate additional file access.

### File-wrapper document adapters

*Source: `swiftui-updates`.*

Use `FileWrapperDocumentReader` and `FileWrapperDocumentWriter` when a `ReadableDocument` or `WritableDocument` uses file wrappers for its I/O.

### Exporting writable documents

*Source: `framework-updates`.*

Pass a `WritableDocument` to `fileExporter(isPresented:document:contentType:defaultFilename:onCompletion:onCancellation:)` to export it to disk in the requested content type.

## Web content and scrolling

### WebPage navigation policy and bundled resources

*Source: `swiftui-2025`.*

Supply a `NavigationDecider` to `WebPage` to allow or cancel a navigation action and adjust its `NavigationPreferences`. To route external links out of the web view, cancel their navigation and hand the URL to SwiftUI’s `openURL` action. Use a `URLSchemeHandler` to serve bundled HTML and CSS through a custom scheme.

### WebView scrolling defaults

*Source: `swiftui-2025`.*

`WebView` bounces on both axes even when the content fits. Use `.scrollBounceBehavior(.basedOnSize, axes: .horizontal)` to restrict horizontal bounce to overflow, and enable the `.look` input kind with `webViewScrollInputBehavior` on visionOS to opt into look-to-scroll.

## Image loading

### AsyncImage HTTP caching

*Source: `swiftui-2026`.*

On the 2027 OS releases, `AsyncImage` caches according to HTTP response headers by default. Use `AsyncImage(request: URLRequest(url: imageURL, cachePolicy: .returnCacheDataElseLoad))` for per-request control, or set a shared session configured with a custom `URLCache` on an ancestor using `.asyncImageURLSession(imageSession)`.

## Text editing and search

### Rich-text formatting rules

*Source: `framework-updates`.*

Use `AttributedTextFormattingDefinition` to define how attributed text can be styled in a particular editing context.

### Find navigation in editable views

*Source: `framework-updates`.*

Use `FindContext` to create a find navigator in views that support text editing.

### Text field completions

*Source: `swiftui-updates`.*

Add completion choices with `textInputSuggestions(_:)` and mark each choice with the text it should insert using `textInputCompletion(_:)`. The label can include details beyond the inserted value.

```swift
TextField("City", text: $city)
    .textInputSuggestions {
        Text("Paris, France").textInputCompletion("Paris")
    }
```

### Editable search tokens

*Source: `swiftui-updates`.*

Pass a binding to `editableTokens:` in `searchable(text:editableTokens:isPresented:placement:prompt:token:)`. The `token` closure receives a binding to the individual token so its view can edit it.
