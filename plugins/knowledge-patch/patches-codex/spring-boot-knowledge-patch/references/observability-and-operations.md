# Observability, Logging, Actuator, and Operations

## Actuator endpoint access and extension APIs

### Actuator endpoint access

**3.4.0:** Use `management.endpoints.access.default` and `management.endpoint.<id>.access` with `none`, `read-only`, or `unrestricted`, and use `defaultAccess` on custom `@Endpoint` declarations. `management.endpoints.access.max-permitted=read-only` caps even explicitly unrestricted endpoints, and the deprecated `management.endpoints.enabled-by-default` now also applies to endpoints without `@ConditionalOnEnabledEndpoint`.

### Heapdump endpoint access

**3.5.0:** The heapdump endpoint now defaults to `none`. To enable it over HTTP, configure both web exposure and endpoint access.

```properties
management.endpoints.web.exposure.include=heapdump
management.endpoint.heapdump.access=unrestricted
```

### Actuator exposure conditions

**3.4.0:** Use `EndpointExposure.WEB` in custom `@ConditionalOnAvailableEndpoint` conditions that used `EndpointExposure.CLOUD_FOUNDRY`. An `EndpointExposureOutcomeContributor` implementation can influence those conditions for a custom platform integration.

### Non-null sanitization keys

**4.0.0:** Supply a non-null key when constructing `SanitizableData`. Construction now fails for a null key, so `getKey()` and `getLowerCaseKey()` return non-null values.

### Optional parameters for Actuator operations

**4.0.0:** Replace the deprecated two-argument `OperationMethod(Method, OperationType)` constructor with the overload that takes a third argument, a `Predicate<Parameter>` identifying optional parameters.

### Triggering Quartz jobs through Actuator

**3.5.0:** Send `POST /actuator/quartz/jobs/{groupName}/{jobName}` to trigger an existing Quartz job.

## Health, certificates, and process information

### SSL bundle health and expiry reporting

**3.4.0:** Actuator reports SSL bundle certificate information and upcoming expirations in `/actuator/info`. Set `management.health.ssl.certificate-validity-warning-threshold` to control the warning window, and check the SSL health contributor for `OUT_OF_SERVICE` when a certificate is invalid.

**4.0.0:** Read upcoming expirations in `details.expiringChains` of the SSL health response. Otherwise-valid certificates within that window now show `VALID` in both SSL info and health, replacing `WILL_EXPIRE_SOON`.

### SSL bundle metrics

**3.5.0:** Use `ssl.chains` to count certificate chains by validity status and `ssl.chain.expiry` to measure seconds until each chain expires.

### Actuator process and truststore information

**4.1.0:** The `info` endpoint adds `process.uptime`, `process.startTime`, `process.currentTime`, `process.timezone`, `process.locale`, and `process.workingDirectory`. It also reports truststore certificates, whose expiry times are now available as metrics.

### MongoDB health checks with the Java driver

**4.0.0:** Actuator can report MongoDB health when the application uses the MongoDB Java driver directly. Update imports of the health indicator classes, which moved from `spring-boot-data-mongodb` to `spring-boot-mongodb` and changed packages.

### LDAP health without a protocol version

**2026-10-spring-projects-spring-boot-release-notes:** In 4.1.2, `LdapHealthIndicator` can report `UP` when a reachable LDAP server does not expose a protocol version.

## Tracing, export, and context propagation

### Tracing export switch

**4.0.0:** Replace `management.tracing.enabled` with `management.tracing.export.enabled`. In custom configuration, replace `@ConditionalOnEnabledTracing` with `@ConditionalOnEnabledTracingExport`.

### OTLP transport and exporter controls

**3.4.0:** Set `management.otlp.tracing.transport=grpc` to export spans over gRPC. The default is HTTP, and `management.otlp.tracing.export.enabled=false` disables the OTLP trace exporter independently of other exporters. OTLP log export can be disabled with `management.otlp.logging.export.enabled=false`, or disable log export globally with `management.logging.export.enabled=false`.

