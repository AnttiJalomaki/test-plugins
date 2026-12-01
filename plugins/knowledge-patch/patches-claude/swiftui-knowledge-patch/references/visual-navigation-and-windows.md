# Visual Design, Navigation, and Windows

## Window adaptation and appearance

### iPad menu commands and window resizing

*Source: `swiftui-2025`.*

The scene’s existing `.commands { TextEditingCommands() }` also populates the iPadOS 26 menu bar. Migrate away from the deprecated `UIRequiresFullscreen` Info.plist key and let `NavigationSplitView` adapt its visible columns as the window resizes.

### Resizable iPhone apps

*Source: `swiftui-2026`.*

iPhone apps can be resized in iPhone Mirroring and when running on iPad. Use the resize handles in Xcode 27 Live Previews to test those window sizes.

### macOS window resize anchor

*Source: `swiftui-2025`.*

SwiftUI synchronizes content-driven window resize animations with the content animation. Apply `.windowResizeAnchor(.top)` to the content view to anchor the resize at the top, for example when switching between settings tabs of different heights.

### Inactive iPad windows

*Source: `swiftui-2026`.*

Standard icons and text dim when an iPad window becomes inactive. Read `@Environment(\.appearsActive)` in custom controls and use its value to adjust their appearance.

## Toolbars and menu commands

### Toolbar item groups

*Source: `swiftui-2025`.*

Place `ToolbarSpacer(.fixed, placement: .primaryAction)` between items in the same toolbar placement to put them in separate Liquid Glass groups.

### Toolbar overflow and priority

*Source: `swiftui-2026`.*

Use `.visibilityPriority(.high)` on a `ToolbarItemGroup` to keep it visible longer as space shrinks. Use `ToolbarOverflowMenu` for actions that should always live in overflow, and `.topBarPinnedTrailing` for an action that must stay visible.

```swift
EditorView().toolbar {
    ToolbarItemGroup {
        UndoButton()
        RedoButton()
    }
        .visibilityPriority(.high)
    ToolbarOverflowMenu { ExportButton() }
    ToolbarItem(placement: .topBarPinnedTrailing) { ShareButton() }
}
```

### Vertical toolbar controls

*Source: `2026-12-swiftui-documentation`.*

Read `@Environment(\.toolbarVerticalEdge)` to position custom UI relative to the system’s vertical controls, or use `toolbarVerticalBehavior(_:)` to opt a view out and move its bar content to the standard top and bottom toolbars. Set individual standard or customizable items with `axisBehavior(_:)` and values such as `.horizontalOnly` or `.verticalPreferred`, and use `toolbarVerticalCompressionBehavior(_:)` with `.prefersToolbarItems` or `.prefersTabBar` to choose which content to favor when bars share limited space.

```swift
Text("Library")
    .toolbar {
        ToolbarItem {
            Button("Refresh", action: refresh)
        }
        .axisBehavior(.verticalPreferred)
    }
```

### Menu bar icons

*Source: `swiftui-2026`.*

iPad and Mac menu bars now show fewer command icons by default. Apply `.labelStyle(.titleAndIcon)` to the command's `Label` to show its icon.

### Collapse the navigation bar on scroll

*Source: `swiftui-2026`.*

Apply `.toolbarMinimizeBehavior(.onScrollDown, for: .navigationBar)` to a scroll view to collapse the navigation bar as the user scrolls down.

## Navigation, presentations, and controls

### Prominent tabs

*Source: `swiftui-2026`.*

Declare `Tab(role: .prominent) { CartView() }` inside a `TabView` to place a destination at the bottom trailing edge, apart from the other tabs.

### Search placement in a split view

*Source: `wwdc25-whats-new`.*

Apply `.searchable(text:)` to the outer `NavigationSplitView`. In iOS and iPadOS 26, this places search at the bottom on iPhone and in the top trailing corner on iPad.

```swift
NavigationSplitView {
    Text("Trips")
} detail: {
    Text("Select a trip")
}
.searchable(text: $query)
```

