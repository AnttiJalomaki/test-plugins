# Dependencies, Publishing, and Distributions

## Dependency creation and resolution

### Partially stable strongly typed dependency blocks (8.13.0)

The `org.gradle.api.artifacts.dsl.Dependencies` API for defining custom, strongly typed `dependencies` blocks is partially stable. Version catalog dependency support remains subject to change.

### Stable dependency factory (9.1.0)

`Project.getDependencyFactory()` is now stable for build logic that creates dependencies.

### Stable project dependency overloads (9.7.1)

`DependencyHandler.project()` and `project(String)`, and `DependencyFactory.createProjectDependency()` and `createProjectDependency(String)`, are now stable.

### Detached configurations and resolution roots (9.0.0-update-2)

A configuration created with `configurations.detachedConfiguration(...)` can resolve a dependency on its own project. Code inspecting `ResolutionResult` should handle `RootComponentIdentifier` at the root of detached and `buildscript` configurations and `ProjectComponentIdentifier` at the root of ordinary project configurations.

### Resolved artifact attributes and capabilities (9.7.1)

Use `ResolvedArtifactResult.getAttributes()` and `getCapabilities()` to read artifact metadata directly. Gradle plans to deprecate `ResolvedArtifactResult.getVariant()` in a future release.

### Gradle 10 dependency ordering preview (9.7.1)

Enable `ENHANCED_GRAPH_ORDERING` in settings to preview Gradle 10 artifact ordering, which ignores dependency constraints when traversing the resolved graph. `DEFAULT` visits dependencies breadth-first, `CONSUMER_FIRST` puts consumers before dependencies, and `DEPENDENCY_FIRST` reverses that order.

```kotlin
enableFeaturePreview("ENHANCED_GRAPH_ORDERING")
```

## Variant and transform diagnostics

### Artifact transform report (8.13.0)

Run `./gradlew :app:artifactTransforms` to list the transforms registered in `:app`. The report shows the action type, cacheability, and input and output attributes used to diagnose ambiguous transform selection.

### Attribute disambiguation precedence (7.6.5)

Run `./gradlew resolvableConfigurations` when diagnosing dependency variant selection. In the `Disambiguation Rules` section, the number beside an attribute is its disambiguation precedence.

### Secondary variant descriptions (9.0.0-upgrade)

`ConfigurationVariant.getDescription()` now returns `Property<String>` in place of `Optional<String>`. Set it with `variant.description.set("Compiled classes")` in Kotlin DSL to display the description in `outgoingVariants`.

## Resolution compatibility fixes

### Transitive dependency exclusions across paths (8.14)

Gradle 8.14.3 fixes a resolution bug that could drop a transitive dependency even when a path to it still allowed it.

### Dependency exclusions for included builds (8.14)

Gradle 8.14.5 fixes dependency exclusions involving dependencies from included builds.

### Dependency rule target types (9.3.1)

