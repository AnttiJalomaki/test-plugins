# Scenes, Interoperability, and Diagnostics

## App scenes and utility panels

### Assistive Access scene

*Source: `swiftui-2025`.*

On iOS 26, add `AssistiveAccess { SimplifiedContentView() }` alongside your `WindowGroup` in `App.body` to supply a dedicated interface when the app runs in Assistive Access.

### Remote immersive rendering

*Source: `swiftui-2025`.*

Use the macOS `RemoteImmersiveSpace` scene with CompositorServices to render stereo content on a visionOS 26 headset. The Mac app can receive input events and use hover effects in the remote space.

### Utility window visibility

*Source: `swiftui-updates`.*

Declare a `UtilityWindow` scene for a macOS utility panel and use `WindowVisibilityToggle` to let people show or hide it.

## UIKit and AppKit integration

### Hosting SwiftUI scenes in UIKit and AppKit

*Source: `framework-updates`.*

Use `UIHostingSceneDelegate` in UIKit or `NSHostingSceneRepresentation` in AppKit to host and present SwiftUI scenes.

### SwiftUI hosting in Interface Builder

*Source: `wwdc25-whats-new`.*

On macOS 26, use `NSHostingView` in Interface Builder to embed SwiftUI content in an AppKit interface.

### Bridging SwiftUI environment values and UIKit traits

*Source: `swiftui-updates`.*

Conform an environment key to `UITraitBridgedEnvironmentKey` to bridge a SwiftUI environment value to its corresponding UIKit trait.

### AppKit gesture recognizers

*Source: `swiftui-updates`.*

Conform a wrapper to `NSGestureRecognizerRepresentable` to attach an AppKit gesture recognizer to a SwiftUI view.

## Widgets and accessibility

### Widget detail levels

*Source: `swiftui-2025`.*

Read `@Environment(\.levelOfDetail) private var levelOfDetail: LevelOfDetail` in a widget view with `WidgetKit` imported. Use `.simplified` to show fewer details and `.default` for the regular layout.

### Localized color names for accessibility

*Source: `swiftui-updates`.*

Use the `accessibilityName:` interpolation to produce a localized description of a SwiftUI color, for example `.accessibilityLabel(Text("\(accessibilityName: swatchColor)"))`.

## Development tools

### Exporting SwiftUI coding skills

*Source: `swiftui-2026`.*

Run `xcrun agent skills export` with Xcode 27 to export its bundled SwiftUI coding skills as Markdown for use in other tools.
