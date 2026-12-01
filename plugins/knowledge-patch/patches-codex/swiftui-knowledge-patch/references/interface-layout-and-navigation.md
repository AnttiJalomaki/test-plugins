# Interface, Layout, and Navigation

## Window adaptation and menu commands

### iPad menu commands and window resizing (swiftui-2025)

The scene’s existing `.commands { TextEditingCommands() }` also populates the iPadOS 26 menu bar. Migrate away from the deprecated `UIRequiresFullscreen` Info.plist key and let `NavigationSplitView` adapt its visible columns as the window resizes.

### Resizable iPhone apps (swiftui-2026)

iPhone apps can be resized in iPhone Mirroring and when running on iPad. Use the resize handles in Xcode 27 Live Previews to test those window sizes.

### Inactive iPad windows (swiftui-2026)

Standard icons and text dim when an iPad window becomes inactive. Read `@Environment(\.appearsActive)` in custom controls and use its value to adjust their appearance.

### macOS window resize anchor (swiftui-2025)

SwiftUI synchronizes content-driven window resize animations with the content animation. Apply `.windowResizeAnchor(.top)` to the content view to anchor the resize at the top, for example when switching between settings tabs of different heights.

### Menu bar icons (swiftui-2026)

iPad and Mac menu bars now show fewer command icons by default. Apply `.labelStyle(.titleAndIcon)` to the command's `Label` to show its icon.

## Toolbars, tabs, search, and Liquid Glass

### Toolbar item groups (swiftui-2025)

Place `ToolbarSpacer(.fixed, placement: .primaryAction)` between items in the same toolbar placement to put them in separate Liquid Glass groups.

### Toolbar overflow and priority (swiftui-2026)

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

### Collapse the navigation bar on scroll (swiftui-2026)

Apply `.toolbarMinimizeBehavior(.onScrollDown, for: .navigationBar)` to a scroll view to collapse the navigation bar as the user scrolls down.

### Prominent tabs (swiftui-2026)

Declare `Tab(role: .prominent) { CartView() }` inside a `TabView` to place a destination at the bottom trailing edge, apart from the other tabs.

### Search placement in a split view

Apply `.searchable(text:)` to the outer `NavigationSplitView`. In iOS and iPadOS 26, this places search at the bottom on iPhone and in the top trailing corner on iPad.

```swift
NavigationSplitView {
    Text("Trips")
} detail: {
    Text("Select a trip")
}
.searchable(text: $query)
```

### Interactive glass on macOS (swiftui-2026)

Custom Liquid Glass elements on macOS can now use interactive glass to respond to pointer clicks.

### System Liquid Glass tint

On the 2027 OS releases, SwiftUI Liquid Glass automatically updates its tint when the user adjusts the system Liquid Glass slider.

## Adaptive arrangements and device geometry

### Adaptive arrangement views

Use `ArrangementView` to lay out primary and secondary content in response to the environment. Select a style with `arrangementViewStyle(_:)`, or implement `ArrangementViewStyle.makeBody(configuration:)` and build a custom layout from `configuration.primary` and `configuration.secondary`.

### Split arrangement axes and sizing

The `.split` style places the views side by side on the axes allowed by `axes(_:)`, and children can read the current axis with `@Environment(\.splitArrangementAxis)`. Size a child relative to its companion with `splitArrangementLayoutRatio(_:)` or its per-axis minimum, ideal, and maximum overload, set absolute width and height constraints with `splitArrangementLayoutSize(minWidth:idealWidth:maxWidth:minHeight:idealHeight:maxHeight:)`, or prefer the child’s own ideal size with `splitArrangementFixedLayoutSize(horizontal:vertical:)`.

```swift
arrangement.arrangementViewStyle(.split.axes(.horizontal))
```

### Overlay arrangements

The `.overlay` style layers the primary view above the secondary view, and its `axes(_:)` controls which axes can switch to a side-by-side layout. Use `overlayArrangementEdge(_:)` to anchor the overlaid content to a vertical or horizontal edge and `@Environment(\.overlayArrangementZIndex)` to read a child’s z-index.

### Hardware reserved regions

Query a view’s intersecting hardware regions with `GeometryProxy.reservedRegions(kind:options:layoutDirectionBehavior:)` to work around camera occlusions or hinge divisions using kinds such as `.occlusion` and `.division`. Pass `.includeInactive` to include inactive regions and use `ReservedRegion.ID` to track the same region across coordinate spaces or over time.

### Hinge state

On iPhone Duo, attach `onHingeChange(isEnabled:_:)` to receive updates as a `DeviceHingeContext`. Use `DeviceHinge` to read the current angle and status, such as `.closed`, `.partiallyOpen`, or `.fullyOpen`.

### Camera capture accessory

Use `CameraCaptureAccessory` to show content on the outer display of iPhone Duo while the device is open, the app is in the foreground, and a camera capture session is active.

## Spatial layout and manipulation

### Volumetric overlays and alignment (swiftui-2025)

On visionOS, `VStackLayout().depthAlignment(.center)` aligns children along the depth axis. Position an overlay in three dimensions by passing an `Alignment3D` value to `Model3D(named: "Map").spatialOverlay(alignment: sunAlignment) { Model3D(named: "Sun") }`.

### Overlapping spatial layout

Use `SpatialContainer` to align overlapping views in three dimensions.

### Volumetric aspect ratio and rotation

Use `aspectRatio3D(_:contentMode:)` to size volumetric content to a three-dimensional aspect ratio and `rotation3DLayout(_:)` to rotate content as part of layout.

### Depth spacing in ZStack

On visionOS, supply `spacing:` to set the distance between a stack's children along the depth axis.

```swift
ZStack(alignment: .center, spacing: 16) {
    Text("One")
    Text("Two")
}
```

### Depth-aware ornament anchors

Pass a `UnitPoint3D` to `OrnamentAttachmentAnchor.scene(_:)` to position a volume's ornament along its depth as well as its height and width.

### Physical distances in spatial views

Use `PhysicalMetricsConverter` to translate between display points and physical distances on visionOS.

### Manipulation and surface snapping (swiftui-2025)

Apply `.manipulable()` to a model view and read `@Environment(\.surfaceSnappingInfo)` to react to the surface it snaps to. For example, show a pedestal only when `snappingInfo.classification == .table`.
