# UI, Text, Scenes, and Documents

## Deprecations and callback isolation

### UIScreen main screen deprecation (26.0)

The 26 SDK formally deprecates `UIScreen.mainScreen` on iOS, tvOS, and visionOS.

### Localized string interpolation (26.0)

Interpolating nonlocalized types into `LocalizedStringResource`, `String(localized:)`, or `AttributedString(localized:)` now produces a deprecation warning. Interpolate a localized value, or use `String(describing: value)` when the nonlocalized representation is intentional.

### SwiftUI preference-change callback isolation (18.4)

The `onPreferenceChange` callback no longer requires `@Sendable`, removing the extra restriction on closures that access main-actor-isolated values.

## SwiftUI controls and form layout

### SwiftUI control-size ranges (26.0)

`ControlSize` is comparable and `controlSize(_:)` accepts a range to clamp the size inherited from the environment.

```swift
Button("Save") {}
    .controlSize(.small ... .large)
```

### Grouped-form footers and section actions (26.0)

With the macOS 26 SDK, grouped-form section footers use leading alignment and default text styling. Put actions on the section with `sectionActions(content:)` to place them at the trailing edge on macOS and in individual form rows on iOS and iPadOS.

### Button-style picker sizing (26.0)

Pickers that render as buttons fit their content by default with the iOS and macOS 26 SDKs. Apply `.buttonSizing(.flexible)` to fill the available width.

## Navigation, inspectors, gestures, and search

### NavigationLink container values (26.0)

With the version 26 SDKs, a `NavigationLink` forms a single view in view-list contexts. Apply `containerValue` to the link itself when the enclosing container needs a value previously set on the label or by the link's `ButtonStyle`.

### Inspector navigation requirements (26.0)

On iOS and iPadOS, place inspector columns in a `NavigationSplitView` hierarchy for presentation. Rebuilding with the 26 SDK can also make inspector toolbar items depend on navigation.

### SwiftUI gesture priority (26.0)

With the iOS, macOS, tvOS, and visionOS 26 SDKs, plain SwiftUI gestures yield to a view's existing UIKit and AppKit recognizers as well as its SwiftUI gestures. Use `highPriorityGesture(_:isEnabled:)` to take precedence or `simultaneousGesture(_:isEnabled:)` for equal priority.

### Search controller layout (26.0)

If a tab's search bar disappears on first selection, set `navigationItem.searchBarPlacementAllowsToolbarIntegration = false` when assigning the search controller. When presenting a `UISearchController` directly in an app built with the 26 SDK, adjust custom result-view constraints that relied on the removed `UIView-Encapsulated-Layout-Width` or `UIView-Encapsulated-Layout-Height` constraints.

## Text direction, indentation, and list markers

### Content-based writing direction (26.0)

`Text`, `TextEditor`, and `TextField` now derive each paragraph's base direction from its contents. Set `AttributedString.writingDirection` for individual paragraphs, or apply `.writingDirection(strategy: .layoutBased)` to follow the view's layout direction throughout.

### TextKit 2 paragraph indentation (26.0)

TextKit 2 interprets `firstLineHeadIndent`, `headIndent`, and `tailIndent` using the resolved paragraph writing direction when linked with the version 26 SDKs. Older builds use the UI language for indentation in `UILabel`, `NSTextField`, `SwiftUI.Text`, and `NSStringDrawing`.

### TextKit list-marker representation (26.0)

`includesTextListMarkers` on `NSTextList`, `NSTextContentStorage`, and `NSWritingToolsCoordinator` controls whether marker strings appear in the attributed text. TextKit 1 expects those strings in the text, and AppKit on macOS 26 adopts the TextKit 2 representation that UIKit has used since iOS 18.

## Writing Tools integration

### UIWritingToolsCoordinator delegate callbacks (18.4)

The two optional delegate methods for multiple containers are available. The coordinator calls `writingToolsCoordinator:requestsRangeInContextWithIdentifierForPoint:completion:` when implemented, and the delegate can invoke its completion block asynchronously.

### Writing Tools plain-text replacement attributes (18.5)

With `resultOptions = [.plainText]` on `NSWritingToolsCoordinator` or `UIWritingToolsCoordinator`, the attributed string in the delegate’s replacement callback uses the attributes the delegate supplied in `writingToolsCoordinator(_:requestsContextsFor:completion:)`. This also applies to the async callbacks.