`DependencyResolveDetails.useTarget(...)` accepts `ExternalDependency` and `DependencyConstraint` instances again in dependency resolution rules. [Gradle issue #36359](https://github.com/gradle/gradle/issues/36359)

### Cross-project dependency manipulation (9.3.1)

Gradle 9.3.1 fixes the 9.3.0 regression in build logic that manipulates dependencies across projects. [Gradle issue #36428](https://github.com/gradle/gradle/issues/36428)

### Kotlin Gradle plugin variant resolution (9.4.1)

Gradle 9.4.1 fixes the 9.4.0 dependency resolution failure for builds requesting the `org.jetbrains.kotlin:kotlin-gradle-plugin-api-gradle813` capability. [Gradle issue #36961](https://github.com/gradle/gradle/issues/36961)

## Repositories, cache permissions, and source access

### Maven mirror settings reuse (2026-09-gradle-gradle-release-notes)

Gradle can reuse Maven mirror settings, so Maven and Gradle builds can share repository mirror configuration.

### Repository disabling on connection failures (8.14)

Gradle 8.14.4 fixes repository disabling when a repository fails to answer or its hostname cannot be resolved.

### Dependency-cache artifact permissions (9.6.1)

Gradle 9.6.1 restores `0644` permissions for dependency-cache artifacts, allowing other users with access to the cache directory to read them. Gradle 9.6.0 wrote those artifacts with `0600` permissions. [Gradle issue #38284](https://github.com/gradle/gradle/issues/38284)

### Git SSH agent authentication (9.0.0-upgrade)

Gradle's JGit-based SSH operations can now authenticate through an SSH agent.

## Publication configuration

### Metadata changes after publication creation (9.0.0-upgrade)

Modifying Gradle Module Metadata after eagerly populating a publication from the same component now fails. Configure the component before creating the publication.

### Lazy publication variants (9.2.0)

`AdhocComponentWithVariants.addVariantsFromConfiguration` and `withVariantsFromConfiguration` now accept `Provider<ConsumableConfiguration>`. Pass the provider returned by `configurations.consumable` directly so the configuration stays unrealized until publishing needs it.

```kotlin
plugins {
    base
    `maven-publish`
}

group = "org.example"
version = "1.0"

val variantJar = tasks.register<Jar>("variantJar")
val publishedVariant = configurations.consumable("publishedVariant") {
    outgoing.artifact(variantJar)
    attributes {
        attribute(Category.CATEGORY_ATTRIBUTE, objects.named<Category>("example"))
    }
}

publishing {
    val component = softwareComponentFactory.adhoc("example")
    component.addVariantsFromConfiguration(publishedVariant) {}
    publications {
        create<MavenPublication>("example") {
            from(component)
        }
    }
}
```

### Distribution repository in a Maven POM (9.1.0)

Set `pom.distributionManagement.repository` on a `MavenPublication` to include the distribution repository in its generated POM.

```kotlin
plugins { `maven-publish` }

publishing {
    publications {
        create<MavenPublication>("release") {
            pom {
                distributionManagement {
                    repository {
                        id = "releases"
                        url = "https://repo.example.com/releases"
                    }
                }
            }
        }
    }
}
```

### Plugin Publish 2.0.0 compatibility (9.1.0)

`com.gradle.plugin-publish` 2.0.0 requires Gradle 7.4 or later and moves its configuration properties to the Provider API. It supports the Configuration Cache, with Gradle 8.1.1 or later required for signed publications.

## Artifact assembly and distribution packaging

### Explicit assembly of custom artifacts (9.0.0-update-2)

Custom output artifacts that previously relied on implicit attachment to `assemble` now need explicit task wiring. For example, wire an existing `packageDocs` task into `assemble` as follows.

```kotlin
tasks.named("assemble") {
    dependsOn("packageDocs")
}
```

### Custom artifacts in the archives configuration (9.0.0-upgrade)

The `archives` configuration stops collecting artifacts from other configurations based on their visibility. For a registered archive task named `specialJar`, add its artifact with `configurations.named("archives") { outgoing.artifact(specialJar) }`.

### Multiple packaging plugins (9.0.0-upgrade)

When `ear`, `war`, and `java` are applied to the same project, `assemble` builds all three artifacts and the `archives` configuration contains all three.

### Custom distributions without a default `main` (8.13.0)

Apply `distribution-base` to get packaging and installation tasks for the distributions you declare. The plugin registers no default `main` distribution.

```kotlin
plugins {
    id("distribution-base")
}

distributions {
    create("cli") {
        contents {
            from("src/cli")
        }
    }
}
```

### Jakarta EE 11 deployment descriptor (9.1.0)

In an `ear` project, use `tasks.ear { deploymentDescriptor { version = "11" } }` to generate a Jakarta EE 11 `application.xml`.

## Archive reproducibility and permissions

### Reproducible archive defaults (9.0.0-update-2)

Archive tasks now use deterministic entry order and fixed timestamps and permissions. If packaged scripts need an executable bit, set their permissions explicitly.

```kotlin
tasks.register<Zip>("packageScripts") {
    archiveFileName = "scripts.zip"
    destinationDirectory = layout.buildDirectory.dir("distributions")
    from("src/scripts") {
        filePermissions { unix("rwxr-xr-x") }
    }
}
```

### Preserving source permissions and API stability

(9.0.0-upgrade)

Call `useFileSystemPermissions()` in an archive task to preserve source permissions, or set `org.gradle.archives.use-file-system-permissions=true` in `gradle.properties` to apply this to all archive tasks.

(9.3.0)

`AbstractArchiveTask.useFileSystemPermissions()` is now stable and covered by Gradle's backward compatibility policy.

### Custom reproducible archive timestamps (9.7.1)

Set `reproducibleFileTimestamp` on archive tasks to apply the same timestamp, in epoch milliseconds, to every entry. Convert `SOURCE_DATE_EPOCH` from seconds when using it as the source.

```kotlin
tasks.withType<AbstractArchiveTask>().configureEach {
    reproducibleFileTimestamp.set(providers.environmentVariable("SOURCE_DATE_EPOCH").map {
        java.time.Instant.ofEpochSecond(it.toLong()).toEpochMilli()
    })
}
```

## Signing and dependency verification

### OpenPGP signature versions (9.0.0-upgrade)

The `signing` plugin produces OpenPGP signatures matching the key version and supports version 6 keys.

### Full GPG fingerprints for dependency verification (7.6.5)

Starting with Gradle 7.6.1, configure trusted GPG keys for dependency verification with their full fingerprints.

### Missing dependency verification keys (9.2.0)

When `<key-servers enabled="false"/>` is set in `gradle/verification-metadata.xml` and verification fails because keys are missing, Gradle adds `--export-keys` to the suggested command.

### Provenance for trusted PGP keys (9.7.1)

Add informational `origin` and `reason` attributes to `<trusted-key>` and `<pgp>` in `gradle/verification-metadata.xml`. Gradle preserves these attributes when rewriting the file and writes it using `dependency-verification-1.4.xsd`.

```xml
<trusted-keys>
    <trusted-key id="8756c4f765c9ac3cb6b85d62379ce192d401ab61"
                 group="com.github.javaparser" origin="https://keyserver.ubuntu.com"
                 reason="Verified against the maintainer's website"/>
</trusted-keys>
```

### Signing-key rotation diagnostics (9.7.1)

When dependency verification cannot find an artifact's signing key on a key server, the console and HTML report count other trusted keys separately for the artifact's module and group. Those counts can help identify a possible key rotation.
