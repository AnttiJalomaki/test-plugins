# Packages, builds, and platforms

## Package traits and conditional dependencies

### Choosing SwiftPM dependency traits (6.1)

Package traits can control conditional compilation and optional dependencies. In `Package.swift`, include `.default` alongside any named traits to keep the dependency's default traits enabled.

```swift
.package(url: "https://example.org/SomePackage.git",
         from: "1.0.0", traits: [.default, "Embedded"])
```

### Declaring and forwarding SwiftPM traits (6.1-guide)

With Swift tools 6.1, declare package defaults with `.default(enabledTraits:)` and let one trait activate others through its `enabledTraits` list. Use `.when(traits:)` to forward a local trait to a dependency, and use `#if Animation` in your own targets because the dependency's trait name is scoped to its package.

```swift
// swift-tools-version: 6.1
import PackageDescription

let package = Package(
    name: "Gallery",
    traits: [
        .default(enabledTraits: ["Images"]),
        .init(name: "Images"),
        .init(name: "Animation", enabledTraits: ["Images"]),
    ],
    dependencies: [
        .package(path: "../image-tools", traits: [
            .init(name: "Animated", condition: .when(traits: ["Animation"])),
        ]),
    ],
    targets: [
        .target(name: "Gallery", dependencies: [
            .product(name: "ImageTools", package: "image-tools",
                     condition: .when(traits: ["Images"])),
        ]),
    ]
)
```

### Conditional SwiftPM products (6.1-guide)

A target dependency's `.product` condition can use `traits:` to make that product available only when the local trait is enabled, as `Images` does above. To restrict it by platform as well, use `.when(platforms: [.macOS], traits: ["Images"])`.

### Listing package traits (6.3)

Run `swift package show-traits` to list the traits a package supports before choosing which to enable.

### Selecting root-package traits from the command line (6.1-guide)

`swift build`, `swift run`, and `swift test` accept comma-separated trait names with `--traits`, or can enable all traits or disable the package defaults.

```sh
swift test --traits Images,Animation
swift test --enable-all-traits
swift test --disable-default-traits
```

## Build engines, macros, and generated C inputs

### Swift Build preview in SwiftPM (6.3)

SwiftPM offers Swift Build as a preview build engine across its supported platforms. [Preview setup](https://docs.swift.org/swiftpm/documentation/packagemanagerdocs/swiftbuildpreview)

### Shared macro implementation libraries (6.3)

A library target used exclusively by macro targets can use prebuilt Swift Syntax binaries, so macro implementations can share code in a separate library target.

### SwiftPM build plugins that generate C inputs (6.3-embedded-and-c)

Opt into experimental generation of C sources, headers, a module map, or API Notes for a C target with this tools-version line in the manifest of the package using the build plugin. Both the native build system and Swift Build support the feature.

```swift
// swift-tools-version: 6.3;(experimentalCGen)
```

A target can have one generated module map, and its referenced headers and API Notes must be beside it. Remove any module map in the target's public headers path when generating one. The build system adds the plugin output's fixed `include` directory to the C target's include paths and those of its transitive dependents.

## Library interfaces and optimization

### Module selectors in generated interfaces

Swift 6.3 lets library-evolution builds opt in to module selectors in interface files with `-enable-module-selectors-in-module-interface` in `OTHER_SWIFT_FLAGS`. Swift 6.4 enables this by default and lets you opt out with `-Xfrontend -disable-module-selectors-in-module-interface`.

### Optimization attributes for library APIs (6.3)

Use `@specialize` to provide concrete specializations of a generic API and `@inline(always)` to require inlining at direct call sites. In an ABI-stable library, use `@export(implementation)` to make a function body available for client-side optimization.

```swift
@export(implementation)
public func doubled(_ value: Int) -> Int { value * 2 }
```

## Platform deployment and availability

### WebAssembly deployment (6.2)

Swift 6.2 supports building client and server applications for WebAssembly, with deployment to browsers or other Wasm runtimes.

### Swift SDK for Android (6.3)

Swift 6.3 ships the first official Swift SDK for Android for building native programs and Swift packages. Use `swift-java` and `swift-java-jni-core` to integrate Swift into Kotlin or Java apps. [Android SDK setup](https://www.swift.org/documentation/articles/swift-sdk-for-android-getting-started.html)

### Shared platform availability from version 26

Swift 6.4 supports `anyAppleOS` in `@available` and `#available` for macOS, iOS, tvOS, watchOS, and visionOS starting at 26.0. A specific platform entry takes precedence over the shared version for that platform.

```swift
@available(anyAppleOS 26.0, *)
func useNewAPI() {}

if #available(anyAppleOS 26.0, macOS 26.4, *) {
    useNewAPI()
}
```

### Availability checks inside unavailable code

From Swift 6.2, if an enclosing declaration is unavailable on a platform, that platform's minimum-version checks are skipped inside it. If this exposes another overload and makes a call ambiguous, use an explicit argument type to select the intended overload.
