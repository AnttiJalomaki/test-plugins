# JVM and build tooling

[Skill index](../SKILL.md)

## Gradle and Android migration

### Gradle compiler option properties (2.3-language-guide)

Reads and writes through `kotlinOptions` properties now produce errors, including in task configuration. Migrate to `compilerOptions`, for example `compilerOptions.jvmTarget.set(JvmTarget.JVM_25)` with `org.jetbrains.kotlin.gradle.dsl.JvmTarget` imported. [Compatibility guide](https://kotlinlang.org/docs/compatibility-guide-23.html#deprecate-properties-in-kotlinoptions-dsl)

### Kotlin integration with AGP 9 (2.3-language-guide)

On AGP 9, use built-in Kotlin for Android-only modules and remove `org.jetbrains.kotlin.android`. For multiplatform Android libraries, apply `com.android.kotlin.multiplatform.library` and change `kotlin { androidTarget { … } }` to `kotlin { android { … } }`, or stay on AGP 8.x with Kotlin 2.3.10 to retain `androidTarget`. [Release guide](https://kotlinlang.org/docs/whatsnew23.html#breaking-changes-and-deprecations)

### Android Extensions configuration error (2.1.20-guide)

Applying `kotlin-android-extensions` now fails at Gradle configuration time. [Guide](https://kotlinlang.org/docs/whatsnew2120.html#breaking-changes-and-deprecations)

### Kotlin JVM plugin in Gradle build logic (2.3-language-guide)

When `kotlin-dsl` reports an incompatible Kotlin plugin version, let it supply the Kotlin JVM plugin or set the explicitly applied plugin's version to `embeddedKotlinVersion` for unpublished build logic. [Compatibility guide](https://kotlinlang.org/docs/compatibility-guide-23.html#unsupported-kgp-version-warning-when-using-kotlin-dsl-and-kotlin-jvm-plugins)

### Test dependency configurations (2.3-language-guide)

The Kotlin Gradle plugin now warns on `testApi()`. Use `testImplementation()` or change `commonTest.dependencies { api(...) }` to `commonTest.dependencies { implementation(...) }`. [Compatibility guide](https://kotlinlang.org/docs/compatibility-guide-23.html#deprecate-testapi-configuration)

### Ant build removal (2.3-language-guide)

Kotlin 2.3.0 removes Ant build support. Migrate Kotlin builds that use it to Gradle or Maven. [Compatibility guide](https://kotlinlang.org/docs/compatibility-guide-23.html#remove-support-for-ant)

### Gradle and Android plugin compatibility

(release-catalogs) The Kotlin Gradle plugin 2.0.20 supports Gradle through 8.8. [Release history](https://kotlinlang.org/docs/releases.html#release-history)

(2.1.20-guide) The Kotlin Gradle plugin is fully compatible with Gradle 7.6.3 through 8.11. [Guide](https://kotlinlang.org/docs/whatsnew2120.html#gradle)

(2.2-language-guide) Kotlin 2.2.0 fully supports Gradle 7.6.3 through 8.14. [Guide](https://kotlinlang.org/docs/whatsnew22.html#gradle)

(2.3-language-guide) Kotlin 2.3.0 fully supports Gradle 7.6.3 through 9.0.0 and Android Gradle plugin 8.2.2 through 8.13.0. [Release guide](https://kotlinlang.org/docs/whatsnew23.html#gradle)

(2.3-tooling-guide) Kotlin 2.3.20 fully supports Gradle 7.6.3 through 9.3.0. [Guide](https://kotlinlang.org/docs/whatsnew2320.html#compatibility-with-gradle-9-3-0)

(2.4.0) The Kotlin Gradle plugin is compatible with Gradle 9.5.0.

(2026-09-jetbrains-kotlin-release-notes) The Kotlin Gradle plugin adds compatibility with Gradle 9.7. [KT-87992](https://youtrack.jetbrains.com/issue/KT-87992)

### Android dexing after upgrading to 2.2.0 (2.2.0)

Use Kotlin 2.2.10 if an Android build starts failing during dexing with a `Cannot read field` error after upgrading to 2.2.0. [KT-79276](https://youtrack.jetbrains.com/issue/KT-79276)

### Gradle Isolated Projects support (2.1.20-guide)

Kotlin JVM, Android, and supported Multiplatform builds can evaluate Isolated Projects using Gradle's system property on Gradle 8.10 or later, with JS and Wasm targets currently unsupported. If the new multiplatform behavior causes build problems, set `kotlin.kmp.isolated-projects.support=disable` to opt out of that behavior and of project isolation. [Guide](https://kotlinlang.org/docs/whatsnew2120.html#kotlin-gradle-plugins-compatible-with-gradle-s-isolated-projects)

### Gradle configuration cache (2.2.0)

Kotlin 2.2.21 fixes `compileKotlin` failures with the Gradle configuration cache and restores compatibility with the cache when the Signing plugin uses GnuPG. [KT-79047](https://youtrack.jetbrains.com/issue/KT-79047) · [KT-80950](https://youtrack.jetbrains.com/issue/KT-80950)

### Removed IDE metadata configurations (2.2.0)

Kotlin 2.2.21 removes the old scoped, resolvable and intransitive `DependenciesMetadata` configurations used by the legacy multiplatform IDE import. Remove references to these configurations from custom build logic. [KT-61127](https://youtrack.jetbrains.com/issue/KT-61127)

## Gradle sources, tasks, and incremental compilation

### Gradle compilation source replacement (2.2-language-guide)

`KotlinCompileTool.setSource(...)` now replaces the configured sources. Call `source(...)` to append sources. [Compatibility guide](https://kotlinlang.org/docs/compatibility-guide-22.html#correct-setsource-function-in-kotlincompiletool-to-replace-sources)

### Gradle source set resources (2.2-language-guide)

`KotlinCompilationOutput.resourcesDirProvider` now produces a deprecation error. Register resource directories through `KotlinSourceSet.resources`, for example `resources.srcDir("extraResources")` inside the source set. [Compatibility guide](https://kotlinlang.org/docs/compatibility-guide-22.html#deprecate-kotlincompilationoutput-resourcesdirprovider-property)

### Generated Kotlin sources (2.3-language-guide)

Register generated code on a `KotlinSourceSet` through the experimental `generatedKotlin` property. Gradle plugin and build logic that reads both handwritten and generated files should use `sourceSet.allKotlinSources`. [Compatibility guide](https://kotlinlang.org/docs/compatibility-guide-23.html#change-the-approach-to-registering-all-generated-sources)

### Gradle warning mode (2.2-language-guide)

Kotlin Gradle plugin warnings now fail the build with `--warning-mode=fail` and are hidden by `--warning-mode=none`, with `kotlin.internal.diagnostics.ignoreWarningMode=true` available to opt out. [Guide](https://kotlinlang.org/docs/whatsnew22.html#kgp-compatibility-with-warning-mode)

### Removed classpath snapshot switch (2.1.20-guide)

Remove `kotlin.incremental.classpath.snapshot.enabled` from Gradle properties. The Kotlin Gradle plugin has removed this switch. [Guide](https://kotlinlang.org/docs/whatsnew2120.html#breaking-changes-and-deprecations)

### Incremental compilation settings (2.3-language-guide)

Remove `kotlin.compiler.preciseCompilationResultsBackup` and `kotlin.compiler.keepIncrementalCompilationCachesInMemory` from Gradle properties. The task properties `KotlinCompile.classpathSnapshotProperties.useClasspathSnapshot` and `KotlinCompile.classpathSnapshotProperties.classpath` are also removed. [Backup switches](https://kotlinlang.org/docs/compatibility-guide-23.html#remove-properties-to-disable-precise-compilation-backup) · [Task properties](https://kotlinlang.org/docs/compatibility-guide-23.html#remove-kotlincompile-classpathsnapshotproperties-properties)

### Incremental recompilation of inline lambdas (2.2-tooling-guide)

In Kotlin 2.2.20, editing a lambda inside an inline function invalidates that function's call sites in other modules during an incremental build. This fixes stale downstream behavior after lambda-only edits. [Guide](https://kotlinlang.org/docs/whatsnew2220.html#incremental-compilation-detects-changes-in-lambdas-of-inline-functions)

### Android compilations from Gradle plugins (2.2.0)

Kotlin 2.2.10 adds support for creating a `KotlinJvmAndroidCompilation` through `KotlinBaseApiPlugin`. [KT-77023](https://youtrack.jetbrains.com/issue/KT-77023)

### Gradle plugin API opt-in (2026-09-jetbrains-kotlin-release-notes)

Use `@OptIn(DelicateKotlinGradlePluginApi::class)` when calling Gradle plugin APIs marked with that annotation. Uses of `CleanableStore` and `CleanDataTask` now trigger deprecation errors. [KT-87481](https://youtrack.jetbrains.com/issue/KT-87481) [KT-83679](https://youtrack.jetbrains.com/issue/KT-83679)

### kapt configuration

(2.2-language-guide) `BaseKapt.annotationProcessorOptionsProviders` is a `ListProperty<CommandLineArgumentProvider>`. Migrate from the singular `annotationProcessorOptionProviders` and pass a collection of providers with `addAll(...)`. [Compatibility guide](https://kotlinlang.org/docs/compatibility-guide-22.html#deprecate-basekapt-annotationprocessoroptionproviders-property)

(2.2-tooling-guide) Gradle now warns when `kapt.use.k2=false` is set. Remove the property to use the default K2 implementation. [Guide](https://kotlinlang.org/docs/whatsnew2220.html#breaking-changes-and-deprecations)

## ABI validation and library publication

### ABI validation setup and task migration

(2.2-language-guide) Enable the experimental ABI validator in each library module and run `./gradlew checkLegacyAbi` to compare against the reference dump or `./gradlew updateLegacyAbi` to refresh it after reviewing the differences. For multiplatform builds, `klib { keepUnsupportedTargets = false }` makes validation fail on targets the host cannot build, overriding the default that infers their ABI changes from supported targets. [Guide](https://kotlinlang.org/docs/whatsnew22.html#binary-compatibility-validation-included-in-kotlin-gradle-plugin)

```kotlin
kotlin {
    @OptIn(org.jetbrains.kotlin.gradle.dsl.abi.ExperimentalAbiValidation::class)
    abiValidation {
        enabled.set(true)
    }
}
```

(2.3-tooling-guide) Use `checkKotlinAbi`, `updateKotlinAbi`, and `internalDumpKotlinAbi` in place of `checkLegacyAbi`, `updateLegacyAbi`, and `dumpLegacyAbi`. The old names still work in 2.3.20, and enabling ABI validation now makes Gradle's `check` run `checkKotlinAbi` automatically. [Guide](https://kotlinlang.org/docs/whatsnew2320.html#improvements-to-binary-compatibility-validation-in-kgp)

(2.4.10) Kotlin 2.4.10 fixes an open range in `kotlinAbiValidationCompatClasspath` that could resolve `kotlin-build-tools-impl` to `2.4.20-Beta1` when the validator expected `2.4.0`. [KT-87223](https://youtrack.jetbrains.com/issue/KT-87223)

(2026-09-jetbrains-kotlin-release-notes) Kotlin's ABI validator supports modules using the `com.android.kotlin.multiplatform.library` plugin. [KT-85950](https://youtrack.jetbrains.com/issue/KT-85950)

### Additional Gradle publication variants (2.1.20-guide)

In Kotlin JVM and Multiplatform builds, the experimental `adhocSoftwareComponent()` API provides an `AdhocComponentWithVariants` for adding custom variants to the publication. [Guide](https://kotlinlang.org/docs/whatsnew2120.html#support-for-adding-custom-gradle-publication-variants)

```kotlin
kotlin {
    @OptIn(ExperimentalKotlinGradlePluginApi::class)
    publishing {
        adhocSoftwareComponent()
    }
}
```

### PGP tasks for library publication (2.2-tooling-guide)

Run `generatePgpKeys` with `-Psigning.password` and `--name` to write the key pair to `build/pgp`. Run `uploadPublicPgpKey --keyring <path-to-public.asc>` to upload the public key to `keyserver.ubuntu.com`. [Guide](https://kotlinlang.org/docs/whatsnew2220.html#new-gradle-tasks-for-generating-and-uploading-pgp-keys)

### Local Maven Central publication checks (2.2-tooling-guide)

With Gradle's Signing and Maven Publish plugins, run the publication checks explicitly, for example `./gradlew checkSigningConfiguration checkPomFileForKotlinMultiplatformPublication`. They verify signing and public-key availability and validate the named publication's POM. [Guide](https://kotlinlang.org/docs/whatsnew2220.html#new-gradle-tasks-to-test-verification-locally)

### Publishing helpers with Gradle Isolated Projects (2.2.0)

Use Kotlin Gradle plugin 2.2.21 for the fix that lets its publishing helpers work with Gradle Isolated Projects. [KT-81148](https://youtrack.jetbrains.com/issue/KT-81148)

## Build Tools API and Maven

### JVM compiler selection and Build Tools API defaults

(2.3-tooling-guide) The Kotlin Gradle plugin now uses the experimental Build Tools API for JVM compilation by default, so JVM builds use it without opting in. [Guide](https://kotlinlang.org/docs/whatsnew2320.html#kotlin-jvm-compilation-uses-build-tools-api-by-default)

(2.2-language-guide) Set `kotlin.compiler.runViaBuildToolsApi=true` in `gradle.properties` and use `kotlin { compilerVersion.set("2.1.21") }` with `ExperimentalBuildToolsApi` and `ExperimentalKotlinGradlePluginApi` opt-ins. The experimental Build Tools API also supports incremental compilation with `kotlin.compiler.execution.strategy=in-process` in Gradle and is enabled by default for Maven. [Guide](https://kotlinlang.org/docs/whatsnew22.html#new-experimental-build-tools-api)

### Build Tools API operation lifecycle (2.3-tooling-guide)

Configure a mutable builder returned by `toolchains.jvm.jvmCompilationOperationBuilder(sources, destination)` and pass its immutable `build()` result to the build session's `executeOperation`. Cancellation through `CancellableBuildOperation.cancel()` is best effort, and the caller of `executeOperation` can catch `OperationCancelledException`. [Guide](https://kotlinlang.org/docs/whatsnew2320.html#improvements-to-build-operations)

### Build Tools API JVM metrics (2.3-tooling-guide)

Set `builder[BuildOperation.METRICS_COLLECTOR]` to a `BuildMetricsCollector` that implements `collectMetric(name: String, type: BuildMetricsCollector.ValueType, value: Long)`. The JVM uses consistent metrics across execution strategies and reports incremental or daemon-specific metrics only when applicable. [Guide](https://kotlinlang.org/docs/whatsnew2320.html#consistent-metric-collection-across-build-tools)

### Build Tools API compiler plugin configuration (2.3-tooling-guide)

Set `CommonCompilerArguments.COMPILER_PLUGINS` to a list of compiler plugin configuration objects when integrating a build tool, replacing CLI-based plugin configuration. [Guide](https://kotlinlang.org/docs/whatsnew2320.html#easier-configuration-of-compiler-plugins-by-build-tools)

### Build Tools API for JS, Wasm, and metadata (2026-09-jetbrains-kotlin-release-notes)

Build tool integrations can use the API to compile and link Kotlin/JS and Kotlin/Wasm and to compile multiplatform metadata. The API also supports incremental Kotlin/JS compilation and type-safe JS compiler arguments. [KT-78204](https://youtrack.jetbrains.com/issue/KT-78204) [KT-78205](https://youtrack.jetbrains.com/issue/KT-78205) [KT-78206](https://youtrack.jetbrains.com/issue/KT-78206) [KT-78207](https://youtrack.jetbrains.com/issue/KT-78207) [KT-78224](https://youtrack.jetbrains.com/issue/KT-78224) [KT-84401](https://youtrack.jetbrains.com/issue/KT-84401) [KT-85663](https://youtrack.jetbrains.com/issue/KT-85663)

### Maven source roots and standard library defaults (2.3-tooling-guide)

Set `<extensions>true</extensions>` on `org.jetbrains.kotlin:kotlin-maven-plugin` in the POM's `<build><plugins>`. The extension registers existing `src/main/kotlin` and `src/test/kotlin` directories when unspecified and adds `kotlin-stdlib` when absent. Set `<kotlin.smart.defaults.enabled>false</kotlin.smart.defaults.enabled>` in the POM's `<properties>` to disable both defaults. [Guide](https://kotlinlang.org/docs/whatsnew2320.html#maven-simplified-setup-for-kotlin-projects)

### Maven daemon and incremental compilation

(2.2-tooling-guide) The `kotlin-maven-plugin` uses the daemon by default in Kotlin 2.2.20. Set `<kotlin.compiler.daemon>false</kotlin.compiler.daemon>` in the POM's `<properties>` to opt out, or use `<kotlin.compiler.daemon.jvmArgs>Xmx1500m,Xms500m</kotlin.compiler.daemon.jvmArgs>` to customize its JVM options. [Guide](https://kotlinlang.org/docs/whatsnew2220.html#maven-support-for-the-kotlin-daemon-in-the-kotlin-maven-plugin)

(2.2.0) Use `kotlin-maven-plugin` 2.2.21 if an incremental build in 2.2.20 fails to resolve Java classes with the Kotlin daemon disabled. [KT-81218](https://youtrack.jetbrains.com/issue/KT-81218)

### Maven JVM target alignment (2.4.0)

The Kotlin Maven plugin automatically aligns the Java and Kotlin JVM target versions.

## Java interoperability and compiler plugins

### JVM interface defaults (2.2-language-guide)

The stable `-jvm-default` option replaces `-Xjvm-default` and defaults to `enable`, which emits JVM default methods alongside compatibility bridges and `DefaultImpls`. Use `-jvm-default=disable` to restore the previous generation strategy if Java implementations encounter conflicting defaults from unrelated interfaces, or use `-jvm-default=no-compatibility` to generate only JVM default methods. [Compatibility guide](https://kotlinlang.org/docs/compatibility-guide-22.html#change-default-method-generation-for-interface-functions-on-jvm) · [Guide](https://kotlinlang.org/docs/whatsnew22.html#changes-to-default-method-generation-for-interface-functions)

### Annotated lambdas and reflection (2.2-language-guide)

Annotated JVM lambdas now use `invokedynamic` by default. Compile with `-Xindy-allow-annotated-lambdas=false` if reflection depends on annotations on generated lambda classes. [Compatibility guide](https://kotlinlang.org/docs/compatibility-guide-22.html#enable-invokedynamic-for-annotated-lambdas-by-default)

### Synthetic properties from Kotlin getters (2.2-language-guide)

Access through a Java subclass or a mapped Java type can now fail if the getter was declared in Kotlin. Replace the synthetic property access with a call to the getter, such as `obj.getName()`. [Compatibility guide](https://kotlinlang.org/docs/compatibility-guide-22.html#prohibit-synthetic-properties-from-kotlin-getters)

### Java synthetic property references revoked (language-roadmap)

Kotlin revoked the experiment that let code reference a Java getter as a Kotlin property, for example `Person::name` for `getName()`. Use `Person::getName` where the receiving API accepts a function reference. [KT-8575](https://youtrack.jetbrains.com/issue/KT-8575)

### Boxed value-class type checks (2.2-language-guide)

JVM `is` and `as` checks against `Number` and `Comparable` now use the boxed value class's own type, independently of the wrapped value's type. [Compatibility guide](https://kotlinlang.org/docs/compatibility-guide-22.html#correct-type-checks-on-inline-value-classes-for-number-and-comparable)

### Delegation to Java with mismatched generics (2.3-language-guide)

Kotlin now rejects interface delegation to a Java class when a non-generic Java override implements a generic interface method. Implement a delegate with matching generic signatures to preserve the Kotlin interface contract. [Compatibility guide](https://kotlinlang.org/docs/compatibility-guide-23.html#prohibit-delegating-a-kotlin-interface-to-a-java-class-when-the-generic-signatures-don-t-match)

### Serialization annotations on inlined lambdas (2.3-language-guide)

`@JvmSerializableLambda` on an inlined or `crossinline` lambda now causes a compilation error. Use a `noinline` parameter or a non-inline function when the lambda must be serialized. [Compatibility guide](https://kotlinlang.org/docs/compatibility-guide-23.html#prohibit-jvmserializablelambda-annotation-on-inline-and-crossinline-lambdas)

### Java equals overrides under JSpecify (2.3.0)

Use Kotlin 2.3.10 if 2.3.0 reports an `equals` override conflict involving a Java `equals(Object)` declaration under JSpecify's `@NullMarked`. [KT-83314](https://youtrack.jetbrains.com/issue/KT-83314)

### Vert.x nullability (2.3-tooling-guide)

Kotlin/JVM now recognizes `io.vertx.codegen.annotations.Nullable` and warns on nullability mismatches by default. Pass `-Xnullability-annotations=@io.vertx.codegen.annotations:strict` to make those mismatches errors. [Guide](https://kotlinlang.org/docs/whatsnew2320.html#support-for-vert-x-nullable-annotation)

### Java unmodifiable collections (2.3-tooling-guide)

Kotlin/JVM treats collection returns annotated with `org.jetbrains.annotations.Unmodifiable` or `UnmodifiableView` as read-only. Assigning them to a mutable collection type warns in 2.3.20, with an error planned for 2.5.0. Use a read-only type or make a mutable copy when you need to change the collection. [Guide](https://kotlinlang.org/docs/whatsnew2320.html#support-for-java-unmodifiable-collection-annotations)

### JVM boxed declarations and generated overloads (2026-09-jetbrains-kotlin-release-notes)

Applying `@JvmExposeBoxed` to a private declaration is prohibited. JVM overloads generated by `@IntroducedAt` lose the synthetic flag, making them visible to Java source callers. [KT-87032](https://youtrack.jetbrains.com/issue/KT-87032) [KT-86751](https://youtrack.jetbrains.com/issue/KT-86751)

### Lombok builders, equality, and logging

(2.1.20-guide) The experimental Kotlin Lombok plugin recognizes `@SuperBuilder` on Java class hierarchies, so Kotlin callers can set inherited fields through the generated builder. It also recognizes constructor-level `@Builder`. [Guide](https://kotlinlang.org/docs/whatsnew2120.html#lombok-compiler-plugin-support-for-superbuilder-and-updates-on-builder)

(2026-09-jetbrains-kotlin-release-notes) The Lombok plugin supports `@EqualsAndHashCode` and `@Log` on Kotlin classes. It also supports the logging annotations `@Slf4j`, `@CommonsLog`, `@Flogger`, `@JBossLog`, `@Log4j`, `@Log4j2`, and `@XSlf4j`. [KT-86145](https://youtrack.jetbrains.com/issue/KT-86145) [KT-85758](https://youtrack.jetbrains.com/issue/KT-85758) [KT-81622](https://youtrack.jetbrains.com/issue/KT-81622)

### JPA opens entities by default (2.3-tooling-guide)

Gradle's `kotlin("plugin.jpa")` and Maven's JPA preset now configure `all-open` alongside `no-arg` for `@Entity`, `@Embeddable`, and `@MappedSuperclass` in both the `javax.persistence` and `jakarta.persistence` namespaces. This enables lazy proxies without a separate all-open setup, and Maven's `kotlin-maven-noarg` now brings in `kotlin-maven-allopen`. [Guide](https://kotlinlang.org/docs/whatsnew2320.html#improved-jpa-support-in-the-kotlin-plugin-jpa-plugin)

### Sources for OSGi dependencies (2.1.20-guide)

The `kotlin-osgi-bundle` distribution now includes sources for all its dependencies, so IntelliJ IDEA can download them for documentation and debugging. [Guide](https://kotlinlang.org/docs/whatsnew2120.html#download-sources-for-kotlin-artifacts-in-projects-with-osgi-support)

## Bytecode, metadata, and reflection

### JVM bytecode targets

(2.4.0) Kotlin/JVM can target Java 26.

(2.3-language-guide) Kotlin 2.3.0 can emit Java 25 bytecode with `-jvm-target 25`. [Release guide](https://kotlinlang.org/docs/whatsnew23.html#kotlin-jvm-support-for-java-25)

### Annotations in Kotlin metadata

(2.4.0) Kotlin/JVM now includes annotations in Kotlin metadata by default. Compiling with Kotlin 2.4.0 no longer requires `-Xannotations-in-metadata` to emit them.

(2.2-language-guide) Compile with `-Xannotations-in-metadata` and opt in to `kotlin.metadata.ExperimentalAnnotationsInMetadata` in code using `kotlin-metadata-jvm`. Read or edit annotations through properties such as `KmClass.annotations`, `KmFunction.extensionReceiverAnnotations`, and `KmProperty.backingFieldAnnotations` when processing metadata. [Guide](https://kotlinlang.org/docs/whatsnew22.html#support-for-reading-and-writing-annotations-in-kotlin-metadata)

### Compiler plugin data in Kotlin metadata (2.3.0)

Kotlin 2.3.21 adds `CompilerPluginData` to the `Km` metadata API for tools that consume compiler plugin data. [KT-71848](https://youtrack.jetbrains.com/issue/KT-71848)

### JVM reflection on types and function references (2.3.0)

Kotlin 2.3.10 fixes `kotlin-reflect` errors when inspecting supertypes (`Type parameter not found: 0`) or reflecting on a function reference to `FunctionN.invoke` (`Unknown origin`). It also fixes `KType` argument comparisons involving a `Nothing` type parameter. [KT-83361](https://youtrack.jetbrains.com/issue/KT-83361) · [KT-42199](https://youtrack.jetbrains.com/issue/KT-42199) · [KT-81024](https://youtrack.jetbrains.com/issue/KT-81024)

### JVM reflection on Java inner classes (2026-10-jetbrains-kotlin-release-notes)

Kotlin 2.4.21 fixes a JVM reflection failure where inspecting a Java non-static inner class of a generic outer class could throw `NoSuchElementException`. [KT-89280](https://youtrack.jetbrains.com/issue/KT-89280)

## Scripts and command-line execution

### Kotlin scripting entry points (2.2-language-guide)

Use `kotlinc -Xrepl` to opt into the deprecated REPL. Keep JSR-223 scripting on language version 1.9 to continue using it, and expect a deprecation warning if your Maven build uses `KotlinScriptMojo`. [Compatibility guide](https://kotlinlang.org/docs/compatibility-guide-22.html#deprecations-to-kotlin-scripting)

### Bundled `kotlinr` command (2.4.10)

The Kotlin command-line distribution now includes `kotlinr`. [KT-86930](https://youtrack.jetbrains.com/issue/KT-86930)

### Dependencies in Kotlin scripts (2.1.20)

Kotlin 2.1.20 can fail to resolve dependencies declared in `.main.kts` scripts. Kotlin 2.1.21 fixes the regression. [KT-76424](https://youtrack.jetbrains.com/issue/KT-76424)

### JVM targets in `.main.kts` scripts (2.4.10)

Kotlin 2.4.10 applies the JVM target set by a `.main.kts` file annotation such as `@file:CompilerOptions("-jvm-target", "17")`. Kotlin 2.4.0 fell back to JVM 1.8 for scripts with this option. [KT-87076](https://youtrack.jetbrains.com/issue/KT-87076)

### Extension functions from imported scripts (2.4.10)

K2 can resolve extension functions from imported scripts in cases that previously failed with a `FirResolvedTypeRef` exception. [KT-86352](https://youtrack.jetbrains.com/issue/KT-86352)

### Transitive dependencies on repeated script runs (2026-10-jetbrains-kotlin-release-notes)

Kotlin 2.4.21 fixes a `NoClassDefFoundError` on the second execution of a script that uses a transitive dependency from an imported script. [KT-89247](https://youtrack.jetbrains.com/issue/KT-89247)

### JSR-223 evaluation with generic Java bindings (2026-10-jetbrains-kotlin-release-notes)

Kotlin 2.4.21 fixes a JSR-223 failure where using generic Java bindings could cause all subsequent `eval()` calls to fail. [KT-89220](https://youtrack.jetbrains.com/issue/KT-89220)

### Deleting script source files on Windows (2026-10-jetbrains-kotlin-release-notes)

Kotlin 2.4.21 closes the file stream after reading `VirtualFileScriptSource.text`, so Windows can delete the script source without waiting for garbage collection to release that handle. [KT-88453](https://youtrack.jetbrains.com/issue/KT-88453)

### Companion blocks in scripts and reflection (2026-09-jetbrains-kotlin-release-notes)

Kotlin scripts and the REPL support companion blocks and extensions. On the JVM, reflection's `call` and `callBy` support them, and `KClass.members` excludes companion-block members inherited from supertypes. [KT-84861](https://youtrack.jetbrains.com/issue/KT-84861) [KT-85902](https://youtrack.jetbrains.com/issue/KT-85902) [KT-85903](https://youtrack.jetbrains.com/issue/KT-85903)

## Kotlin Toolchain projects and publication

### Compiler and JDK requirements (compose-multiplatform-0.12.0)

Kotlin Toolchain requires JDK 17 or newer to compile and Kotlin compiler 2.2.20 or newer. Use `settings.jvm.release` to target an older Java runtime.

### Default tool and framework versions (compose-multiplatform-0.12.0)

Kotlin Toolchain 0.12.0 defaults to Kotlin 2.4.10, JDK 25, JUnit Platform 6.1.3, KSP 2.3.11, Ktor 3.5.2, Spring Boot 4.1.0, DataFrame 1.0.0-rc01, and Kotlinx.rpc 0.10.3.

### Updating the toolchain (compose-multiplatform-0.12.0)

Run `kotlin update` in an existing project. For IDE support for the latest features, use IntelliJ IDEA 2026.2.1 or newer with the latest Kotlin Toolchain plugin.

### Project-root-relative paths (compose-multiplatform-0.12.0)

Prefix a local path with `//` to resolve it from the project root. Use it for module dependencies and other path fields such as `apply`.

```yaml
dependencies:
  - //shared
```

### Multiplatform library publication (compose-multiplatform-0.12.0)

Enable publishing on a Kotlin Toolchain `lib` to publish its common API, per-platform artifacts, sources, and module metadata for Gradle consumers. Publications include commonized and per-platform cinterop bindings and exclude Compose resources.

```yaml
product:
  type: lib
  platforms: [jvm, android, iosArm64, iosSimulatorArm64, wasmJs]

settings:
  publishing:
    enabled: true
    group: org.example
    version: 1.0.0
```

### Publishing checksum defaults (compose-multiplatform-0.12.0)

Publications generate MD5 and SHA-1 checksums by default and omit checksums for `.asc` signature files. Set the checksum list explicitly to include SHA-256 and SHA-512.

```yaml
settings:
  publishing:
    checksums: [md5, sha1, sha256, sha512]
```

### Wasm web applications (compose-multiplatform-0.12.0)

Kotlin Toolchain can build a `wasm-js/app` module into a web app and fetch transitive npm dependencies from multiplatform libraries. Run it with `kotlin run` and customize `index.html` and other web resources as needed. [Wasm application guide](https://kotlin-toolchain.org/dev/user-guide/product-types/wasm-js-app/)

### Compose Hot Reload from the command line (compose-multiplatform-0.12.0)

Start an app with `kotlin run --compose-hot-reload-mode`. Use the DevTools menu’s **Restart the application** action to restart it.

### Compose Hot Reload MCP configuration (compose-multiplatform-0.12.0)

For a Kotlin Toolchain project, use the project’s wrapper to launch the MCP server from `mcp.json`.

```json
{
  "mcpServers": {
    "Compose Hot Reload": {
      "command": "./kotlin",
      "args": ["compose-hot-reload-mcp-server"]
    }
  }
}
```

### Compose previews in the IDE (compose-multiplatform-0.12.0)

Use `androidx.compose.ui.tooling.preview.Preview` with the Android plugin to preview composables in Android modules and `kmp/lib` modules that target Android.

### iOS run configurations (compose-multiplatform-0.12.0)

In IntelliJ IDEA 2026.2.1 and later, use the iOS run configuration to select a device, set Xcode options, and choose Debug or Release.

## IDE support

### Kotlin language server for VS Code (conference-updates)

The official Kotlin extension for Visual Studio Code offered a pre-alpha build at KotlinConf 2025. It already supported basic project import and Java interoperability alongside completion, navigation, inspections, and quick fixes. [Kotlin language server](https://github.com/Kotlin/kotlin-lsp)
