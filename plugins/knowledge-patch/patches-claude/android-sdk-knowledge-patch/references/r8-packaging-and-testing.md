# R8, Packaging, and Test Infrastructure

## Keep-rule validation and shrinking behavior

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

### Keep rules for desugared interface methods (AGP 9.0.0)

For `minSdk < 24`, keep rules on interface methods lose their effect on synthesized companion methods. For separately compiled artifacts that relied on this, desugar the library to class files first and target the companion methods in the rules used to compile that artifact with R8 before merging it with the app.

### R8 configuration debugging option (AGP 9.0.0)

Remove `-addconfigurationdebugging` from R8 rules. The option now emits a warning and has lost its effect.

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

## Optimization DSL and keep-rule source sets

### Optimization DSL for R8 keep rules (AGP 9.3.1)

In an app module, put the `optimization` block inside a build type such as `release`. Library module tests also support this DSL, and enabling optimization through it turns on code optimization and optimized resource shrinking together without requiring an explicit default Android keep rules file.

### Keep-rule source sets (AGP 9.3.1; 9.3.0)

Place `.keep` files under `src/<variant>/keepRules/`, for example `src/release/keepRules/app.keep`. App and library modules can use these source sets with either optimization DSL, and Kotlin Multiplatform modules can use them to define consumer keep rules.

Kotlin Multiplatform modules pick up consumer keep rules from keep-rule source sets without an explicit `consumerKeepRules.publish = true` setting.

## Configuration reports, retracing, and desugaring

### Standalone R8 Configuration Analyzer (AGP 9.3.1)

Run the variant-specific analyzer task to generate the R8 configuration report without completing APK or app bundle compilation.

```sh
./gradlew :app:analyzeReleaseR8Config
```

### Mapping IDs in R8 stack traces

Starting with AGP 8.12, when optimization or obfuscation requires retracing, R8 emits `r8-map-id-<MAP_ID>` as the source-file attribute, using the full mapping hash. A custom `-renamesourcefileattribute` takes precedence. If using compatibility mode (`android.enableR8.fullMode=false`), remove `-keepattributes SourceFile` to get the mapping ID.

### L8 mappings in the app mapping file (AGP 9.3.0)

The app's `mapping.txt` includes L8 obfuscation mappings, so the same file can retrace frames from desugared libraries.

### L8 keep-rule generation (AGP 9.0.0)

Use `TraceReferences` to generate keep rules for L8 in direct D8 or R8 integrations. The `--desugared-lib-pg-conf-output` CLI flag and `setDesugaredLibraryKeepRuleConsumer` builder methods were removed.

## Packaging and native-library diagnostics

### Packaging and report removals (AGP 9.0.0)

Remove embedded Wear OS `wearApp` configurations and `AndroidSourceSet.wearAppConfigurationName`. Use app bundles for screen-density splits. Update scripts that invoke the removed `androidDependencies` or `sourceSets` report tasks.

### Native library merge blame file (AGP 9.3.0)

AGP supports the `native_libs_merge_blame_file` output for tracing where merged native libraries came from.

## Test variants, runners, and aggregate reports

### AndroidX and instrumentation runner defaults (AGP 9.0.0)

`android.useAndroidx` and `android.default.androidx.test.runner` now default to `true`. The default on-device runner is `androidx.test.runner.AndroidJUnitRunner`. Set `defaultConfig.testInstrumentationRunner` explicitly for a custom runner.

### Unit-test variants (AGP 9.0.0)

AGP creates unit-test components only for the tested build type, normally `debug`. Set `android.onlyEnableUnitTestForTheTestedBuildType=false` if the project needs unit-test components for other build types.

### Dependency constraints (AGP 9.0.0)

With the new `android.dependency.useConstraints=false` default, inter-configuration constraints apply only to application device tests. Set it to `true` to restore AGP 8.13 behavior.

### Unified test and coverage reports

AGP 9.2 can generate experimental HTML reports that aggregate unit and instrumentation results and coverage across modules and build variants. Enable the reporting tasks in `gradle.properties`.

```properties
android.experimental.reportAggregationSupport=true
```
