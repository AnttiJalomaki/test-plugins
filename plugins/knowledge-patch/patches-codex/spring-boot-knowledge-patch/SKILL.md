---
name: spring-boot-knowledge-patch
description: Spring Boot
version: "4.2.0"
license: MIT
metadata:
  author: Nevaberry
---


# Spring Boot Knowledge Patch

Load this skill when upgrading or configuring Spring Boot applications, diagnosing
changed defaults, or adapting integrations with Spring Framework, Spring Data,
Spring Security, Spring Cloud, and Spring AI.

Use the quick references below for common migration and configuration decisions.
Read the relevant topic file for complete guidance, version attribution, and examples.

## Reference index

| Reference | Topics |
| --- | --- |
| [Configuration and container](references/configuration-and-container.md) | Binding, imports, bean conditions, injection, expressions, tasks, metadata, Compose, service connections |
| [Data and messaging](references/data-and-messaging.md) | Repositories, JPA, JDBC, Batch, MongoDB, Cassandra, Redis, Pulsar, JMS, RabbitMQ |
| [Observability and operations](references/observability-and-operations.md) | Endpoint access, health, certificates, tracing, OpenTelemetry, metrics, logging |
| [Runtime, build, and migration](references/runtime-build-and-migration.md) | Dependencies, removed APIs, native hints, image builds, packaging, layers, build metadata |
| [Security](references/security.md) | Authorization, MFA, CSRF, OAuth 2, JWT, SAML, TLS, mail |
| [Spring AI](references/spring-ai.md) | Dependencies, ingestion, memory, evaluation, telemetry, MCP |
| [Testing](references/testing.md) | Container properties, database replacement, HTTP tests, context lifecycle, bean overrides, native tests, AOT |
| [Web and HTTP clients](references/web-and-http-clients.md) | Routing, rendering, sessions, servers, HTTP clients, JSON, GraphQL, Gateway, gRPC |

## Breaking changes and deprecations

### Removed APIs and integration changes

Boot 4.1 removes APIs and properties deprecated in Boot 4.0. Change layered jar
extraction from the removed `layertools` jar mode to `tools`.
Boot 4.2.0 deprecates its Apache Pulsar integration.

Framework 7 drops support for legacy lifecycle and resource annotations from
`javax.annotation` and injection annotations from `javax.inject`; use the
`jakarta.annotation` and `jakarta.inject` equivalents. Its Framework-specific
Undertow WebSocket and WebFlux HTTP adapters were removed.

Framework 7 removes `HttpComponentsClientHttpRequestFactory#setConnectTimeout`
overloads and its OkHttp3 integration. Review explicit connection timeouts and
request factories. Update callers that pass `HttpHeaders` as a `MultiValueMap`
or use removed map operations; `asMultiValueMap()` is a deprecated migration bridge.

### Bean conditions and injection

With Boot 3.4, supplying `annotation` on a `@Bean` method's `@ConditionalOnBean`
or `@ConditionalOnMissingBean` suppresses return-type inference. Supply the type
through `value` alongside `annotation` to preserve the previous criteria.

Boot 3.5 matches the generic signature when those conditions infer a bean type.
For `Converter<String, Integer>`, use `@ConditionalOnMissingBean(Converter.class)`
to check for any `Converter` as before. Declare an additional bean with
`@Bean(defaultCandidate = false)` to let an auto-configured bean of that type coexist.

Framework 6.2 rejects `void` bean methods, combined `@Bean` and `@Autowired`
methods, and a `REGISTER_BEAN` condition on a configuration with `@ComponentScan`.
Put bean dependencies in method parameters and move the late condition to the
bean definitions it should govern.

### JSON and security API migration

Framework 7 prefers Jackson 3 and falls back to deprecated Jackson 2 support.
Use `tools.jackson` for mapper types while retaining Jackson annotations under
`com.fasterxml.jackson.annotation`. Replace `Jackson2ObjectMapperBuilder` with
the mapper's builder, such as `JsonMapper.builder()` or `CBORMapper.builder()`.

Implement `AuthorizationManager.authorize` in place of `check`. Use
`PathPatternRequestMatcher` instead of the removed `MvcRequestMatcher` and
`AntPathRequestMatcher`. Upgrade SAML integrations to OpenSAML 5 and use
`AssertingPartyMetadata` in place of APIs based on `AssertingPartyDetails`.

### Build and dependency migrations

For Boot 4.1 Maven test AOT processing, use `-Dmaven.test.skip=true` to skip it;
`-DskipTests` alone leaves it enabled. The `nativeTest` profile runs native tests
only in modules declaring both the Spring Boot and GraalVM Native Build Tools
Maven plugins.

Use `org.htmlunit:htmlunit`, change `com.gargoylesoftware.htmlunit` imports to
`org.htmlunit`, and migrate Selenium integration to
`org.seleniumhq.selenium:htmlunit3-driver`. For version-independent WebJars asset
resolution, replace `org.webjars:webjars-locator-core` with
`org.webjars:webjars-locator-lite`.

## Configuration and application execution

### Validation and empty values

For a `@Validated` configuration properties class, add `@Valid` to each nested
field that should be validated: Boot 3.4 validates the bound object from the root.
Use `true` or `false` for boolean flags such as `.enabled`.

Boot 3.4 ignores YAML empty maps such as `feature: {}`. In Boot 4.1 they survive
in the resulting `PropertySource`; constructor binding supports defaults for
explicitly empty properties. Absent `Optional` constructor parameters in
`@ConfigurationProperties` bind to `Optional.empty()`.

### Task executors and decorators

Change named references from `taskExecutor` to `applicationTaskExecutor`.
Set `spring.task.execution.mode=force` to retain Boot's executor with a custom
`Executor` bean and use it for integrations including `@Async`; an
`AsyncConfigurer` can still select the async executor.

