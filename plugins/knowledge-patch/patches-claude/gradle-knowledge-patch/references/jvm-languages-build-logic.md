# JVM, Languages, and Build Logic

## Java and daemon toolchains

### Daemon JVM provisioning and criteria

(8.13.0) With a toolchain resolver configured in `settings.gradle.kts`, `updateDaemonJvm` records per-platform `toolchainUrl.<OS>.<ARCH>` entries in `gradle/gradle-daemon-jvm.properties`. Gradle uses those URLs to download a daemon JDK when no local installation matches the criteria.

```kotlin
plugins {
    id("org.gradle.toolchains.foojay-resolver-convention") version "0.9.0"
}
```

```sh
./gradlew updateDaemonJvm --jvm-version=17
```

(9.2.0) Daemon JVM criteria are now stable, and using them no longer emits an incubation warning.

### Native Image-capable Java toolchains (8.14)

Set `nativeImageCapable` to require a JDK with GraalVM Native Image support. Daemon toolchain selection also supports this criterion.

```groovy
plugins { id 'java' }

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
        nativeImageCapable = true
    }
}
```

### `JAVA_HOME` in toolchain auto-detection (9.0.0-update-2)

The JDK at `JAVA_HOME` is now a candidate for Java toolchain auto-detection, including in IDE builds. Toolchain detection also honors environment variables supplied through the Tooling API’s `LongRunningOperation.setEnvironmentVariables(...)`.

### Java 26 support (9.4.0)

Gradle supports Java 26 for both the daemon JVM and Java toolchains.

### Java 27 support (2026-09-gradle-gradle-release-notes)

Gradle 9.8.0 adds support for Java 27.

### Packaged Java toolchains on Debian and Ubuntu (2026-10-gradle-gradle-release-notes)

