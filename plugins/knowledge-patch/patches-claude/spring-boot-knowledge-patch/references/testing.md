# Testing

## Container properties and test databases

### Dynamic properties from container beans

(3.4.0) Injecting `DynamicPropertyRegistry` into a container `@Bean` method now fails by default. Declare a separate `@Bean` returning a `DynamicPropertyRegistrar` and inject the container into that method so it starts before its properties are used. For a temporary migration, set `spring.testcontainers.dynamic-property-registry-injection=warn` to allow registry injection with a warning or use `allow` to enable it silently.

### Container-backed test databases

(3.4.0) `@AutoConfigureTestDatabase` now detects container-backed databases and can keep them without `replace = Replace.NONE`. Set `replace = Replace.AUTO_CONFIGURED` to explicitly replace auto-configured data sources.

## HTTP and embedded server tests

### Boot-configured RestTestClient

(4.0.0) In mock servlet tests using `@AutoConfigureMockMvc`, an injected `RestTestClient` exercises the underlying `MockMvc` instance. When `@SpringBootTest` runs on a defined or random port, Boot's injected client targets the running server.

### Embedded web servers in tests

(4.1.0) Add `@AutoConfigureWebServer` when a test needs the embedded web server factory bean.

### HtmlUnit dependency migration

(3.4.0) Use `org.htmlunit:htmlunit` and update `com.gargoylesoftware.htmlunit` imports to `org.htmlunit`. For the Selenium integration, change the artifact from `org.seleniumhq.selenium:htmlunit-driver` to `org.seleniumhq.selenium:htmlunit3-driver`.

### HtmlUnit client class replacements

(4.0.0) Use `UriBuilderFactoryWebClient` in place of `LocalHostWebClient` and `UriBuilderFactoryWebConnectionHtmlUnitDriver` in place of `LocalHostWebConnectionHtmlUnitDriver`.

## Test contexts and bean overrides

### SpringExtension context scope

(4.0.0-framework-7) JUnit Jupiter's `SpringExtension` now uses a method-scoped `ExtensionContext`, so constructor, field, and method injection in `@Nested` tests can use the same application context. If a custom `TestExecutionListener.prepareTestInstance` needs the current test class, use `testContext.getTestInstance().getClass()`. To recover class-scoped behavior for a hierarchy, put `@SpringExtensionConfig(useTestClassScopedExtensionContext = true)` on its top-level test class.

### Test context pausing

(4.0.0-framework-7) Cached test application contexts can pause when idle and restart on reuse. In 7.0.0 they pause immediately. Starting in 7.0.3, the default is to pause only when the next cache lookup selects a different context. In 7.0.3 and later, set the JVM property `spring.test.context.cache.pause` to `always` for immediate pausing or `never` to disable it.

### Scoped test bean overrides

(4.0.0-framework-7) `@MockitoBean`, `@MockitoSpyBean`, and `@TestBean` can now target non-singleton beans, including prototypes and beans with custom scopes.

## Native tests, AOT, and Spock

### Maven native tests

(3.5.0) The `nativeTest` profile now runs native tests only in modules that declare both the Spring Boot and GraalVM Native Build Tools Maven plugins.

### Maven test AOT processing

(4.1.0) Use `-Dmaven.test.skip=true` to skip the Spring Boot Maven plugin’s test AOT processing. Passing `-DskipTests` alone leaves test AOT processing enabled.

### Spock support

(4.1.0) Boot restores Spock support with the Groovy 5-compatible Spock 2.4 release.
