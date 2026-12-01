# Android Gradle Plugin and Build Toolchain

## Toolchain requirements and Kotlin resolution

### Toolchain requirements (AGP 9.0.0)

AGP 9.0 requires Gradle 9.1.0, JDK 17, and SDK Build Tools 36.0.0 or newer, and supports up to API 36.1. The default NDK is r28c (`28.2.13676358`).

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

### AGP 9.2 toolchain

AGP 9.2 sets Gradle 9.4.1 as the minimum and default, supports SDKs through API 37.0, and updates the Kotlin Gradle plugin dependency to 2.3.10.

### Gradle requirement and maximum API level (AGP 9.3.1)

AGP 9.3 sets the minimum and default Gradle version to 9.5.0 and supports compiling against SDKs up to API level 37.

### Gradle 9.6.0 minimum (AGP 9.4.0)

Gradle 9.6.0 is both the minimum and default version for AGP 9.4.

## Public DSL, Kotlin modules, and migration opt-outs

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

### Kotlin Multiplatform module layout

With the AGP 9 public DSL, migrate Android targets in Kotlin Multiplatform modules to `com.android.kotlin.multiplatform.library`. Move the Android application to a separate Gradle module if it currently shares a module with `org.jetbrains.kotlin.multiplatform`.

### Per-module built-in Kotlin opt-out

With built-in Kotlin enabled globally, a module without Kotlin sources can disable it in its own build script to omit the Kotlin compile task and standard-library dependency.

```kotlin
android {
    enableKotlin = false
}
```

A module that still uses `kotlin-android` during migration can set `android { enableKotlin = false }` while built-in Kotlin stays enabled globally.

### CommonExtension type and block methods (AGP 9.0.0)

Remove the type arguments from `CommonExtension` in convention plugins. The block methods move to `ApplicationExtension`, `LibraryExtension`, `DynamicFeatureExtension`, and `TestExtension`. Use the property getter for shared configuration to retain binary compatibility with earlier AGP versions.

```kotlin
extensions.getByType<CommonExtension>().defaultConfig.apply {
    minSdk {
        version = release(28)
    }
}
```

### KMP local dependency selection (AGP 9.0.0)

Replace `DependencyVariantSelection` with `DependencySelection` exposed at `kotlin.android.localDependencySelection`.

### Public API dependency for custom plugins

Compile custom build logic against the `gradle-api` artifact. The AGP 10 roadmap tentatively plans to limit compilation against the `gradle` artifact to that same public API, with no companion dependency to restore access to internal classes.

## SDK, package, dependency, and test defaults

### AAR minimum compile SDK (AGP 9.0.0)

An Android library defaults its consumers' minimum `compileSdk` to the library's own compile SDK. To support consumers still on an older API, set an explicit `minCompileSdk` under `android.defaultConfig.aarMetadata`.

### Unique library package names (AGP 9.0.0)

`android.uniquePackageNames` now defaults to `true`. Give each library a distinct package name, or set `android.uniquePackageNames=false` during migration.

### Default target SDK and Java version (AGP 9.0.0)

Apps and tests with an unset `targetSdk` now inherit `compileSdk`. Java source and target compatibility defaults move from Java 8 to Java 11. Pin those values explicitly if your project depends on the earlier defaults.

### AndroidX and instrumentation runner defaults (AGP 9.0.0)

`android.useAndroidx` and `android.default.androidx.test.runner` now default to `true`. The default on-device runner is `androidx.test.runner.AndroidJUnitRunner`. Set `defaultConfig.testInstrumentationRunner` explicitly for a custom runner.

### Unit-test variants (AGP 9.0.0)

AGP creates unit-test components only for the tested build type, normally `debug`. Set `android.onlyEnableUnitTestForTheTestedBuildType=false` if the project needs unit-test components for other build types.

### Dependency constraints (AGP 9.0.0)

With the new `android.dependency.useConstraints=false` default, inter-configuration constraints apply only to application device tests. Set it to `true` to restore AGP 8.13 behavior.

### Dynamic feature flavor dimension matching (AGP 9.4.0)

AGP 9.4 warns when a dynamic feature module has missing, extra, or mismatched flavor dimensions relative to its base app. Set the following in `gradle.properties` to make mismatches fail the build, which becomes the default in AGP 10.0.

