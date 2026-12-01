# Remote I/O and Authentication

## Remote-write protocol and metadata

### Remote Write 2.0 receiver

The receiver follows the Remote Write 2.0-rc.4 specification, which calls the created timestamp (CT) the start timestamp (ST). (3.8.0)

### Remote Write 2.0 metadata

Remote Write 2.0 propagates metric units and avoids sending invalid metadata for metrics that have no metadata. (3.2.0)

### WAL metadata for Remote Write 2.0

Enable `--enable-feature=metadata-wal-records` to send WAL-backed per-series metadata with Remote Write 2.0. (feature-flags)

### Histogram start timestamps over Remote Write 2.0

Remote Write 2.0 now forwards histogram start timestamps. (3.13.2-3.14.0)

### Remote Write 2.x samples without metadata

The receiver counts samples and histograms ingested without metadata in `prometheus_api_remote_write_without_metadata_appended_samples_total` even with `metadata-wal-records` disabled. (2026-11-prometheus-prometheus-release-notes)

### Type and unit labels in remote write

With `--enable-feature=type-and-unit-labels`, Remote Write 2.0 includes type and unit labels on outgoing time series. (3.7.0)

The remote-write receiver avoids creating duplicate labels when `--enable-feature=type-and-unit-labels` is enabled. (3.9.0-update-2)

### Custom-bucket native histogram transport

Federation can carry native histograms with custom buckets. Remote Write 1.0 skips these histograms and logs a warning. (3.7.0)

### Classic histogram conversion for remote write

Set the experimental `convert_nhcb_to_classic` option for a remote-write receiver that needs classic histograms in place of native histograms with custom buckets. (2026-11-prometheus-prometheus-release-notes)

```yaml
remote_write:
  - url: https://receiver.example/api/v1/write
    convert_nhcb_to_classic: true
```

## Requests, queues, and transport

### Remote-write HTTP/2 defaults off

Prometheus 3 disables HTTP/2 for outgoing remote write by default. To retain HTTP/2, set `enable_http2: true` on the corresponding `remote_write` entry. (3-migration)

```yaml
remote_write:
  - url: https://receiver.example/api/v1/write
    enable_http2: true
```

### Random-IP DNS resolution for remote write

Remote write can optionally resolve a destination hostname by choosing a random IP from the DNS answers. (3.1.0)

### Remote-write queue configuration validation

Prometheus rejects invalid `queue_config` settings under `remote_write` when it loads the configuration. (3.12.0)

### Remote-write Snappy size limit

The remote-write receiver rejects Snappy-compressed requests whose declared decoded size exceeds 32 MB. Keep batches within that limit after decompression. (3.12.0)

### Malformed native histograms over remote write

The remote-write receiver returns HTTP `400` for malformed native histograms, so senders can treat them as invalid requests. (3.7.0)

### Too-old native histograms over Remote Write 2.0

The Remote Write 2.0 histogram write path returns HTTP `400` for `ErrTooOldSample`, so senders can treat the rejection as permanent. (3.11.0)

### Debug logging for failed Remote Write 2.0 requests

Use the remote-write `failed_request_logging` setting to log failed Remote Write 2.0 requests at debug level. (2026-09-prometheus-prometheus-release-notes)

## Remote-write monitoring migrations

### Deprecated remote-write metrics

Update dashboards and alerts to use these replacements. The queue timestamp accounts for relabeling. (3.7.0)

- `prometheus_remote_storage_samples_in_total` → `prometheus_wal_watcher_records_read_total{type="samples"}` and `prometheus_remote_storage_samples_dropped_total`
- `prometheus_remote_storage_histograms_in_total` → `prometheus_wal_watcher_records_read_total{type=~".*histogram_samples"}` and `prometheus_remote_storage_histograms_dropped_total`
- `prometheus_remote_storage_exemplars_in_total` → `prometheus_wal_watcher_records_read_total{type="exemplars"}` and `prometheus_remote_storage_exemplars_dropped_total`
- `prometheus_remote_storage_highest_timestamp_in_seconds` → `prometheus_remote_storage_queue_highest_timestamp_seconds`

### Removed Remote Write 2.0 metadata metrics

Remote Write 2.0 queues no longer expose `prometheus_remote_storage_metadata_total`, `prometheus_remote_storage_metadata_failed_total`, `prometheus_remote_storage_metadata_retried_total`, or `prometheus_remote_storage_metadata_bytes_total`. Check dashboards and alerts that use them. (2026-11-prometheus-prometheus-release-notes)

### Remote-write batch duration

