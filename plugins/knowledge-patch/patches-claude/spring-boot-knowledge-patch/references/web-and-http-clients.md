# Web Applications and HTTP Clients

## Routing, URI parsing, and API versions

### HTTP path matching

(4.0.0-framework-7) Remove uses of `suffixPatternMatch`, `registeredSuffixPatternMatch`, `trailingSlashMatch`, `matchOptionalTrailingSeparator`, `favorPathExtension`, and `ignoreUnknownPathExtensions`. MVC deprecates `PathMatcher` and `HandlerMappingIntrospector`. With parsed `PathPattern` mappings, `/**/pages/index.html` can now match multiple leading segments.

### Trailing slash handling

(3.4.0-framework-6.2) Use the Servlet or reactive `UrlHandlerFilter` to redirect paths such as `/blog/post/` to `/blog/post` or to rewrite the request path before routing.

### URI parser selection

(3.4.0-framework-6.2) `UriComponentsBuilder` defaults to strict RFC 3986 parsing. Use the WHATWG parser when accepting browser-style URL input that the application will return to a browser.

```java
UriComponents uri = UriComponentsBuilder
        .fromUriString(input, UriComponentsBuilder.ParserType.WHAT_WG).build();
```

### API versioning in routes, clients, and tests

(4.0.0) Configure API versioning under `spring.mvc.apiversion.*` for MVC or `spring.webflux.apiversion.*` for WebFlux. Supply `ApiVersionResolver`, `ApiVersionParser`, or `ApiVersionDeprecationHandler` beans to customize those parts of the strategy.

