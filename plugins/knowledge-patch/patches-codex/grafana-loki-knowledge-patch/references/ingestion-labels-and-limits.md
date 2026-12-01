# Ingestion, Labels, and Limits

## Backfills, labels, and structured metadata

### Per-tenant time sharding (3.4.0)

For backfills that would otherwise hit the out-of-order ingestion window, set the following in the tenant's limits. Loki adds a synthetic `__time_shard__` label and splits streams into time windows of half `max_chunk_age`, normally one hour.

```yaml
shard_streams:
  time_sharding_enabled: true
```

### Structured metadata extraction and sanitization

(3.4.0) Configure extraction per tenant to add fields to structured metadata as logs arrive. Sources can be stream labels, existing structured metadata keys, or keys parsed from JSON or logfmt log lines.

(3.4.0-update-2) The distributor sanitizes structured metadata at ingestion. Check the stored metadata when choosing field names for query filters.

### Retention matching on discovered service names (3.4.0-update-2)

Loki applies retention matching and usage tracking to push requests with the discovered `service_name` label in place. Per-stream retention selectors can match that label even when the client omits it.

### Log-level discovery and normalization

(3.5.0) Automatic log-level discovery can find a level field nested inside a JSON log line.

(3.6.0-update-2) Automatic log-level detection normalizes `Information` to `info`. Use `info` when filtering by the detected value. [Level normalization](https://github.com/grafana/loki/issues/18195)

### Truncated line identifiers (3.6.0)

The distributor marks truncated log lines with an identifier so the shortened entries can be recognized downstream. [Truncation marker](https://github.com/grafana/loki/issues/18262)

## OTLP mapping, overrides, and errors

### OTLP stream labels and tenant overrides

(3.4.0) Loki's default OTLP mapping promotes the `deployment.environment.name` resource attribute to a stream label.

(3.6.0-update-2) Loki applies the global OTLP configuration to a tenant’s configuration only when that tenant’s OTLP settings are updated in the overrides. [OTLP override behavior](https://github.com/grafana/loki/issues/19213)

### OTLP error responses (3.4.0)

Loki writes protobuf status messages for OTLP ingestion errors. Decode the status from the response body when handling a failed export.

## Distributor limits and ingestion policies

### Uncompressed push size limit and default

(3.6.0) The distributor can cap the size of a received message after decompression. Account for the uncompressed payload when sizing batches from clients that compress pushes. [Receive size limit](https://github.com/grafana/loki/issues/16915)

(upgrade-guide) The distributor's uncompressed receive-size limit defaults to 100 MB. [Upgrade guide](https://grafana.com/docs/loki/latest/setup/upgrade/#distributor-max-receive-limits-for-uncompressed-bytes)

### Empty push requests (3.4.0)

The distributor returns HTTP `422 Unprocessable Content` for a push request with no streams.

### Distributor enforcement and rejection details

(3.5.0) The distributor can enforce ingestion limits. Use dry-run mode to evaluate the checks without rejecting pushes on that basis. [Distributor dry-run mode](https://github.com/grafana/loki/issues/16754)

(3.5.0) Distributor rate-limit reasons identify the affected stream by its labels, so operators can match a rejection to the stream that sent the data.

### Ingestion policy mapping and push logging

(3.5.0-update-2) Loki can map streams to ingestion policies and supports a global policy. It logs when more than one policy matches the same stream. [Stream mapping](https://github.com/grafana/loki/issues/15982) · [Global policy](https://github.com/grafana/loki/issues/16439) · [Overlapping matches](https://github.com/grafana/loki/issues/16321)

(3.6.0) Loki merges default ingestion policy mappings with tenant-specific mappings. With `log_push_request` enabled, distributor push logs identify the ingestion policy. [Mapping merge](https://github.com/grafana/loki/pull/18926) · [Push logging](https://github.com/grafana/loki/issues/18712)

### Per-policy required labels and stream limits

(3.5.0-update-2) Set required stream labels per ingestion policy to enforce different label requirements on different sets of streams. [Per-policy label enforcement](https://github.com/grafana/loki/issues/16182)

(3.6.0) Ingester stream limits can be overridden per ingestion policy. [Stream limit overrides](https://github.com/grafana/loki/pull/18994)

### Policy blocking and error attribution

(3.5.0-update-2) Loki can block ingestion for streams assigned to a policy. A blocked push can return HTTP `260`. [Policy blocking](https://github.com/grafana/loki/issues/16203) · [HTTP 260 handling](https://github.com/grafana/loki/issues/16387)

(3.7.0) Errors for blocked ingestion or enforced labels include the resolved policy. Use it to identify which policy rejected a stream. [Resolved policy errors](https://github.com/grafana/loki/issues/19826)

### Ingestion reporting by policy (3.5.0-update-2)

The `received_bytes` metric includes a `policy` label for breaking down received traffic by ingestion policy. Reporting of observed resource and metadata labels also accounts for the policy. [Received bytes](https://github.com/grafana/loki/issues/16056) · [Resource and metadata labels](https://github.com/grafana/loki/issues/16189)

### Tenant applied-limits API (3.6.0)

The applied-limits endpoint reports the effective limits for a tenant and returns defaults for an unknown tenant. An allowlist can filter the returned limits. [Endpoint](https://github.com/grafana/loki/issues/17101) · [Default limits](https://github.com/grafana/loki/issues/17942) · [Allowlist](https://github.com/grafana/loki/issues/18521)

### Simulated distributor latency (3.5.0-update-2)

The distributor can add artificial latency when testing the ingestion path. [Distributor latency simulation](https://github.com/grafana/loki/issues/16733)

## Kafka and distributed ingest limits

### Kafka tenant topics and removed distributor write paths

(3.5.0) Loki's Kafka ingestion path supports separate topics per tenant. [Tenant topic support](https://github.com/grafana/loki/issues/15977)

(3.6.0) The distributor stops writing to the Kafka metadata topic and removes the tenant-topic tee. Review any consumers that relied on those distributor writes. [Metadata topic](https://github.com/grafana/loki/issues/17525) · [Tenant-topic tee](https://github.com/grafana/loki/pull/19082)

### Kafka startup without a committed offset (3.4.0-update-2)

Loki starts reading from the beginning of a Kafka partition when there is no committed offset.

### Tenant rate limits and partition stream limits

(3.5.0-update-2) The `ingest-limits` service can enforce a tenant's ingestion rate across the deployment. [Global tenant rate limiting](https://github.com/grafana/loki/issues/16727)

(3.6.0-update-2) The ingest-limits service enforces the maximum stream count for each partition synchronously. A partition can reject new streams as soon as its limit is reached. [Partition stream limits](https://github.com/grafana/loki/issues/17527)

### Ingest-limits Kafka and cache settings

(3.6.0) The ingest-limits service reads its Kafka topic and consumer group from its own configuration and exposes a configurable eviction interval. [Kafka configuration](https://github.com/grafana/loki/issues/17831) · [Eviction interval](https://github.com/grafana/loki/issues/17808)

(3.6.0-update-2) The ingest-limits configuration can disable the cache used for partition consumers. [Cache setting](https://github.com/grafana/loki/issues/17318)

### Ingest-limits readiness and failover (3.6.0-update-2)

Ingest-limits reports readiness once all its partitions are ready. The limits frontend can fail over to another zone. [Partition readiness](https://github.com/grafana/loki/issues/18092) · [Cross-zone failover](https://github.com/grafana/loki/pull/17408)

### Kafka latency histograms (3.6.0-update-2)

Kafka read and write latency histograms can be enabled for deployments that need latency distributions. [Histogram setting](https://github.com/grafana/loki/issues/17089)

## Aggregated metrics and patterns

### Aggregated metric streams and local configuration

(3.5.0) The distributor exempts aggregated metric streams from label enforcement. The querier accepts aggregated metric queries only from Logs Drilldown.

(3.4.0-update-2) The bundled `loki-local-config.yaml` enables metric aggregation.

### Pattern persistence, filtering, and log levels

(3.6.0) Enable pattern persistence to store patterns as aggregated metrics. Logs Drilldown can query those persisted patterns. [Feature flag](https://github.com/grafana/loki/issues/18285) · [Persisted pattern queries](https://github.com/grafana/loki/pull/17980)

(3.6.0) The pattern ingester supports volume-based filtering and attaches the detected log level as structured metadata when pushing patterns. [Volume filtering](https://github.com/grafana/loki/pull/18838) · [Detected level](https://github.com/grafana/loki/issues/16924)

### Pattern push retries and shutdown draining

(2026-11-grafana-loki-release-notes) Loki 3.7.11 retries pattern pushes that return HTTP `429` or `5xx` and drops pushes that return other `4xx` responses. [Push retry handling](https://github.com/grafana/loki/issues/26670)

(2026-11-grafana-loki-release-notes) Loki 3.7.11 drains buffered pattern aggregation pushes on shutdown. [Buffer draining](https://github.com/grafana/loki/issues/26674)

## WAL recovery

### Ingester WAL recovery (2026-10-grafana-loki-release-notes)

Loki 3.7.9 preserves record order during concurrent appends to the ingester’s write-ahead log (WAL), preventing a failure that could make the WAL unrecoverable. [WAL ordering fix](https://github.com/grafana/loki/issues/25125)
