# Diagnostics, Charts, and Color

## Charts and compilation

### Function surfaces in three-dimensional charts (swiftui-2025)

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

### Deeply branching Charts on older deployment targets (swiftui-2026)

When a `Chart` closure with roughly ten or more branches times out while back-deploying below iOS 27, iPadOS 27, macOS 27, or visionOS 27, move the branches to an `@ChartContentBuilder` function returning `some ChartContent` and call that function from the chart closure.

## Color representation and accessibility

### Resolved HDR colors

Use `Color.ResolvedHDR` to represent resolved RGBA components together with HDR headroom information.

### Localized color names for accessibility

Use the `accessibilityName:` interpolation to produce a localized description of a SwiftUI color, for example `.accessibilityLabel(Text("\(accessibilityName: swatchColor)"))`.

## Development tools

### Exporting SwiftUI coding skills (swiftui-2026)

Run `xcrun agent skills export` with Xcode 27 to export its bundled SwiftUI coding skills as Markdown for use in other tools.