**4.1.0:** OTLP log, metric, and trace exporters support SSL bundles, and OTLP metric export supports `management.otlp.metrics.export.compression-mode=gzip`. OTLP metrics automatically include exemplar support when Micrometer Tracing is in use, with selection configurable via `management.tracing.exemplars.filter`.

### OpenTelemetry resource attributes

**3.5.0:** Boot reads `OTEL_RESOURCE_ATTRIBUTES` and `OTEL_SERVICE_NAME`, with resource attributes configured through Boot properties taking precedence. `spring.application.group` supplies `service.namespace`, and the old `service.group` attribute is deprecated.

### OpenTelemetry SDK settings

**4.1.0:** Set `management.opentelemetry.enabled=false` to use no-op SDK providers while keeping propagation. Boot reads a wider set of standard `OTEL_*` environment variables and supports `management.opentelemetry.tracing.sampler`, span and log limits under `management.opentelemetry.tracing.limits.*` and `management.opentelemetry.logging.limits.*`, and settings for the batch log record processor. [Environment variable mappings](https://docs.spring.io/spring-boot/4.1-SNAPSHOT/reference/actuator/observability.html#actuator.observability.opentelemetry.environment-variables)

### Async context propagation

**4.1.0:** Boot supports propagating observation context across the executor boundary for `@Async` methods. [Context propagation configuration](https://docs.spring.io/spring-boot/4.1/reference/actuator/observability.html#actuator.observability.context-propagation)

### Coroutine context propagation

**4.0.0-framework-7:** Use `PropagationContextElement` for automatic context propagation into Kotlin coroutines, including tracing context. [Coroutine context propagation](https://docs.spring.io/spring-framework/reference/languages/kotlin/coroutines.html#coroutines.propagation)

## Metrics and observation conventions

### Prometheus Pushgateway migration

**3.5.0:** Switch to `io.prometheus:prometheus-metrics-exporter-pushgateway`. Replace `management.prometheus.metrics.export.pushgateway.base-url` with `management.prometheus.metrics.export.pushgateway.address` in `host:port` form, using `scheme=https` for TLS, `token` for token authentication, or `format=text` for text under the same prefix.

### Redis command observations

**4.0.0:** Boot configures Lettuce's `MicrometerTracing` in place of `MicrometerCommandLatencyRecorder`. Redis command observations can now produce both metrics and spans.

### Metric tags on annotated methods

**4.0.0:** Boot's metrics aspects resolve `@MeterTag` on `@Counted` and `@Timed` methods using a SpEL-backed `ValueExpressionResolver`.

### Messaging and JVM observation conventions

**4.1.0:** Register `KafkaListenerObservationConvention`, `KafkaTemplateObservationConvention`, `RabbitListenerObservationConvention`, `RabbitTemplateObservationConvention`, `RabbitStreamListenerObservationConvention`, or `RabbitStreamTemplateObservationConvention` beans to customize the corresponding auto-configured components. Boot also applies `JvmMemoryMeterConventions`, `JvmThreadMeterConventions`, `JvmClassLoadingMeterConventions`, and `JvmCpuMeterConventions` beans to the corresponding JVM meter binders.

### Scheduled task observation class rename

**4.0.0:** Update imports and auto-configuration exclusions from `ScheduledTasksObservabilityAutoConfiguration` to `ScheduledTasksObservationAutoConfiguration`.

### Spring Security observation key

**3.5.0:** Update reports that reference `security.security.reached.filter.section` to use `spring.security.reached.filter.section`.

## Structured logging and file rotation

### Structured ECS logs

**3.5.0:** ECS JSON now uses nested objects, and Logback and Log4j markers appear in `tags`. Configure structured stack trace output under `logging.structured.json.stacktrace.*`.

### Empty service fields in ECS logs

**2026-11-spring-projects-spring-boot-release-notes:** In 4.0.10 and 4.1.3, ECS structured log records omit empty `service` and `service.node` objects. [ECS output change](https://github.com/spring-projects/spring-boot/pull/52495)

### Log4j file rotation

**4.1.0:** Boot’s Log4j file logging supports `size`, `time`, `size-and-time`, and `cron` rotation strategies. The default is `size`.
