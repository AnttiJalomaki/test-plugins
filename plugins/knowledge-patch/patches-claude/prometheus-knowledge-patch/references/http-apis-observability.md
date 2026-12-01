# HTTP APIs and Observability

## API responses and discovery

### UTF-8 label names in the label-values API

(3.0.0)

Starting in 3.0.1, the label-values endpoint accepts UTF-8 label names in its URL path.

### Rules API pagination token

(3.1.0)

Read the next-page token from `groupNextToken` in the list-rules response. Update clients that look for the old literal JSON key `groupNextToken:omitempty`.

### Query result series limit

(3.2.0)

Set `limit` on `/api/v1/query` or `/api/v1/query_range` to cap the number of returned series.

```http
GET /api/v1/query?query=up&limit=10
```

### Server identity and time in the status API

(3.2.0)

The status API reports the server node and its current time.

### Scrape pools for dropped targets

(3.3.0)

Each entry in `data.droppedTargets` from `/api/v1/targets` now includes a `scrapePool` field. Clients can use it to identify which scrape pool a dropped target came from.

### Caching HTTP API responses by origin

(3.5.0)

HTTP API responses include `Vary: Origin`, allowing shared caches to keep responses for different request origins separate.

### Loaded TSDB block metadata

(3.6.0)

Use `GET /api/v1/status/tsdb/blocks` to inspect metadata for the blocks the TSDB currently has loaded.

### Feature discovery API

(3.9.0)

Call `GET /api/v1/features` to discover which features a Prometheus server supports.

### TSDB statistics limit

(3.9.0)

When setting `limit` on `GET /api/v1/status/tsdb`, use a value no higher than `10000`. The cap applies to the cardinality statistics returned by that endpoint.

### HTTP API OpenAPI specification

(3.10.0)

Fetch `GET /api/v1/openapi.yaml` for the HTTP API's OpenAPI 3.2 specification.

### Readiness response header

(3.10.0)

The `/-/ready` endpoint includes `X-Prometheus-Stopping` in the `NotReady` state.

### Self-metrics status API

(3.12.0)

Call `GET /api/v1/status/self_metrics` to retrieve the server’s own current metrics as JSON.

### Empty relabel values in the configuration API

(3.13.2-3.14.0)

`/api/v1/status/config` preserves explicit `separator: ""` and `replacement: ""` entries in the reported relabeling configuration.

### Duration expressions in the AST API

(3.12.0)

The `/parse_ast` response includes duration expressions, allowing API clients to inspect calculated selector ranges.

## Experimental search

### Experimental search API

(3.13.0)

The HTTP API adds experimental endpoints for searching metric names, label names, and label values.

### Search API result limits

(feature-flags)

Enable `--enable-feature=search-api` for fuzzy matching and filtering. The `--web.search.max-limit` cap defaults to `10000`, rejects larger explicit `limit` values with HTTP 400, and clamps the default response limit of `100` to the cap. A cap of `0` removes the limit on explicit requests.

### Experimental search batch size

(2026-11-prometheus-prometheus-release-notes)

The experimental search endpoints clamp `batch_size` to `1000`.

### Search across remote-read storage

(2026-11-prometheus-prometheus-release-notes)

Search responses warn when a participating remote-read backend lacks search support, so results can omit series from that backend.

### Search label-value limits

(2026-11-prometheus-prometheus-release-notes)

With `limit` set, `/api/v1/search/label_values` returns the lexically smallest matching label values.

## Query statistics, accounting, and cost

### Query statistics parameter values

(3.13.2-3.14.0)

Use `stats=true` or `stats=all` on `/api/v1/query` and `/api/v1/query_range`. Other values still enable basic statistics with a deprecation warning in 3.14.0 and will be rejected in the next major release.

### Query storage sample counts

(3.13.0)

Query statistics now report `samplesRead` for samples read from storage, and the engine exports `prometheus_engine_query_samples_read_total`. Request `stats=all` with `--enable-feature=promql-per-step-stats` to get `samplesReadPerStep`. `totalQueryableSamples` can count a reused sample in multiple range-vector windows.

### Per-step sample counts

(feature-flags)

For a range-vector function evaluated over multiple steps, `totalQueryableSamplesPerStep` counts the full window at each step, the same basis used by `prometheus_engine_query_samples_total`. `samplesReadPerStep` counts the full first window and then only points absent from the previous step's window.

### Sample accounting in range queries

(3.13.0)

When `end` falls between steps, subqueries stop at the parent query’s last evaluation step, correcting `peakSamples` and accounting against `query.max-samples`. Functions such as `predict_linear()` over a range vector pinned with `@` now count `totalQueryableSamples` correctly after the first step.

### Subqueries in query statistics

(2026-11-prometheus-prometheus-release-notes)

