# Mappings, Time Series, and Observability

## Mapping definitions, source, and field limits

### Mapping metadata restrictions

In 9.0.0, metadata field definitions no longer accept `type`, `fields`, `copy_to`, or `boost`. The `mode` attribute in the `_source` mapping has no effect.

### Mapping limits

**9.3.0.** `index.mapping.nested_parents.limit` separately limits nested parent mappings, and the nested fields limit rises to 100. Overlong field names can be ignored during indexing.

### Nested fields in time-series indices

**9.1.0.** Mappings for indices with `index.mode: time_series` can contain `nested` fields.

### Nested mappings with disabled subobjects

In 9.5.0, mappings can define `nested` fields beneath objects configured with `subobjects: false`.

### Synthetic source behavior

**9.1.0.** Enabling synthetic source also enables synthetic recovery source by default. Field types that parse arrays ignore `synthetic_source_keep: arrays`.

### Synthetic source for normalized keywords

In 9.3.0, `keyword` fields with a normalizer support native synthetic `_source`.

### Flattened field mappings

**9.4.0.** A `flattened` mapping can use `properties` to give selected subfields explicit types. Flattened fields also support passthrough for mapped subfields and an option to preserve leaf arrays accurately.

### Term queries on unindexed flattened fields

In 9.5.0, `term` queries can match a `flattened` field with `index: false`.

### `pattern_text` mapping type

**9.2.0.** The `pattern_text` field mapping is available in technical preview.

### Disabling pattern text templating

The `index.mapping.pattern_text.disable_templating` setting is registered in 9.2.2. Set it to `true` to disable templating for `pattern_text` fields in an index.

### Ignored dynamic array paths

