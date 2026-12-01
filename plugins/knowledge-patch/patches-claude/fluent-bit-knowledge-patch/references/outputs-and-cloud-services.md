# Outputs and Cloud Services

## Forward interoperability and payloads

### Forward metadata default in 5.0.4[^batch-1]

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

### Forward metadata per upstream node[^batch-2]

The `forward` output honors `retain_metadata_in_forward_mode` in an upstream node's configuration, so metadata retention can be set for each destination.

### Forward acknowledgment token format[^batch-3]

The `forward` output sends chunk acknowledgment tokens as base64-encoded 128-bit identifiers.

### Forward log groups with dynamic tags in 5.2.0[^batch-4]

The `forward` output preserves log groups when it uses dynamic tags.

## HTTP methods and export compression

### HTTP PUT output[^batch-5]

The `http` output can send records using HTTP `PUT`.

### HTTP PATCH output in 5.1.5[^batch-6]

The `http` output can send records using HTTP `PATCH`.

### Output compression[^batch-7]

The `opentelemetry` output adds Zstandard compression. The `http` output adds Zstandard and Snappy.

### Cloud output compression[^batch-1]

Kinesis Data Streams supports `gzip`, `zstd`, and `snappy`. Kinesis Data Firehose and S3 add `snappy`, and the `azure_blob` output adds `zstd` transfer compression.

## OpenTelemetry and Prometheus metric export limits

### OpenTelemetry output metric datapoint limit in 5.1.2[^batch-8]

The `opentelemetry` output supports a maximum datapoint count for exported metrics.

### OpenTelemetry metric age cutoff in 5.1.3[^batch-6]

The `opentelemetry` output can filter out metrics older than a configured age before export.

### Prometheus remote-write stale metric cutoff in 5.1.2[^batch-8]

The `prometheus_remote_write` output applies a one-hour cutoff when expiring stale metrics.

## S3 files and uploader backpressure

### S3 Parquet output[^batch-9]

The `s3` output can write Parquet files. It also supports Zstandard (`zstd`) compression.

### S3 uploader cooldowns and spool backpressure in 5.2.1[^batch-4]

The `s3` output persists uploader cooldowns and propagates backpressure from its spool.

## Google Cloud Storage buffering, files, and authentication

### GCS buffering across tags in 5.1.2[^batch-8]

Enable `unify_tag` in a `gcs` output to buffer records from all tags matched by that output into the same file.

```yaml
unify_tag: true
```

### GCS upload file size in 5.1.3[^batch-6]

Use `total_file_size` on the `gcs` output to set the size of files buffered for upload.

### GCS Parquet compression in 5.1.2[^batch-8]

The `gcs` output supports compression for Parquet files.

### Record timestamps in GCS objects in 5.2.1[^batch-4]

The `gcs` output writes record timestamps to its uploaded objects.

### GCS Application Default Credentials in 5.1.2[^batch-8]

The `gcs` output can obtain credentials through Application Default Credentials (ADC).

### GCS Workload Identity Federation in 5.1.2[^batch-8]

The `gcs` output can authenticate using Workload Identity Federation.

## Cloud destinations and stream failures

### Kusto managed identity[^batch-7]

The `azure_kusto` output supports Azure managed identity authentication.

### Missing CloudWatch log streams[^batch-3]

The CloudWatch Logs output treats a missing log stream as a permanent failure for the current chunk and evicts the stale stream state.

### CloudLogs output in 5.1.3[^batch-6]

Use the `arvancloud_cloudlogs` output to send logs to CloudLogs.

### Chronicle API output in 5.1.5[^batch-6]

The `chronicle` output can send logs through the Chronicle API.

## Splunk event metadata and timestamps

### OTLP metadata in the Splunk output[^batch-7]

The `splunk` output supports OTLP metadata when forwarding records.

### Splunk HEC event timestamps in 5.1.2[^batch-8]

Set `time_key` in the `splunk` output to the record field that provides the HEC event timestamp. For records with a timestamp field called `event_time`, add this setting to the output.

```yaml
time_key: event_time
```

## Loki metadata and InfluxDB tags

### Loki structured metadata from maps[^batch-7]

Use `structured_metadata_map_keys` in the `loki` output to promote the entries of a record map into structured metadata. For example, select a top-level map named `metadata` with `structured_metadata_map_keys $metadata`.

### InfluxDB tag key lists[^batch-2]

The `influxdb` output reads `tag_keys` as a single string containing space-separated record keys to write as tags.

```yaml
pipeline:
  outputs:
    - name: influxdb
      match: '*'
      tag_keys: 'host region'
```

## Elasticsearch, OpenSearch, and Stackdriver compatibility

### Elasticsearch document type in 1.5[^batch-10]

The `es` output changes its default `type` from `flb_type` to `_doc`. Elasticsearch 5.6 through 6.1 require a type without a leading underscore, so set `type flb_type` explicitly for those versions.

### Partial bulk successes in 5.1.2[^batch-8]

The `es` and `opensearch` outputs handle bulk responses containing a mix of successful and failed operations.

### Stackdriver project IDs in 1.6[^batch-10]

The `stackdriver` output switches the monitored resource’s `project_id` to the project ID string. Update Cloud Logging queries that filter on the old numeric project number.

## Kafka serialization and shutdown

### Empty Avro maps in 5.0.10[^batch-8]

The `kafka` output accepts empty maps in records when the corresponding Avro schema field has type `map`.

### Protobuf with Kafka Schema Registry in 5.1.3[^batch-6]

The `kafka` output supports Protobuf serialization with Kafka Schema Registry.

### Infinite Kafka shutdown grace in 5.1.2[^batch-8]

The `kafka` output honors an infinite shutdown grace period when configured.

## Vivo exporter API and telemetry

### Vivo exporter API and groups[^batch-5]

The Vivo exporter uses endpoints under `/api/v1/` and supports groups.

### Vivo exporter internal metrics path in 4.2[^batch-10]

Update scrapers that query the Vivo exporter’s internal metrics to use `/api/v1/internal/metrics`.

### Compressed OTLP JSON in the Vivo exporter in 5.2.0[^batch-4]

The Vivo exporter can send compressed OTLP JSON.

## Output throttling

### Output throttling in 5.2.0[^batch-4]

Fluent Bit adds throttling support for output plugins.

[^batch-1]: 5.0-guide.
[^batch-2]: 5.0.4.
[^batch-3]: 5.0.9.
[^batch-4]: 2026-11-fluent-fluent-bit-release-notes.
[^batch-5]: 4.2.0.
[^batch-6]: 2026-10-fluent-fluent-bit-release-notes.
[^batch-7]: 4.0.0.
[^batch-8]: 2026-09-fluent-fluent-bit-release-notes.
[^batch-9]: 4.1.0.
[^batch-10]: upgrade-notes.
