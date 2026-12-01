# Outputs and Integrations

## Forward metadata and log groups

### Forward metadata default in 5.0.4 (5.0-guide)

Starting in 5.0.4, the `forward` output defaults `retain_metadata_in_forward_mode` to `true`, which embeds event metadata in an extended MessagePack payload that Fluentd receivers reject. Set it to `false` when sending to Fluentd.

```yaml
pipeline:
  outputs:
    - name: forward
      match: "*"
      host: fluentd-host
      port: 24224
      retain_metadata_in_forward_mode: false
```

### Forward metadata per upstream node (5.0.4)

The `forward` output honors `retain_metadata_in_forward_mode` in an upstream node's configuration, so metadata retention can be set for each destination.

### Forward acknowledgment token format (5.0.9)

The `forward` output sends chunk acknowledgment tokens as base64-encoded 128-bit identifiers.

### Forward log groups with dynamic tags in 5.2.0 [^november-notes]

The `forward` output preserves log groups when it uses dynamic tags.

## HTTP and telemetry export

### HTTP PUT output (4.2.0)

The `http` output can send records using HTTP `PUT`.

### HTTP PATCH output in 5.1.5 [^october-notes]

The `http` output can send records using HTTP `PATCH`.

### OAuth 2.0 client credentials on HTTP outputs (5.0-guide)

Set `oauth2.enable on` on the `http` output to enable client-credentials token acquisition. It supports `basic`, `post`, and `private_key_jwt` client authentication.

### OpenTelemetry output request signing (4.1.0)

The `opentelemetry` output can authenticate requests using AWS Signature Version 4 (SigV4).

### Output compression (4.0.0)

The `opentelemetry` output adds Zstandard compression. The `http` output adds Zstandard and Snappy.

### OpenTelemetry output metric datapoint limit in 5.1.2 [^september-notes]

The `opentelemetry` output supports a maximum datapoint count for exported metrics.

### OpenTelemetry metric age cutoff in 5.1.3 [^october-notes]

The `opentelemetry` output can filter out metrics older than a configured age before export.

### Prometheus remote-write stale metric cutoff in 5.1.2 [^september-notes]

The `prometheus_remote_write` output applies a one-hour cutoff when expiring stale metrics.

## Cloud object storage and compression

### S3 Parquet output (4.1.0)

The `s3` output can write Parquet files. It also supports Zstandard (`zstd`) compression.

### Cloud output compression (5.0-guide)

Kinesis Data Streams supports `gzip`, `zstd`, and `snappy`. Kinesis Data Firehose and S3 add `snappy`, and the `azure_blob` output adds `zstd` transfer compression.

### GCS buffering across tags in 5.1.2 [^september-notes]

Enable `unify_tag` in a `gcs` output to buffer records from all tags matched by that output into the same file.

```yaml
unify_tag: true
```

### GCS upload file size in 5.1.3 [^october-notes]

Use `total_file_size` on the `gcs` output to set the size of files buffered for upload.

### GCS Parquet compression in 5.1.2 [^september-notes]

The `gcs` output supports compression for Parquet files.

### GCS Application Default Credentials in 5.1.2 [^september-notes]

The `gcs` output can obtain credentials through Application Default Credentials (ADC).

### GCS Workload Identity Federation in 5.1.2 [^september-notes]

The `gcs` output can authenticate using Workload Identity Federation.

### Record timestamps in GCS objects in 5.2.1 [^november-notes]

The `gcs` output writes record timestamps to its uploaded objects.

## Log and analytics services

### Kusto managed identity (4.0.0)

The `azure_kusto` output supports Azure managed identity authentication.

### OTLP metadata in the Splunk output (4.0.0)

The `splunk` output supports OTLP metadata when forwarding records.

### Splunk HEC event timestamps in 5.1.2 [^september-notes]

Set `time_key` in the `splunk` output to the record field that provides the HEC event timestamp. For records with a timestamp field called `event_time`, add this setting to the output.

```yaml
time_key: event_time
```

### Loki structured metadata from maps (4.0.0)

Use `structured_metadata_map_keys` in the `loki` output to promote the entries of a record map into structured metadata. For example, select a top-level map named `metadata` with `structured_metadata_map_keys $metadata`.

### InfluxDB tag key lists (5.0.4)

The `influxdb` output reads `tag_keys` as a single string containing space-separated record keys to write as tags.

```yaml
pipeline:
  outputs:
    - name: influxdb
      match: '*'
      tag_keys: 'host region'
```

### Stackdriver project IDs in 1.6 [^upgrade-notes]

The `stackdriver` output switches the monitored resource’s `project_id` to the project ID string. Update Cloud Logging queries that filter on the old numeric project number.

### Elasticsearch document type in 1.5 [^upgrade-notes]

The `es` output changes its default `type` from `flb_type` to `_doc`. Elasticsearch 5.6 through 6.1 require a type without a leading underscore, so set `type flb_type` explicitly for those versions.

### Partial bulk successes in 5.1.2 [^september-notes]

The `es` and `opensearch` outputs handle bulk responses containing a mix of successful and failed operations.

### Missing CloudWatch log streams (5.0.9)

The CloudWatch Logs output treats a missing log stream as a permanent failure for the current chunk and evicts the stale stream state.

### CloudLogs output in 5.1.3 [^october-notes]

Use the `arvancloud_cloudlogs` output to send logs to CloudLogs.

### Chronicle API output in 5.1.5 [^october-notes]

The `chronicle` output can send logs through the Chronicle API.

## Kafka serialization and shutdown

### Empty Avro maps in 5.0.10 [^september-notes]

The `kafka` output accepts empty maps in records when the corresponding Avro schema field has type `map`.

### Protobuf with Kafka Schema Registry in 5.1.3 [^october-notes]

The `kafka` output supports Protobuf serialization with Kafka Schema Registry.

### Infinite Kafka shutdown grace in 5.1.2 [^september-notes]

The `kafka` output honors an infinite shutdown grace period when configured.

## Vivo exporter endpoints and payloads

### Vivo exporter API and groups (4.2.0)

The Vivo exporter uses endpoints under `/api/v1/` and supports groups.

### Vivo exporter internal metrics path in 4.2 [^upgrade-notes]

Update scrapers that query the Vivo exporter’s internal metrics to use `/api/v1/internal/metrics`.

### Compressed OTLP JSON in the Vivo exporter in 5.2.0 [^november-notes]

The Vivo exporter can send compressed OTLP JSON.

## Output thresholds and throttling

### Exit output thresholds (4.0.0)

The `exit` output can stop Fluent Bit after an elapsed time (`time_count`, in seconds) or a record count (`record_count`). This output sets a 30-second limit.

```ini
[OUTPUT]
    Name       exit
    Match      *
    time_count 30
```

### Output throttling in 5.2.0 [^november-notes]

Fluent Bit adds throttling support for output plugins.

[^november-notes]: Source batch: `2026-11-fluent-fluent-bit-release-notes`.
[^october-notes]: Source batch: `2026-10-fluent-fluent-bit-release-notes`.
[^september-notes]: Source batch: `2026-09-fluent-fluent-bit-release-notes`.
[^upgrade-notes]: Source batch: `upgrade-notes`.