```properties
android.enforceDynamicFeatureVariantMatching=true
```

### Unified test and coverage reports

AGP 9.2 can generate experimental HTML reports that aggregate unit and instrumentation results and coverage across modules and build variants. Enable the reporting tasks in `gradle.properties`.

```properties
android.experimental.reportAggregationSupport=true
```

## Resources, sources, packaging, and Variant API wiring

### Non-final application resource IDs (AGP 9.0.0)

App code now compiles against a non-final `R` class by default. Rewrite Java `switch` cases that use resource IDs as `if` comparisons.

### Resource values and shader compilation (AGP 9.0.0)

Enable resource values with `android { buildFeatures { resValues = true } }` in modules that define them. Shader modules similarly require `shaders = true` and an explicit shader compiler directory in `local.properties`, for example `glslc.dir=/opt/shader-tools`.

### AIDL and RenderScript flags (AGP 9.0.0)

Remove `android.defaults.buildfeatures.aidl` and `android.defaults.buildfeatures.renderscript`. Set `aidl = true` or `renderScript = true` in the `android.buildFeatures` block of each module that uses the corresponding sources.

### Packaged AIDL API

The public DSL exposes `aidlPackagedList` only on `LibraryExtension`. Configure packaged AIDL in the library module that owns those API files.

### Generated source directories (AGP 9.0.0)

The `AndroidSourceSet` DSL rejects providers for generated sources by default. Register task-produced directories with `addGeneratedSourceDirectory` on the relevant `variant.sources` entry in `androidComponents.onVariants`.

### SDK and custom test hooks (AGP 9.0.0)

Under the default public DSL, migrate `sdkDirectory`, `ndkDirectory`, `bootClasspath`, `adbExecutable`, and `adbExe` lookups to `androidComponents.sdkComponents`. Migrate `deviceProvider` and `testServer` integrations to Gradle-managed devices.

### Variant API replacements (AGP 9.0.0)

Move `transformClassesWith` and `setAsmFramesComputationMode` from `Component` to `component.instrumentation`, and replace `finalizeDSl` with `finalizeDsl`. Use `enable` on component builders and `enabled` on variant outputs. Use `includeInApk` and `includeInBundle` on `DependenciesInfoBuilder`.

### Variant properties move to specific interfaces (AGP 9.0.0)

Use `GeneratesApkBuilder` for `targetSdk` and `targetSdkPreview`, `HasUnitTest` for `unitTest`, and `HasUnitTestBuilder` for `enableUnitTest` (also replacing `unitTestEnabled`). Replace the removed variant SDK getters ending in `SdkVersion` with `minSdk`, `maxSdk`, or `targetSdk` as applicable.

### Removed DSL methods and blocks (AGP 9.0.0)

Use the mutable `Installation.installOptions` and `ProductFlavor.dimension` properties. Remove `AndroidSourceSet.jni`, `BuildType.isRenderscriptDebuggable`, and the experimental `PostProcessing` block.

### Packaging and report removals (AGP 9.0.0)

Remove embedded Wear OS `wearApp` configurations and `AndroidSourceSet.wearAppConfigurationName`. Use app bundles for screen-density splits. Update scripts that invoke the removed `androidDependencies` or `sourceSets` report tasks.

### Native library merge blame file (AGP 9.3.0)

AGP supports the `native_libs_merge_blame_file` output for tracing where merged native libraries came from.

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

### AGP 10 task and classpath migration

The roadmap removes legacy task getters such as `getJavaCompile()`, `getMergeResourcesProvider()`, and `getAssembleProvider()`. Use `variant.artifacts` to wire file inputs and outputs, and move bytecode processing that relied on `getCompileConfiguration()` or `getCompileClasspath()` to `variant.instrumentation.transformClassesWith(...)` with an `AsmClassVisitorFactory`.

## R8 configuration and keep-rule source sets

### Keep-file validation and default configuration (AGP 9.0.0)

Missing keep files declared in the build DSL now fail the build. Use `getDefaultProguardFile("proguard-android-optimize.txt")` in place of `proguard-android.txt` and put app-specific overrides in a custom rules file.

### Global options in consumer keep rules (AGP 9.0.0)

