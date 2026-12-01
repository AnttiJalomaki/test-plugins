# AGP Toolchain and Public APIs

## Toolchain and Kotlin resolution

### Toolchain requirements (AGP 9.0.0)

AGP 9.0 requires Gradle 9.1.0, JDK 17, and SDK Build Tools 36.0.0 or newer, and supports up to API 36.1. The default NDK is r28c (`28.2.13676358`).

### AGP 9.2 toolchain

AGP 9.2 sets Gradle 9.4.1 as the minimum and default, supports SDKs through API 37.0, and updates the Kotlin Gradle plugin dependency to 2.3.10.

### Gradle requirement and maximum API level (AGP 9.3.1)

AGP 9.3 sets the minimum and default Gradle version to 9.5.0 and supports compiling against SDKs up to API level 37.

### Gradle 9.6.0 minimum (AGP 9.4.0)

Gradle 9.6.0 is both the minimum and default version for AGP 9.4.

### Kotlin and KSP version resolution (AGP 9.0.0)

AGP brings KGP 2.2.10 as a runtime dependency and raises older KSP versions to `2.2.10-2.0.2`. Declare a higher version on the root `buildscript` classpath using `org.jetbrains.kotlin:kotlin-gradle-plugin` or `com.google.devtools.ksp:symbol-processing-gradle-plugin`. For a downgrade, opt out with `android.builtInKotlin=false` and use a strict classpath version. KGP can go as low as 2.0.0.

```kotlin
buildscript {
    dependencies {
        classpath("org.jetbrains.kotlin:kotlin-gradle-plugin") {
            version { strictly("2.0.0") }
        }
    }
}
```

## Public DSL and variant migration

### AGP 9.0 legacy DSL opt-out

AGP 9.0 exposes the public DSL by default. Move the legacy `applicationVariants`, `libraryVariants`, `testVariants`, and `unitTestVariants` hooks to `androidComponents.onVariants`, and move `variantFilter` to `androidComponents.beforeVariants` with a variant selector. If a third-party plugin still needs the legacy DSL, use `android.newDsl=false` in `gradle.properties` and also disable built-in Kotlin if you still apply the incompatible `org.jetbrains.kotlin.android` plugin.

```properties
android.newDsl=false
android.builtInKotlin=false
```

### Per-module Variant API opt-out (AGP 9.4.0)

Use `android.newDsl.optOut` in `gradle.properties` to let a specific module keep using the legacy Variant API during migration. The new Variant API becomes mandatory in AGP 10.

```properties
android.newDsl.optOut=:example-lib1
```

### AGP 10 removal of global opt-outs

The AGP 10 roadmap makes the public DSL and built-in Kotlin mandatory and removes both global switches. To check compatibility on AGP 9.x, set these in `gradle.properties` and clear module-specific DSL opt-outs.

```properties
android.newDsl=true
android.builtInKotlin=true
```

### CommonExtension type and block methods (AGP 9.0.0)

Remove the type arguments from `CommonExtension` in convention plugins. The block methods move to `ApplicationExtension`, `LibraryExtension`, `DynamicFeatureExtension`, and `TestExtension`. Use the property getter for shared configuration to retain binary compatibility with earlier AGP versions.

```kotlin
extensions.getByType<CommonExtension>().defaultConfig.apply {
    minSdk {
        version = release(28)
    }
}
```

### Variant API replacements (AGP 9.0.0)

Move `transformClassesWith` and `setAsmFramesComputationMode` from `Component` to `component.instrumentation`, and replace `finalizeDSl` with `finalizeDsl`. Use `enable` on component builders and `enabled` on variant outputs. Use `includeInApk` and `includeInBundle` on `DependenciesInfoBuilder`.

### Variant properties move to specific interfaces (AGP 9.0.0)

Use `GeneratesApkBuilder` for `targetSdk` and `targetSdkPreview`, `HasUnitTest` for `unitTest`, and `HasUnitTestBuilder` for `enableUnitTest` (also replacing `unitTestEnabled`). Replace the removed variant SDK getters ending in `SdkVersion` with `minSdk`, `maxSdk`, or `targetSdk` as applicable.

### Removed DSL methods and blocks (AGP 9.0.0)

Use the mutable `Installation.installOptions` and `ProductFlavor.dimension` properties. Remove `AndroidSourceSet.jni`, `BuildType.isRenderscriptDebuggable`, and the experimental `PostProcessing` block.

### SDK and custom test hooks (AGP 9.0.0)

Under the default public DSL, migrate `sdkDirectory`, `ndkDirectory`, `bootClasspath`, `adbExecutable`, and `adbExe` lookups to `androidComponents.sdkComponents`. Migrate `deviceProvider` and `testServer` integrations to Gradle-managed devices.

### Public API dependency for custom plugins

