# State, Concurrency, Animation, and Builders

## State initialization and composition

### Lazy State initialization

*Source: `swiftui-2026`.*

The Xcode 27 `@State` macro lazily evaluates the initial value once per view identity, including on iOS 17, macOS 14, and aligned releases. For values supplied by `init`, omit the inline default because it takes precedence, and initialize non-state stored properties before assigning state.

```swift
struct Counter: View {
    let title: String
    @State private var count: Int

    init(title: String, start: Int) {
        self.title = title
        self.count = start
    }

    var body: some View { Text("\(title): \(count)") }
}
```

### State composition and synthesized initializers

*Source: `swiftui-2026`.*

Remove other property wrappers stacked with `@State`. If an extension used a synthesized memberwise initializer for a view with private state, define the initializer explicitly.

## Callback concurrency

### Off-main layout and effect callbacks

*Source: `swiftui-2025`.*

SwiftUI can call `Layout` requirements, `Shape.path(in:)`, `visualEffect`, and the transform closure of `onGeometryChange` off the main actor. Capture a sendable snapshot of view state before a `@Sendable` callback runs, for example `Text("Loading").visualEffect { [pulse] content, _ in content.blur(radius: pulse ? 2 : 0) }`.

## Builders and deployment compatibility

### Unified ContentBuilder

*Source: `swiftui-2026`.*

Xcode 27 unifies builders such as `ViewBuilder` under `@ContentBuilder`, which works with older deployment targets. Builders including those on `Group`, `ForEach`, and `Section` accept unconstrained elements, with the assembled content conforming to the required protocol when its elements do.

### ShapeStyle and type-name ambiguities

*Source: `swiftui-2026`.*

When a styled expression becomes ambiguous in `background` or `overlay`, use the closure overload, such as `.overlay { Color.blue.opacity(0.3).blendMode(.overlay) }`. Qualify colliding names in builder bodies, such as `SwiftUI.Color.clear`.

### Concrete builder result types

*Source: `swiftui-2026`.*

A two-expression stack can now produce `VStack<TupleContent<Text, Text>>`, so prefer opaque return types such as `some View`. For a concrete constraint back-deploying below iOS 27, iPadOS 27, macOS 27, or visionOS 27, retain `VStack<TupleView<(Text, Text)>>` and explicitly construct `VStack { TupleView((Text("A"), Text("B"))) }`.

### Empty nested builders with MapKit

*Source: `swiftui-2026`.*

If an empty nested builder resolves to `EmptyMapContent` when MapKit is in scope, give it an explicit `EmptyContent()` or `EmptyView()`, as in `Group { EmptyView() }`. For a conditionally compiled branch that can disappear, put the empty value in `#else`.

### Deeply branching Charts on older deployment targets

*Source: `swiftui-2026`.*

When a `Chart` closure with roughly ten or more branches times out while back-deploying below iOS 27, iPadOS 27, macOS 27, or visionOS 27, move the branches to an `@ChartContentBuilder` function returning `some ChartContent` and call that function from the chart closure.

## Shape animation

### Synthesized animation data

*Source: `wwdc25-whats-new`.*

Use `@Animatable` to generate a shape’s `animatableData` from its stored properties and mark properties to exclude with `@AnimatableIgnored`. Here the center, radius, and end angle interpolate while the drawing direction is excluded.

```swift
import SwiftUI

@Animatable
struct Arc: Shape {
    var center: CGPoint
    var radius: CGFloat
    var endAngle: Angle
    @AnimatableIgnored var clockwise: Bool

    func path(in rect: CGRect) -> Path {
        var path = Path()
        path.addArc(center: center, radius: radius, startAngle: .degrees(0),
                    endAngle: endAngle, clockwise: clockwise)
        return path
    }
}
```
