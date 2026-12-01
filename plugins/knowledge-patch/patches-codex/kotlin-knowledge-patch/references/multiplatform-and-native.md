# Multiplatform and Native

[Skill index](../SKILL.md)

## Source sets, dependencies, and IDE support

### Direct Java actualization in Kotlin Multiplatform (language-roadmap)

Since Kotlin 2.1.0, a JVM source set can experimentally use a Java declaration as the actual implementation of a common Kotlin `expect` declaration. [KT-67202](https://youtrack.jetbrains.com/issue/KT-67202)

### Common dependencies in the Kotlin Gradle DSL (2.2-tooling-guide)

With Gradle 8.8 or later, dependencies declared in `kotlin { dependencies { … } }` in a multiplatform module go to `commonMain`. Opt in to the experimental DSL. [Guide](https://kotlinlang.org/docs/whatsnew2220.html#new-approach-for-declaring-common-dependencies)

```kotlin
import org.jetbrains.kotlin.gradle.ExperimentalKotlinGradlePluginApi

kotlin {
    @OptIn(ExperimentalKotlinGradlePluginApi::class)
    dependencies {
        implementation("org.jetbrains.kotlinx:kotlinx-coroutines-core:1.10.2")
    }
}
```

### Shared source sets for web (2.2-tooling-guide)

The default hierarchy template creates `webMain` and `webTest` for projects with both `js()` and `wasmJs()`. Move shared web code into these source sets, and rename a custom source set or target that conflicts with the generated names. [Guide](https://kotlinlang.org/docs/whatsnew2220.html#shared-source-set-for-js-and-wasmjs-targets)

### Dependency target diagnostics (2.2-tooling-guide)

The multiplatform plugin now reports which targets a dependency supports. Set `kotlin.kmp.eagerUnresolvedDependenciesDiagnostic=false` in `gradle.properties` to restrict the check to metadata compilations and imports, or set `kotlin.kmp.unresolvedDependenciesDiagnostic=false` to disable it. [Guide](https://kotlinlang.org/docs/whatsnew2220.html#new-diagnostic-for-target-support-in-dependencies)

### Multiplatform dependency matching (2.3-tooling-guide)

Stricter dependency matching can cause metadata compilation to fail when common and platform source sets resolve a dependency differently. Check resolution in both source sets when metadata compilation fails after upgrading. [Workaround](https://youtrack.jetbrains.com/issue/KT-84533#tldr-workaround)

### Multiplatform IDE availability

(conference-updates) The Kotlin Multiplatform plugin is available in both IntelliJ IDEA and Android Studio. [Plugin announcement](https://blog.jetbrains.com/kotlin/2025/05/kotlin-multiplatform-tooling-now-in-intellij-idea-and-android-studio/)

(language-roadmap) The Kotlin Multiplatform IDE plugin now supports Windows and Linux hosts. [KMT-789](https://youtrack.jetbrains.com/issue/KMT-789)

## JVM targets in multiplatform projects

### JVM executables in Kotlin Multiplatform (2.1.20-guide)

Use the experimental `jvm { binaries { executable { … } } }` DSL to create a `JavaExec` task and a distribution for a JVM compilation. Gradle 8.7 and later require this migration from the Application plugin in Kotlin Multiplatform builds, and the default executable creates `runJvm`. [Guide](https://kotlinlang.org/docs/whatsnew2120.html#kotlin-multiplatform-new-dsl-to-replace-gradle-s-application-plugin)

```kotlin
kotlin {
    jvm {
        @OptIn(ExperimentalKotlinGradlePluginApi::class)
        binaries {
            executable {
                mainClass.set("example.MainKt")
            }
        }
    }
}
```

### Java source sets in Kotlin Multiplatform (2.1.20-guide)

Kotlin Multiplatform creates Java source sets by default as it phases out `withJava()`. Projects using Gradle's Java test fixtures plugin should upgrade directly to Kotlin 2.1.21 to avoid compatibility problems. [Guide](https://kotlinlang.org/docs/whatsnew2120.html#breaking-changes-and-deprecations)

### JVM test fixture dependencies in multiplatform builds (2.2.0)

With Kotlin 2.2.10, dependencies declared through Gradle's `testFixturesApi` and related configurations are available to the `jvmTestFixtures` source set. [KT-77466](https://youtrack.jetbrains.com/issue/KT-77466)

### JVM records in common sources (2.3.0)

Kotlin 2.3.21 fixes `compileCommonMainKotlinMetadata` reporting `Cannot access 'java.lang.Record'` when `commonMain` contains an `@JvmRecord` declaration. [KT-85626](https://youtrack.jetbrains.com/issue/KT-85626)

## Native hosts, Apple targets, and caches

### Publishing KLIBs from different hosts (2.2-tooling-guide)

Any supported host can now produce publishable `.klib` artifacts by default, so remove `kotlin.native.enableKlibsCrossCompilation=true`. Use a Mac for cinterop dependencies in the library or its dependent modules, CocoaPods integration, and building or testing final binaries for Darwin targets. [Guide](https://kotlinlang.org/docs/whatsnew2220.html#stable-cross-platform-compilation-for-kotlin-libraries)

### Native cross-compilation checks (2.3-tooling-guide)

Gradle plugins can use `crossCompilationSupported` to check a Native target. The check is enabled by default and requires the host manager to enable the target and all its compilations to be free of cinterop dependencies. [Guide](https://kotlinlang.org/docs/whatsnew2320.html#cross-compilation-checker)

### Xcode 16.3 compatibility (2.1.20-guide)

Use Kotlin/Native 2.1.21 for Xcode 16.3. That patch also fixes the related cinterop compilation failure in multiplatform projects. [Guide](https://kotlinlang.org/docs/whatsnew2120.html#support-for-xcode-16-3)

### Xcode 26 support (2.2-tooling-guide)

Use Kotlin/Native 2.2.21 or later with Xcode 26. [Guide](https://kotlinlang.org/docs/whatsnew2220.html#support-for-xcode-26)

### Apple deployment and Intel target support

(2.3-language-guide) Kotlin/Native now requires iOS and tvOS 14.0 and watchOS 7.0. Intel targets `macosX64`, `iosX64`, `tvosX64`, and `watchosX64` move to support tier 3. [Release guide](https://kotlinlang.org/docs/whatsnew23.html#changes-to-apple-target-support)

(2.3-tooling-guide) Kotlin 2.3.20 deprecates `macosX64`, `tvosX64`, and `watchosX64`, with removal planned for the next Kotlin release. [Guide](https://kotlinlang.org/docs/whatsnew2320.html#breaking-changes-and-deprecations)

(2026-09-jetbrains-kotlin-release-notes) Kotlin/Native raises its Apple deployment targets to match Xcode 27. [KT-87187](https://youtrack.jetbrains.com/issue/KT-87187)

### Version-specific Native cache opt-out (2.3-tooling-guide)

Replace the deprecated `kotlin.native.cacheKind` property with `disableNativeCache` on the affected binary. Supply a Kotlin version and a reason, with an optional issue URI. [Guide](https://kotlinlang.org/docs/whatsnew2320.html#new-dsl-for-disabling-compilation-cache)

```kotlin
kotlin {
    iosArm64().binaries.framework {
        disableNativeCache(version = DisableCacheInKotlinVersion.`2_3_0`, reason = "Cache bug")
    }
}
```

### Native commonization cache cleanup (2.2-language-guide)

Remove `kotlin.mpp.enableOptimisticNumberCommonization` and `kotlin.mpp.enablePlatformIntegerCommonization` from `gradle.properties`. Run `./gradlew cleanNativeDistributionCommonization` to clear cached artifacts produced by those modes. [Compatibility guide](https://kotlinlang.org/docs/compatibility-guide-22.html#deprecate-commonization-parameters)

### Kotlin/Native incremental compilation default (2026-09-jetbrains-kotlin-release-notes)

Kotlin/Native enables incremental compilation by default. To disable it in a Gradle build, set `kotlin.incremental.native=false` in `gradle.properties`. [KT-86657](https://youtrack.jetbrains.com/issue/KT-86657) [KT-82510](https://youtrack.jetbrains.com/issue/KT-82510)

### Kotlin/Native type alias binding on the iOS simulator (2.4.10)

Kotlin 2.4.10 fixes an `IrTypeAliasSymbolImpl is already bound` failure on `iosSimulatorArm64` for the `kotlinx.datetime/Instant|null[0]` signature. [KT-86501](https://youtrack.jetbrains.com/issue/KT-86501)

## Native allocation and runtime protection

### Kotlin/Native garbage collector default (2.4.0)

Kotlin/Native now uses the concurrent mark-and-sweep (CMS) garbage collector by default.

### Kotlin/Native per-object allocation (2.2-language-guide)

Set `kotlin.native.binary.pagedAllocator=false` in `gradle.properties` to opt into per-object allocation with the default allocator. This replaces using `-Xallocator=std` to avoid allocation paging. [Guide](https://kotlinlang.org/docs/whatsnew22.html#per-object-memory-allocation)

### Kotlin/Native allocation tags on Apple platforms (2.2-language-guide)

In Xcode Instruments VM Tracker, the default Kotlin/Native allocator tags allocations as `246` when mmap and paging are enabled. Set `kotlin.native.binary.mmapTag` to choose another tag or set it to `0` to disable tagging. [Guide](https://kotlinlang.org/docs/whatsnew22.html#improved-tracking-of-memory-consumption-on-apple-platforms)

### Kotlin/Native stack protection (2.2-tooling-guide)

Set `kotlin.native.binary.stackProtector=yes` in `gradle.properties` to add stack canaries to functions selected by the default heuristic. Use `strong` for broader coverage or `all` for every function. [Guide](https://kotlinlang.org/docs/whatsnew2220.html#support-for-stack-canaries-in-binaries)

### Generic value classes on Kotlin/Native (2.1.20)

Executables built with Kotlin/Native 2.1.20 can crash when using generic value classes. Kotlin 2.1.21 fixes the regression. [KT-76252](https://youtrack.jetbrains.com/issue/KT-76252)

## C and Objective-C interoperability

### Direct C and Objective-C interop (2.3-tooling-guide)

On Kotlin 2.3.20 or later, pass `-Xccall-mode direct` to the cinterop tool to try the experimental mode for C and Objective-C libraries. Keep libraries built in this mode for local testing. [Guide](https://kotlinlang.org/docs/whatsnew2320.html#new-interoperability-mode-for-c-or-objective-c-libraries)

```kotlin
kotlin {
    targets.withType<org.jetbrains.kotlin.gradle.plugin.mpp.KotlinNativeTarget>().configureEach {
        compilations.configureEach {
            cinterops.configureEach {
                extraOpts += listOf("-Xccall-mode", "direct")
            }
        }
    }
}
```

### C string interop (2026-09-jetbrains-kotlin-release-notes)

C interop generates a `CValuesRef` overload for C string parameters, so callers can supply a C string buffer directly. [KT-86654](https://youtrack.jetbrains.com/issue/KT-86654)

### Reserved packages in Kotlin/Native (2026-09-jetbrains-kotlin-release-notes)

By default, the Native compiler rejects sources in the `kotlin` package. C interop also rejects generating KLIBs with declarations in `kotlin` or `kotlinx.cinterop`. [KT-85764](https://youtrack.jetbrains.com/issue/KT-85764) [KT-85765](https://youtrack.jetbrains.com/issue/KT-85765)

### C interop Gradle task properties (2.2-language-guide)

`CInteropProcess.konanVersion` and `destinationDir` now produce deprecation errors. Read `kotlinNativeVersion` and configure the output with `destinationDirectory.set(...)`. [Version property](https://kotlinlang.org/docs/compatibility-guide-22.html#deprecate-konanversion-in-cinteropprocess) · [Destination property](https://kotlinlang.org/docs/compatibility-guide-22.html#deprecate-destinationdir-in-cinteropprocess)

### Native compiler distribution and plugin artifacts (2.2-tooling-guide)

The Native distribution now ships the embeddable compiler JAR, so remove `kotlin.native.useEmbeddableCompilerJar=false` and update tooling that loads `konan/lib/kotlin-native.jar`. Gradle compiler plugins must supply the Native artifact through `KotlinCompilerPluginSupportPlugin.getPluginArtifact()` in place of `getPluginArtifactForNative()`. [Guide](https://kotlinlang.org/docs/whatsnew2220.html#reduced-size-of-kotlin-native-distribution)

### Objective-C block parameter names

(2.3-language-guide) Exported headers now include Kotlin function-type parameter names by default. To restore the previous output, set `kotlin.native.binary.objcExportBlockExplicitParameterNames=false` in `gradle.properties`. [Release guide](https://kotlinlang.org/docs/whatsnew23.html#default-explicit-names-in-block-types-for-objective-c-headers)

(2.2-tooling-guide) Set `kotlin.native.binary.objcExportBlockExplicitParameterNames=true` to preserve names from Kotlin function types in generated Objective-C block declarations. For example, `block: (name: String) -> Unit` yields a block parameter named `name`. [Guide](https://kotlinlang.org/docs/whatsnew2220.html#explicit-names-in-block-types-for-objective-c-headers)

### KDoc export to Objective-C headers (2.2-tooling-guide)

Kotlin/Native now passes `-Xexport-kdoc` by default, so generated framework headers can include comments from KLIBs. To suppress them in an individual framework, use `exportKdoc.set(false)` in its `binaries { framework { … } }` block with the `ExperimentalKotlinGradlePluginApi` opt-in. [Guide](https://kotlinlang.org/docs/whatsnew2220.html#exporting-kdocs-to-objective-c-headers-by-default)

### Objective-C metaclass casts and Network framework blocks (2.3.0)

Kotlin/Native 2.3.21 fixes a `TypeCastException` when casting an Objective-C protocol metaclass with `genericSafeCasts` enabled. It also fixes a `TypeCastException` seen in 2.3.20 when passing a block to `nw_parameters_create_secure_tcp`. [KT-85399](https://youtrack.jetbrains.com/issue/KT-85399) · [KT-85508](https://youtrack.jetbrains.com/issue/KT-85508)

### Swift package dependencies and framework linking

(2.4.0) Kotlin/Native projects can use Swift packages as dependencies.

(2.3.0) Kotlin/Native 2.3.21 addresses undefined symbols when linking an iOS target against Objective-C frameworks added through Swift Package Manager. [KT-84678](https://youtrack.jetbrains.com/issue/KT-84678)

## Swift export configuration

### Swift export with direct Xcode integration (2.2-tooling-guide)

In a directly integrated Xcode project, change the Run Script task from `embedAndSignAppleFrameworkForXcode` to `./gradlew :shared:embedSwiftExportForXcode`, using your shared module's Gradle path. Experimental Swift export in Kotlin 2.2.20 no longer requires `kotlin.experimental.swift-export.enabled`. [Guide](https://kotlinlang.org/docs/whatsnew2220.html#how-to-enable-swift-export)

### Swift export configuration for dependencies (multiplatform-interop)

Use `swiftExport.export(...)` to expose a dependency as its own Swift module with its own `moduleName` and `flattenPackage`. Kotlin packages appear as nested Swift enums by default, such as `foo.bar`, and `flattenPackage` strips the specified package prefix. [Gradle configuration](https://kotlinlang.org/docs/native-swift-export.html#configure-kotlin-project) · [Package mapping](https://kotlinlang.org/docs/native-swift-export.html#packages)

```kotlin
kotlin {
    swiftExport {
        moduleName = "Shared"

        export(project(":subproject")) {
            moduleName = "Subproject"
            flattenPackage = "com.subproject.library"
        }

        configure {
            freeCompilerArgs.add("-Xexpect-actual-classes")
        }
    }
}
```

### Compiler opt-ins for Swift export (multiplatform-interop)

`swiftExport.configure` passes compiler arguments to link tasks. For exported declarations that require opt-in, register the annotation in the module's `kotlin` block, for example `compilerOptions { optIn.add("kotlin.time.ExperimentalTime") }`. [Swift export limitations](https://kotlinlang.org/docs/native-swift-export.html#current-limitations)

### Swift export module name collisions (multiplatform-interop)

Export can fail when two dependencies share the same artifact name in their Gradle coordinates, even if their groups differ. [KT-80185](https://youtrack.jetbrains.com/issue/KT-80185)

## Swift export types and calls

### Generic types and collections in Swift export (multiplatform-interop)

Generic type parameters are erased to their upper bounds. Kotlin `Any` maps to `KotlinRuntime.KotlinBase`. The exporter skips types that inherit from `List`, `Set`, or `Map`. [Limitations](https://kotlinlang.org/docs/native-swift-export.html#current-limitations) · [Type mappings](https://kotlinlang.org/docs/native-swift-export.html#mappings)

### Function values across the Swift boundary (multiplatform-interop)

Function values can cross the boundary from Swift to Kotlin only. [Swift export limitations](https://kotlinlang.org/docs/native-swift-export.html#current-limitations)

### Nullable primitives and characters in Swift (multiplatform-interop)

Nullable primitives use Swift optionals directly, so Kotlin `Int?` becomes Swift `Int32?`. Kotlin `Char` maps to `Unicode.UTF16.CodeUnit`. [Swift export](https://kotlinlang.org/docs/native-swift-export.html) · [Type mappings](https://kotlinlang.org/docs/native-swift-export.html#mappings)

### Kotlin extension functions in Swift (multiplatform-interop)

An extension receiver becomes the first, unlabeled parameter in Swift. For example, Kotlin's `fun Int.doubled(): Int = this * 2` is called as `doubled(21)` in Swift. [Function mapping](https://kotlinlang.org/docs/native-swift-export.html#functions)

### Swift enums and variadic parameters

(2.3-language-guide) Swift export maps Kotlin enums to native Swift enums and a Kotlin `vararg` to a Swift variadic parameter. For example, `fun log(vararg messages: String)` exports as `func log(messages: Swift.String...)`, which you can call as `log(messages: "one", "two")`. Variadic export requires a concrete element type. [Release guide](https://kotlinlang.org/docs/whatsnew23.html#improved-interop-through-swift-export)

(multiplatform-interop) Exported enums conform to `CaseIterable`, `LosslessStringConvertible`, and `RawRepresentable`. Kotlin case names and properties carry over, so an exported `Color` with a `RED` case and an `rgb` property supports `Color.allCases` and `Color.RED.rgb`. [Enum mapping](https://kotlinlang.org/docs/native-swift-export.html#enums)

### Swift export of sealed classes (2026-09-jetbrains-kotlin-release-notes)

Swift export supports exporting Kotlin sealed classes. [KT-80000](https://youtrack.jetbrains.com/issue/KT-80000)

### Swift export inheritance and conformance (2026-09-jetbrains-kotlin-release-notes)

Swift export supports cross-language subtyping, including subclassing, protocol conformance, properties, async calls, and superclass calls. It also handles default Kotlin interface method implementations. [KT-66888](https://youtrack.jetbrains.com/issue/KT-66888) [KT-66889](https://youtrack.jetbrains.com/issue/KT-66889) [KT-66890](https://youtrack.jetbrains.com/issue/KT-66890) [KT-87503](https://youtrack.jetbrains.com/issue/KT-87503) [KT-86890](https://youtrack.jetbrains.com/issue/KT-86890) [KT-86406](https://youtrack.jetbrains.com/issue/KT-86406) [KT-87068](https://youtrack.jetbrains.com/issue/KT-87068)
