# Packages, builds, and platforms

## Declaring and selecting package traits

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

### Choosing SwiftPM dependency traits (6.1)

Package traits can control conditional compilation and optional dependencies. In `Package.swift`, include `.default` alongside any named traits to keep the dependency's default traits enabled.

```swift
.package(url: "https://example.org/SomePackage.git",
         from: "1.0.0", traits: [.default, "Embedded"])
```

### Listing package traits (6.3)

Run `swift package show-traits` to list the traits a package supports before choosing which to enable.

### Selecting root-package traits from the command line (6.1-guide)

`swift build`, `swift run`, and `swift test` accept comma-separated trait names with `--traits`, or can enable all traits or disable the package defaults.

```sh
swift test --traits Images,Animation
swift test --enable-all-traits
swift test --disable-default-traits
```

## Migration diagnostics and warning policies

### Migration to upcoming language features (6.2)

Use migration diagnostics to find code that would stop compiling or change behavior when you enable an upcoming feature. Apply the suggested fix-its to preserve existing behavior. [Feature migration guide](https://www.swift.org/migration/documentation/swift-6-concurrency-migration-guide/featuremigration)

### Compiler warning controls by diagnostic group (6.1-guide)

Use `-print-diagnostic-groups` to find group names, then pass `-Werror <group>` to promote a group's warnings or `-Wwarning <group>` to keep them as warnings. Flag order matters, so put `-Wwarning` after `-warnings-as-errors` to exempt a group.

```sh
swiftc -print-diagnostic-groups main.swift
swiftc -warnings-as-errors -Wwarning DeprecatedDeclaration main.swift
```

### SwiftPM warning controls (6.2)

Set warning policies per target in `Package.swift`. Put `.treatWarning(_:as:)` after `.treatAllWarnings(as:)` to keep a particular diagnostic group at warning severity while promoting the rest to errors.

```swift
// swift-tools-version: 6.2
import PackageDescription

let package = Package(
    name: "MyLibrary",
    targets: [
        .target(name: "MyLibrary", swiftSettings: [
            .treatAllWarnings(as: .error),
            .treatWarning("DeprecatedDeclaration", as: .warning),
        ]),
    ]
)
```

### Source-level warning controls

Swift 6.4's `@diagnose` sets a diagnostic group to `error`, `warning`, or `ignored` within the annotated declaration's lexical scope. Use `reason:` to record the rationale alongside the override.

```swift
@available(*, deprecated)
func legacy() {}

@diagnose(DeprecatedDeclaration, as: warning, reason: "Compatibility shim")
func bridge() { legacy() }
```

### Existential syntax warning severity

Swift 6.1 treats implicit existential `any` diagnostics, including those from `ExistentialAny`, as warnings until a later language mode. Pass `-Werror ExistentialAny` to enforce explicit `any` as an error.

## Build engines, plugins, and generated interfaces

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

### Module selectors in generated interfaces

Swift 6.3 lets library-evolution builds opt in to module selectors in interface files with `-enable-module-selectors-in-module-interface` in `OTHER_SWIFT_FLAGS`. Swift 6.4 enables this by default and lets you opt out with `-Xfrontend -disable-module-selectors-in-module-interface`.

## Deployment and availability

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