`prometheus_remote_storage_sent_batch_duration_seconds` now includes time spent sending the request. Account for the timing change when comparing batch latency across the upgrade. (3.11.0)

## Remote read and federation

### TSDB selector contract

TSDB-compatible backends, including third-party `remote_read` implementations, must return only series that match the requested selectors. Returning unmatched series can produce undefined behavior. (3.0-migration)

### Native histogram validation in remote read

Prometheus validates native histograms returned by remote-read backends before using them. (3.9.0)

### Remote-read concurrency wait metric

The native histogram `prometheus_remote_read_handler_gate_wait_duration_seconds` measures time spent waiting for remote-read concurrency slots, including waits canceled before a slot opens. (2026-11-prometheus-prometheus-release-notes)

### Float native histograms in federation

Prometheus 3.13.4 fixes corruption of float native histogram samples served by federation. (2026-10-prometheus-prometheus-release-notes)

## OAuth2, Azure, and redirected credentials

### JWT bearer OAuth2 grants

OAuth2 token requests can use a JWT assertion as the authorization grant under RFC 7523 §3.1. (3.8.0)

### System-assigned Azure managed identity

Set an empty `client_id` in a remote-write entry’s Azure AD managed identity configuration to use the system-assigned identity. (3.5.0)

```yaml
azuread:
  managed_identity:
    client_id: ""
```

### Azure Workload Identity

Remote write can use Azure Workload Identity to authenticate to a receiver. (3.7.0)

Remote write with Azure Workload Identity reads the token from the path in `AZURE_FEDERATED_TOKEN_FILE`. (3.13.2-3.14.0)

### Custom Azure AD token scopes for remote write

Azure AD authentication for remote write accepts a custom token scope for receivers that require a resource-specific scope. (3.9.0)

### Azure Monitor certificate authentication

Remote write supports certificate-based authentication for ingesting data into an Azure Monitor Workspace. (3.13.0)

### Credentials on cross-host redirects

Prometheus strips Authorization credentials and configured headers when following redirects to a different host. If scraping, remote read or write, alerting, or service discovery needs authentication at the destination, configure its URL directly. (3.13.0)

## AWS SigV4

### FIPS endpoints for SigV4

Set `use_fips_sts_endpoint` in the `sigv4` block to use a FIPS endpoint for AWS STS calls. (3.8.0)

```yaml
sigv4:
  use_fips_sts_endpoint: true
```

### External IDs for SigV4

Set `external_id` in the HTTP client's `sigv4` block when the AWS role being assumed requires an STS external ID. (3.11.0)

```yaml
sigv4:
  role_arn: arn:aws:iam::123456789012:role/prometheus-writer
  external_id: prometheus-writer
```

### SigV4 AssumeRole session settings

The `sigv4` block for remote write and Alertmanager supports `session_name` and `tags` for STS AssumeRole sessions. It also exposes the signing service through `service_name`. (2026-09-prometheus-prometheus-release-notes)

```yaml
sigv4:
  role_arn: arn:aws:iam::123456789012:role/prometheus-writer
  session_name: prometheus-writer
```

## Alertmanager delivery and relabeling

### Alertmanager version floor

Prometheus 3 requires Alertmanager 0.16.0 or later and uses the v2 API. Change explicit `api_version: v1` settings under `alerting.alertmanagers` to `api_version: v2`. (3.0-migration)

### Alertmanager notification batch size

Set `--alertmanager.notification-batch-size=128` on Prometheus to send at most 128 alerts in each batch to Alertmanager. (3.4.0)

### Independent Alertmanager send loops

Prometheus runs independent Alertmanager send loops so that a slow send need not stall delivery through the other loops. (3.10.0)

### Alert drop decisions after relabeling

Prometheus takes alert relabeling into account when deciding which alerts to treat as dropped. This matters when relabeling filters alerts before delivery to Alertmanager. (3.3.0-update-2)

### Alert relabeling per Alertmanager configuration

A label change in an Alertmanager configuration's `alert_relabel_configs` applies only to alerts sent through that configuration. Subsequent Alertmanager configurations start with the original labels. (3.7.0)

### Notification errors count affected alerts

`prometheus_notifications_errors_total` increases by the number of alerts affected by a notification error. A failed batch containing five alerts adds five to the counter. (3.1.0)

### Alertmanager notification metric labels

`prometheus_notifications_dropped_total`, `prometheus_notifications_queue_capacity`, and `prometheus_notifications_queue_length` now carry an `alertmanager` label. Update queries that expect one series to aggregate across Alertmanagers where appropriate. (3.10.0)