Boot 4.0 composes multiple `TaskDecorator` beans into a `CompositeTaskDecorator`
for auto-configured executors and schedulers. Use `@Order` or `Ordered` to control
their order. Boot 4.1 supports observation context propagation across the executor
boundary for `@Async` methods.

### JPA bootstrap and Redis database selection

In Boot 4.1, `spring.data.jpa.repositories.bootstrap-mode=deferred` requires a
suitable `AsyncTaskExecutor` for the auto-configured entity manager factory;
startup fails without one. In `lazy` mode the factory's bootstrap executor is
unset by default. Use `spring.jpa.bootstrap` to configure background initialization.

When `spring.data.redis.url` is set, include the database index in that URL, such
as `redis://localhost:6379/2`. Boot ignores `spring.data.redis.database` in this
case and selects database 0 when the URL has no index.

## HTTP clients and web services

### Request execution and transport defaults

Framework 6.2 sends a `RestClient.retrieve()` request only when a terminal
operation runs on the returned `ResponseSpec`. To send and discard the body:

```java
restClient.get().uri("/spring").retrieve().toBodilessEntity();
```

If Apache HttpClient's HTTP/1.1 upgrade behavior causes failures through Envoy or
Istio, use the request factory builder bean in the web reference to disable
protocol upgrades for Boot's REST client auto-configuration.

Boot 3.5's configured `WebClient` follows redirects by default. Boot 4.1's Reactor
client builders configure `proxyWithSystemProperties()`; use
`withHttpClientDefaults` to replace the defaults or `withoutHttpClientDefaults`
to clear them. Set `spring.http.clients.cookie-handling` for auto-configured clients or use
`RestTemplateBuilder` and `HttpClientSettings` for individual clients.

### API versioning, interfaces, and gRPC

Configure API versioning under `spring.mvc.apiversion.*` or
`spring.webflux.apiversion.*`. Customize it with `ApiVersionResolver`,
`ApiVersionParser`, or `ApiVersionDeprecationHandler` beans. HTTP service groups
use `@ImportHttpServices` and can customize clients with
`RestClientHttpServiceGroupConfigurer`.

Boot supports writing and testing gRPC clients and servers with standalone Netty
servers or Servlet integration over HTTP/2. In Boot 4.1.2, user customizations
take precedence over conflicting Boot gRPC client properties.

## Operations and observability

### Endpoint access

Use `management.endpoints.access.default` and `management.endpoint.<id>.access`
with `none`, `read-only`, or `unrestricted`. The global
`management.endpoints.access.max-permitted=read-only` caps even explicitly
unrestricted endpoints. Boot 3.5's heapdump endpoint defaults to `none`; enabling
it over HTTP requires both exposure and access:

```properties
management.endpoints.web.exposure.include=heapdump
management.endpoint.heapdump.access=unrestricted
```

### Tracing, export, and SDK controls

Replace `management.tracing.enabled` with `management.tracing.export.enabled`
and `@ConditionalOnEnabledTracing` with `@ConditionalOnEnabledTracingExport`.
Set `management.otlp.tracing.transport=grpc` for gRPC span export; HTTP is the
default. `management.otlp.tracing.export.enabled=false` disables only the OTLP
trace exporter independently of other exporters.

Set `management.opentelemetry.enabled=false` to use no-op SDK providers while
keeping propagation. OTLP log, metric, and trace exporters support SSL bundles.
Use `management.otlp.metrics.export.compression-mode=gzip` for metric compression.

### Certificates and TLS

Use `management.health.ssl.certificate-validity-warning-threshold` for the
certificate warning window. In Boot 4.0, upcoming expirations appear in
`details.expiringChains`; otherwise-valid certificates in the window show `VALID`
in SSL info and health, replacing `WILL_EXPIRE_SOON`.

Boot 4.0.7 enables SSL hostname verification in mail auto-configuration. Use a
mail server hostname matching its certificate. Configure an `InetAddressFilter`
to block disallowed IP addresses in blocking and reactive HTTP clients.

## Testing and development services

Container bean methods no longer accept `DynamicPropertyRegistry` injection by
default. Declare a separate `@Bean` returning `DynamicPropertyRegistrar`, injecting
the container there so it starts before its properties are used. The temporary
`spring.testcontainers.dynamic-property-registry-injection` settings `warn` and
`allow` permit registry injection with a warning or silently, respectively.

`@AutoConfigureTestDatabase` detects container-backed databases and can keep them
without `replace = Replace.NONE`. Use `replace = Replace.AUTO_CONFIGURED` to
explicitly replace auto-configured data sources. Add `@AutoConfigureWebServer`
when a test needs the embedded web server factory bean.

Cached test application contexts can pause and restart. Framework 7.0.0 pauses
immediately; 7.0.3 defaults to pausing when the next cache lookup selects a different
context. In 7.0.3 and later, `spring.test.context.cache.pause=always` selects
immediate pausing and `never` disables it; this is a JVM property.

## Data access and AI integration

Use Spring Data's `Vector` in modules that support vector mapping and
`Vector.of(embedding)` to keep the domain type consistent across stores.
MongoDB supports `VectorIndex` and `VectorSearchOperation`; Cassandra supports
`@VectorType`, `@SaiIndexed`, and approximate-nearest-neighbor `VectorSort.ann`.

For Spring AI, `MessageWindowChatMemory` delegates persistence to a
`ChatMemoryRepository`; JDBC, Cassandra, and Neo4j implementations are available.
Use `VectorStoreChatMemoryAdvisor` for semantically similar past messages,
`RelevancyEvaluator` for response relevance, and `FactCheckingEvaluator` to check
whether a supplied document supports a claim.