Library and feature publishing rejects global options such as `-dontoptimize` and `-dontobfuscate` in consumer rules. Move required options into application rules. For prebuilt dependencies, check the app variant's `configuration.txt` for `# REMOVED CONSUMER RULE:` entries to see options stripped by AGP.

### Keeping default constructors (AGP 9.0.0)

R8 strict full-mode keep rules now require an explicit constructor member when a rule keeps a class whose no-argument constructor is accessed indirectly.

```proguard
-keep class com.example.EntryPoint { <init>(); }
```

### Resource shrinking flags (AGP 9.0.0)

Optimized resource shrinking is enabled by default when resource shrinking runs. Remove `android.r8.integratedResourceShrinking` and `android.enableNewResourceShrinker.preciseShrinking`, which now cause a build error.

### Kotlin null checks in R8 (AGP 9.0.0)

`-processkotlinnullchecks remove_message` is the default for Kotlin compiler checks through `kotlin.jvm.internal.Intrinsics`. R8 rewrites those checks to `getClass()` calls, dropping the messages. Choose `keep` to preserve the original checks or `remove` to eliminate them. If multiple rules set the option, the strongest explicit value wins (`remove`, then `remove_message`, then `keep`).

### R8 runtime-invisible annotation attributes

In AGP 9.2, wildcard `-keepattributes` patterns such as `*Annotation*` no longer match runtime-invisible annotations. Name each attribute explicitly if it needs to survive R8.

```proguard
-keepattributes RuntimeInvisibleAnnotations,RuntimeInvisibleParameterAnnotations,RuntimeInvisibleTypeAnnotations
```

### R8 negated member names

AGP 9.2 R8 rules accept `!` before a member name pattern. The same syntax works in an `-if` precondition, where wildcards in a negated name are unavailable for backreferences in the consequent.

```proguard
-keepclassmembers class com.example.MyClass {
    *** !*ForTesting(...);
}
```

### R8 configuration debugging option (AGP 9.0.0)

Remove `-addconfigurationdebugging` from R8 rules. The option now emits a warning and has lost its effect.

### Standalone R8 Configuration Analyzer (AGP 9.3.1)

Run the variant-specific analyzer task to generate the R8 configuration report without completing APK or app bundle compilation.

```sh
./gradlew :app:analyzeReleaseR8Config
```

### Optimization DSL for R8 keep rules (AGP 9.3.1)

In an app module, put the `optimization` block inside a build type such as `release`. Library module tests also support this DSL, and enabling optimization through it turns on code optimization and optimized resource shrinking together without requiring an explicit default Android keep rules file.

### Keep-rule source sets (AGP 9.3.1)

Place `.keep` files under `src/<variant>/keepRules/`, for example `src/release/keepRules/app.keep`. App and library modules can use these source sets with either optimization DSL, and Kotlin Multiplatform modules can use them to define consumer keep rules.

(AGP 9.3.0) Kotlin Multiplatform modules pick up consumer keep rules from keep-rule source sets without an explicit `consumerKeepRules.publish = true` setting.

## Desugaring, mappings, and retracing

### Keep rules for desugared interface methods (AGP 9.0.0)

For `minSdk < 24`, keep rules on interface methods lose their effect on synthesized companion methods. For separately compiled artifacts that relied on this, desugar the library to class files first and target the companion methods in the rules used to compile that artifact with R8 before merging it with the app.

### L8 keep-rule generation (AGP 9.0.0)

Use `TraceReferences` to generate keep rules for L8 in direct D8 or R8 integrations. The `--desugared-lib-pg-conf-output` CLI flag and `setDesugaredLibraryKeepRuleConsumer` builder methods were removed.

### Mapping IDs in R8 stack traces

Starting with AGP 8.12, when optimization or obfuscation requires retracing, R8 emits `r8-map-id-<MAP_ID>` as the source-file attribute, using the full mapping hash. A custom `-renamesourcefileattribute` takes precedence. If using compatibility mode (`android.enableR8.fullMode=false`), remove `-keepattributes SourceFile` to get the mapping ID.

### L8 mappings in the app mapping file (AGP 9.3.0)

The app's `mapping.txt` includes L8 obfuscation mappings, so the same file can retrace frames from desugared libraries.
