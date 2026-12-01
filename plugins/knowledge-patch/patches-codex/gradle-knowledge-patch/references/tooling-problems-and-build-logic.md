# Tooling API, Problems API, and Build Logic

## Tooling models, execution, and synchronization

### Stable Tooling API streamed values (8.13.0)

The asynchronous build-action API is now stable. Register a `StreamedValueListener` through `BuildActionExecuter.setStreamedValueListener(...)` on the client and call `BuildController.send(Object)` in the build action.

### Resilient Tooling API sync (9.7.1)

Use the incubating `BuildController.fetch(...)` to retrieve available tooling models with structured failures. A failing sync can still deliver discovered projects, resolved Kotlin DSL script classpaths and imports, and models for healthy included builds or `buildSrc` to intermediate result handlers before reporting the operation as failed.

### Gradle DSL base-script model (8.14)

The `GradleDslBaseScriptModel` is available on the 8.14 line starting with 8.14.4.

### Independent Tooling API parallelism (9.4.0)

Set `org.gradle.tooling.parallel` in `gradle.properties` to control Tooling API actions such as IDE sync independently of task execution. When unset, it takes the value of `org.gradle.parallel`.

```properties
org.gradle.tooling.parallel=true
org.gradle.parallel=false
```

### Tooling API version and help output (9.4.0)

`BuildEnvironment.getVersionInfo()` returns the exact `gradle --version` text without starting a daemon. The new `org.gradle.tooling.model.build.Help` model returns the `gradle --help` text through `getRenderedText()`.

```java
String version = connection.getModel(BuildEnvironment.class).getVersionInfo();
String help = connection.getModel(Help.class).getRenderedText();
```

### Relative project directories in the Tooling API (9.5.1)

