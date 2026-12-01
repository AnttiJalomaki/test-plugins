# Runtime, Build, Dependencies, and Migration

## Runtime and dependency compatibility

### Framework integration baselines

**4.0.0-framework-7:** Spring Framework 7 retains JDK 17 and moves to Jakarta EE 11. Align integrations with Servlet 6.1 and WebSocket 2.2 (Tomcat 11 or Jetty 12.1), JPA 3.2, Bean Validation 3.1, Netty 4.2, Kotlin 2.2, JUnit 6, and GraalVM 25 as applicable. Framework-specific Undertow WebSocket and WebFlux HTTP adapters were removed.

### Java 27 support

**2026-10-spring-projects-spring-boot-release-notes:** Spring Boot 4.0.9 and 4.1.2 support Java 27 and expose `JavaVersion.TWENTY_SEVEN` for Java-version checks.

### Managed dependency versions in 4.2.0

**2026-11-spring-projects-spring-boot-release-notes:** Spring Boot 4.2.0 manages Spring Framework 7.1.0, Spring Security 7.2.0, Spring Data BOM 2026.1.0, Spring Batch 6.1.0, Reactor BOM 2026.0.0, Micrometer 1.18.0, and Micrometer Tracing 1.8.0. [Dependency upgrades](https://github.com/spring-projects/spring-boot/releases/tag/v4.2.0)

### Library compatibility

**3.4.0-framework-6.2:** The FreeMarker and HtmlUnit integrations require FreeMarker 2.3.33 or later and HtmlUnit 4.2 or later. Native images require Hibernate 6.5 or later when using Hibernate, and the Protobuf codecs and converters support Protobuf 4.x.

### jOOQ Java requirement

**4.1.0:** The upgrade notes identify jOOQ 3.20 as the supported baseline and require Java 21 or later for it. The dependency list reports 3.21.5, so check the Java requirement of the jOOQ artifact your build resolves.

### Gradle minimum versions

**3.4.0:** The Boot Gradle plugin requires Gradle 7.6.4 or newer in the 7.x series, or 8.4 or newer in the 8.x series.

### Fabric8 Kubernetes client upgrade

**spring-cloud-2025.0.0:** Spring Cloud Kubernetes 3.3.0 moves from Fabric8 6.13.x to 7.3.1 for compatibility with Jackson 2.19.x in Spring Boot 3.5.0. Align any directly declared Fabric8 client dependencies with the new version when upgrading.

## Removed and deprecated integration APIs

### 4.0 deprecation removals

**4.1.0:** Check for APIs and properties deprecated in Boot 4.0 before upgrading, since 4.1 removes them. Change layered jar extraction from the removed `layertools` jar mode to `tools`.

### New deprecations

**4.1.0:** Migrate embedded Derby applications to H2 or HSQLDB as Derby support and the `DatabaseDriver.DERBY` and `EmbeddedDatabaseConnection.DERBY` constants are deprecated. Dynatrace V1 configuration is deprecated in favor of V2, and DevTools LiveReload is deprecated.

### Auto-configuration member visibility

**4.0.0:** Update custom integrations that call nonconstant public members of auto-configuration classes, which have been removed. Previously public members of configurations imported by auto-configuration classes are now package-private.

### EnvironmentPostProcessor package move

**4.0.0:** Update imports and `META-INF/spring.factories` registration keys to `org.springframework.boot.EnvironmentPostProcessor`. The old `org.springframework.boot.env.EnvironmentPostProcessor` interface is deprecated.

### Commons Logging dependency

**4.0.0-framework-7:** `spring-jcl` was removed in favor of Apache Commons Logging 1.3.0. Update explicit dependencies if you declared the old module. Existing Commons Logging API calls still work.

### HtmlUnit dependency migration

**3.4.0:** Use `org.htmlunit:htmlunit` and update `com.gargoylesoftware.htmlunit` imports to `org.htmlunit`. For the Selenium integration, change the artifact from `org.seleniumhq.selenium:htmlunit-driver` to `org.seleniumhq.selenium:htmlunit3-driver`.

### WebJars asset locator

**3.4.0:** For version-independent asset resolution, replace `org.webjars:webjars-locator-core` with the managed `org.webjars:webjars-locator-lite` dependency. Support for the older locator is deprecated.

## Native images and reflection

### Netty reachability metadata

**3.4.0:** For native images using Netty on Boot 3.4.0, set the GraalVM reachability metadata repository version to `0.3.14` under `configuration > metadataRepository > version` in Maven's `native-maven-plugin` or under `graalvmNative > metadataRepository > version` in Gradle. Boot 3.4.1 and later handle this without the override.

### Native reflection hints

**3.4.0-framework-6.2:** Use `@RegisterReflection` to register reflection hints for arbitrary types in native images. Use `@ReflectionScan` to discover reflection hints on classes outside the set of Spring beans.

### Native-image runtime hints

**4.0.0-framework-7:** Resource hints now use globs. Use `/files/**/*.ext` to include nested directories, and remove resource excludes, which are no longer supported. For reflection introspection, `hints.reflection().registerType(MyType.class)` covers methods, constructors, and fields. For reflective field access, replace `PUBLIC_FIELDS` and `DECLARED_FIELDS` with `INVOKE_PUBLIC_FIELDS` and `INVOKE_DECLARED_FIELDS`.

## Buildpack images and registry access

### OCI builders, platforms, and credentials

**3.4.0:** Maven's `spring-boot:build-image` and Gradle's `bootBuildImage` use `paketobuildpacks/builder-jammy-java-tiny` by default for JVM apps, so select `paketobuildpacks/builder-jammy-base` if you need a shell or the previous set of system libraries. Both plugins accept `imagePlatform` to select the platform of builder, run, and buildpack images and `trustBuilder` to control how the buildpack lifecycle is invoked.

**3.5.0:** The default builder is `paketobuildpacks/builder-noble-java-tiny`. Set the run image to `paketobuildpacks/ubuntu-noble-run-base` if you need a shell, and use Docker’s `config.json` or credential helpers to supply registry authentication to the Maven or Gradle plugin.

### Gradle image build environment variables

**4.1.0:** Pass `--environment` to `bootBuildImage` once per variable. Command-line values override matching values from the build script.

## Packaging, layers, and build metadata

### Milestones and release candidates on Maven Central

**4.0.0:** Starting with 4.0.0-M1, Maven Central carries Spring Boot milestones and release candidates. Use your regular Maven Central repository configuration to resolve them.

### Development-tool dependency packaging

**4.0.0:** Add this entry to a development-only dependency's `META-INF/MANIFEST.MF` so Boot excludes the dependency from the application's executable jar.

```text
Spring-Boot-Jar-Type: development-tool
```

### Gradle build-info output

**4.1.0:** Gradle’s `BuildInfo` task now writes `META-INF/build-info.properties` relative to its destination directory. Set `filename` to `build-info.properties` to restore the previous task-relative path, and account for `bootBuildInfo`’s destination now being a main resource source directory when using Boot’s `buildInfo` DSL.

### Maven layer configuration from dependencies

**4.1.0:** Place a custom layer descriptor at `META-INF/spring/layers/<name>.xml` and add the artifact containing it as a dependency of the Spring Boot Maven plugin to reuse it when repackaging. [Layer configuration](https://docs.spring.io/spring-boot/4.1/maven-plugin/packaging.html#packaging.layers.configuration)

### Gradle custom layer exclusions

**2026-11-spring-projects-spring-boot-release-notes:** In 4.0.10 and 4.1.3, exclusions in the Gradle plugin's custom layer configuration remove matching content from the layer. [Gradle layering fix](https://github.com/spring-projects/spring-boot/pull/52530)

### SBOM metadata in Maven WARs

**2026-10-spring-projects-spring-boot-release-notes:** WARs packaged by the Spring Boot Maven plugin now include the SBOM-related manifest attributes.