Gradle 9.8.1 fixes a regression in 9.8.0 that reported valid Java toolchains as invalid on Debian and Ubuntu systems using packaged JDKs. [Gradle issue #39358](https://github.com/gradle/gradle/issues/39358)

## Scala and Groovy documentation

### Explicit Scala version (8.13.0)

The `scala` and `scala-base` plugins accept an explicit Scala 2 or 3 version through `scala.scalaVersion` and use it to resolve Scala toolchain dependencies. With the `scala` plugin, this also removes the need to declare the Scala standard library explicitly.

```kotlin
plugins {
    id("scala")
}

repositories {
    mavenCentral()
}

scala {
    scalaVersion = "3.6.3"
}
```

### Groovydoc Java toolchain and worker heap (9.7.1)

`Groovydoc` uses the project's configured Java toolchain by default. Override its launcher per task and use the incubating `maxMemory` property to size the worker heap.

```kotlin
tasks.named<Groovydoc>("groovydoc") {
    javaLauncher.set(javaToolchains.launcherFor {
        languageVersion.set(JavaLanguageVersion.of(21))
    })
    maxMemory = "1g"
}
```

## Kotlin DSL and convention plugins

### Kotlin DSL language level and compiler (9.0.0-update-2)

Gradle embeds Kotlin 2.2.x and compiles Kotlin DSL build logic with K2 at language level 2.2. Gradle 8.x used language level 1.8 even after it started embedding the Kotlin 2 runtime.

### Generated convention plugin location (7.6.5)

When you opt into incubating features in `gradle init`, the generated convention plugins live in `build-logic`.

### Test dependency in generated Kotlin projects (9.1.0)

`gradle init` now uses `org.jetbrains.kotlin:kotlin-test` in generated Kotlin builds. The configured test runner selects the framework variant, such as JUnit 5, JUnit 4, or TestNG.

### Compile-only plugins in precompiled Kotlin scripts (9.1.0)

A precompiled Kotlin script plugin can apply a plugin declared as a `compileOnly` dependency of its build logic and use the plugin's generated type-safe accessors. The applied plugin still needs to be available on the runtime classpath.

### Type-safe accessors in precompiled Kotlin settings plugins (9.5.0)

Apply `kotlin-dsl` in the convention plugin build to generate type-safe accessors in `*.settings.gradle.kts` files. For example, with the Develocity plugin on the convention build's classpath, configure its settings extension as follows.

```kotlin
// build-logic/build.gradle.kts
plugins { `kotlin-dsl` }
```

```kotlin
// build-logic/src/main/kotlin/my-settings-convention.settings.gradle.kts
plugins { id("com.gradle.develocity") }

develocity {
    buildScan {
        publishing.onlyIf { false }
    }
}
```

### Stable Kotlin DSL helpers (9.0.0-update-2)

Selected Kotlin DSL `invoke` overloads are now stable, including dependency and constraint declarations through a `NamedDomainObjectProvider<Configuration>` and provider-backed dependency declarations with configuration actions. The `DependencyHandler.create(String, action)`, `PluginDependenciesSpec.embeddedKotlin(module)`, and `GroovyBuilderScope.hasProperty(name)` helpers are also stable.

### Build Cache default for Kotlin DSL accessors (9.7.0)

Gradle now regenerates Kotlin DSL accessors locally by default, including in builds that use a remote Build Cache.

### Kotlin Gradle plugin variant resolution (9.4.1)

Gradle 9.4.1 fixes the 9.4.0 dependency resolution failure for builds requesting the `org.jetbrains.kotlin:kotlin-gradle-plugin-api-gradle813` capability. [Gradle issue #36961](https://github.com/gradle/gradle/issues/36961)

### KAPT classpath isolation (9.7.1)

Gradle 9.7.1 fixes the leak of Gradle's bundled ANTLR into the KAPT classpath. [Gradle issue #38791](https://github.com/gradle/gradle/issues/38791)

### Kotlin DSL task option annotation arguments (9.7.1)

Gradle 9.7.1 restores compatibility with the earlier `@Option` argument order in `build.gradle.kts`. [Gradle issue #38873](https://github.com/gradle/gradle/issues/38873)

## ANTLR generation and source wiring

### ANTLR 4 generated package (9.1.0)

In an ANTLR 4 build, `AntlrTask.packageName` sets the generator package and adjusts the output directory to match. Passing `-package` directly is deprecated and becomes an error in Gradle 10.0.0.

```kotlin
tasks.named<AntlrTask>("generateGrammarSource") {
    packageName = "com.example.generated"
}
```

### ANTLR generated source wiring (9.1.0)

The Java source set automatically follows changes to the ANTLR output directory. Tasks consuming that source set now depend on grammar generation.

### ANTLR task discovery (9.2.0)

`./gradlew tasks` now lists `generateGrammarSource` and `generateTestGrammarSource` under `Antlr tasks`.

## Plugin declarations and validation

### Default plugin IDs (9.4.0)

With `java-gradle-plugin`, a plugin declaration's `id` defaults to its registration name. Set `id` explicitly to override it.

```kotlin
gradlePlugin {
    plugins.register("com.example.greeting") {
        implementationClass = "com.example.GreetingPlugin"
    }
}
```

### Stricter validation for published plugins (9.4.0)

Plugin projects using `com.gradle.plugin-publish`, `ivy-publish`, or `maven-publish` enable stricter validation by default, including checks for missing task input annotations. Local plugins can opt in with `tasks.validatePlugins { enableStricterValidation = true }`.

### Validation of `@Optional` task properties (9.6.0)

`validatePlugins` now explains that a property annotated only with `@Optional` needs an input or output annotation, or `@Internal` if Gradle should ignore it. It reports a dedicated error for combining `@Internal` and `@Optional`. Remove `@Optional` from such properties.

## Shared settings files

### Settings directory access

(8.13.0) Use `layout.settingsDirectory.file("version.txt")` from any project in the build to resolve a shared file beside `settings.gradle(.kts)`.

(9.4.0) `ProjectLayout.getSettingsDirectory()` is now stable and covered by Gradle's backward compatibility policy.

## Compilation, files, and runtime compatibility

### Multi-release JAR compatibility (7.6.5)

Gradle 7.6.4 fixes 7.6.3 failures with plugins packaged as multi-release JARs and with incremental compilation when a compile classpath contains a multi-release JAR with Java 21 classes.

### Non-UTF-8 C sources (9.3.1)

Gradle 9.3.1 restores compilation of C sources encoded in formats other than UTF-8. [Gradle issue #36399](https://github.com/gradle/gradle/issues/36399)

### Supplementary Unicode characters in filenames (9.3.1)

Gradle can copy files and cache build outputs whose names contain characters outside the Unicode Basic Multilingual Plane. [Gradle issue #789](https://github.com/gradle/gradle/issues/789) · [Gradle issue #36387](https://github.com/gradle/gradle/issues/36387)

### Process stream compatibility (9.7.1)

Gradle 9.7.1 restores `BaseExecSpec` stream behavior to its API contract after the 9.7.0 regression. [Gradle issue #38787](https://github.com/gradle/gradle/issues/38787)

### Transformer compatibility (9.7.1)

Gradle 9.7.1 restores compatibility for working `Transformer` implementations affected by 9.7.0. [Gradle issue #38792](https://github.com/gradle/gradle/issues/38792)

### Ant task classpath isolation (9.7.1)

Gradle 9.7.1 restores classpath isolation for `ant.taskdef` with an explicit classpath. Gradle 9.7.0 resolved task classes parent-first against its bundled JARs. [Gradle issue #38861](https://github.com/gradle/gradle/issues/38861)
