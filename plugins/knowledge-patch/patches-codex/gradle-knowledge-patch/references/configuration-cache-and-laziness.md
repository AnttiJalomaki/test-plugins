# Configuration Cache and Lazy Configuration

## Cache adoption, modes, and supported operations

### Configuration Cache adoption prompt (9.0.0-update-2)

Gradle suggests enabling the Configuration Cache at the end of a build with no known incompatibilities when the feature has been left unset. Set this in `gradle.properties` to disable the cache explicitly and suppress the prompt.

```properties
org.gradle.configuration-cache=false
```

### Automatic Configuration Cache fallback (9.0.0-update-2)

When an invocation requires a known unsupported feature, such as source dependencies or an incompatible Eclipse or IDEA task, Gradle can run without the Configuration Cache automatically. Look in the Configuration Cache report for the reason.

### Configuration Cache problems during task execution (9.0.0-update-2)

An execution-time Configuration Cache problem aborts the task immediately and prevents Gradle from marking it up to date or caching its outputs. In warning mode, tasks marked as incompatible prevent reuse of the Configuration Cache entry.

### Read-only Configuration Cache (9.1.0)

The read-only mode reuses existing Configuration Cache entries and skips storing new entries on a miss.

```sh
./gradlew build --configuration-cache -Dorg.gradle.configuration-cache.read-only=true
```

### Separate configuration caches for offline mode (7.6.5)

Gradle stores separate configuration cache entries for online and `--offline` builds. Build logic can vary configuration by offline mode and get the corresponding cached result.

### Configuration cache support for reporting tasks (7.6.5)

The `dependencies`, `buildEnvironment`, `projects`, and `properties` tasks support `--configuration-cache`.

### Configuration cache support for Maven Publish (7.6.5)

The `maven-publish` plugin supports publication with the configuration cache enabled, for example `./gradlew publish --configuration-cache`.

### Configuration cache recovery after dependency resolution failures (7.6.5)

With the configuration cache enabled, a later build can recover from a dependency resolution failure once the underlying problem is fixed.

### Configuration Cache encryption keystore (9.1.0)

Gradle uses the JVM's default keystore type when it supports symmetric keys and falls back to `PKCS12` for known formats that support only asymmetric keys.

## Project property tracking and IDE reuse

### Project properties in cached builds (9.1.0)

Changing a `-P` property can reuse the Configuration Cache entry when its provider is read only during task execution. The Configuration Cache report lists properties read during configuration under **Build configuration inputs**.

```kotlin
tasks.register("echoMessage") {
    val message = providers.gradleProperty("message")
    doLast { println(message.orNull) }
}
```

### Direct reads of command-line project properties (9.1.0-update-2)

