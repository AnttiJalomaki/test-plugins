# Remote Storage and OTLP

## Remote-write transport, validation, and metadata

### Remote-write HTTP/2 defaults off

(3-migration)

Prometheus 3 disables HTTP/2 for outgoing remote write by default. To retain HTTP/2, set `enable_http2: true` on the corresponding `remote_write` entry.

```yaml
remote_write:
  - url: https://receiver.example/api/v1/write
    enable_http2: true
```

### Random-IP DNS resolution for remote write

(3.1.0)

Remote write can optionally resolve a destination hostname by choosing a random IP from the DNS answers.

### Remote Write 2.0 receiver

(3.8.0)

The receiver follows the Remote Write 2.0-rc.4 specification, which calls the created timestamp (CT) the start timestamp (ST).

### Malformed native histograms over remote write

(3.7.0)

The remote-write receiver returns HTTP `400` for malformed native histograms, so senders can treat them as invalid requests.

### Too-old native histograms over Remote Write 2.0

(3.11.0)

The Remote Write 2.0 histogram write path returns HTTP `400` for `ErrTooOldSample`, so senders can treat the rejection as permanent.

### Remote-write Snappy size limit

(3.12.0)

The remote-write receiver rejects Snappy-compressed requests whose declared decoded size exceeds 32 MB. Keep batches within that limit after decompression.

### Remote-write queue configuration validation

(3.12.0)

Prometheus rejects invalid `queue_config` settings under `remote_write` when it loads the configuration.

### Remote Write 2.0 metadata

(3.2.0)

Remote Write 2.0 propagates metric units and avoids sending invalid metadata for metrics that have no metadata.

### WAL metadata for Remote Write 2.0

(feature-flags)

Enable `--enable-feature=metadata-wal-records` to send WAL-backed per-series metadata with Remote Write 2.0.

### WAL metadata in Agent mode

(2026-11-prometheus-prometheus-release-notes)

Prometheus Agent now supports `--enable-feature=metadata-wal-records`.

### Type and unit labels over Remote Write 2.0

(3.7.0)

With `--enable-feature=type-and-unit-labels`, Remote Write 2.0 includes type and unit labels on outgoing time series.

### Type and unit labels on remote-write receive

(3.9.0-update-2)

The remote-write receiver avoids creating duplicate labels when `--enable-feature=type-and-unit-labels` is enabled.

### Histogram start timestamps over Remote Write 2.0

(3.13.2-3.14.0)

Remote Write 2.0 now forwards histogram start timestamps.

### Custom-bucket native histogram transport

(3.7.0)

Federation can carry native histograms with custom buckets. Remote Write 1.0 skips these histograms and logs a warning.

### Classic histogram conversion for remote write

(2026-11-prometheus-prometheus-release-notes)

Set the experimental `convert_nhcb_to_classic` option for a remote-write receiver that needs classic histograms in place of native histograms with custom buckets.

```yaml
remote_write:
  - url: https://receiver.example/api/v1/write
    convert_nhcb_to_classic: true
```

### Debug logging for failed Remote Write 2.0 requests

(2026-09-prometheus-prometheus-release-notes)

Use the remote-write `failed_request_logging` setting to log failed Remote Write 2.0 requests at debug level.

### Remote Write 2.x samples without metadata

(2026-11-prometheus-prometheus-release-notes)

The receiver counts samples and histograms ingested without metadata in `prometheus_api_remote_write_without_metadata_appended_samples_total` even with `metadata-wal-records` disabled.

## Remote-read contracts and federation

### TSDB selector contract

(3.0-migration)

TSDB-compatible backends, including third-party `remote_read` implementations, must return only series that match the requested selectors. Returning unmatched series can produce undefined behavior.

### Native histogram validation in remote read

(3.9.0)

Prometheus validates native histograms returned by remote-read backends before using them.

### Float native histograms in federation

(2026-10-prometheus-prometheus-release-notes)

Prometheus 3.13.4 fixes corruption of float native histogram samples served by federation.

## Azure remote-write authentication

### System-assigned Azure managed identity