Tooling API clients can use relative project directory paths again in Gradle 9.5.1. [Gradle issue #37797](https://github.com/gradle/gradle/issues/37797)

### Isolated Tooling API build system properties (7.6.5)

`LongRunningOperation.withSystemProperties(Map)` supplies an isolated set of system properties to the build. Use it when the Tooling API client runs in a JVM with unrelated settings.

### Tooling API native access on Java 24 (8.14)

Enable native access at startup in the JVM hosting the Tooling API client when it runs on Java 24. The client uses JNI.

## Tooling API test selection and failures

### Selecting tests within a task through the Tooling API (7.6.5)

Call `TestLauncher.withTestsFor` and select a test task with `forTaskPath`. The task's selection supports classes, methods, packages, and patterns.

```java
connection.newTestLauncher()
    .withTestsFor(specs -> specs.forTaskPath(":test").includePackage("org.example"))
    .run();
```

### Running additional tasks with selected tests (7.6.5)

Use `TestLauncher.forTasks(...)` to run regular tasks in the same invocation as selected tests.

```java
connection.newTestLauncher()
    .withTaskAndTestClasses(":integTest", java.util.Collections.singletonList("org.MyTest"))
    .forTasks(":startDB")
    .run();
```

### Tooling API assertion and framework failures (7.6.5)

A test progress listener can distinguish `TestAssertionFailure` and `TestFrameworkFailure` in `FailureResult.getFailures()`. If the test framework supplies expected and actual values, `TestAssertionFailure` exposes them.

## Structured Problems API data and groups

### Structured data in the Problems API (8.14)

Attach a typed payload with `ProblemSpec.additionalData(Data.class, action)`, where `Data` is an interface extending `org.gradle.api.problems.AdditionalData`. The payload can include Gradle properties, ordinary bean properties, collections, and nested objects created with `ObjectFactory.newInstance(...)`.

```java
import org.gradle.api.problems.AdditionalData;
import org.gradle.api.problems.ProblemId;
import org.gradle.api.problems.Problems;
import org.gradle.api.provider.Property;

public final class Diagnostics {
    public interface Data extends AdditionalData {
        Property<String> getRule();
    }

    public static void report(Problems problems, ProblemId id) {
        problems.getReporter().report(id, spec ->
            spec.additionalData(Data.class, data -> data.getRule().set("missing-input")));
    }
}
```

### Typed problem data in Tooling API clients (8.14)

Read structured payloads with `CustomAdditionalData.get(View.class)`. Define a client-side getter interface matching the reported fields. A build-side `Property<String>` is exposed as a `String`, and nested payloads can use nested view types.

```java
interface DiagnosticView {
    String getRule();
}

// In the client, for a problem carrying the payload:
var data = (CustomAdditionalData) problem.getAdditionalData();
String rule = data.get(DiagnosticView.class).getRule();
```

### Predefined Problems API groups (2026-11-gradle-gradle-release-notes)

Gradle 9.9 provides predefined Problems API groups that plugins can reuse to categorize the problems they report.

## Problem locations and console reporting

### Problems API entries in the console (9.3.0)

Use `--warning-mode=all` to show relevant Problems API entries in the console alongside the link to the HTML report.

```sh
./gradlew test --warning-mode=all
```

### Source locations for large problem sets (9.7.1)

Gradle captures full traces for the first 50 problems and source locations for up to 2,000 more by default. Use `--warning-mode=all` to capture a location for every problem, with shortened traces after the first 50.

### Linked problem locations in build output (2026-09-gradle-gradle-release-notes)

Gradle can link problem locations in build output so you can jump to the location associated with a diagnostic.

### Suppressing the Problems report link (9.4.0)

Set `org.gradle.warning.mode=none` in `gradle.properties` to omit the Problems HTML report link from console output. Gradle still generates the report.

## Task properties and build layout

### Settings directory access and API stability

(8.13.0)

Use `layout.settingsDirectory.file("version.txt")` from any project in the build to resolve a shared file beside `settings.gradle(.kts)`.

(9.4.0)

`ProjectLayout.getSettingsDirectory()` is now stable and covered by Gradle's backward compatibility policy.

### Enum keys in nested task inputs (8.14)

An `@Nested` map property can use a concrete enum as its key type, such as `Map<Mode, Options>`.

### Integer task options (7.6.5)

Declare a command-line task option on a `Property<Integer>` getter. With the declaration below, pass the value as `./gradlew retryJob --retry-count=3`.

```java
@Option(option = "retry-count", description = "Maximum retry count")
public abstract Property<Integer> getRetryCount();
```

### Validation of `@Optional` task properties (9.6.0)

`validatePlugins` now explains that a property annotated only with `@Optional` needs an input or output annotation, or `@Internal` if Gradle should ignore it. It reports a dedicated error for combining `@Internal` and `@Optional`. Remove `@Optional` from such properties.

## Plugin authoring and Kotlin DSL accessors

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

## Scala, ANTLR, and Groovydoc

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

## Build logic and compilation compatibility fixes

### Multi-release JAR compatibility (7.6.5)

Gradle 7.6.4 fixes 7.6.3 failures with plugins packaged as multi-release JARs and with incremental compilation when a compile classpath contains a multi-release JAR with Java 21 classes.

### Process stream compatibility (9.7.1)

Gradle 9.7.1 restores `BaseExecSpec` stream behavior to its API contract after the 9.7.0 regression. [Gradle issue #38787](https://github.com/gradle/gradle/issues/38787)

### KAPT classpath isolation (9.7.1)

Gradle 9.7.1 fixes the leak of Gradle's bundled ANTLR into the KAPT classpath. [Gradle issue #38791](https://github.com/gradle/gradle/issues/38791)

### Transformer compatibility (9.7.1)

Gradle 9.7.1 restores compatibility for working `Transformer` implementations affected by 9.7.0. [Gradle issue #38792](https://github.com/gradle/gradle/issues/38792)

### Ant task classpath isolation (9.7.1)

Gradle 9.7.1 restores classpath isolation for `ant.taskdef` with an explicit classpath. Gradle 9.7.0 resolved task classes parent-first against its bundled JARs. [Gradle issue #38861](https://github.com/gradle/gradle/issues/38861)

### Kotlin DSL task option annotation arguments (9.7.1)

Gradle 9.7.1 restores compatibility with the earlier `@Option` argument order in `build.gradle.kts`. [Gradle issue #38873](https://github.com/gradle/gradle/issues/38873)

### Non-UTF-8 C sources (9.3.1)

Gradle 9.3.1 restores compilation of C sources encoded in formats other than UTF-8. [Gradle issue #36399](https://github.com/gradle/gradle/issues/36399)

### Supplementary Unicode characters in filenames (9.3.1)

Gradle can copy files and cache build outputs whose names contain characters outside the Unicode Basic Multilingual Plane. [Gradle issue #789](https://github.com/gradle/gradle/issues/789) · [Gradle issue #36387](https://github.com/gradle/gradle/issues/36387)

### Circular `shouldRunAfter` constraints (9.2.1)

Circular `shouldRunAfter` task ordering constraints no longer cause an `ArrayIndexOutOfBoundsException`. [Gradle issue #35522](https://github.com/gradle/gradle/issues/35522)
