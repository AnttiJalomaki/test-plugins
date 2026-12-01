# Configuration, Beans, Tasks, and Local Infrastructure

## Bean definitions, selection, and conditions

### Invalid bean methods

(3.4.0-framework-6.2) Configuration processing now rejects `@Bean` methods with a `void` return type and methods annotated with both `@Bean` and `@Autowired`. Declare bean dependencies as parameters of the `@Bean` method.

### Conditions on component scanning

(3.4.0-framework-6.2) A `REGISTER_BEAN` condition such as `@ConditionalOnBean` now causes an error when used on a configuration class with `@ComponentScan`. Move the late condition to the bean definitions it should govern.

### Annotation-based bean conditions

(3.4.0) On a `@Bean` method, supplying `annotation` to `@ConditionalOnBean` or `@ConditionalOnMissingBean` now suppresses inference of the method's return type. Supply that type explicitly via `value` alongside `annotation` to preserve the previous criteria.

### Generic bean conditions

(3.5.0) When `@ConditionalOnBean` or `@ConditionalOnMissingBean` infers the type from a `@Bean` method, it now matches the generic signature. For a method returning `Converter<String, Integer>`, write `@ConditionalOnMissingBean(Converter.class)` to check for any `Converter` as before.

### Additional beans alongside auto-configuration

(3.4.0) Declare an additional bean of an auto-configured type with `@Bean(defaultCandidate = false)`. Boot's type-based bean conditions ignore it, so an extra `DataSource`, for example, can coexist with the auto-configured one.

### Autowiring precedence

(3.4.0-framework-6.2) Among beans that match by type, a parameter name or `@Qualifier` value that matches a bean name now takes precedence over `@Priority`. An eligible `@Primary` bean still takes precedence.

### Generic type matching

(3.4.0-framework-6.2) Spring checks the resolvable parts of generic signatures when considering fallback matches with unresolved type variables or wildcards. If an injection stops resolving after the upgrade, check the injection-point type and the bean definition's type, such as the `@Bean` method's return type.

### Auto-configuration member visibility

(4.0.0) Update custom integrations that call nonconstant public members of auto-configuration classes, which have been removed. Previously public members of configurations imported by auto-configuration classes are now package-private.

### Legacy injection annotations

(4.0.0-framework-7) Replace lifecycle and resource annotations from `javax.annotation` and injection annotations from `javax.inject` with their `jakarta.annotation` and `jakarta.inject` equivalents. Framework 7 drops support for the legacy packages.

### Nullable parameter detection

(4.0.0-framework-7) `MethodParameter.isOptional()` now checks locally declared parameter `@Nullable` annotations for its annotation-based test. Redeclare the annotation on the implementing parameter if optional handling previously relied on an inherited annotation.

### EnvironmentPostProcessor package move

(4.0.0) Update imports and `META-INF/spring.factories` registration keys to `org.springframework.boot.EnvironmentPostProcessor`. The old `org.springframework.boot.env.EnvironmentPostProcessor` interface is deprecated.

## Configuration binding and metadata

### Nested configuration property validation

(3.4.0) For a `@Validated` configuration properties class, add `@Valid` to each nested field that should be validated. Boot 3.4 validates the bound object from the root, so constraints on an unannotated nested object can go unchecked.

### Boolean configuration values

(3.5.0) Use `true` or `false` for boolean flags such as `.enabled`. Some conditions in earlier versions treated any value other than `false` as enabled.

### Profile names

(3.5.0) In 3.5.0, use letters, digits, hyphens, and underscores in profile names and start and end each name with a letter or digit. The relaxation for `.`, `+`, and `@` and the `spring.profiles.validate=false` opt-out arrive in 3.5.1.

### Empty maps and constructor-binding defaults

(3.4.0) Boot ignores empty maps such as `feature: {}` in YAML configuration. An empty map no longer contributes a property to the Spring `Environment`.

