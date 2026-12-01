# Web, Interoperability, and Scenes

## Web content and image loading

### WebPage navigation policy and bundled resources (swiftui-2025)

Supply a `NavigationDecider` to `WebPage` to allow or cancel a navigation action and adjust its `NavigationPreferences`. To route external links out of the web view, cancel their navigation and hand the URL to SwiftUI’s `openURL` action. Use a `URLSchemeHandler` to serve bundled HTML and CSS through a custom scheme.

### WebView scrolling defaults (swiftui-2025)

`WebView` bounces on both axes even when the content fits. Use `.scrollBounceBehavior(.basedOnSize, axes: .horizontal)` to restrict horizontal bounce to overflow, and enable the `.look` input kind with `webViewScrollInputBehavior` on visionOS to opt into look-to-scroll.

### AsyncImage HTTP caching (swiftui-2026)

On the 2027 OS releases, `AsyncImage` caches according to HTTP response headers by default. Use `AsyncImage(request: URLRequest(url: imageURL, cachePolicy: .returnCacheDataElseLoad))` for per-request control, or set a shared session configured with a custom `URLCache` on an ancestor using `.asyncImageURLSession(imageSession)`.

## UIKit and AppKit integration

### Hosting SwiftUI scenes in UIKit and AppKit

Use `UIHostingSceneDelegate` in UIKit or `NSHostingSceneRepresentation` in AppKit to host and present SwiftUI scenes.

### SwiftUI hosting in Interface Builder

On macOS 26, use `NSHostingView` in Interface Builder to embed SwiftUI content in an AppKit interface.

### Bridging SwiftUI environment values and UIKit traits

Conform an environment key to `UITraitBridgedEnvironmentKey` to bridge a SwiftUI environment value to its corresponding UIKit trait.

### AppKit gesture recognizers

Conform a wrapper to `NSGestureRecognizerRepresentable` to attach an AppKit gesture recognizer to a SwiftUI view.

## Utility windows, accessibility, and widgets

### Utility window visibility

Declare a `UtilityWindow` scene for a macOS utility panel and use `WindowVisibilityToggle` to let people show or hide it.

### Assistive Access scene (swiftui-2025)

On iOS 26, add `AssistiveAccess { SimplifiedContentView() }` alongside your `WindowGroup` in `App.body` to supply a dedicated interface when the app runs in Assistive Access.

### Widget detail levels (swiftui-2025)

Read `@Environment(\.levelOfDetail) private var levelOfDetail: LevelOfDetail` in a widget view with `WidgetKit` imported. Use `.simplified` to show fewer details and `.default` for the regular layout.

## Immersive spaces and RealityKit presentations

### Remote immersive rendering (swiftui-2025)

Use the macOS `RemoteImmersiveSpace` scene with CompositorServices to render stereo content on a visionOS 26 headset. The Mac app can receive input events and use hover effects in the remote space.

### Immersive passthrough tint and dimming

In an immersive space, pass `SurroundingsEffect.colorMultiply(_:)` or `SurroundingsEffect.dim(intensity:)` to `preferredSurroundingsEffect(_:)` to tint or dim passthrough.

### Popovers anchored to RealityKit entities (swiftui-2025)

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