### Item-bound dialogs and alerts

*Source: `swiftui-2026`.*

Set an optional state item to a value to present `.confirmationDialog("Delete?", item: $pendingItem) { item in DeleteButton(item) }`. The `.alert` overload takes the same `item:` binding and passes the item to its actions closure.

### Error-backed alerts

*Source: `swiftui-updates`.*

Present an alert directly from an optional error with `alert(error:actions:)` or `alert(error:actions:message:)`. SwiftUI uses the error to supply the title and passes it to the content closures.

### Cross-fade sheet transition

*Source: `framework-updates`.*

Choose the `crossFade` sheet transition to fade the sheet in over the presenting content.

### Slider tick marks

*Source: `framework-updates`.*

`Slider` automatically shows tick marks when you provide a `step`.

```swift
Slider(value: $volume, in: 0...10, step: 1)
```

## Glass and color

### Interactive glass on macOS

*Source: `swiftui-2026`.*

Custom Liquid Glass elements on macOS can now use interactive glass to respond to pointer clicks.

### System Liquid Glass tint

*Source: `wwdc26-whats-new`.*

On the 2027 OS releases, SwiftUI Liquid Glass automatically updates its tint when the user adjusts the system Liquid Glass slider.

### Resolved HDR colors

*Source: `framework-updates`.*

Use `Color.ResolvedHDR` to represent resolved RGBA components together with HDR headroom information.

## Adaptive arrangements

### Adaptive arrangement views

*Source: `2026-12-swiftui-documentation`.*

Use `ArrangementView` to lay out primary and secondary content in response to the environment. Select a style with `arrangementViewStyle(_:)`, or implement `ArrangementViewStyle.makeBody(configuration:)` and build a custom layout from `configuration.primary` and `configuration.secondary`.

### Split arrangement axes and sizing

*Source: `2026-12-swiftui-documentation`.*

The `.split` style places the views side by side on the axes allowed by `axes(_:)`, and children can read the current axis with `@Environment(\.splitArrangementAxis)`. Size a child relative to its companion with `splitArrangementLayoutRatio(_:)` or its per-axis minimum, ideal, and maximum overload, set absolute width and height constraints with `splitArrangementLayoutSize(minWidth:idealWidth:maxWidth:minHeight:idealHeight:maxHeight:)`, or prefer the child’s own ideal size with `splitArrangementFixedLayoutSize(horizontal:vertical:)`.

```swift
arrangement.arrangementViewStyle(.split.axes(.horizontal))
```

### Overlay arrangements

*Source: `2026-12-swiftui-documentation`.*

The `.overlay` style layers the primary view above the secondary view, and its `axes(_:)` controls which axes can switch to a side-by-side layout. Use `overlayArrangementEdge(_:)` to anchor the overlaid content to a vertical or horizontal edge and `@Environment(\.overlayArrangementZIndex)` to read a child’s z-index.

## Hardware regions and device state

### Hardware reserved regions

*Source: `2026-12-swiftui-documentation`.*

Query a view’s intersecting hardware regions with `GeometryProxy.reservedRegions(kind:options:layoutDirectionBehavior:)` to work around camera occlusions or hinge divisions using kinds such as `.occlusion` and `.division`. Pass `.includeInactive` to include inactive regions and use `ReservedRegion.ID` to track the same region across coordinate spaces or over time.

### Hinge state

*Source: `2026-12-swiftui-documentation`.*

On iPhone Duo, attach `onHingeChange(isEnabled:_:)` to receive updates as a `DeviceHingeContext`. Use `DeviceHinge` to read the current angle and status, such as `.closed`, `.partiallyOpen`, or `.fullyOpen`.

### Camera capture accessory

*Source: `2026-12-swiftui-documentation`.*

Use `CameraCaptureAccessory` to show content on the outer display of iPhone Duo while the device is open, the app is in the foreground, and a camera capture session is active.