Compile custom build logic against the `gradle-api` artifact. The AGP 10 roadmap tentatively plans to limit compilation against the `gradle` artifact to that same public API, with no companion dependency to restore access to internal classes.

### AGP 10 task and classpath migration

The roadmap removes legacy task getters such as `getJavaCompile()`, `getMergeResourcesProvider()`, and `getAssembleProvider()`. Use `variant.artifacts` to wire file inputs and outputs, and move bytecode processing that relied on `getCompileConfiguration()` or `getCompileClasspath()` to `variant.instrumentation.transformClassesWith(...)` with an `AsmClassVisitorFactory`.

## Kotlin Multiplatform and module-level Kotlin

### Kotlin Multiplatform module layout

With the AGP 9 public DSL, migrate Android targets in Kotlin Multiplatform modules to `com.android.kotlin.multiplatform.library`. Move the Android application to a separate Gradle module if it currently shares a module with `org.jetbrains.kotlin.multiplatform`.

### Per-module built-in Kotlin opt-out

With built-in Kotlin enabled globally, a module without Kotlin sources can disable it in its own build script to omit the Kotlin compile task and standard-library dependency. An AGP 9.x module that still uses `kotlin-android` during migration can also disable built-in Kotlin locally while it stays enabled globally.

```kotlin
android {
    enableKotlin = false
}
```

### KMP local dependency selection (AGP 9.0.0)

Replace `DependencyVariantSelection` with `DependencySelection` exposed at `kotlin.android.localDependencySelection`.

## Library and module configuration

### AAR minimum compile SDK (AGP 9.0.0)

An Android library defaults its consumers' minimum `compileSdk` to the library's own compile SDK. To support consumers still on an older API, set an explicit `minCompileSdk` under `android.defaultConfig.aarMetadata`.

### Unique library package names (AGP 9.0.0)

`android.uniquePackageNames` now defaults to `true`. Give each library a distinct package name, or set `android.uniquePackageNames=false` during migration.

### Default target SDK and Java version (AGP 9.0.0)

Apps and tests with an unset `targetSdk` now inherit `compileSdk`. Java source and target compatibility defaults move from Java 8 to Java 11. Pin those values explicitly if your project depends on the earlier defaults.

### Non-final application resource IDs (AGP 9.0.0)

App code now compiles against a non-final `R` class by default. Rewrite Java `switch` cases that use resource IDs as `if` comparisons.

### Resource values and shader compilation (AGP 9.0.0)

Enable resource values with `android { buildFeatures { resValues = true } }` in modules that define them. Shader modules similarly require `shaders = true` and an explicit shader compiler directory in `local.properties`, for example `glslc.dir=/opt/shader-tools`.

### AIDL and RenderScript flags (AGP 9.0.0)

Remove `android.defaults.buildfeatures.aidl` and `android.defaults.buildfeatures.renderscript`. Set `aidl = true` or `renderScript = true` in the `android.buildFeatures` block of each module that uses the corresponding sources.

### Packaged AIDL API

The public DSL exposes `aidlPackagedList` only on `LibraryExtension`. Configure packaged AIDL in the library module that owns those API files.

### Dynamic feature flavor dimension matching (AGP 9.4.0)

AGP 9.4 warns when a dynamic feature module has missing, extra, or mismatched flavor dimensions relative to its base app. Set the following in `gradle.properties` to make mismatches fail the build, which becomes the default in AGP 10.0.

```properties
android.enforceDynamicFeatureVariantMatching=true
```

## Generated sources and artifact registration

### Generated source directories (AGP 9.0.0)

The `AndroidSourceSet` DSL rejects providers for generated sources by default. Register task-produced directories with `addGeneratedSourceDirectory` on the relevant `variant.sources` entry in `androidComponents.onVariants`.

### Legacy generated-source task registration

The AGP 10.0 roadmap removes the variant methods `registerJavaGeneratingTask()` and `registerResGeneratingTask()`. Use the Sources API entry for the kind of source the task produces.

### Variant-level BuildConfig fields and resource values

The AGP 10.0 roadmap removes the legacy variant methods `buildConfigField()` and `resValue()`. In a module that generates `BuildConfig`, set per-variant fields through the `variant.buildConfigFields` map.

```kotlin
import com.android.build.api.variant.BuildConfigField

androidComponents.onVariants { variant ->
    variant.buildConfigFields.put("API_VERSION", BuildConfigField("int", "2", null))
}
```

### Legacy artifact and source-provider registration

The AGP 10.0 roadmap drops `registerArtifactType`, `registerJavaArtifact`, `registerBuildTypeSourceProvider`, `registerProductFlavorSourceProvider`, `registerMultiFlavorSourceProvider`, and `wrapJavaSourceSet` without direct replacements.
