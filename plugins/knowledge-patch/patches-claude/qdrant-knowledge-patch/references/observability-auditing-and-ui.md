# Observability, Auditing, and Web UI

## Audit logs and request tracing

### Audit logging

(1.17.0) Use audit logging to track API operations that require authentication or authorization.

### Reading and querying audit logs

(1.17.1) The 1.17.1 build includes a preview API for reading audit log entries.

(1.18.0) The audit log API aggregates entries from all nodes and supports filtering by time range or any field value. Entries include the timestamp, API method, authentication type, access result, and client details.

### Request tracing IDs and headers

(1.17.1) Audit log entries include the request tracing ID, so operators can correlate entries with request traces.

(1.18.0) Supply the audit log's tracing ID on a request using the `x-request-id`, `x-tracing-id`, or `traceparent` header.

(1.19.1) Keep request tracing IDs at or below 256 bytes, counting every encoded byte of multibyte characters.

### Audit log output

(2026-10-qdrant-qdrant-release-notes) Set `audit.output` to `stdout` or `stderr` to send audit events to a process stream. The default is `file`. [Audit log output](https://qdrant.tech/documentation/security/#audit-log-output)

```yaml
audit:
  output: stdout
```

### Audit logs and telemetry

(1.18.0-update-2) Telemetry and metrics report the audit log configuration and data size. Calls to telemetry endpoints are excluded from the audit log.

## Metrics and telemetry

### Per-collection API metrics

(1.17.1) The 1.17.1 build includes preview support for Prometheus metrics broken down by collection.

(1.18.0) Scrape `/metrics?per_collection=true` to add the `collection` label to `rest_responses_*` and `grpc_responses_*` metrics for request counts, failure counts, and response durations.

### Dedicated metrics port

(1.17.0-update-2) Serve `/metrics` on a dedicated HTTP port so internal monitoring can scrape a separate listener.

### CPU core usage metric

(1.19.1) Scrape `cpu_cores_used` from `/metrics` to monitor CPU usage in cores.

### Indexed-only exclusion metric at zero

(1.16.2) The server now exports `collection_indexed_only_excluded_points` even when the count is zero, so monitoring can distinguish a zero count from a missing series.

### Vector count metric with no vectors

(1.16.2) `collections_vector_total` now reports positive zero when there are no vectors. Exact-text metric checks may need to account for the change from `-0.0`.

### Snapshot metrics at zero

(1.16.3) The server now emits `snapshot_creation_running`, `snapshot_recovery_running`, and `snapshot_created_total` when their values are zero, so monitoring can distinguish zero from a missing series.

### Cluster-wide telemetry

(1.17.0) Call `/cluster/telemetry` to see telemetry for all peers, including cluster operations such as leader elections, resharding, and shard transfers.

### Telemetry timeout

(1.16.3) Telemetry honors its timeout when fetching shard statistics.

### Optimization errors in telemetry

(1.16.3) Telemetry now reports optimization errors correctly when an optimizer panics.

### Effective resources in telemetry

(1.19.0-update-2) Telemetry reports effective CPU, RAM, and disk resources, accounting for cgroup limits where applicable.

### gRPC response timing

(1.19.0-update-2) gRPC responses can now include request timing.

### Snapshot telemetry with collection-scoped tokens

(2026-11-qdrant-qdrant-release-notes) Starting in 1.20.1, a collection-scoped JWT sees snapshot telemetry only for collections it can access. [Snapshot telemetry scope](https://github.com/qdrant/qdrant/pull/11477)

## Memory and optimization monitoring

### Collection memory monitoring

(1.18.0) Open the **Memory** tab on the collection detail page or use the collection memory API. Both report disk, RAM, and OS page cache usage for vectors, payloads, and indexes, summed across the cluster.

### TurboQuant heap memory reporting

(1.18.1) Heap memory reports now account for TurboQuant usage that earlier releases undercounted.

### Segment optimization monitoring

(1.17.0) Call `/collections/{collection_name}/optimizations` for current status and details of ongoing and past segment optimizations across the cluster. In the Web UI, open the collection's Optimizations tab to see the timeline and inspect individual tasks and their durations.

## Snapshot progress and operational logs

### Snapshot download logs

(1.16.3) Snapshot download logs now include the elapsed time and download speed.

### Snapshot transfer progress

(1.18.2) A new snapshot transfer reports its own progress from the start.

### Shard transfer monitoring

(2026-10-qdrant-qdrant-release-notes) In 1.19.2, use the `collection_shard_transfer_failed` metric to track transfer failures. The snapshot transfer comment reports bytes transferred and the transfer rate. [Failure metric](https://github.com/qdrant/qdrant/pull/7714) · [Transfer comment](https://github.com/qdrant/qdrant/pull/10813)

### Slow operations during shard WAL recovery

(1.18.2) Shard write-ahead log (WAL) recovery now logs slow operations so operators can diagnose recovery delays.

### Log time zone

(2026-10-qdrant-qdrant-release-notes) Set the `TZ` environment variable to control the time zone used for log timestamps. The default is UTC. [Log timestamps](https://github.com/qdrant/qdrant/pull/11118)

## Web UI collection workflows

### Collection creation command preview

(1.17.0-update-2) The Web UI's Create Collection dialog previews the exact command it will run.

### Web UI point search

(1.17.0) Use the collection's point search to find points similar to an existing point, filter by payload values, or look up a point by ID.

### Web UI resharding

(1.17.0) In managed cloud deployments, collections can be resharded from the Web UI.

### Web UI resharding progress

(1.19.0-update-2) The Web UI displays progress for ongoing resharding operations.

### Web UI payload index management

(1.19.0-update-2) Use the Web UI to manage payload indexes and their configuration.

### Web UI bulk collection deletion

(1.19.0-update-2) Select multiple collections in the Web UI to delete them together.

### Web UI collection metadata

(1.19.0-update-2) View and edit collection metadata in the Web UI.

### High-contrast theme

(github-releases) The Web UI bundled with 1.18.0 includes a high-contrast theme.