In 9.1.6 and 9.2.0, `_ignored` records the full field path when a dynamic array field is ignored. Use the full path when querying for those entries. [Release note reference](https://github.com/elastic/elasticsearch/pull/136315)

### Runtime fields and index sorting

In 9.4.3, a runtime field cannot shadow a field used for index sorting.

### Explicit WKT dimensions

**9.1.0.** WKT geometry accepts explicit Z and M dimension markers, as in `POINT Z (1 2 3)`.

### Geometry nesting depth

Versions 9.4.8 and 9.5.5 enforce a maximum nesting depth when constructing geometries. Flatten deeply nested geometry collections if they exceed the limit. [Release note](https://github.com/elastic/elasticsearch/pull/160004)

*Batch attribution: 2026-10-elasticsearch-release-notes.*

## Time-series and LogsDB storage, identity, and routing

### LogsDB sort and routing fields

**9.0.0.** LogsDB accepts explicit index sort settings. Set `index.logsdb.route_on_sort_fields: true` to use the configured sort fields for shard routing.

### Doc-values skippers

**9.3.0.** Set `index.mapping.use_doc_values_skipper: true` to add sparse indexes to fields configured with `index: false` and `doc_values: true`. The 9.3 release notes give a `false` default for standard indices and `true` for time-series indices, which use skippers for `@timestamp`, dimensions, and `_tsid`. In 9.4, LogsDB also enables the setting by default.

Set `index.mapping.use_doc_values_skipper` to `false` to disable skippers on a time-series index.

### Text norms in LogsDB and time-series indices

In 9.2.0, `text` fields in LogsDB and time-series indices have norms disabled by default.

### Time-series document identity

**9.4.0.** New time-series indices use synthetic `_id` values and disable sequence numbers. Update-by-query and delete-by-query disable optimistic concurrency control for indices without sequence numbers.

### Optimistic concurrency in time-series indices

Set `index.disable_sequence_numbers: false` in the time-series index template if your writes require optimistic concurrency control. When sequence numbers are disabled, index, update, and delete requests using `if_seq_no` fail, and searches with `seq_no_primary_term=true` return sentinel sequence numbers.

### Deleting time-series documents by synthetic ID

Version 9.4.6 fixes silently skipped deletes on time-series indices with synthetic `_id` values. [Release note](https://github.com/elastic/elasticsearch/pull/156903)

*Batch attribution: 2026-09-elasticsearch-release-notes.*

### Replica consistency with sequence numbers disabled

Versions 9.4.8 and 9.5.5 fix replica divergence on indices with `index.disable_sequence_numbers: true`. [Release note](https://github.com/elastic/elasticsearch/pull/158870)

*Batch attribution: 2026-10-elasticsearch-release-notes.*

### Time-series codec default

New time-series indices in 9.5.0 use the ES95 doc-values codec by default. To opt out for a new index, set `index.time_series.es95_codec.enabled: false` in its settings or index template.

### Time-series codec compatibility

In 9.4.0, time-series indices with synthetic document IDs support `index.codec: best_compression`.

### Time-series routing opt-out

In 9.2.0, an index setting can disable the `index.dimensions` strategy for shard routing and `_tsid` generation. [Release note reference](https://github.com/elastic/elasticsearch/pull/135673)

### IP field mapping in time-series indices

In 9.4.9 and 9.5.6, `ip` fields in `time_series` indices honor the mapping's `index` and `doc_values` flags. [Release note](https://github.com/elastic/elasticsearch/pull/161299)

*Batch attribution: 2026-11-elasticsearch-release-notes.*

## Columnar indices

### Columnar index modes

In 9.5.0, `columnar` and `logsdb_columnar` are in technical preview. They flatten object mappings, reconstruct source from doc values by default, and preserve array order. The LogsDB variant supplies an `@timestamp` mapping and sorts on `host.name` and `@timestamp` when present.

```http
PUT /columnar-events
{"settings":{"index.mode":"columnar"}}
```

### Columnar field constraints

In columnar mappings, set `doc_values.multi_value: false` to reject multiple values or `doc_values.nullability: false` to reject missing fields and explicit nulls.

### Columnar source storage

In 9.5.0, columnar modes default to doc-values-only storage for non-text fields. `text` fields require an explicit mapping and are indexed by default, and Enterprise deployments can select the `columnar_stored` source mode to store a prebuilt columnar representation.

### Columnar unsigned integer queries

In 9.5.4, queries on columnar `unsigned_long` fields can fall back to doc values. A field mapped as `{"type":"unsigned_long","index":false,"doc_values":true}` can be queried through those values. [Release note](https://github.com/elastic/elasticsearch/pull/158545)

*Batch attribution: 2026-09-elasticsearch-release-notes.*

## OpenTelemetry metrics, histograms, and ingestion

### OTel metrics field limit

**9.0.0.** The field limit for OTel metrics indices increases to 10,000.

### OTLP metrics ingestion

**9.2.0.** The `/_otlp/v1/metrics` endpoint accepts OTLP metrics in technical preview.

### Native histogram mappings

**9.3.0.** Map native OpenTelemetry distributions as `{"type": "exponential_histogram"}`. ES|QL supports `PERCENTILES`, `AVG`, `MIN`, `MAX`, and `SUM` on this field type, and time-series data streams also support a dedicated T-digest histogram metric.

### OTLP histogram mapping

The OTLP metrics endpoint uses `exponential_histogram` by default in 9.4.0.

### Time-series metric temporality

In 9.5.0, OTLP counters and histograms can use cumulative or delta temporality. ES|QL `TS` queries honor the stored temporality, downsampling preserves it, and other ingestion paths can identify the dimension carrying it with `index.time_series.temporality_field`.

### OTLP ingestion defaults

In 9.5.0, OTLP logs and traces are enabled by default. In 9.3.8 and 9.4.4, OTLP number data points that omit a value are ignored.

### OTLP metrics writer privileges

In 9.2.1, a writer can send metrics to `/_otlp/v1/metrics` with `create_doc` and `auto_configure` privileges on the destination. [Release note reference](https://github.com/elastic/elasticsearch/pull/137325)

### Oversized time-series protobuf requests

Versions 9.4.7 and 9.5.4 guard time-series protobuf ingestion against oversized requests. Split an oversized payload into smaller requests. [Release note](https://github.com/elastic/elasticsearch/pull/157968)

*Batch attribution: 2026-09-elasticsearch-release-notes.*

### OTLP metric identity and empty units

In 9.5.7, an empty unit on an OTLP metric is omitted from the time-series identifier, `_tsid`. [Release note](https://github.com/elastic/elasticsearch/pull/163955)

*Batch attribution: 2026-11-elasticsearch-release-notes.*

## PromQL and Prometheus APIs

### PromQL in ES|QL

**9.4.0.** `PROMQL` is a technical-preview source command. Name the result column before the parenthesized expression to reference it later in the pipeline.

```esql
PROMQL index=k8s-downsampled start="2026-02-17T08:00:00Z" end="2026-02-17T09:00:00Z" step=30m avg_bytes=(avg(rate(network.total_bytes_in[30m])))
| SORT avg_bytes DESC, step
```

### Prometheus-compatible REST APIs

**9.4.0.** The Prometheus plugin is enabled by default, and its REST endpoints are in technical preview. Under `/_prometheus/api/v1`, use `POST /write` for remote-write payloads, `GET /query` for instant vectors, `GET /series` for matching label sets, and `GET /labels` for label names. The `/query_range` endpoint accepts `query`, `start`, `end`, `step`, and an optional `index`, and returns a Prometheus matrix.

### PromQL duration parameters

In 9.4.0, PromQL query durations accept parameters, so clients can vary durations without rewriting the expression.

### PromQL native histograms

In 9.5.0, PromQL can query `exponential_histogram` fields with `increase()`, `sum()`, `histogram_quantile()`, `histogram_avg()`, `histogram_count()`, and `histogram_sum()`.

### Prometheus endpoints and index defaults

In 9.4.2, PromQL and Prometheus discovery default to `metrics-*` when no index is specified. In 9.5.0, the Prometheus API adds `GET /_prometheus/api/v1/metadata` and `GET /_prometheus/api/v1/status/buildinfo`.

### Prometheus HTTP inputs

In 9.5.0, PromQL query and discovery endpoints accept form-encoded POST requests when security and HTTP TLS are enabled. Prometheus remote write can route data using the `data_stream` label.

### PromQL on nanosecond timestamps

In 9.5.1, PromQL can query indices whose timestamp field is mapped as `date_nanos`.

### PromQL union

In 9.5.0, PromQL supports the top-level `or` set operator, such as `process_cpu_seconds_total or node_cpu_seconds_total`.

### Prometheus remote write protocol

Use remote write 1.0 payloads with `POST /_prometheus/api/v1/write`. Versions 9.4.8 and 9.5.5 reject remote write 2.0 requests. [Release note](https://github.com/elastic/elasticsearch/pull/159987)

*Batch attribution: 2026-10-elasticsearch-release-notes.*

## Query logging and operational metrics

### Query logging coverage

In 9.4.0, query logging covers `_search`, ES|QL, EQL, and SQL.

### Query log fields

In 9.4.3, query logging can capture request filters for ES|QL, SQL, and EQL. In 9.5.0, ES|QL and SQL query logging also supports query parameters.

### Count API statistics groups

In 9.5.0, assign Count API requests to a statistics group with `stats`, for example `GET /events/_count?stats=event-counts`.

### Dense vector off-heap statistics

In 9.1.0, Nodes Stats and Index Stats report off-heap memory statistics for dense vectors. [Release note reference](https://github.com/elastic/elasticsearch/pull/126704)