(4.0.0-framework-7) Version requests in annotated controller mappings or functional routes. `RestClient`, `WebClient`, and HTTP interface clients can set versions on outgoing requests, and MockMvc and `WebTestClient` support versioned tests. [MVC API versioning](https://docs.spring.io/spring-framework/reference/web/webmvc-versioning.html)

## Request binding and response rendering

### Constructor binding for collections

(3.4.0-framework-6.2) Request data can now bind directly to `List`, `Map`, and array constructor arguments on model attributes, including indexed fields such as `tags[0]` for a list argument named `tags`.

### Request header binding

(3.4.0-framework-6.2) Request headers can now supply values when Spring binds a controller's `@ModelAttribute` argument.

### HTML fragment responses

(3.4.0-framework-6.2) Spring MVC and WebFlux controllers can render multiple views in one response or stream rendered views for incremental page updates.

### Content type for empty WebFlux responses

(3.4.0-framework-6.2) WebFlux no longer generates a `Content-Type` header for endpoints that return an empty body, such as `Mono.empty()`.

### Web response settings

(4.1.0) Use `server.compression.additional-mime-types` to extend the response types eligible for compression. Configure application-wide WebFlux HTML escaping with `spring.webflux.default-html-escape`.

### Empty CORS configuration

(4.0.0-framework-7) An empty CORS configuration no longer causes Spring to reject preflight requests.

### Partitioned cookies on reactive servers

(3.4.0-framework-6.2) Reactive servers support the `Partitioned` cookie attribute for cross-site cookies. This support excludes Undertow.

### Reactive session cookie default

(2026-10-spring-projects-spring-boot-release-notes) Boot now adds a `SameSite` attribute to reactive session cookies when `server.reactive.session.cookie.same-site` is unset. Set the property explicitly if the application requires a particular policy.

## Servlets, resources, and embedded servers

### Servlet and filter registration

(3.5.0) Use `@ServletRegistration` or `@FilterRegistration` on a bean method to register a servlet or filter with explicit mapping options. An empty dispatcher-type set on a `FilterRegistrationBean` now has the same effect as passing `null`.

```java
@Bean
@FilterRegistration(name = "my-filter", urlPatterns = "/test/*", order = 0)
MyFilter myFilter() {
    return new MyFilter();
}
```

### Static resource locations

(3.4.0-framework-6.2) Spring now appends trailing slashes to static resource locations configured as strings. Supply the trailing slash yourself when passing a directory as a `Resource`.

### WebJars asset locator

(3.4.0) For version-independent asset resolution, replace `org.webjars:webjars-locator-core` with the managed `org.webjars:webjars-locator-lite` dependency. Support for the older locator is deprecated.

### STOMP lifecycle phase

(3.4.0-framework-6.2) STOMP-over-WebSocket infrastructure now runs at lifecycle phase `0`, so it starts before Boot's embedded web server at its default phase.

### Tomcat APR default

(3.5.0) `server.tomcat.use-apr` now defaults to `never`. Set it to `when-available` or `always` to use APR.

### Tomcat static-resource cache

(4.0.0) Set `server.tomcat.resource.cache-max-size` to change the maximum size of Tomcat's static-resource cache.

### Tomcat locale count limit

(2026-11-spring-projects-spring-boot-release-notes) Boot 4.0.10 and 4.1.3 expose configuration for Tomcat's `maxLocaleCount` setting. [Tomcat configuration change](https://github.com/spring-projects/spring-boot/pull/52367)

### Tomcat TLS host customization

(2026-10-spring-projects-spring-boot-release-notes) Tomcat retains SSL host configuration customizations during initialization and when SSL bundles reload.

### Graceful shutdown after web server restart

(2026-11-spring-projects-spring-boot-release-notes) In 4.0.10 and 4.1.3, graceful shutdown waits for active requests even after Tomcat or Jetty has restarted. [Graceful shutdown fix](https://github.com/spring-projects/spring-boot/pull/52162)

### Forwarded headers on reactive cloud deployments

(2026-11-spring-projects-spring-boot-release-notes) Spring Boot 4.2.0 revises forwarded-header handling and preserves support for forwarded headers on reactive web servers running on a cloud platform. [Forwarded-header changes](https://github.com/spring-projects/spring-boot/issues/52800) · [Reactive cloud behavior](https://github.com/spring-projects/spring-boot/pull/52806)

## HTTP client execution and transport settings

### HTTP client factory removals

(4.0.0-framework-7) `HttpComponentsClientHttpRequestFactory#setConnectTimeout` overloads and the Framework's OkHttp3 integration were removed. Review explicitly configured connection timeouts and request factories when upgrading.

### HttpHeaders API

(4.0.0-framework-7) Update callers that pass `HttpHeaders` as a `MultiValueMap` or use removed map operations. `asMultiValueMap()` is available as a deprecated migration bridge.

### RestClient request execution

(3.4.0-framework-6.2) `RestClient.retrieve()` now sends the request only when you call a terminal operation on the returned `ResponseSpec`. Use `toBodilessEntity()` if you need to send the request and discard the body.

```java
restClient.get().uri("/spring").retrieve().toBodilessEntity();
```

### HTTP protocol upgrades through Envoy or Istio

(3.4.0) Apache HttpClient's new HTTP/1.1 upgrade behavior can cause failures through Envoy or Istio. If affected, supply this request factory builder bean to Boot's REST client auto-configuration.

```java
@Bean
HttpComponentsClientHttpRequestFactoryBuilder httpComponentsClientHttpRequestFactoryBuilder() {
    return ClientHttpRequestFactoryBuilder.httpComponents()
            .withDefaultRequestConfigCustomizer(config -> config.setProtocolUpgradeEnabled(false));
}
```

### HTTP client redirects

(3.5.0) Boot-configured `WebClient` now follows redirects by default and supports global timeout and redirect configuration. `TestRestTemplate` inherits the regular `RestTemplate` redirect settings and deprecates `HttpOption.ENABLE_REDIRECTS` in favor of `withRedirects(…)`.

### HTTP client and test-client cookies

(4.1.0) Set `spring.http.clients.cookie-handling` for auto-configured HTTP clients or configure individual clients through `RestTemplateBuilder` and `HttpClientSettings`. `TestRestTemplate` now aligns its cookie handling with `RestTemplate` and offers a `withCookieHandling` override.

(2026-10-spring-projects-spring-boot-release-notes) In 4.1.2, `spring.http.clients.cookie-handling` also applies to reactive HTTP clients backed by the HttpComponents connector.

### Reactor proxy settings and builder defaults

(4.0.0-framework-7) The Reactor HTTP client used by `WebClient` now reads the JVM properties `https.proxyHost` and `https.proxyPort` automatically.

(4.1.0) Boot’s `ReactorClientHttpRequestFactoryBuilder` and `ReactorClientHttpConnectorBuilder` now configure `proxyWithSystemProperties()` on the underlying Reactor client. Use `withHttpClientDefaults` to replace the defaults or `withoutHttpClientDefaults` to clear them.

### Virtual threads for JDK HTTP clients

(4.0.0) With `spring.threads.virtual.enabled=true`, Boot configures auto-configured clients backed by the JDK's `HttpClient` to use virtual threads.

### Outbound HTTP address filtering

(4.1.0) Configure an `InetAddressFilter` to block requests to disallowed IP addresses in both blocking and reactive HTTP clients. [Address filtering configuration](https://docs.spring.io/spring-boot/4.1/reference/io/rest-client.html#io.rest-client.global-configuration.inetaddress-filtering)

## HTTP interface clients

### HTTP service groups

(4.0.0-framework-7) Declare interface groups with `@ImportHttpServices(group = "weather", types = WeatherService.class)` to register injectable client proxies. Customize the underlying client for a group with a `RestClientHttpServiceGroupConfigurer` bean.

```java
@Bean
RestClientHttpServiceGroupConfigurer weatherClient() {
    return groups -> groups.filterByName("weather").forEachClient(
            (group, builder) -> builder.defaultHeader("User-Agent", "My-Application"));
}
```

### HTTP service streaming bodies

(4.0.0-framework-7) Declare a `StreamingHttpOutputMessage.Body` parameter to write a request body to its output stream. Return `InputStream` or `ResponseEntity<InputStream>` to consume the response as a stream.

## JSON and HTTP conversion

### HTTP conversion properties

(3.5.0) Move `spring.mvc.converters.preferred-json-mapper` to `spring.http.converters.preferred-json-mapper`. Move `spring.codec.log-request-details` and `spring.codec.max-in-memory-size` to `spring.http.codecs.log-request-details` and `spring.http.codecs.max-in-memory-size`.

### Jackson 3 converter migration

(4.0.0-framework-7) The Framework prefers Jackson 3 and falls back to deprecated Jackson 2 support. Use `tools.jackson` for mapper types and keep Jackson annotations such as `@JsonView` under `com.fasterxml.jackson.annotation`. Replace Spring's `Jackson2ObjectMapperBuilder` with the Jackson 3 mapper's builder, such as `JsonMapper.builder()` or `CBORMapper.builder()`.

### Jackson 3 features and factories

(4.1.0) Configure shared CBOR, JSON, and XML features under `spring.jackson.read.*` and `spring.jackson.write.*`, and read and write constraints under `spring.jackson.factory.*`. Auto-configured mappers can obtain Jackson handlers from application beans, and the factories accept `JsonFactoryBuilderCustomizer`, `CborFactoryBuilderCustomizer`, and `XmlFactoryBuilderCustomizer` beans.

### MVC message converter configuration

(4.0.0-framework-7) To replace the JSON converter in a `WebMvcConfigurer`, override the `HttpMessageConverters.ServerBuilder` overload.

```java
@Override
public void configureMessageConverters(HttpMessageConverters.ServerBuilder builder) {
    builder.jsonMessageConverter(new JacksonJsonHttpMessageConverter(
            JsonMapper.builder().findAndAddModules().build()));
}
```

### Replacing the default String HTTP message converter

(2026-11-spring-projects-spring-boot-release-notes) In 4.0.10 and 4.1.3, an HTTP message converters customizer can replace the default `StringHttpMessageConverter`. [Converter customization fix](https://github.com/spring-projects/spring-boot/pull/52251)

### Kotlin Serialization auto-configuration and converter selection

(4.0.0) Add `spring-boot-starter-kotlin-serialization` to get a `Json` bean configurable through `spring.kotlinx.serialization.json.*`. Its HTTP message converter is tried before the other JSON converters.

(2026-10-spring-projects-spring-boot-release-notes) Boot now applies JSON customizations to its auto-configured Kotlinx Serialization codec.

(2026-11-spring-projects-spring-boot-release-notes) In 4.0.10 and 4.1.3, Kotlin Serialization backs off when JSON-B is the only other JSON converter. [Converter selection fix](https://github.com/spring-projects/spring-boot/pull/52304)

### Kotlin Serialization type eligibility

(4.0.0-framework-7) Kotlin Serialization converters and codecs now check `KotlinDetector.hasSerializableAnnotation` by default. If a type should be handled under different criteria, use a converter or codec constructor that accepts a custom type predicate.

### Gson JSON in WebFlux

(4.0.0-framework-7) Use `GsonEncoder` and `GsonDecoder` for Gson-backed WebFlux JSON. The encoder can stream NDJSON, and the decoder cannot decode to `Flux`.

## GraphQL and gRPC

### GraphQL HTTP configuration

(3.5.0) Move `spring.graphql.path` to `spring.graphql.http.path` and `spring.graphql.sse.timeout` to `spring.graphql.http.sse.timeout`.

### GraphQL HTTP OPTIONS requests

(2026-11-spring-projects-spring-boot-release-notes) The auto-configured GraphQL HTTP endpoint supports `OPTIONS` requests in 4.2.0. [GraphQL endpoint change](https://github.com/spring-projects/spring-boot/issues/52663)

### Spring gRPC integration

(4.1.0) Boot supports writing and testing gRPC clients and servers, with standalone Netty servers or Servlet integration over HTTP/2. Existing Spring gRPC 1.0 applications can use the migration guide to move to 1.1 with Boot 4.1. [gRPC reference](https://docs.spring.io/spring-boot/4.1/reference/io/grpc.html) · [Spring gRPC migration guide](https://github.com/spring-projects/spring-grpc/wiki/Spring-gRPC-1.1-Migration-Guide)

### gRPC client configuration precedence

(2026-10-spring-projects-spring-boot-release-notes) In 4.1.2, user customizations take precedence over conflicting Boot gRPC client properties.

### gRPC load-balancing child policies

(2026-10-spring-projects-spring-boot-release-notes) In 4.1.2, gRPC client load-balancing configuration binds even when child policies are omitted.

### gRPC service configuration durations

(2026-10-spring-projects-spring-boot-release-notes) In 4.1.2, gRPC service configuration duration values preserve fractional seconds.

## Spring Cloud Gateway

### Gateway module and starter renames

(spring-cloud-2025.0.0) Replace deprecated Gateway artifacts with the corresponding server or proxy exchange artifacts for your web stack. The deprecated artifacts log a warning.

- `spring-cloud-gateway-server` → `spring-cloud-gateway-server-webflux`
- `spring-cloud-gateway-server-mvc` → `spring-cloud-gateway-server-webmvc`
- `spring-cloud-starter-gateway` → `spring-cloud-starter-gateway-server-webflux`
- `spring-cloud-starter-gateway-mvc` → `spring-cloud-starter-gateway-server-webmvc`
- `spring-cloud-gateway-webflux` → `spring-cloud-gateway-proxyexchange-webflux`
- `spring-cloud-gateway-mvc` → `spring-cloud-gateway-proxyexchange-webmvc`

### Gateway configuration prefixes

(spring-cloud-2025.0.0) Move configuration under the prefix for your Gateway variant. Add `spring-boot-properties-migrator` if you need temporary support for the deprecated prefixes.

- Server WebFlux: `spring.cloud.gateway.*` → `spring.cloud.gateway.server.webflux.*`
- Server Web MVC: `spring.cloud.gateway.mvc.*` → `spring.cloud.gateway.server.webmvc.*`
- Proxy Exchange WebFlux: `spring.cloud.gateway.proxy.*` → `spring.cloud.gateway.proxy-exchange.webflux.*`
- Proxy Exchange Web MVC: `spring.cloud.gateway.proxy.*` → `spring.cloud.gateway.proxy-exchange.webmvc.*`

### Forwarded headers require trusted proxies

(spring-cloud-2025.0.0) Gateway Server disables `Forwarded` and `X-Forwarded-*` header handling by default. To enable it, set `trusted-proxies` for your server stack to a Java regular expression matching the proxies you trust.

```properties
# Server WebFlux
spring.cloud.gateway.server.webflux.trusted-proxies=10\\.0\\.0\\..*
# Server Web MVC
spring.cloud.gateway.server.webmvc.trusted-proxies=10\\.0\\.0\\..*
```