(3.5.0)

Set an empty `client_id` in a remote-write entry’s Azure AD managed identity configuration to use the system-assigned identity.

```yaml
azuread:
  managed_identity:
    client_id: ""
```

### Azure Workload Identity for remote write

(3.7.0)

Remote write can use Azure Workload Identity to authenticate to a receiver.

### Azure federated token file for remote write

(3.13.2-3.14.0)

Remote write with Azure Workload Identity reads the token from the path in `AZURE_FEDERATED_TOKEN_FILE`.

### Custom Azure AD token scopes for remote write

(3.9.0)

Azure AD authentication for remote write accepts a custom token scope for receivers that require a resource-specific scope.

### Azure Monitor certificate authentication

(3.13.0)

Remote write supports certificate-based authentication for ingesting data into an Azure Monitor Workspace.

## AWS SigV4 authentication

### FIPS endpoints for SigV4

(3.8.0)

Set `use_fips_sts_endpoint` in the `sigv4` block to use a FIPS endpoint for AWS STS calls.

```yaml
sigv4:
  use_fips_sts_endpoint: true
```

### External IDs for SigV4

(3.11.0)

Set `external_id` in the HTTP client's `sigv4` block when the AWS role being assumed requires an STS external ID.

```yaml
sigv4:
  role_arn: arn:aws:iam::123456789012:role/prometheus-writer
  external_id: prometheus-writer
```

### SigV4 AssumeRole session settings

(2026-09-prometheus-prometheus-release-notes)

The `sigv4` block for remote write and Alertmanager supports `session_name` and `tags` for STS AssumeRole sessions. It also exposes the signing service through `service_name`.

```yaml
sigv4:
  role_arn: arn:aws:iam::123456789012:role/prometheus-writer
  session_name: prometheus-writer
```

## OTLP name translation and attributes

### OTLP translation without UTF-8 escaping

(3.0.0)

Use `NoUTF8EscapingWithSuffixes` to preserve UTF-8 in the OTLP receiver’s translated names while keeping metric suffixes.

```yaml
otlp:
  translation_strategy: NoUTF8EscapingWithSuffixes
```

### Colons in OTLP metric names

(3.0.0)

The OTLP receiver preserves colons in metric names when generating names with suffixes.

### Untranslated OTLP names and attributes

(3.4.0)

The OTLP receiver can preserve metric names and attributes as sent. Select the no-translation strategy when queries need to use the original names.

### OTLP underscore escaping without suffixes

(3.6.0)

Set `otlp.translation_strategy` to `UnderscoreEscapingWithoutSuffixes` to keep underscore escaping while omitting generated type and unit suffixes.

```yaml
otlp:
  translation_strategy: UnderscoreEscapingWithoutSuffixes
```

### OTLP attribute names with underscores

(3.7.0)

Version 3.7.0 changed underscore translation for labels derived from OTLP attributes. Version 3.7.1 restores the `key_` prefix for names that start with a single underscore and preserves consecutive underscores.

### Reserved OTLP metric-name attribute

(3.10.0)

The OTLP receiver filters out attributes named `__name__` to prevent duplicate labels. Use a different attribute name to keep the value available as a label.

### OTLP attribute name collisions

(3.13.2-3.14.0)

OTLP translation warns when distinct attribute names such as `k8s.pod.name` and `k8s_pod_name` sanitize to the same label. Track these warnings with `prometheus_api_otlp_translation_warnings_total` by `category`.

### Bulk OTLP resource attribute promotion

(3.5.0)

Set `promote_all_resource_attributes` to promote OTLP resource attributes to metric labels. List any attributes to exclude from promotion in `ignore_resource_attributes`.

```yaml
otlp:
  promote_all_resource_attributes: true
  ignore_resource_attributes: [process.pid, service.instance.id]
```

### OTLP instrumentation scope labels

(3.6.0)

Set `otlp.promote_scope_metadata` to expose instrumentation scope metadata as labels on ingested metrics. Queries can then filter or group metrics by scope.

```yaml
otlp:
  promote_scope_metadata: true
```

