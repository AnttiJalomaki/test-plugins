# Gradle 9 Upgrade

## Runtime and plugin compatibility

### JVM requirements for Gradle clients (9.0.0-upgrade)

The Gradle daemon requires JVM 17 or newer. The Wrapper, command-line launcher, Tooling API client, and TestKit can still run on JVM 8 and start a build using a newer JVM.

### Minimum supported plugin versions (9.0.0-upgrade)

Gradle 9.0.0 raises the minimum supported Kotlin Gradle Plugin to `2.0.0`, Android Gradle Plugin to `8.4.0`, and Gradle Enterprise plugin to `3.13.1`.

### Runtime floors for DSL-authored plugins (9.0.0-upgrade)

Plugins built with Gradle 9 using the Kotlin DSL require Gradle 8.11 or later by default because they publish Kotlin 2 metadata. Target an earlier Kotlin 1.x version to support older Gradle releases. Plugins built with the Groovy DSL require Gradle 7.0 or later.

### Kotlin DSL language level and compiler (9.0.0-update-2)

Gradle embeds Kotlin 2.2.x and compiles Kotlin DSL build logic with K2 at language level 2.2. Gradle 8.x used language level 1.8 even after it started embedding the Kotlin 2 runtime.

### API nullability and non-null Kotlin type arguments

(9.0.0-update-2)

The Gradle API uses JSpecify nullability annotations. Kotlin build logic and plugins can encounter stricter compile-time checks for nullable Gradle API parameters and return values.

(gradle-9-upgrade)

Gradle's JSpecify annotations enforce non-null type arguments on APIs such as `Provider<T>` and `Property<T>`. Add an `Any` bound to generic Kotlin extensions and represent optional values with an unset `Property<String>`, which callers can read with `orNull`.

```kotlin
fun <T : Any> Provider<T>.isConfigured(): Boolean = isPresent
```

### Boxed Boolean getters in Groovy (9.0.0-upgrade)

Gradle embeds Groovy 4.0.27, which stops treating `isX()` getters returning boxed `Boolean` as bean properties. Gradle's own property handling accepts them through Gradle 9.

### Groovy 3 plugin super calls (9.0.0-upgrade)

Plugins compiled with Groovy 3 can fail to resolve `super` calls at runtime under the Groovy 4 runtime in Gradle 9.

## Project configuration and removed conventions

### Included project directories (gradle-9-upgrade)

Gradle fails during configuration if an included project's directory is missing, read-only, or points to a file. Create the directory before configuration or set `project(":child").projectDir = file("modules/child")` in settings to point to an existing writable directory.

### Removed plugin conventions (gradle-9-upgrade)

Gradle 9 removes the `Convention` API, including `Project.getConvention()` and `Task.getConvention()`. Move base plugin settings to the `base` extension, such as `base { archivesName.set("app") }`, and move settings from the WAR, EAR, and project-report conventions onto the corresponding tasks.

### Implicit lookup in parent projects (9.6.0)

Gradle now warns when a property or method lookup resolves through a parent project, including property lookups through `findProperty()`, `property()`, and `hasProperty()`. Gradle 10 removes this fallback. Migrate shared values to `gradle.properties`, move shared logic into convention plugins, or use explicit references, then enable the removal early in `settings.gradle` or `settings.gradle.kts`.

```kotlin
enableFeaturePreview("NO_IMPLICIT_LOOKUP_IN_PARENT_PROJECTS")
```

### Custom build files in GradleBuild tasks (9.0.0-upgrade)

The `GradleBuild.buildFile` property has been removed. The task now uses the standard build file layout.

### Cache cleanup configuration (9.0.0-upgrade)

`org.gradle.cache.cleanup` and `buildCache.local.removeUnusedEntriesAfterDays` have been removed. Control automatic cleanup and unused local build cache retention through Gradle User Home cache cleanup settings in an init script.

### Legacy software model reports (9.0.0-upgrade)

The `model` and `component` report tasks are added only in projects that apply a rule-based plugin.

### IDEA module test directories (9.0.0-upgrade)

Replace `testSourceDirs` and `testResourceDirs` on the IDEA plugin's `IdeaModule` with `testSources` and `testResources`.

## Kotlin DSL migration

### Kotlin DSL script labels (9.0.0-upgrade)

Replace references to the script target through `this@Build_gradle`, `this@Settings_gradle`, and `this@Init_gradle` with `project`, `settings`, and `gradle`, respectively. Rename or capture top-level declarations that those labels were used to disambiguate.

### JVM target for the Kotlin DSL plugin (gradle-9-upgrade)

`kotlinDslPluginOptions.jvmTarget` has been removed. Set a Java toolchain in the build that applies `kotlin-dsl` to select the target JVM version.

```kotlin
java {
    toolchain.languageVersion.set(JavaLanguageVersion.of(17))
}
```

### Kotlin DSL string-based object lookup (gradle-9-upgrade)

Replace the removed `"name"()` lookup for tasks and other domain objects with `named("name")`, for example `val checkTask = tasks.named("check")` in a project that applies `base`.

### Legacy Kotlin DSL configuration accessors (9.0.0-upgrade)

The eager configuration accessors retained for older plugin binaries are gone. Recompile affected plugins using provider access such as `configurations.compileClasspath.get().files`.