Gradle tracks direct configuration-time reads of `gradle.startParameter.projectProperties`. Changing a `-P` value accessed through that map can invalidate the Configuration Cache entry. [Gradle issue #34953](https://github.com/gradle/gradle/issues/34953)

### Configuration Cache tracking for `gradle.properties` (9.4.0)

A change to `gradle.properties` can reuse the Configuration Cache entry when the changed project property is unused during configuration. A task that reads its provider during execution sees the updated value.

### Configuration Cache tracking for system and environment project properties (9.6.0)

Changing a project property supplied via `-Dorg.gradle.project.<name>=<value>` or `ORG_GRADLE_PROJECT_<name>` can now reuse the Configuration Cache entry if configuration never reads that property. A task that reads its `providers.gradleProperty(...)` provider during execution gets the current value, even if the source switches between a system property and an environment variable.

### Configuration Cache reuse in IDE builds (9.7.1)

Gradle sets `idea.io.use.nio2` at the start of every build. That gives IntelliJ IDEA and Android Studio builds a consistent Configuration Cache input whether Gradle compiles Kotlin DSL scripts or reuses compiled scripts.

## Cache diagnostics and build listeners

### Configuration Cache diagnostics (9.0.0)

When diagnosing a Configuration Cache failure, check the report for unsafe concurrent access and Groovy DSL closures that capture script state.

### Configuration cache integrity checks (8.14)

Enable integrity checks when diagnosing configuration cache serialization or loading failures. They can identify the task field and codec involved and increase cache size and read/write time.

```properties
org.gradle.configuration-cache.integrity-check=true
```

### Build event listeners with the Configuration Cache (9.0.0-upgrade)

For `BuildEventsListenerRegistry.onTaskCompletion`, pass the provider returned by `BuildServiceRegistry.registerIfAbsent(...)` or `BuildServiceRegistration.getService()`. Other providers now trigger a Configuration Cache problem. Set `org.gradle.configuration-cache.unsafe.ignore.unsupported-build-events-listeners=true` to temporarily restore the behavior of discarding unsupported listeners.

## Project isolation, dependency inputs, and agents

### Isolated Projects (9.7.1)

Enable incubating Isolated Projects with `--isolated-projects` or `org.gradle.isolated-projects=true` in a Configuration Cache-compatible build. Accessing mutable state such as `project(":other").tasks` or `gradle.extensions` fails by default, and the legacy `org.gradle.unsafe.isolated-projects` property names are deprecated aliases.

```properties
org.gradle.isolated-projects=true
# Discover violations while preserving isolation guarantees.
org.gradle.isolated-projects.diagnostics=true
# For migration experiments, treat violations as warnings.
# org.gradle.isolated-projects.dangerously-ignore-problems=true
```

### Dependency graphs as Configuration Cache task inputs (9.7.1)

Use a `Property<ResolutionResult>` as a task input with the Configuration Cache. It exposes `allComponents` and `allDependencies` directly for analysis without downloading artifacts.

```kotlin
plugins { java }

abstract class ReportComponents : DefaultTask() {
    @get:Input abstract val graph: Property<ResolutionResult>

    @TaskAction
    fun report() {
        logger.lifecycle("Resolved ${graph.get().allComponents.size} components")
    }
}

tasks.register<ReportComponents>("reportComponents") {
    graph.set(configurations.runtimeClasspath.map { it.incoming.resolutionResult })
}
```

### Java agents with Configuration Cache and TestKit (9.7.1)

The Configuration Cache supports third-party agents attached at JVM startup in ordinary daemon builds and TestKit's default daemon mode. For TestKit debugging with an agent, use `-Dorg.gradle.debug=true` and attach the debugger to the daemon.

```properties
# gradle.properties of the build under test
org.gradle.jvmargs=-javaagent:/path/to/jacocoagent.jar=destfile=build/jacoco/functionalTest.exec
```

## Lazy configurations, attributes, and collections

### Lazy configuration realization with the base plugin (8.14)

Applying `base`, including through the Java or Kotlin plugins, no longer eagerly realizes configurations declared with `register` or incubating role-based factories such as `resolvable`. Put setup for a registered configuration in its configuration action so it runs when Gradle realizes that configuration.

```kotlin
val codegen by configurations.registering {
    description = "Dependencies for code generation"
}
```

### Lazy configuration inheritance (9.4.0)

Pass a configuration provider directly to `extendsFrom` to establish inheritance without immediately realizing the parent.

```kotlin
val parent = configurations.dependencyScope("parent")
configurations.resolvable("child") {
    extendsFrom(parent)
}
```

### Lazy copying between attribute containers (9.1.0)

`target.addAllLater(source)` reads attributes lazily from another `AttributeContainer`. Source values override earlier target values for matching keys, and a later assignment on the target takes precedence.

```kotlin
val color = Attribute.of("color", String::class.java)
val source = configurations.create("source").attributes
val target = configurations.create("target").attributes
source.attribute(color, "green")
target.addAllLater(source)
source.attribute(color, "purple")
check(target.getAttribute(color) == "purple")
```

### Locking a domain object collection (9.5.0)

Call `DomainObjectCollection.disallowChanges()` to prevent additions and removals. Pending elements stay lazy, and individual elements remain configurable.

```kotlin
class Entry(val name: String)

val entries = objects.domainObjectContainer(Entry::class)
entries.register("main")
entries.disallowChanges()
```

### Lazy domain object collection elements (9.7.1)

`DomainObjectCollection.getElements()` exposes the collection as a `Provider<? extends Collection<T>>`. Wiring this provider into a task input carries through producer task dependencies from providers registered with `addLater` or `addAllLater`.

## Lazy task properties and Groovy assignment

### Groovy DSL coercions for lazy properties (9.6.0)

Groovy DSL assignment resolves strings relative to the project directory for `Property<File>`, `RegularFileProperty`, and `DirectoryProperty`. A `ListProperty<T>` or `SetProperty<T>` accepts a single element as a one-element collection and also accepts a typed array.

```groovy
abstract class ScanOptions extends DefaultTask {
    @InputDirectory abstract DirectoryProperty getWorkingDir()
    @Input abstract ListProperty<String> getIncludePatterns()
    @Input abstract SetProperty<String> getExcludePatterns()
}

tasks.register('scanOptions', ScanOptions) {
    workingDir = '.'
    includePatterns = ['Foo', 'Bar'] as String[]
    excludePatterns = 'Baz'
}
```

### Lazy file and directory properties on built-in tasks (9.7.1)

Incubating properties such as `Javadoc.destinationDirectory`, `War.webXmlFile`, and `CreateStartScripts.outputDirectory` accept providers. They share values with their eager counterparts. [Lazy file property variants](https://docs.gradle.org/9.7.1/userguide/working_with_files.html#sec:lazy_file_property_variants)

```kotlin
tasks.named<Javadoc>("javadoc") {
    destinationDirectory.set(layout.buildDirectory.dir("docs/javadoc"))
}
```

## Build Cache behavior and service implementations

### Build Cache default for Kotlin DSL accessors (9.7.0)

Gradle now regenerates Kotlin DSL accessors locally by default, including in builds that use a remote Build Cache.

### Streaming entries to custom build caches (9.7.1)

In a custom `BuildCacheService`, use `BuildCacheEntryWriter.getInputStream()` to supply cache entry content to clients that consume a stream. The existing `writeTo(OutputStream)` pushes content to a destination stream.