`TotalSamples` and `TotalSamplesPerStep` now include samples evaluated by subqueries and exclude the materialized subquery output. For range queries, `SamplesRead` also includes reads from subqueries pinned with `@`.

### Histogram samples in query limits

(3.8.0)

PromQL counts histogram samples when enforcing its sample limit, so histogram-heavy queries can reach the limit sooner.

### Experimental query cost controls

(2026-11-prometheus-prometheus-release-notes)

Enable `--enable-feature=query-cost` for query cost estimates, actual cost reporting, and configurable execution limits.

## Metrics and dashboards

### Notification errors count affected alerts

(3.1.0)

`prometheus_notifications_errors_total` increases by the number of alerts affected by a notification error. A failed batch containing five alerts adds five to the counter.

### Rule evaluation duration sum

(3.1.0)

The rule-group metric with suffix `rule_group_last_rule_duration_sum_seconds` reports the sum of individual rule evaluation times during the group's last evaluation.

### Go mutex wait metric

(3.1.0)

Prometheus exposes `go_sync_mutex_wait_total_seconds_total` to track cumulative Go mutex wait time in seconds.

### Cluster label in the Prometheus mixin

(3.3.0)

Set `clusterLabel` in the mixin configuration when cluster identity uses a different label name.

```jsonnet
local mixin = import 'mixin.libsonnet';
mixin + { _config+:: { clusterLabel: 'k8s_cluster' } }
```

### Stale series in the TSDB head

(3.6.0)

Query `prometheus_tsdb_head_stale_series` to monitor the number of stale series in the current TSDB head.

### Deprecated remote-write metrics

(3.7.0)

Update dashboards and alerts to use these replacements. The queue timestamp accounts for relabeling.

- `prometheus_remote_storage_samples_in_total` → `prometheus_wal_watcher_records_read_total{type="samples"}` and `prometheus_remote_storage_samples_dropped_total`
- `prometheus_remote_storage_histograms_in_total` → `prometheus_wal_watcher_records_read_total{type=~".*histogram_samples"}` and `prometheus_remote_storage_histograms_dropped_total`
- `prometheus_remote_storage_exemplars_in_total` → `prometheus_wal_watcher_records_read_total{type="exemplars"}` and `prometheus_remote_storage_exemplars_dropped_total`
- `prometheus_remote_storage_highest_timestamp_in_seconds` → `prometheus_remote_storage_queue_highest_timestamp_seconds`

### Removed Remote Write 2.0 metadata metrics

(2026-11-prometheus-prometheus-release-notes)

Remote Write 2.0 queues no longer expose `prometheus_remote_storage_metadata_total`, `prometheus_remote_storage_metadata_failed_total`, `prometheus_remote_storage_metadata_retried_total`, or `prometheus_remote_storage_metadata_bytes_total`. Check dashboards and alerts that use them.

### Stable remote-write dashboard UID

(3.8.0-update-2)

The Prometheus mixin assigns a fixed UID to its remote-write dashboard, so dashboard links can use the same UID across imports.

### Self-monitoring histograms

(3.9.0)

PromQL, rule evaluation, service discovery, and scraping expose native histograms alongside their existing summaries. For notification latency, use the new histogram `prometheus_notifications_latency_histogram_seconds`.

### Out-of-order sample lag

(3.9.0)

The `prometheus_tsdb_sample_ooo_delta` histogram records how far out of order samples arrive, in seconds, for both accepted and rejected samples.

### Alertmanager notification metric labels

(3.10.0)

`prometheus_notifications_dropped_total`, `prometheus_notifications_queue_capacity`, and `prometheus_notifications_queue_length` now carry an `alertmanager` label. Update queries that expect one series to aggregate across Alertmanagers where appropriate.

### Remote-write batch duration

(3.11.0)

`prometheus_remote_storage_sent_batch_duration_seconds` now includes time spent sending the request. Account for the timing change when comparing batch latency across the upgrade.

### Native histogram counts in the TSDB head

(3.13.2-3.14.0)

Monitor the number of native histogram series and buckets in the head with `prometheus_tsdb_head_native_histogram_series` and `prometheus_tsdb_head_native_histogram_buckets`, respectively.

### Remote-read concurrency wait metric

(2026-11-prometheus-prometheus-release-notes)

The native histogram `prometheus_remote_read_handler_gate_wait_duration_seconds` measures time spent waiting for remote-read concurrency slots, including waits canceled before a slot opens.

## Profiling and tracing

### On-demand wall-time profiling

(3.10.0; 3.12.0)

Request `GET /debug/pprof/fgprof` to collect an on-demand wall-time profile, which includes time spent waiting (3.10.0). The `fgprof` endpoint accepts one profile at a time; wait for the active collection to finish before requesting another (3.12.0).

### Query log trace correlation

(3.11.0)

With tracing enabled, the query log includes `traceID` alongside `spanID` for correlation with distributed traces.
