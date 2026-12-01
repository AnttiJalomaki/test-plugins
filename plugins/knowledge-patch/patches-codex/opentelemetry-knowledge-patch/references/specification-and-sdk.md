# Specification and SDK

## Deprecations and compatibility

### Legacy propagators and exporter[^b4]

The Zipkin exporter is deprecated and optional to implement in Specification 1.52.0. The Jaeger and OT Trace propagators are deprecated and optional to implement in 1.54.0.

### Deprecated compatibility requirements[^b4]

OpenTracing compatibility requirements are deprecated in Specification 1.56.0, followed by OpenCensus compatibility requirements in 1.58.0.

### Positive signal enablement settings[^b4]

Specification 1.54.0 replaces `disabled` with `enabled` on `TracerConfig`, `MeterConfig`, and `LoggerConfig`. Invert the previous value when migrating.

## Context propagation and tracing

### Environment-variable context propagation[^b4][^b13]

Environment variables as context propagation carriers reach Release Candidate in Specification 1.59.0. Apply the carrier's POSIX.1-2024-aligned normalization rules to lookup keys, read and return only normalized environment variable names, and normalize an empty name to `_`.

Environment variables as context propagation carriers reach stable in Specification 1.63.0. [Context carrier stability](https://github.com/open-telemetry/opentelemetry-specification/pull/5389)

### W3C randomness flag[^b4]

Specification 1.52.0 requires support for the W3C Trace Context randomness flag.

### Trace sampler availability[^b4]

Specification 1.50.0 restores `TraceIdRatioBased` on a deprecation timeline. The `AlwaysRecord` sampler is introduced in 1.52.0 and reaches stable in 1.56.0. [TraceIdRatioBased](https://github.com/open-telemetry/opentelemetry-specification/pull/4627) · [AlwaysRecord](https://github.com/open-telemetry/opentelemetry-specification/pull/4699)

### Signal enablement checks[^b4]

Specification 1.52.0 stabilizes the synchronous metric instrument `Enabled` API and `LogRecordProcessor.Enabled`. Version 1.56.0 stabilizes the tracer's `enabled` operation.

### Global propagator support[^b5]

Specification 1.61.0 makes global propagator support a recommendation for implementations. [Global propagator requirement](https://github.com/open-telemetry/opentelemetry-specification/pull/5294)

### Sampler shutdown[^b8]

Specification 1.62.0 adds `Sampler.Shutdown` to the trace SDK sampler contract for sampler lifecycle cleanup. [Sampler shutdown](https://github.com/open-telemetry/opentelemetry-specification/pull/5335)

### Span processor ending hook[^b8]

Stop calling the in-development `SpanProcessor.OnEnding` hook after the processor's `Shutdown`. [Span processor lifecycle](https://github.com/open-telemetry/opentelemetry-specification/pull/5316)

### Span type[^b13]

The in-development Span Type is an optional span creation parameter. The SDK validates its syntax and exposes the value through `ReadableSpan`. [Span Type](https://github.com/open-telemetry/opentelemetry-specification/pull/5378)

## Metric instruments, Views, and export

### Binding synchronous metric instruments[^b4]

Specification 1.57.0 adds the in-development `Bind` API to synchronous metric instruments for repeated recordings with the same attributes. [Bind API](https://github.com/open-telemetry/opentelemetry-specification/pull/5050)

### Periodic metric export batch sizing[^b4][^b5][^b13]

Set `maxExportBatchSize` on a periodic exporting `MetricReader` to limit each export batch. This parameter is in development in Specification 1.56.0.

The periodic exporting `MetricReader` parameter `maxExportBatchSize` reaches stable in Specification 1.61.0. [Batch size stability](https://github.com/open-telemetry/opentelemetry-specification/pull/5291)

Set `OTEL_METRIC_EXPORT_MAX_BATCH_SIZE` to cap each export batch from a periodic exporting `MetricReader`. [Batch size environment variable](https://github.com/open-telemetry/opentelemetry-specification/pull/5359)

```sh
export OTEL_METRIC_EXPORT_MAX_BATCH_SIZE=256
```

### Metric stream names from Views[^b4]

As of Specification 1.57.0, a View can supply a metric stream `name` outside the syntax allowed for instrument names.

### Composable metric Views[^b5]

Specification 1.61.0 adds the `view_matching_mode` parameter to the SDK `MeterProvider` to support composing Views that match the same instrument. [View matching](https://github.com/open-telemetry/opentelemetry-specification/pull/5173)

### Periodic metric reader shutdown[^b8]

A periodic exporting `MetricReader` must include the effects of `ForceFlush` in its `Shutdown` operation. [Metric reader shutdown](https://github.com/open-telemetry/opentelemetry-specification/pull/5305)

### Instrument attribute advisory and exemplars[^b13]

The metric instrument advisory `Attributes` is a recommended allow-list of attribute keys. An empty list retains no attributes on the metric stream, and exemplars retain measurement attributes filtered out by the advisory. [Attribute allow-list](https://github.com/open-telemetry/opentelemetry-specification/pull/5391) · [Exemplar attributes](https://github.com/open-telemetry/opentelemetry-specification/pull/5392)

### Opt-in metric streams[^b13]

Use the `OptIn` instrument advisory to mark a metric for opt-in collection. A matching View can use the `enabled` stream parameter to control whether the stream is emitted. [Opt-in advisory and View enablement](https://github.com/open-telemetry/opentelemetry-specification/pull/4809)

## Logs and events

### Logger filtering[^b4]

Specification 1.50.0 adds the logger configuration parameters `minimum_severity` and `trace_based` to filter by severity and trace sampling. [Logger configuration](https://github.com/open-telemetry/opentelemetry-specification/pull/4612)

### Exceptions in the Logs API[^b4]

The Logger `Emit` operation accepts an optional `Exception` parameter for passing the exception object. The parameter is introduced in Specification 1.54.0 and stable in 1.55.0.

### Log Events as span events[^b4]

Use the event-to-span-event bridge introduced in Specification 1.56.0 to represent log Events on their associated spans. [Bridge specification](https://github.com/open-telemetry/opentelemetry-specification/pull/5006)

### ETW log severity mapping[^b4]

The Logs Data Model appendix in Specification 1.59.0 provides a mapping from Event Tracing for Windows levels to `SeverityNumber` for log importers. [ETW mapping](https://github.com/open-telemetry/opentelemetry-specification/pull/5159)

### Entity information in log events[^b4]

Specification 1.58.0 defines how to communicate entity information as structured log events. [Entity events](https://github.com/open-telemetry/opentelemetry-specification/pull/4836)

### Journal and syslog mapping[^b8]

For log importers, the Logs Data Model appendix adds a systemd-journald mapping example and aligns the syslog mapping. [Log mappings](https://github.com/open-telemetry/opentelemetry-specification/pull/4995)

### ETW provider name[^b13]

When an Event Tracing for Windows provider name is available, the log mapping can include it as `etw.provider.name`. [ETW provider name](https://github.com/open-telemetry/opentelemetry-specification/pull/5363)

## Resources, entities, and attributes

### Resource entities[^b1]

Specification 1.60.0 adds an Entity specification and extends the Resource SDK specification to support entities when describing telemetry resources.

### Complex attributes in non-OTLP protocols[^b4][^b8]

Complex `AnyValue` attribute values and their limits stabilize in Specification 1.53.0. Version 1.58.0 recommends encoding an individual attribute or an attribute collection as a JSON object when a non-OTLP protocol needs a string representation, with guidance for nested values in arrays and maps.

The non-OTLP representations for individual attributes and attribute collections reach stable in Specification 1.62.0. [Attribute representation stability](https://github.com/open-telemetry/opentelemetry-specification/pull/5149)

### Service resource detector fallback[^b5]

In Specification 1.61.0, the named `service` resource detector can determine the service name from platform-specific sources when `OTEL_SERVICE_NAME` is unset. This applies to declarative and explicit detector configuration. [Service detector fallback](https://github.com/open-telemetry/opentelemetry-specification/pull/5280)

### Nested attribute value depth[^b5]

Specification 1.61.0 adds `AttributeValueDepthLimit` to limit nesting in array and map attribute values. [Attribute depth limit](https://github.com/open-telemetry/opentelemetry-specification/pull/5186)

### Attribute ordering compliance[^b5]

Specification 1.61.0 removes the attribute ordering requirement from its compliance matrix. [Attribute ordering](https://github.com/open-telemetry/opentelemetry-specification/pull/5205)

### Entity-aware resource detectors[^b8]

Set `OTEL_EXPERIMENTAL_ENTITIES_ENABLED=true` to opt in to entity generation by resource detectors. With that setting, detectors should be entity-aware. [Resource detectors](https://github.com/open-telemetry/opentelemetry-specification/pull/5147)

### Entity-resource startup[^b8]

Specification 1.62.0 adds in-development guidance for SDKs that assemble resources from entities at startup. [Entity-resource startup](https://github.com/open-telemetry/opentelemetry-specification/pull/5057)

### Entity environment configuration[^b8]

Specification 1.62.0 removes `OTEL_ENTITIES` from the general environment variable configuration specification. [Entity environment variables](https://github.com/open-telemetry/opentelemetry-specification/pull/5147)

## Declarative configuration

### Declarative SDK plugin APIs[^b4]

In Specification 1.54.0, the declarative SDK plugin API renames `ComponentProvider` to `PluginComponentProvider` and `CreatePlugin` to `CreateComponent`.

### Unset instrumentation configuration[^b4]

Declarative configuration returns an empty instrumentation configuration object when the setting is omitted, as of Specification 1.54.0.

### Declarative SDK creation[^b4]

Specification 1.53.0 adds optional programmatic customization to declarative SDK `Create`. Version 1.56.0 adds in-development guidance for exposing the effective `Resource` returned by `Create`.

### Declarative environment-variable substitution[^b4]

Specification 1.55.0 allows language-specific prefixes in declarative configuration's environment-variable substitution.

### Unrecognized resource detectors in declarative configuration[^b8]

Declarative SDK configuration should continue startup when it encounters an unrecognized resource detector. A missing component for any other SDK plugin produces a configuration error. [Declarative resource detectors](https://github.com/open-telemetry/opentelemetry-specification/pull/5323)

### SDK component names[^b13]

Applications can supply optional names for SDK components. [SDK component names](https://github.com/open-telemetry/opentelemetry-specification/pull/5300)

### Declarative resource detector plugin type[^b13]

Use `ExperimentalResourceDetector` as the declarative configuration type for a resource detector's `PluginComponentProvider`. [Resource detector plugin type](https://github.com/open-telemetry/opentelemetry-specification/pull/5427)

## OTLP export contracts

### OTLP exporter size limits[^b1]

Specification 1.60.0 adds separate maximum request and response size options to the OTLP exporter configuration specification.

### OTLP exporter timeout[^b8]

The OTLP exporter timeout covers the entire batch export, including every request attempt and the waits between retries. An earlier caller deadline takes precedence. [Export timeout](https://github.com/open-telemetry/opentelemetry-specification/pull/5347)

### Exporter call bounds[^b13]

Trace, metric, and log exporter `Export` calls must have a finite upper bound. The only exception is synchronous output through an API that supports neither deadlines nor cancellation. [Export call bounds](https://github.com/open-telemetry/opentelemetry-specification/pull/5355)

## Prometheus translation and export

### Prometheus exporter targets[^b1]

The Target section of the Prometheus Metrics Exporter specification is stable in 1.60.0.

### Prometheus exporter option names and resource-label stability[^b4][^b5]

For the SDK Prometheus metrics exporter, Specification 1.57.0 recommends `scope_info_enabled` and `target_info_enabled` in place of `without_scope_info` and `without_target_info`. Invert those two booleans and rename `with_resource_constant_labels` to `resource_constant_labels` when migrating.

The Prometheus Metrics Exporter setting `resource_constant_labels` reaches stable in Specification 1.61.0. [Resource label setting stability](https://github.com/open-telemetry/opentelemetry-specification/pull/5130)

### Prometheus instrumentation scope labels[^b4]

Specification 1.57.0 stabilizes the mapping of `otel_scope_` labels to OTLP instrumentation scope and the conversion from OpenTelemetry instrumentation scope to Prometheus labels.

### Prometheus native histograms with custom buckets[^b4]

Specification 1.56.0 defines how to convert Prometheus Native Histograms with Custom Buckets to OTLP histograms. Version 1.58.0 adds the reverse conversion as an optional mapping.

### Prometheus exporter content negotiation[^b5]

The Prometheus Metrics Exporter content negotiation specification reaches stable in 1.61.0. [Content negotiation stability](https://github.com/open-telemetry/opentelemetry-specification/pull/5136)

### Prometheus Unknown-typed metric transformation[^b8]

The transformation for Prometheus Unknown-typed metrics reaches stable in Specification 1.62.0. [Unknown-typed metric transformation](https://github.com/open-telemetry/opentelemetry-specification/pull/5213)

### Prometheus Info metric transformation[^b8]

The transformation for Prometheus Info metrics reaches stable in Specification 1.62.0. [Info metric transformation](https://github.com/open-telemetry/opentelemetry-specification/pull/5211)

### Optional histogram sum[^b13]

The OpenTelemetry Histogram to Prometheus Histogram mapping now covers points with an unset `Sum`. [Histogram sum handling](https://github.com/open-telemetry/opentelemetry-specification/pull/5274)

### Native histogram zero threshold[^b13]

Set the Prometheus Native Histogram `ZeroThreshold` to `0` when the source OpenTelemetry Exponential Histogram leaves it unset. [Zero threshold fallback](https://github.com/open-telemetry/opentelemetry-specification/pull/5418)

### Prometheus target info resource attributes[^b13]

When converting OpenTelemetry resource attributes to the Prometheus `target` info metric, include `service.name`, `service.namespace`, and `service.instance.id` along with the other resource attributes. [Target info mapping](https://github.com/open-telemetry/opentelemetry-specification/pull/5368)

### Prometheus Remote Write job labels[^b13]

When translating Prometheus Remote Write to OTLP, map the whole `job` label to `service.name`. A `job` of `payments/api` becomes a `service.name` of `payments/api`. [Remote Write resource mapping](https://github.com/open-telemetry/opentelemetry-specification/pull/5356)

### Prometheus scrape endpoint attributes[^b13]

Derive `server.address` and `server.port` from the scrape target's relabeled `__address__` and `url.scheme` from its relabeled `__scheme__`. Omit `server.address` for localhost, loopback, and unspecified addresses. [Scrape resource mapping](https://github.com/open-telemetry/opentelemetry-specification/pull/5356)

## SDK internal telemetry

### SDK processor metric timing[^b1]

Record `otel.sdk.processor.span.processed` and `otel.sdk.processor.log.processed` at handoff to the exporter regardless of the export outcome. For records dropped after shutdown, `already_shutdown` is the `error.type` value, and the SDK specification governs when the processor drops records.

### SDK exporter retries[^b3]

Count items once per export operation, after the final attempt completes. Record one `otel.sdk.exporter.operation.duration` measurement covering every attempt and backoff, and omit `error.type` on exporter inflight metrics.

### SDK span counters[^b3]

Replace `otel.sdk.span.ended` with `otel.sdk.span.started`, which can distinguish parent span origins. For `otel.sdk.span.live`, use only `RECORD_ONLY` or `RECORD_AND_SAMPLE` as `otel.span.sampling_result`.

### SDK internal metrics[^b11]

`error.type` is conditionally required on `otel.sdk.processor.{span,log}.processed` and `otel.sdk.exporter.{span,log,metric_data_point}.exported`. Count records in `otel.sdk.log.created` at intake on an enabled logger, before filtering individual records.

## Library and security guidelines

### Security-related changes to stable components[^b8]

Narrowly scoped security changes to stable SDK and Contrib components can change behavior, configuration defaults, supported values, or emitted telemetry without a major version bump. Preserve API compatibility and document the security rationale, user impact, and migration in the release notes. [Security change guidelines](https://github.com/open-telemetry/opentelemetry-specification/pull/5357)

### Automatic injectability criteria[^b13]

Use the library guidelines' automatic injectability criteria when preparing an instrumentation library for the OpenTelemetry Injector, system packages, or the OpenTelemetry Operator. [Automatic injectability guidelines](https://github.com/open-telemetry/opentelemetry-specification/pull/5308)

### Runtime and dependency version requirements[^b13]

The library guidelines allow tightening runtime or dependency version requirements to address an identified security risk, including loss of security maintenance. [Security-related version requirements](https://github.com/open-telemetry/opentelemetry-specification/pull/5404)

## Source attributions

[^b1]: `2026-08-stable`.
[^b3]: `semantic-conventions`.
[^b4]: `specification`.
[^b5]: `2026-09-open-telemetry-opentelemetry-specification-release-notes`.
[^b8]: `2026-10-open-telemetry-opentelemetry-specification-release-notes`.
[^b11]: `2026-11-open-telemetry-semantic-conventions-release-notes`.
[^b13]: `2026-11-open-telemetry-opentelemetry-specification-release-notes`.
