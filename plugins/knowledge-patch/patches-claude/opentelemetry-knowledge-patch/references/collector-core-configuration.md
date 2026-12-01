# Collector Core and Configuration

## Contents

- [Component IDs and support status](#component-ids-and-support-status)
- [Configuration, reloads, telemetry, and Go migrations](#configuration-reloads-telemetry-and-go-migrations)
- [Custom builds, generation, and component development](#custom-builds-generation-and-component-development)
- [HTTP, gRPC, and OTLP transport](#http-grpc-and-otlp-transport)
- [Queueing, batching, and memory limits](#queueing-batching-and-memory-limits)
- [pdata and profiles APIs](#pdata-and-profiles-apis)

## Component IDs and support status

### Collector component IDs [^aug-stable]

Use `azure_monitor` in place of `azuremonitor` for the Azure Monitor exporter and `sql_query` in place of `sqlquery` for the SQL Query receiver. `sqlquery` is available as a deprecated alias.

### Contrib component stability [^contrib-09]

In 0.162.0, the Lookup processor and `sd_notify` extension reach alpha.

### Contrib component support status [^contrib-10]

In 0.163.0, `windows_event_log` reaches beta. In 0.164.0, the Azure Data Explorer and LogicMonitor exporters and the Riak receiver are marked unmaintained.

### Mezmo exporter and Wavefront receiver removal [^contrib-09]

Contrib 0.161.0 removes `mezmo`, so use the OTLP/HTTP exporter to send those logs. Contrib 0.162.0 removes the Wavefront receiver and marks the Simple Prometheus receiver unmaintained.

### Receiver and connector ID migrations [^contrib-09]

Use `icmp_check` in place of `icmpcheckreceiver` and `windows_perf_counters` in place of `windowsperfcounters` in 0.160.0. In 0.162.0, use `aws_s3` for the `awss3` receiver and `grafana_cloud` for the `grafanacloud` connector, with the old IDs from both releases accepted as deprecated aliases.


## Configuration, reloads, telemetry, and Go migrations

### Collector Go configuration fields [^aug-stable]

In Collector 0.159.0, zPages `Config` makes `confighttp.ServerConfig` a named field, and `confighttp.AuthConfig` does the same for `configauth.Config`. Update Go code that relied on promoted field selectors to go through the named field.

### Collector SDK error logging [^core-09]

Collector 0.160.0 sends SDK-internal errors, including errors exporting the Collector's own telemetry, through the configured Collector logger. These errors now follow the configured log encoding.

### Collector component configuration schemas [^collector-0157]

Core now ships `config.schema.yaml` files for the `debug`, `otlp`, and `otlphttp` exporters, the `otlp` receiver, the `batch` and `memory_limiter` processors, and the `memory_limiter` and `zpages` extensions.

### Collector receiver-only reload [^collector-0157]

Enable the alpha gate with `--feature-gates=service.partialReload`. Together with the beta `service.partialReloadReceivers` gate, it restarts only the receivers on a configuration reload when all non-receiver sections are unchanged.

### Collector scraper record units [^aug-stable]

Collector 0.159.0 uses `{record}` as the unit for `otelcol_scraper_scraped_log_records`, `otelcol_scraper_errored_log_records`, `otelcol_scraper_scraped_profile_records`, and `otelcol_scraper_errored_profile_records`.

### Collector telemetry resource detection [^collector-0157]

Set `service.telemetry.resource.detection/development.detectors` to detect resource attributes for the Collector's own telemetry. The supported detector entries are `container`, `host`, `process`, and `service`.

```yaml
service:
  telemetry:
    resource:
      detection/development:
        detectors:
          - host: {}
```

### Collector telemetry resource schema URL [^core-09]

In Collector 0.160.0, callbacks passed to `telemetry.WithCreateResource` return `(pcommon.Resource, string, error)`, with the schema URL in the second result. Components can read that URL from `component.TelemetrySettings.ResourceSchemaURL`.

### Component status watcher migration [^core-11]

Collector 0.165.0 deprecates `componentstatus.Watcher` in favor of `extensioncapabilities.ComponentStatusWatcher`.

### Config URI expansion after escaped expressions [^core-09]

In Collector 0.161.0, `confmap` preserves escaped URI expressions as literal text and continues substituting valid URI expressions that follow them.

### Contrib unmaintained components [^contrib-11]

Contrib 0.166.0 marks the Logz.io exporter, Avro Log Encoding extension, and Named Pipe and Solace receivers unmaintained.

### Environment defaults in OpAMP raw configuration [^core-10]

Collector 0.164.0 redacts nonempty literal defaults such as `literal` in `${env:NAME:-literal}` from the raw configuration reported by the OpAMP extension when `reports_raw_config` is enabled. The redaction applies to references using the `env` provider.

### FIPS mode in startup logs [^core-11]

Collector 0.166.0 emits a `FIPS140` field in its startup log. Use that field to verify whether `GODEBUG=fips140=on` took effect.

### Go configuration redaction [^contrib-11]

Contrib 0.165.0 changes the Resource Detection `openshift` detector's `token` to `configopaque.String`. Contrib 0.166.0 extends the Go type change to these fields so printed configuration redacts their values. Convert string variables with `configopaque.String(value)` when setting the fields from Go.

- Exporters include Azure Blob `auth.client_secret` and `auth.connection_string`, Pulsar `auth.oauth2.private_key`, RabbitMQ `connection.auth.plain.password`, and Sematext `metrics.app_token` and `logs.app_token`.
- Extensions include Azure Auth `service_principal.client_secret`, Cloud Foundry Garden Observer `cloud_foundry.auth` fields `password`, `access_token`, `refresh_token`, and `client_secret`, DB Storage `datasource`, Headers Setter header `value`, and SolarWinds APM Settings `key`.
- Processors include Signing inline `private_key` and `hmac_key` and OpenBao `token`, and Verify inline `hmac_key`.
- Receivers include Azure Blob `connection_string` and `event_hub.endpoint`, Azure Event Hub `connection` and the blob checkpoint store's `connection`, Azure Monitor `client_secret`, Cloudflare `logs.secret`, GitHub and GitLab webhook `secret`, Huawei Cloud CES `proxy_password`, Oracle DB `datasource` and `password`, Pulsar `auth.oauth2.private_key`, SNMP `community`, SQL Query and SQL Server `datasource`, SSH Check `password`, Webhook Event `required_header.value`, and Windows Event Log `remote.password`.

### Legacy unmarshaler option removal [^core-09]

Collector 0.161.0 removes `xconfmap.WithForceUnmarshaler`.

### OpAMP raw configuration redaction [^core-11]

In Collector 0.166.0, the raw snapshot used by `reports_raw_config` masks leaves missing from the marshaled configuration, including values under `enabled: false` sections and omitted zero-valued fields. Nulls, booleans, and plain `${...}` provider references stay visible.

### Opaque maps in configuration snapshots [^core-10]

Collector 0.163.0 redacts opaque `MapList` values in unexpanded configuration snapshots.

### Processor pipeline identity [^core-11]

In Collector 0.166.0, the service graph populates `processor.Settings.PipelineID` so a processor can identify the pipeline its instance serves.

### Scraper controller API removal [^core-09]

Collector 0.161.0 removes the deprecated `AddScraper` function from `scraperhelper/controller`.

### Service configuration snapshots [^core-09]

Collector 0.161.0 removes `extensioncapabilities.ConfigWatcher`, `Extensions.NotifyConfig`, and `service.Settings.CollectorConf`. Migrate to `ConfigSnapshotWatcher`, `NotifyConfigSnapshot`, and `Settings.ConfigSnapshot`, respectively.

### Service logging API removals [^core-09]

Collector 0.161.0 removes the deprecated `ZapOptions` and `LoggingOptions` from the service package.

### Shared receivers on partial reload [^core-11]

In Collector 0.166.0, adding, removing, or rebuilding a receiver for one signal during a partial reload rebuilds it for every signal it serves. Receivers such as `otlp` can keep serving their other signals after the reload.

### TPM credential redaction [^core-11]

Collector 0.166.0 treats `configtls` fields `tpm::auth` and `tpm::owner_auth` as opaque so both are redacted in configuration snapshots.

### confmap unmarshaler option [^collector-0157]

Replace the deprecated `xconfmap.WithForceUnmarshaler` with `confmap.WithForceUnmarshaler`. The option forces the top-level `Unmarshal` method even when the `Conf` is already an argument to an `Unmarshal` method.


## Custom builds, generation, and component development

### Builder detector selection [^core-10]

In Collector 0.163.0, set `dist.resource.detection.detectors` in the Collector Builder configuration to select the Resource Detection processor detectors to include in a custom distribution. The Builder generates Go build tags for that selection.

### Collector Builder distribution names [^core-11]

In Collector 0.166.0, the Collector Builder rejects `dist.name` values that contain `.` or `/`.

### Contrib FreeBSD builds [^contrib-10]

In 0.163.0, `freebsd/amd64` builds gain the Pulsar receiver and lose support for the Datadog exporter and extension.

### Contrib modules for the 0.164.0 artifacts [^contrib-10]

The Contrib 0.164.0 release artifacts use the 1.3.1/0.164.1 patch. For custom builds, use the patched modules to avoid dependencies on the unpublished 1.2.0 versions of `pkg/ottl` and `processor/k8sattributesprocessor`.

### Contrib platform support [^contrib-11]

Contrib 0.165.0 adds `freebsd/amd64` builds for the Pulsar exporter. Contrib 0.166.0 supports `aix/ppc64` for the Datadog connector, exporter, and extension, with Gohai host metadata unavailable on AIX. The Docker Stats receiver gains Windows support in 0.166.0.

### Core build and Windows support [^core-09]

Collector 0.160.0 requires Go 1.26.0 or later to build Core. Windows `amd64` is tier 1 and Windows `arm64` is tier 2.

### Feature gate IDs [^core-09]

Collector 0.160.0 allows underscores in feature gate IDs in `mdatagen`. Collector 0.161.0 rejects empty dot-separated segments in feature gate IDs such as `.foo`, `foo.`, and `foo..bar`.

### Feature gate registration [^core-11]

Collector 0.165.0 accepts underscores in IDs registered through the `featuregate` package.

### Generated README docs for exported configuration [^core-11]

In Collector 0.165.0, `mdatagen` renders objects and scalar aliases under `exported_configs` after the `config:` table. Packages that define only `exported_configs` can generate README docs by adding the configuration markers.

### Generated exporter queue defaults [^core-10]

In Collector 0.163.0, declare `sending_queue` in an exporter's `metadata.yaml` to opt into `mdatagen`-generated defaults for the queue and batch sender. For a repository-wide audit, run generation with `MDATAGEN_SENDING_QUEUE_OPT_OUT=true` to also generate standard defaults for exporters that omit the field.

### Generated metric migration gates [^core-10]

In Collector 0.163.0, `mdatagen`-generated emitters with both metric migration gates enabled emit only the latest metric with its v1 attributes.

### Generated metric migration options [^core-11]

In Collector 0.166.0, `mdatagen` can generate a separate `Record` function for a migration target that computes a different value with `independent_value`. Use `emitted_name_config_key` to use the target's emitted metric name in configuration, docs, validation errors, and warnings in place of its `@vN` key.

### Generated metrics builder configuration [^core-09]

Collector 0.161.0 removes the deprecated `DefaultMetricsBuilderConfig` function from the `mdatagen` output.

### Generated optional configuration defaults [^core-09]

In Collector 0.162.0, set `go_struct: {optional_mode: default}` in `mdatagen` metadata to generate an optional object section with a fallback default that stays absent until configured. Omitting `optional_mode` retains `configoptional.Some` behavior.

### Generated processor context tests [^core-09]

In Collector 0.162.0, `mdatagen` processor lifecycle tests verify by default that the next consumer receives the incoming context unchanged. Set `skip_context_propagation: true` to opt out.

### Generated tests by platform [^core-10]

In Collector 0.164.0, set `supported_platforms` in `mdatagen` component metadata to target explicitly supported platforms in generated component tests.

### Metric assertion snapshot operators [^contrib-09]

In `pmetricassert`, use `resources/count: {min: 1}` to constrain cardinality and `/include` to match a subset of a collection. Both operators work for resources, scopes, metrics, and datapoints and compose with each other, while pairing `/count` with an exact list is a schema error.

### Metric assertion snapshot precision [^contrib-09]

Use `double_value/precision3: 1.235` in a datapoint assertion to compare double values rounded to three decimal places. Supported precision is 0 through 15, and combining this operator with an exact `double_value` on the same datapoint is a schema error.


## HTTP, gRPC, and OTLP transport

### Client response limits [^core-11]

In Collector 0.166.0, the `otlp_grpc` exporter caps backend response headers and trailers at 64 KiB and logs at most 1 KiB of a partial-success `error_message`. HTTP clients created by `confighttp.ClientConfig.ToClient` cap response headers at 1 MiB.

### Contrib HTTP keepalive defaults [^contrib-09]

Contrib 0.162.0 enables HTTP keepalive in OpAMP Supervisor, the Azure Monitor, Coralogix, Honeycomb Marker, LogicMonitor, and Sematext exporters, and the AWS Proxy, Datadog, Health Check, Health Check v2, HTTP Forwarder, Jaeger Remote Sampling, MCP, Remote Tap, and Sumo Logic extensions. The default also changes for the Remote Tap processor and the AWS Container Insights, ECS Container Metrics, AWS Firehose, AWS X-Ray, Azure Functions, Cloudflare, Collectd, Datadog, GitHub, GitLab, HAProxy, HTTP Check, Huawei Cloud CES, InfluxDB, Jaeger, Libhoney, Loki, NSX-T, Prometheus, Prometheus Remote Write, SignalFx, SkyWalking, Splunk HEC, Webhook Event, and Zipkin receivers.

### HTTP and gRPC transport middleware [^core-11]

Collector 0.165.0 lets `configmiddleware` extensions override the dialer used by `confighttp.ToClient` and `configgrpc.ToClient`. In 0.166.0, listener middleware extensions can create HTTP and gRPC server listeners.

### HTTP and gRPC zstd decoder limits [^core-11]

Collector 0.165.0 bounds the zstd decoder window by the configured request limit, `max_request_body_size` for `confighttp` and `max_recv_msg_size_mib` for `configgrpc`.

### HTTP keepalive configuration [^core-09]

Collector 0.160.0 deprecates flat `confighttp` keepalive fields. Move the client fields `idle_conn_timeout`, `max_idle_conns`, and `max_idle_conns_per_host` and the server field `idle_timeout` under `keepalive` and replace the client setting `disable_keep_alives: true` or the server setting `keep_alives_enabled: false` with `keepalive: {enabled: false}`.

Deprecated fields still work with a warning in 0.160.0. Combining them with a `keepalive` block produces a configuration error.

### HTTP keepalive field removal [^core-11]

The Collector 1.71.0/0.165.0 release promotes `confighttp` to stable and removes the deprecated client fields `IdleConnTimeout`, `MaxIdleConns`, `MaxIdleConnsPerHost`, and `DisableKeepAlives`. Migrate configurations that still use these fields to the nested `keepalive` settings.

### HTTP keepalive setting precedence [^core-09]

Collector 0.162.0 enables `pkg.confighttp.PrioritizeNewKeepalive` by default. Use `--feature-gates=-pkg.confighttp.PrioritizeNewKeepalive` to restore the previous client behavior of dropping the nested keepalive configuration in favor of the deprecated fields.

### Invalid UTF-8 at the OTLP receiver [^core-11]

In Collector 0.166.0, `--feature-gates=receiver.otlp.rejectInvalidUTF8` rejects invalid spans, data points, log records, and profiles and reports them through OTLP partial success counts. An invalid string in the shared profiles dictionary rejects every profile in the request.

Use `--feature-gates=receiver.otlp.sanitizeInvalidUTF8` to replace runs of invalid bytes with U+FFFD and forward the whole request. Rejection takes precedence when both gates are active.

### OTLP receiver HTTP error status [^core-09]

In Collector 0.162.0, the OTLP receiver preserves the original HTTP error status when the request has an unsupported or malformed `Content-Type`. For example, an authentication error still returns HTTP 401.

### OTLP/HTTP exporter error URLs [^core-10]

In Collector 0.164.0, the `otlp_http` exporter reports the destination URL used for a request in 4xx and 5xx errors, including when middleware clones the request and rewrites its URL.

### configgrpc balancer API [^collector-0157]

Replace calls to the removed `configgrpc.BalancerName()` with the constant `configgrpc.DefaultBalancerName`.

### gRPC pick-first address shuffling [^core-11]

Collector 0.166.0 leaves resolved addresses in order by default for the `pick_first` balancer. Add this to a `configgrpc` client using that balancer to shuffle the list before choosing an address.

```yaml
pick_first:
  shuffle_address_list: true
```


## Queueing, batching, and memory limits

### Batch size histogram buckets [^collector-0157]

The Batch processor and exporter queue histograms `otelcol_processor_batch_batch_send_size_bytes` and `otelcol_exporter_queue_batch_send_size_bytes` use power-of-two boundaries from 128 B through 16 MiB. Update dashboard and alert queries that select specific `le` values.

### Collector exporter queue batching [^aug-stable]

In Collector 0.159.0, `pkg.exporterhelper.queueBatchEnabled` controls the batch defaults returned by `NewDefaultQueueConfig()`. The `otelcol_exporter_queue_batch_send_size` and `otelcol_exporter_queue_batch_send_size_bytes` histograms now measure outgoing batches and appear only when `sending_queue.batch` is configured, while `otelcol_exporter_enqueue_size` and `otelcol_exporter_enqueue_size_bytes` measure incoming requests for queue sizing.

### Duplicate batching warning [^core-11]

Collector 0.165.0 logs a startup warning when a pipeline uses both the `batch` processor and exporter-helper batching. The check is limited to the pipeline and exporters that expose their batching capability.

### Exporter queue cancellation with wait_for_result [^core-11]

In Collector 0.165.0, an exporter helper with `wait_for_result` waits for the result of an accepted request even if the caller cancels its context. Cancellation can still stop a request before the queue accepts it.

### Exporter queue partition configuration in Go [^core-10]

Collector 0.164.0 exposes `exporterhelper.PartitionConfig` and `exporterhelper.NewDefaultPartitionConfig()` so Go callers can customize exporter queue partitions.

### Exporter queue partition limits [^core-09]

Collector 0.162.0 defaults `idle_timeout` to `90s` and `cache_size` to `10000` active partition batchers, with a positive cache size required. Monitor `otelcol_exporter_queue_batch_partition_cache_size` and `otelcol_exporter_queue_batch_partition_cache_capacity` for current size and capacity.

```yaml
sending_queue:
  batch:
    partition:
      cache_size: 10000
      idle_timeout: 90s
```

### Exporter queue span attributes [^core-09]

Collector 0.162.0 adds `exporter` and `data_type` attributes to `exporter/enqueue` spans.

### Exporter queue storage API [^core-11]

Collector 0.166.0 changes the exporter helper queue's Go storage ID to use an optional value and the `configstorage` module.

### Memory Limiter extension refusals [^core-09]

Collector 0.162.0 exposes `otelcol_memorylimiter_refused_requests` for network requests refused by the `memory_limiter` extension.

### Memory Limiter forced garbage collection [^core-11]

In Collector 0.165.0, disable forced garbage collection by placing this setting inside the `memory_limiter` processor configuration.

```yaml
garbage_collector:
  enabled: false
```

### Oversized log records in exporter batches [^core-09]

Starting in Collector 0.162.0, the exporter helper drops only the oversized log record when splitting a batch and preserves the records that follow it.

### Oversized spans and profiles in exporter batches [^core-10]

In Collector 0.163.0, the exporter helper drops only the individual oversized span or profile when splitting a batch and preserves the items that follow it.

### Queue Batch processor ID [^core-09]

Rename `queuebatch` to `queue_batch` in the processor configuration and pipeline references for Collector 0.162.0.

### Queue Batch processor stability and metrics [^core-11]

Collector 0.165.0 promotes `queue_batch` to beta for traces, metrics, and logs and to alpha for profiles. The processor reports its queue and batch telemetry as processor metrics.


## pdata and profiles APIs

### Profile API removals [^core-09]

Collector 0.161.0 removes the deprecated `AggregationTemporality`, `Duration`, and `SetDuration` APIs from `pprofile`.

### Profile attribute string encoding [^core-09]

Collector 0.161.0 uses the `ProfilesDictionary` string table for resource and scope attribute strings when marshaling and unmarshaling OTLP profiles export requests. It preserves inline keys when `key_strindex` is unset and clears the index after resolving it.

### Profile location index errors [^core-09]

In Collector 0.160.0, `pprofile`'s `FromLocationIndices` returns an error for negative or out-of-range location indices.

### Profile processor and scraper telemetry [^core-11]

In Collector 0.165.0, `xprocessorhelper.NewProfiles` emits `otelcol_processor_incoming_items`, `otelcol_processor_outgoing_items`, and `otelcol_processor_internal_duration`. In 0.166.0, `xscraperhelper.NewProfilesController` emits receiver telemetry for scraped profiles.

### Profile sample metrics by type [^core-11]

In Collector 0.165.0, the OTLP receiver uses `xreceiverhelper.ObsReport.EndProfilesOpBySampleType` to record `otelcol_receiver_{accepted,refused,failed}_profile_samples` with a `sample_type` attribute formatted as `type:unit`. Custom receivers should call `ProfileSampleCountsByType` before passing profiles downstream, where the data can be mutated.

### Profiles development version on OTLP [^core-10]

In Collector 0.163.0, OTLP Profiles exporters send the development version of their compiled-in schema. The OTLP receiver treats absent version metadata as the initial development version and rejects malformed, repeated, or unsupported versions before decoding the payload.

### Profiles strings on OTLP/gRPC [^core-10]

In Collector 0.163.0, the OTLP/gRPC Profiles client sends resource and scope attribute strings as dictionary references on the wire, matching the OTLP/HTTP client.

### UTF-8 handling in pdata requests [^core-11]

Collector 0.166.0 adds `ValidateUTF8`, `RejectInvalidUTF8`, and `SanitizeUTF8` to the pdata OTLP `ExportRequest` types for all four signals. They respectively check all strings, remove and count invalid signal items, or replace invalid byte sequences with U+FFFD.

### Unsigned integers in pdata hashes [^core-10]

In Collector 0.164.0, Go callers can use `xhash.WithUint64(v)` to avoid a signed conversion and preserve the hash produced by `xhash.WithValue(pcommon.NewValueInt(int64(v)))` within that release.

### pdata byte copy behavior [^core-09]

Starting in Collector 0.162.0, byte values copied by `pcommon.Value.CopyTo` have independent backing arrays. This also applies to byte values copied through `pcommon.Map.CopyTo` and `pcommon.Slice.CopyTo`.

### pdata hash API location [^core-09]

Collector 0.162.0 moves the pdata hashing APIs from Contrib to Core under `xpdata`.

### pdata hash compatibility [^core-10]

All `xpdata/xhash` values change in Collector 0.163.0. Recompute any stored hashes before comparing them with hashes from the new version.

### pdata protobuf nesting limit [^core-11]

Collector 0.165.0 enforces a recursion depth limit of 100 when pdata unmarshals protobuf `AnyValue`, `ArrayValue`, `KeyValueList`, and `KeyValue` values.

## Source batch attributions

[^aug-stable]: `2026-08-stable`.
[^collector-0157]: `collector-0.157.0`.
[^core-09]: `2026-09-open-telemetry-opentelemetry-collector-release-notes`.
[^contrib-09]: `2026-09-open-telemetry-opentelemetry-collector-contrib-release-notes`.
[^contrib-10]: `2026-10-open-telemetry-opentelemetry-collector-contrib-release-notes`.
[^core-10]: `2026-10-open-telemetry-opentelemetry-collector-release-notes`.
[^core-11]: `2026-11-open-telemetry-opentelemetry-collector-release-notes`.
[^contrib-11]: `2026-11-open-telemetry-opentelemetry-collector-contrib-release-notes`.
