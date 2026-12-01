# Specification and SDK

## Contents

- [Compatibility and instrumentation libraries](#compatibility-and-instrumentation-libraries)
- [Declarative configuration and SDK components](#declarative-configuration-and-sdk-components)
- [Export limits and deadlines](#export-limits-and-deadlines)
- [Logs, exceptions, and event mapping](#logs-exceptions-and-event-mapping)
- [Metric instruments, Views, and readers](#metric-instruments-views-and-readers)
- [Prometheus exporters and metric translation](#prometheus-exporters-and-metric-translation)
- [Resources, entities, and attribute representation](#resources-entities-and-attribute-representation)
- [Tracing, context propagation, and signal lifecycle](#tracing-context-propagation-and-signal-lifecycle)

## Compatibility and instrumentation libraries

### Automatic injectability criteria [^spec-11]

Use the library guidelines' automatic injectability criteria when preparing an instrumentation library for the OpenTelemetry Injector, system packages, or the OpenTelemetry Operator. [Automatic injectability guidelines](https://github.com/open-telemetry/opentelemetry-specification/pull/5308)

### Deprecated compatibility requirements [^spec]

OpenTracing compatibility requirements are deprecated in Specification 1.56.0, followed by OpenCensus compatibility requirements in 1.58.0.

### Runtime and dependency version requirements [^spec-11]

The library guidelines allow tightening runtime or dependency version requirements to address an identified security risk, including loss of security maintenance. [Security-related version requirements](https://github.com/open-telemetry/opentelemetry-specification/pull/5404)

### Security-related changes to stable components [^spec-10]

Narrowly scoped security changes to stable SDK and Contrib components can change behavior, configuration defaults, supported values, or emitted telemetry without a major version bump. Preserve API compatibility and document the security rationale, user impact, and migration in the release notes. [Security change guidelines](https://github.com/open-telemetry/opentelemetry-specification/pull/5357)


## Declarative configuration and SDK components

### Declarative SDK creation [^spec]

Specification 1.53.0 adds optional programmatic customization to declarative SDK `Create`. Version 1.56.0 adds in-development guidance for exposing the effective `Resource` returned by `Create`.

### Declarative SDK plugin APIs [^spec]

In Specification 1.54.0, the declarative SDK plugin API renames `ComponentProvider` to `PluginComponentProvider` and `CreatePlugin` to `CreateComponent`.

### Declarative environment-variable substitution [^spec]

Specification 1.55.0 allows language-specific prefixes in declarative configuration's environment-variable substitution.

### Declarative resource detector plugin type [^spec-11]

Use `ExperimentalResourceDetector` as the declarative configuration type for a resource detector's `PluginComponentProvider`. [Resource detector plugin type](https://github.com/open-telemetry/opentelemetry-specification/pull/5427)

### Positive signal enablement settings [^spec]

Specification 1.54.0 replaces `disabled` with `enabled` on `TracerConfig`, `MeterConfig`, and `LoggerConfig`. Invert the previous value when migrating.

### SDK component names [^spec-11]

Applications can supply optional names for SDK components. [SDK component names](https://github.com/open-telemetry/opentelemetry-specification/pull/5300)

### Unrecognized resource detectors in declarative configuration [^spec-10]

Declarative SDK configuration should continue startup when it encounters an unrecognized resource detector. A missing component for any other SDK plugin produces a configuration error. [Declarative resource detectors](https://github.com/open-telemetry/opentelemetry-specification/pull/5323)

### Unset instrumentation configuration [^spec]

Declarative configuration returns an empty instrumentation configuration object when the setting is omitted, as of Specification 1.54.0.


## Export limits and deadlines

### Exporter call bounds [^spec-11]

Trace, metric, and log exporter `Export` calls must have a finite upper bound. The only exception is synchronous output through an API that supports neither deadlines nor cancellation. [Export call bounds](https://github.com/open-telemetry/opentelemetry-specification/pull/5355)

### OTLP exporter size limits [^aug-stable]

Specification 1.60.0 adds separate maximum request and response size options to the OTLP exporter configuration specification.

### OTLP exporter timeout [^spec-10]

The OTLP exporter timeout covers the entire batch export, including every request attempt and the waits between retries. An earlier caller deadline takes precedence. [Export timeout](https://github.com/open-telemetry/opentelemetry-specification/pull/5347)


## Logs, exceptions, and event mapping

### ETW log severity mapping [^spec]

The Logs Data Model appendix in Specification 1.59.0 provides a mapping from Event Tracing for Windows levels to `SeverityNumber` for log importers. [ETW mapping](https://github.com/open-telemetry/opentelemetry-specification/pull/5159)

### ETW provider name [^spec-11]

When an Event Tracing for Windows provider name is available, the log mapping can include it as `etw.provider.name`. [ETW provider name](https://github.com/open-telemetry/opentelemetry-specification/pull/5363)

### Entity information in log events [^spec]

Specification 1.58.0 defines how to communicate entity information as structured log events. [Entity events](https://github.com/open-telemetry/opentelemetry-specification/pull/4836)

### Exceptions in the Logs API [^spec]

The Logger `Emit` operation accepts an optional `Exception` parameter for passing the exception object. The parameter is introduced in Specification 1.54.0 and stable in 1.55.0.

### Journal and syslog mapping [^spec-10]

For log importers, the Logs Data Model appendix adds a systemd-journald mapping example and aligns the syslog mapping. [Log mappings](https://github.com/open-telemetry/opentelemetry-specification/pull/4995)

### Log Events as span events [^spec]

Use the event-to-span-event bridge introduced in Specification 1.56.0 to represent log Events on their associated spans. [Bridge specification](https://github.com/open-telemetry/opentelemetry-specification/pull/5006)

### Logger filtering [^spec]

Specification 1.50.0 adds the logger configuration parameters `minimum_severity` and `trace_based` to filter by severity and trace sampling. [Logger configuration](https://github.com/open-telemetry/opentelemetry-specification/pull/4612)


## Metric instruments, Views, and readers

### Binding synchronous metric instruments [^spec]

Specification 1.57.0 adds the in-development `Bind` API to synchronous metric instruments for repeated recordings with the same attributes. [Bind API](https://github.com/open-telemetry/opentelemetry-specification/pull/5050)

### Composable metric Views [^spec-09]

Specification 1.61.0 adds the `view_matching_mode` parameter to the SDK `MeterProvider` to support composing Views that match the same instrument. [View matching](https://github.com/open-telemetry/opentelemetry-specification/pull/5173)

### Instrument attribute advisory and exemplars [^spec-11]

The metric instrument advisory `Attributes` is a recommended allow-list of attribute keys. An empty list retains no attributes on the metric stream, and exemplars retain measurement attributes filtered out by the advisory. [Attribute allow-list](https://github.com/open-telemetry/opentelemetry-specification/pull/5391) · [Exemplar attributes](https://github.com/open-telemetry/opentelemetry-specification/pull/5392)

### Metric stream names from Views [^spec]

As of Specification 1.57.0, a View can supply a metric stream `name` outside the syntax allowed for instrument names.

### Opt-in metric streams [^spec-11]

Use the `OptIn` instrument advisory to mark a metric for opt-in collection. A matching View can use the `enabled` stream parameter to control whether the stream is emitted. [Opt-in advisory and View enablement](https://github.com/open-telemetry/opentelemetry-specification/pull/4809)

### Periodic metric export batch size environment variable [^spec-11]

Set `OTEL_METRIC_EXPORT_MAX_BATCH_SIZE` to cap each export batch from a periodic exporting `MetricReader`. [Batch size environment variable](https://github.com/open-telemetry/opentelemetry-specification/pull/5359)

```sh
export OTEL_METRIC_EXPORT_MAX_BATCH_SIZE=256
```

### Periodic metric export batch sizing [^spec] [^spec-09]

Set `maxExportBatchSize` on a periodic exporting `MetricReader` to limit each export batch. This parameter is in development in Specification 1.56.0.

The periodic exporting `MetricReader` parameter `maxExportBatchSize` reaches stable in Specification 1.61.0. [Batch size stability](https://github.com/open-telemetry/opentelemetry-specification/pull/5291)

### Periodic metric reader shutdown [^spec-10]

A periodic exporting `MetricReader` must include the effects of `ForceFlush` in its `Shutdown` operation. [Metric reader shutdown](https://github.com/open-telemetry/opentelemetry-specification/pull/5305)


## Prometheus exporters and metric translation

### Native histogram zero threshold [^spec-11]

Set the Prometheus Native Histogram `ZeroThreshold` to `0` when the source OpenTelemetry Exponential Histogram leaves it unset. [Zero threshold fallback](https://github.com/open-telemetry/opentelemetry-specification/pull/5418)

### Optional histogram sum [^spec-11]

The OpenTelemetry Histogram to Prometheus Histogram mapping now covers points with an unset `Sum`. [Histogram sum handling](https://github.com/open-telemetry/opentelemetry-specification/pull/5274)

### Prometheus Info metric transformation [^spec-10]

The transformation for Prometheus Info metrics reaches stable in Specification 1.62.0. [Info metric transformation](https://github.com/open-telemetry/opentelemetry-specification/pull/5211)

### Prometheus Remote Write job labels [^spec-11]

When translating Prometheus Remote Write to OTLP, map the whole `job` label to `service.name`. A `job` of `payments/api` becomes a `service.name` of `payments/api`. [Remote Write resource mapping](https://github.com/open-telemetry/opentelemetry-specification/pull/5356)

### Prometheus Unknown-typed metric transformation [^spec-10]

The transformation for Prometheus Unknown-typed metrics reaches stable in Specification 1.62.0. [Unknown-typed metric transformation](https://github.com/open-telemetry/opentelemetry-specification/pull/5213)

### Prometheus exporter content negotiation [^spec-09]

The Prometheus Metrics Exporter content negotiation specification reaches stable in 1.61.0. [Content negotiation stability](https://github.com/open-telemetry/opentelemetry-specification/pull/5136)

### Prometheus exporter option names [^spec]

For the SDK Prometheus metrics exporter, Specification 1.57.0 recommends `scope_info_enabled` and `target_info_enabled` in place of `without_scope_info` and `without_target_info`. Invert those two booleans and rename `with_resource_constant_labels` to `resource_constant_labels` when migrating.

### Prometheus exporter resource labels [^spec-09]

The Prometheus Metrics Exporter setting `resource_constant_labels` reaches stable in Specification 1.61.0. [Resource label setting stability](https://github.com/open-telemetry/opentelemetry-specification/pull/5130)

### Prometheus exporter targets [^aug-stable]

The Target section of the Prometheus Metrics Exporter specification is stable in 1.60.0.

### Prometheus instrumentation scope labels [^spec]

Specification 1.57.0 stabilizes the mapping of `otel_scope_` labels to OTLP instrumentation scope and the conversion from OpenTelemetry instrumentation scope to Prometheus labels.

### Prometheus native histograms with custom buckets [^spec]

Specification 1.56.0 defines how to convert Prometheus Native Histograms with Custom Buckets to OTLP histograms. Version 1.58.0 adds the reverse conversion as an optional mapping.

### Prometheus scrape endpoint attributes [^spec-11]

Derive `server.address` and `server.port` from the scrape target's relabeled `__address__` and `url.scheme` from its relabeled `__scheme__`. Omit `server.address` for localhost, loopback, and unspecified addresses. [Scrape resource mapping](https://github.com/open-telemetry/opentelemetry-specification/pull/5356)

### Prometheus target info resource attributes [^spec-11]

When converting OpenTelemetry resource attributes to the Prometheus `target` info metric, include `service.name`, `service.namespace`, and `service.instance.id` along with the other resource attributes. [Target info mapping](https://github.com/open-telemetry/opentelemetry-specification/pull/5368)


## Resources, entities, and attribute representation

### Attribute ordering compliance [^spec-09]

Specification 1.61.0 removes the attribute ordering requirement from its compliance matrix. [Attribute ordering](https://github.com/open-telemetry/opentelemetry-specification/pull/5205)

### Complex attributes in non-OTLP protocols [^spec]

Complex `AnyValue` attribute values and their limits stabilize in Specification 1.53.0. Version 1.58.0 recommends encoding an individual attribute or an attribute collection as a JSON object when a non-OTLP protocol needs a string representation, with guidance for nested values in arrays and maps.

### Entity environment configuration [^spec-10]

Specification 1.62.0 removes `OTEL_ENTITIES` from the general environment variable configuration specification. [Entity environment variables](https://github.com/open-telemetry/opentelemetry-specification/pull/5147)

### Entity-aware resource detectors [^spec-10]

Set `OTEL_EXPERIMENTAL_ENTITIES_ENABLED=true` to opt in to entity generation by resource detectors. With that setting, detectors should be entity-aware. [Resource detectors](https://github.com/open-telemetry/opentelemetry-specification/pull/5147)

### Entity-resource startup [^spec-10]

Specification 1.62.0 adds in-development guidance for SDKs that assemble resources from entities at startup. [Entity-resource startup](https://github.com/open-telemetry/opentelemetry-specification/pull/5057)

### Nested attribute value depth [^spec-09]

Specification 1.61.0 adds `AttributeValueDepthLimit` to limit nesting in array and map attribute values. [Attribute depth limit](https://github.com/open-telemetry/opentelemetry-specification/pull/5186)

### Non-OTLP attribute representation stability [^spec-10]

The non-OTLP representations for individual attributes and attribute collections reach stable in Specification 1.62.0. [Attribute representation stability](https://github.com/open-telemetry/opentelemetry-specification/pull/5149)

### Resource entities [^aug-stable]

Specification 1.60.0 adds an Entity specification and extends the Resource SDK specification to support entities when describing telemetry resources.

### Service resource detector fallback [^spec-09]

In Specification 1.61.0, the named `service` resource detector can determine the service name from platform-specific sources when `OTEL_SERVICE_NAME` is unset. This applies to declarative and explicit detector configuration. [Service detector fallback](https://github.com/open-telemetry/opentelemetry-specification/pull/5280)


## Tracing, context propagation, and signal lifecycle

### Environment-variable context propagation [^spec] [^spec-11]

Environment variables as context propagation carriers reach Release Candidate in Specification 1.59.0. Apply the carrier's POSIX.1-2024-aligned normalization rules to lookup keys, read and return only normalized environment variable names, and normalize an empty name to `_`.

Environment variables as context propagation carriers reach stable in Specification 1.63.0. [Context carrier stability](https://github.com/open-telemetry/opentelemetry-specification/pull/5389)

### Global propagator support [^spec-09]

Specification 1.61.0 makes global propagator support a recommendation for implementations. [Global propagator requirement](https://github.com/open-telemetry/opentelemetry-specification/pull/5294)

### Legacy propagators and exporter [^spec]

The Zipkin exporter is deprecated and optional to implement in Specification 1.52.0. The Jaeger and OT Trace propagators are deprecated and optional to implement in 1.54.0.

### Sampler shutdown [^spec-10]

Specification 1.62.0 adds `Sampler.Shutdown` to the trace SDK sampler contract for sampler lifecycle cleanup. [Sampler shutdown](https://github.com/open-telemetry/opentelemetry-specification/pull/5335)

### Signal enablement checks [^spec]

Specification 1.52.0 stabilizes the synchronous metric instrument `Enabled` API and `LogRecordProcessor.Enabled`. Version 1.56.0 stabilizes the tracer's `enabled` operation.

### Span processor ending hook [^spec-10]

Stop calling the in-development `SpanProcessor.OnEnding` hook after the processor's `Shutdown`. [Span processor lifecycle](https://github.com/open-telemetry/opentelemetry-specification/pull/5316)

### Span type [^spec-11]

The in-development Span Type is an optional span creation parameter. The SDK validates its syntax and exposes the value through `ReadableSpan`. [Span Type](https://github.com/open-telemetry/opentelemetry-specification/pull/5378)

### Trace sampler availability [^spec]

Specification 1.50.0 restores `TraceIdRatioBased` on a deprecation timeline. The `AlwaysRecord` sampler is introduced in 1.52.0 and reaches stable in 1.56.0. [TraceIdRatioBased](https://github.com/open-telemetry/opentelemetry-specification/pull/4627) · [AlwaysRecord](https://github.com/open-telemetry/opentelemetry-specification/pull/4699)

### W3C randomness flag [^spec]

Specification 1.52.0 requires support for the W3C Trace Context randomness flag.

## Source batch attributions

[^aug-stable]: `2026-08-stable`.
[^spec]: `specification`.
[^spec-09]: `2026-09-open-telemetry-opentelemetry-specification-release-notes`.
[^spec-10]: `2026-10-open-telemetry-opentelemetry-specification-release-notes`.
[^spec-11]: `2026-11-open-telemetry-opentelemetry-specification-release-notes`.