### Catalog libraries and bundles in plugin blocks (9.0.0-upgrade)

Referencing version catalog libraries or bundles in a Kotlin DSL `plugins { }` block now fails. Declare those dependencies in `dependencies { }`.

### Explicit Develocity plugin application (9.0.0-upgrade)

Replace the removed Kotlin settings DSL shorthand `gradle-enterprise` with an explicit plugin ID and version, for example `plugins { id("com.gradle.develocity") version "4.0.2" }`.

## Groovy DSL and plugin implementation

### Dynamic lookup in Groovy closures (9.0.0-upgrade)

A `DELEGATE_FIRST` closure now tries the delegate's dynamic methods and properties before checking the owner's declared methods. Qualify an ambiguous reference with `owner.`, `this.`, or `super.` as appropriate.

### Inherited Groovy closures and private members (9.0.0-upgrade)

A closure defined in a superclass can lose access to that class's private members when used through a subclass. Apply `@CompileStatic` to the declaring class to avoid dynamic lookup.

### Groovy-compatible configuration methods in plugins (9.0.0-upgrade)

`ConfigureUtil` and `ClosureBackedAction` have been removed. Declare a configuration method with a single `Action<T>` argument on an object created through `ObjectFactory.newInstance(...)` and Gradle generates a Groovy closure overload. For an existing closure, use `project.configure(target, closure)`.

### Bundled Groovy modules (9.0.0-upgrade)

Gradle removed `groovy-test`, `groovy-console`, and `groovy-sql` from its distribution and `localGroovy()`. Declare any modules your code uses as explicit dependencies.

### Changes to Gradle API subclassing (9.0.0-upgrade)

Gradle's `@Inject` getters are now abstract, so declare custom subclasses that inherit them abstract as well. `AndSpec.and` and `GenerateBuildDashboard.aggregate` are now final, and overriding them causes a runtime failure.

### Removed collection utilities (gradle-9-upgrade)

Replace calls to the removed `org.gradle.util.CollectionUtils` with standard collection operations in the plugin's implementation language.

### Java toolchains for plugin validation (9.0.0-upgrade)

A standalone `ValidatePlugins` task requires the toolchains plugin. Apply it with `plugins { id("jvm-toolchains") }` when a JVM plugin such as `java-library` has yet to apply it.

## Task, source-set, and process migration

### External process helpers (gradle-9-upgrade)

Gradle 9 removes `Project.exec`, `Project.javaexec`, and their counterparts in build, settings, and init scripts. Inject `ExecOperations` for process calls in task actions, or use `providers.exec` and `providers.javaexec` to expose process output as a lazy build input.

```kotlin
val gitVersion = providers.exec {
    commandLine("git", "--version")
}.standardOutput.asText
```

### Output file for WriteProperties (gradle-9-upgrade)

The `WriteProperties` task now requires `destinationFile` instead of the removed `outputFile` property.

```kotlin
tasks.register<WriteProperties>("writeAppProperties") {
    destinationFile.set(layout.buildDirectory.file("generated/app.properties"))
    property("mode", "production")
}
```

### Copy and file-tree permission APIs (gradle-9-upgrade)

Replace `fileMode` and `dirMode` assignments with `filePermissions { ... }` and `dirPermissions { ... }`. Use `FileTreeElement.getPermissions()` when reading permissions and `FileCopyDetails.permissions { ... }` to change them for an individual copy entry.

```kotlin
tasks.register<Copy>("stageScripts") {
    from("src/scripts")
    into(layout.buildDirectory.dir("staged-scripts"))
    eachFile { permissions { unix("rwxr-xr-x") } }
}
```

### Groovy and Scala source directory sets (gradle-9-upgrade)

Replace the removed `GroovySourceSet` and `ScalaSourceSet` interfaces with the source set extensions of type `GroovySourceDirectorySet` and `ScalaSourceDirectorySet`.

```java
sourceSet.getExtensions().getByType(GroovySourceDirectorySet.class)
    .setSrcDirs(java.util.Collections.singletonList("src/customGroovy"));
```

### Scala incremental analysis configurations (gradle-9-upgrade)

Gradle 9 removes the `incrementalScalaAnalysisFor` configurations created by the Scala plugins. Remove custom build logic that looks for these configurations by name.

### C++ and Swift toolchain configuration (9.0.0-upgrade)

For the C++ and Swift application and library plugins, move `toolChains { }` from `model { }` to the top level of the build script.

### Stale class files outside the build directory (9.0.0-upgrade)

Gradle stops deleting stale source-set class files outside the build directory. Builds that direct class output elsewhere must manage that cleanup.

## Deprecated reporting and JVM argument helpers

### Reporting path helper deprecation (9.1.0-update-2)

Gradle deprecates `ReportingExtension.file(String)`, the helper for resolving paths relative to the reports directory. [Gradle issue #33970](https://github.com/gradle/gradle/issues/33970)

### Forked JVM argument setter deprecation (9.1.0-update-2)

Gradle deprecates the `JavaForkOptions.setAllJvmArgs(...)` overloads that replace the full JVM argument list for a forked process. [Gradle issue #33016](https://github.com/gradle/gradle/issues/33016)