### OTLP type and unit labels

(3.6.0)

With `--enable-feature=type-and-unit-labels`, the OTLP receiver adds the `__type__` and `__unit__` labels from metric metadata.

### OTLP metric metadata and units

(3.1.0)

The OTLP receiver now converts metric metadata during ingestion. It also accepts colons in non-standard units.

### OTLP defaults in 3.4.2

(3.4.0)

Starting in 3.4.2, the receiver applies its default configuration when `prometheus.yml` omits the `otlp:` block.

## OTLP resource information and metadata persistence

### OTLP identifying attributes in `target_info`

(3.1.0)

The OTLP receiver retains identifying attributes on `target_info`, making them available in queries against that metric.

### OTLP `target_info` sample coverage

(3.6.0)

The OTLP receiver generates `target_info` samples between the earliest and latest sample timestamps for each resource. This extends coverage for queries that join against `target_info` when a resource's metrics arrive with different timestamps.

### Duplicate OTLP target information

(3.8.0)

The OTLP receiver deduplicates `target_info` samples with the same timestamp for the same series.

### OTLP metadata persistence

(3.9.0)

The OTLP receiver writes metric metadata to disk only when `--enable-feature=metadata-wal-records` is enabled.

## OTLP temporality, histograms, and exemplars

### OTLP delta temporality

(3.2.0)

Start Prometheus with `--enable-feature=otlp-deltatocumulative` to ingest OTLP delta metrics as cumulative series. Prometheus keeps the totals in memory per series, discards them for inactive series, and starts accumulation from zero after a restart.

### Direct OTLP delta ingestion and querying

(3.4.0; feature-flags)

The OTLP receiver can ingest delta metrics as sent; each stored delta represents the change over the reporting interval (3.4.0).

Enable `--enable-feature=otlp-native-delta-ingestion` with `otlp-deltatocumulative` disabled. The receiver ignores `StartTimeUnixNano` and assigns the `unknown` metadata type, so calculate a per-second rate by summing deltas over a multiple of the collection interval and dividing by the window in seconds (feature-flags).

```promql
sum_over_time(delta_metric[10m]) / 600
```

### Federating native OTLP deltas

(feature-flags-update-2)

Match the federation scrape interval to the delta ingestion interval to avoid miscounting samples. Add a temporality label when queries need to distinguish delta series from cumulative series.

### OTLP explicit histograms as native histograms

(3.4.0)

The OTLP receiver can convert explicit bucket histograms to native histograms with custom buckets. Enable the conversion feature to ingest them as native histograms while retaining their explicit bucket boundaries.

### Zero samples from OTLP start times

(3.7.0)

With `--enable-feature=created-timestamp-zero-ingestion`, the OTLP receiver can write zero-valued samples to the TSDB at the metric start times.

### OTLP sum ingestion

(3.10.0)

Version 3.10.0 fixes a case where ingesting OTLP sum metrics could silently lose samples.

### OTLP metrics without datapoints

(2026-09-prometheus-prometheus-release-notes)

A metric with no datapoints no longer causes Prometheus to abort ingestion of the rest of the OTLP payload.

### OTLP histogram exemplars

(3.11.0)

Ingested exemplars are associated with the corresponding parts of the OTLP histogram.

### Future-dated OTLP exemplars

(2026-11-prometheus-prometheus-release-notes)

The OTLP receiver drops exemplars dated more than ten minutes in the future so they cannot block subsequent exemplars for that series.

### OTLP exemplar trace labels

(2026-11-prometheus-prometheus-release-notes)

When a filtered exemplar attribute named `trace_id` or `span_id` collides with the exemplar's trace or span ID, the receiver keeps the trace context and retains the exemplar.

## OTLP request and tracing configuration

### Gzip OTLP request limits

(3.12.0)

The OTLP write endpoint enforces a size limit on the decompressed body of gzip-encoded requests.

### Insecure OTLP HTTP tracing

(3.11.0)

Use 3.11.1 or later if your OTLP HTTP tracing configuration sets `insecure: true`. Version 3.11.0 can fail to start with that setting.
