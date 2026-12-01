# Embedded Swift

## Library types, formatting, and key paths

### Embedded Swift library coverage (6.2)

Embedded Swift supports the full `String` API, existential values (`any`) for class-constrained protocols, and the `InlineArray` and `Span` types.

### Floating-point descriptions in Embedded Swift (6.3-embedded-and-c)

Floating-point types such as `Float` and `Double` now expose `description` and `debugDescription` in Embedded Swift, so their values can be formatted as strings.

### Key paths in Embedded Swift

Swift (next) supports key paths in Embedded Swift, including key paths that survive compile-time evaluation. Capturing a runtime value, such as a subscript index, can allocate, and the `KeyPathAllocation` diagnostic group identifies those sites.

```swift
struct Point { var x: Int }
let x: KeyPath<Point, Int> = \Point.x
```

## Checking restrictions and controlling emitted symbols

### Embedded restriction warnings in regular builds (6.3-embedded-and-c)

The `EmbeddedRestrictions` group diagnoses constructs such as untyped `throws` and passing existential values to generic functions. Embedded builds enable it by default. In a regular build, pass `-Wwarning EmbeddedRestrictions` to the Swift compiler or add the group to the target's SwiftPM settings.

```swift
swiftSettings: [.treatWarning("EmbeddedRestrictions", as: .warning)]
```

### Object-file sections and declaration emission (6.3-embedded-and-c)

Use `@section` to place a global in a named object-file section and `@used` to emit a declaration even when it appears unused. Use `#if objectFormat(...)` to select section names for `ELF`, `MachO`, `COFF`, or `Wasm`.

```swift
#if objectFormat(ELF)
@section("mysection")
#elseif objectFormat(MachO)
@section("__DATA,mysection")
#endif
@used
let myLinkerSetEntry: Int = 42
```

### Embedded library linkage (6.3-embedded-and-c)

Embedded Swift now lets the linker coalesce definitions from a module shared by multiple dependencies, removing the need for the `-mergeable-symbols` and `-emit-empty-object-file` workarounds for diamond dependencies. Apply `@export(interface)` to a function to expose a callable symbol while withholding the function body from clients.

## Register interfaces and debugger inspection

### SVD-based register generation and debugging (6.3-embedded-and-c)

Swift MMIO 0.1.x can generate register interfaces from CMSIS SVD files with the `svd2swift` command or its SwiftPM build plugin. The SVD2LLDB plugin addresses registers by name and can decode their bit fields visually. [Build plugin setup](https://swiftpackageindex.com/apple/swift-mmio/documentation/svd2swift/usingsvd2swiftplugin) · [SVD2LLDB](https://swiftpackageindex.com/apple/swift-mmio/documentation/svd2lldb)

```text
(lldb) svd decode TIMER0.CR 0x0123_4567 --visual
```

### Embedded Swift inspection in LLDB (6.3-embedded-and-c)

Use `memory read -t` with a Swift type to interpret bytes at an address. LLDB can also inspect `Array` and `Dictionary` values in Embedded Swift core dumps using debug information and can display `InlineArray` values.

```text
(lldb) memory read -t MyMessage 0x000000016fdfe970
```

### Armv7-M exception backtraces (6.3-embedded-and-c)

LLDB's `bt` can unwind through an Armv7-M exception frame to show where the interrupted program was executing.