(4.1.0) YAML empty maps such as `feature: {}` now survive in the resulting `PropertySource`, and constructor binding supports defaults for explicitly empty properties. Absent `Optional` constructor parameters in `@ConfigurationProperties` bind to `Optional.empty()`. [Constructor-binding defaults](https://docs.spring.io/spring-boot/4.1/reference/features/external-config.html#features.external-config.typesafe-configuration-properties.constructor-binding.default-values)

### Adapted method validation errors

(3.5.0) Set `spring.validation.method.adapt-constraint-violations=true` to adapt constraint violations to a `MethodValidationResult`. `ErrorAttributes` now includes errors from these results in its `errors` entry.

### Ignoring configuration metadata entries

(3.5.0) Add the property to `ignored.properties` in `META-INF/additional-spring-configuration-metadata.json`. The processor removes it from the generated property list and records it as ignored.

```json
{"ignored":{"properties":[{"name":"my.age"}]}}
```

### Configuration metadata across modules

(4.0.0) When a `@ConfigurationProperties` type refers to a type in another module, mark the referenced type with `@ConfigurationPropertiesSource`. Run the configuration metadata annotation processor in that module if needed to generate its metadata.

## Configuration imports and resources

### Property placeholder escaping

(3.4.0-framework-6.2) Use a backslash to preserve a literal placeholder or to escape a colon inside a property key. In a `.properties` file, double the backslash so it reaches Spring's placeholder parser.

```properties
message=Customer \\${customer.name}
my.host=${sub\\://host}
```

### Escaped property names

(2026-10-spring-projects-spring-boot-release-notes) Boot now keeps `.properties` entries whose keys start with an escaped `#` or `!`.

```properties
\#label=one
\!label=two
```

### Environment-variable imports

(3.5.0) Use an `env:` import to make the individual properties in a multiline environment variable available in the Spring `Environment`. The variable can hold properties or YAML content.

```properties
spring.config.import=env:MY_CONFIGURATION
```

(2026-11-spring-projects-spring-boot-release-notes) In 4.1.3 and 4.2.0, `env:` imports preserve non-ASCII characters in properties content. [Environment import fix](https://github.com/spring-projects/spring-boot/issues/52647)

### Encoding for imported configuration

(4.1.0) Add an encoding hint to a `spring.config.import` location to override the ISO-8859-1 default for `.properties` files.

```properties
spring.config.import=classpath:import.properties[encoding=utf-8]
```

### Config tree imports and binding

(2026-11-spring-projects-spring-boot-release-notes) Boot 4.0.10, 4.1.3, and 4.2.0 load data from config tree imports that reference parent directories. In 4.0.10 and 4.1.3, a value can also bind after a collection of the same element type has been bound from the same tree. [Parent directories](https://github.com/spring-projects/spring-boot/pull/52666) · [Binding](https://github.com/spring-projects/spring-boot/issues/52553)

### Brackets in config data paths

(2026-11-spring-projects-spring-boot-release-notes) In 4.1.3, config data locations can contain literal brackets in their paths. [Config data path fix](https://github.com/spring-projects/spring-boot/pull/52277)

### Base64 resources and custom protocols

(3.4.0) Properties that bind to a Spring `Resource` accept inline data such as `base64:SGVsbG8=`. To register a custom resource protocol, list its resolver class under the `org.springframework.core.io.ProtocolResolver` key in `META-INF/spring.factories`.

## Expressions and proxies

### SpEL property accessors

(3.4.0-framework-6.2) A `PropertyAccessor` that declares a matching target type now takes precedence over a generic accessor such as `ReflectivePropertyAccessor`. If an upgrade changes which accessor handles a property, review the custom accessors' `canRead()` and `canWrite()` checks.

### SpEL indexing

(3.4.0-framework-6.2) Register an `IndexAccessor` to support bracket indexing on a custom type. Use `CompilableIndexAccessor` for compiled expressions or `ReflectiveIndexAccessor` for a reflective implementation, and use null-safe indexing such as `#items?.[0]` when the target can be null.

### Optional values in SpEL

(4.0.0-framework-7) Safe navigation unwraps a present `Optional`, as in `#user?.name`. Elvis also unwraps the value and uses the fallback for an empty optional, as in `#nickname ?: 'Guest'`.

### Per-bean proxy type

(4.0.0-framework-7) A configured CGLIB default now applies across proxy processors, including `@Async`. Override the proxy type on a `@Bean` method or component with `@Proxyable(INTERFACES)` or `@Proxyable(TARGET_CLASS)`, or select specific interfaces with `@Proxyable(interfaces = MyService.class)`.

## Executors, scheduling, and resilience

### Application task executor

(3.5.0) Change named references from `taskExecutor` to `applicationTaskExecutor`. Set `spring.task.execution.mode=force` to keep Boot’s executor even with a custom `Executor` bean and use it for integrations including `@Async`, whose executor can still be selected by an `AsyncConfigurer`.

### Background bean initialization

(3.5.0) Boot provides the named `bootstrapExecutor` for background initialization when `applicationTaskExecutor` exists and no `bootstrapExecutor` has been defined.

### Scheduler decoration and multiple task decorators

(3.5.0) A `TaskDecorator` bean now applies to Boot’s `taskScheduler` and to schedulers created with its auto-configured `ThreadPoolTaskSchedulerBuilder` or `SimpleAsyncTaskSchedulerBuilder`.

(4.0.0) Boot composes multiple `TaskDecorator` beans into a `CompositeTaskDecorator` for its auto-configured executors and schedulers. Set `@Order` or implement `Ordered` to control the order in which the decorators run.

### Scheduled task durations

(3.4.0-framework-6.2) `@Scheduled` accepts duration strings such as `@Scheduled(fixedDelayString = "30s")`, and `@DurationFormat` supports forms such as `30s` and `2h30m`.

### Virtual thread coverage

(3.4.0) With virtual threads enabled, Undertow and `OtlpMeterRegistry` use them. Spring Integration's scheduler also honors the setting in applications without `@EnableScheduling`.

### Core resilience methods

(4.0.0-framework-7) Use `org.springframework.core.retry.RetryTemplate` and `RetryPolicy` for programmatic retry. Add `@EnableResilientMethods` to configuration to enable `@Retryable` and `@ConcurrencyLimit`. For reactive methods, `@Retryable` retries the returned Reactor pipeline.

## Docker Compose and service connections

### Docker Compose arguments

(3.4.0) Boot can use multiple Compose files. Set `spring.docker.compose.arguments` for flags passed to Compose itself and `spring.docker.compose.start.arguments` or `spring.docker.compose.stop.arguments` for flags passed to the lifecycle subcommands.

### Docker Compose startup diagnostics

(4.1.0) If `docker compose up` or `docker compose start` fails, Boot logs the output of `docker compose logs` at `spring.docker.compose.start.log-level`, which defaults to `info`. Compose service connections also recognize `docker.elastic.co/elasticsearch/elasticsearch`.

### Development service connections

(3.4.0) Testcontainers service connections recognize `org.testcontainers.kafka.KafkaContainer` and `org.testcontainers.grafana.LgtmStackContainer`. Compose recognizes `grafana/otel-lgtm`, and both integrations recognize the `redis/redis-stack` and `redis/redis-stack-server` images.

### TLS for development service connections

(3.5.0) Cassandra, Couchbase, Elasticsearch, Kafka, MongoDB, RabbitMQ, and Redis service connections support client TLS. Configure certificates through Testcontainers annotations or Docker Compose labels. [Testcontainers TLS](https://docs.spring.io/spring-boot/3.5/reference/testing/testcontainers.html#testing.testcontainers.service-connections.ssl) · [Compose TLS](https://docs.spring.io/spring-boot/3.5/reference/features/dev-services.html#features.dev-services.docker-compose.ssl)

### MongoDB Atlas local service connections

(4.0.0) Use `@ServiceConnection` with Testcontainers' `MongoDBAtlasLocalContainer` to supply the MongoDB connection details to Boot.

### MariaDB empty-root-password setting in Compose

(2026-10-spring-projects-spring-boot-release-notes) Boot's MariaDB service connection recognizes `MARIADB_ALLOW_EMPTY_ROOT_PASSWORD`. Update Compose files that used `MARIADB_ALLOW_EMPTY_PASSWORD` for Boot's detection.

### RabbitMQ Compose credential fallbacks

(2026-10-spring-projects-spring-boot-release-notes) Boot's RabbitMQ service connection can use its credential fallbacks when a Compose environment variable has no value.

### MongoDB service credentials

(2026-10-spring-projects-spring-boot-release-notes) Boot supports spaces in MongoDB credentials and handles credentials supplied by Docker Compose that need URI encoding.

### PostgreSQL database names in Docker Compose

(2026-11-spring-projects-spring-boot-release-notes) Boot 4.0.10, 4.1.3, and 4.2.0 URL-encode the database name when constructing the PostgreSQL JDBC URL for a Compose service connection. [JDBC URL fix](https://github.com/spring-projects/spring-boot/pull/52625)

### LLDAP user DN in Docker Compose

(2026-11-spring-projects-spring-boot-release-notes) In 4.0.10 and 4.1.3, the LLDAP Compose service connection works with `LLDAP_LDAP_USER_DN` set on the service. [LLDAP connection fix](https://github.com/spring-projects/spring-boot/pull/52397)

### HTTP-only OTLP with Docker Compose

(2026-11-spring-projects-spring-boot-release-notes) When using only OTLP over HTTP, expose the HTTP port in Docker Compose. Boot 4.0.10 and 4.1.3 can create the connection with that port alone. [Compose OTLP fix](https://github.com/spring-projects/spring-boot/pull/52229)

### Embedded LDAPS

(4.1.0) Set `spring.ldap.embedded.ssl.bundle` to the name of an SSL bundle to enable TLS for the auto-configured embedded LDAP server.
