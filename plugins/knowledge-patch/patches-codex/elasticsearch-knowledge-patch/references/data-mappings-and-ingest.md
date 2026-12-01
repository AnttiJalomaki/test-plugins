# Data Streams, Mappings, and Ingest

## Failure stores and rejected writes

### Data-stream failure stores

*Attribution: 8.19.0.*

A data stream can retain documents rejected by ingest pipelines or mapping conflicts in a separate failure store. Enable it in an index template for new streams or through the data stream options endpoint for an existing stream, then query it with the `::failures` selector.

```http
PUT _index_template/my-template
{
  "index_patterns": ["logs-test-*"],
  "data_stream": {},
  "template": {
    "data_stream_options": {
      "failure_store": { "enabled": true }
    }
  }
}

PUT _data_stream/logs-test-apache/_options
{
  "failure_store": { "enabled": true }
}

POST logs-test-*::failures/_search

POST _query
{
  "query": "FROM logs-test-*::failures"
}
```

### Failure-store retention

*Attribution: 9.1.0.*

Failure-store indices have a default retention period and their own lifecycle configuration. You can manage their retention independently of the data stream's regular backing indices.

### Failure-store defaults

*Attribution: 9.2.0.*

Failure stores are enabled by default for newly created `logs-*-*`, OpenTelemetry, and APM data streams. When an invalid document is written to the failure store, the indexing response is HTTP `201 Created` with `"failure_store": "used"`.

### Failure-store document recovery

*Attribution: 9.2.0.*

Use the `recover_failure_document` ingest processor to recover the original document from a failure-store record for remediation.

### Failure stores and indexing backpressure

In 9.3.5 and 9.4.1, indexing backpressure exceptions bypass the failure store. Producers must handle the write rejection directly.

### Time-series failure stores and invalid timestamps

*Attribution: 2026-11-elasticsearch-release-notes.*

Versions 9.4.9 and 9.5.6 fix cases where a document with an invalid timestamp bypassed the time-series data stream's configured failure store. [Release note](https://github.com/elastic/elasticsearch/pull/161117)

### Document source in parse errors

*Attribution: 9.0.0.*

The create, index, update, and bulk APIs include document source in parse errors by default. Pass `?include_source_on_error=false` to omit the source from those errors.

### Expanded document size limit

*Attribution: 9.1.0.*

Indexing enforces a document size limit that accounts for document expansion. A document can hit the limit even when its serialized request body is small.

### Bulk document parse failures

In 9.1.9, 9.2.2, and 9.2.3, a document parse failure in a bulk request with an ingest pipeline is reported on the individual item.

## Log streams and index modes

### LogsDB sort and routing fields

*Attribution: 9.0.0.*

LogsDB accepts explicit index sort settings. Set `index.logsdb.route_on_sort_fields: true` to use the configured sort fields for shard routing.

### Child-stream writes

*Attribution: 9.2.0.*

Enabling `streams` requires that there be no conflicting indices. Once enabled, indexing requests must target child streams.

### Log data streams

*Attribution: 9.4.0.*

Log streams support the `logs.otel` and `logs.ecs` types. The `::failures` selector works in cross-cluster search, and LogsDB enables doc-values skippers by default.

### Logs stream request options

In 9.2.2, logs streams reject a pipeline in the bulk request body. In 9.3.1, logs stream writes accept the `include_source_on_error` request parameter.

### Data stream index modes

Starting in 9.1.0, `GET /_data_stream/<name>` reports the data stream’s index mode. [Release note reference](https://github.com/elastic/elasticsearch/pull/122486)

### Settings for the next data stream backing index

*Attribution: 2026-11-elasticsearch-release-notes.*

In 9.4.9 and 9.5.6, `GET /_data_stream/<name>` reports the effective index mode and settings for the next backing index. Explicit requests to unset settings are honored. [Release note](https://github.com/elastic/elasticsearch/pull/161250)

### Auto-sharding for lookup data streams

In 9.0.5 and 9.1.1, data streams in lookup index mode are excluded from auto-sharding. [Release note reference](https://github.com/elastic/elasticsearch/pull/131429)

### Rollover into time-series index mode

*Attribution: 2026-11-elasticsearch-release-notes.*

Versions 9.4.9 and 9.5.6 reject a rollover that would migrate a data stream from a non-standard index mode to `time_series`. [Release note](https://github.com/elastic/elasticsearch/pull/161992)

## Columnar and flattened mappings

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

*Attribution: 2026-09-elasticsearch-release-notes.*

In 9.5.4, queries on columnar `unsigned_long` fields can fall back to doc values. A field mapped as `{"type":"unsigned_long","index":false,"doc_values":true}` can be queried through those values. [Release note](https://github.com/elastic/elasticsearch/pull/158545)

### Flattened field mappings

*Attribution: 9.4.0.*

A `flattened` mapping can use `properties` to give selected subfields explicit types. Flattened fields also support passthrough for mapped subfields and an option to preserve leaf arrays accurately.

### Term queries on unindexed flattened fields

In 9.5.0, `term` queries can match a `flattened` field with `index: false`.

### Nested mappings with disabled subobjects

In 9.5.0, mappings can define `nested` fields beneath objects configured with `subobjects: false`.

## Time-series identity, routing, and storage

### Time-series document identity

*Attribution: 9.4.0.*

New time-series indices use synthetic `_id` values and disable sequence numbers. Update-by-query and delete-by-query disable optimistic concurrency control for indices without sequence numbers.

### Deleting time-series documents by synthetic ID

*Attribution: 2026-09-elasticsearch-release-notes.*

Version 9.4.6 fixes silently skipped deletes on time-series indices with synthetic `_id` values. [Release note](https://github.com/elastic/elasticsearch/pull/156903)

### Replica consistency with sequence numbers disabled

*Attribution: 2026-10-elasticsearch-release-notes.*

Versions 9.4.8 and 9.5.5 fix replica divergence on indices with `index.disable_sequence_numbers: true`. [Release note](https://github.com/elastic/elasticsearch/pull/158870)

### Time-series backfills

In 9.5.0, enable the cluster setting `data_stream.past_tsdb_index_creation_enabled: true` to let bulk `create` writes create missing backing indices for past timestamps within the data stream's eligible write window. The setting defaults to `false`, and timestamps outside that window remain ineligible for backfill.

### Time-series routing opt-out

In 9.2.0, an index setting can disable the `index.dimensions` strategy for shard routing and `_tsid` generation. [Release note reference](https://github.com/elastic/elasticsearch/pull/135673)

### Time-series codec default

New time-series indices in 9.5.0 use the ES95 doc-values codec by default. To opt out for a new index, set `index.time_series.es95_codec.enabled: false` in its settings or index template.

### Time-series codec compatibility

In 9.4.0, time-series indices with synthetic document IDs support `index.codec: best_compression`.

### Nested fields in time-series indices

*Attribution: 9.1.0.*

Mappings for indices with `index.mode: time_series` can contain `nested` fields.

### IP field mapping in time-series indices

*Attribution: 2026-11-elasticsearch-release-notes.*

In 9.4.9 and 9.5.6, `ip` fields in `time_series` indices honor the mapping's `index` and `doc_values` flags. [Release note](https://github.com/elastic/elasticsearch/pull/161299)

### Oversized time-series protobuf requests

*Attribution: 2026-09-elasticsearch-release-notes.*

Versions 9.4.7 and 9.5.4 guard time-series protobuf ingestion against oversized requests. Split an oversized payload into smaller requests. [Release note](https://github.com/elastic/elasticsearch/pull/157968)

## Field mappings and synthetic source

### Synthetic source behavior

*Attribution: 9.1.0.*

Enabling synthetic source also enables synthetic recovery source by default. Field types that parse arrays ignore `synthetic_source_keep: arrays`.

### Doc-values skippers

*Attribution: 9.3.0.*

Set `index.mapping.use_doc_values_skipper: true` to add sparse indexes to fields configured with `index: false` and `doc_values: true`. The 9.3 release notes give a `false` default for standard indices and `true` for time-series indices, which use skippers for `@timestamp`, dimensions, and `_tsid`. In 9.4, LogsDB also enables the setting by default.

Set it to `false` to disable skippers on a time-series index.

### Mapping limits

*Attribution: 9.3.0.*

`index.mapping.nested_parents.limit` separately limits nested parent mappings, and the nested fields limit rises to 100. Overlong field names can be ignored during indexing.

### Explicit WKT dimensions

*Attribution: 9.1.0.*

WKT geometry accepts explicit Z and M dimension markers, as in `POINT Z (1 2 3)`.

### Geometry nesting depth

*Attribution: 2026-10-elasticsearch-release-notes.*

Versions 9.4.8 and 9.5.5 enforce a maximum nesting depth when constructing geometries. Flatten deeply nested geometry collections if they exceed the limit. [Release note](https://github.com/elastic/elasticsearch/pull/160004)

### `pattern_text` mapping type

*Attribution: 9.2.0.*

The `pattern_text` field mapping is available in technical preview.

### Disabling pattern text templating

The `index.mapping.pattern_text.disable_templating` setting is registered in 9.2.2. Set it to `true` to disable templating for `pattern_text` fields in an index.

### Ignored dynamic array paths

In 9.1.6 and 9.2.0, `_ignored` records the full field path when a dynamic array field is ignored. Use the full path when querying for those entries. [Release note reference](https://github.com/elastic/elasticsearch/pull/136315)

### Runtime fields and index sorting

In 9.4.3, a runtime field cannot shadow a field used for index sorting.

## Ingest processors and simulation

### Appending values from another field

*Attribution: 9.2.0.*

The `append` ingest processor can read values from another field with `copy_from` and skip empty values with `ignore_empty_values`.

```json
{"append": {"field": "tags", "copy_from": "extra_tags", "ignore_empty_values": true}}
```

### CEF ingest processor

*Attribution: 9.3.0.*

The `cef` processor parses Common Event Format messages into structured fields, including the device header, event severity, and extensions. Use `{"cef": {"field": "message"}}` in an ingest pipeline to parse the `message` field.

### Grok validation without extraction

*Attribution: 9.4.0.*

Use `validate_only` to check that an input matches a Grok pattern without writing captures into the document, for example `{"grok":{"field":"message","patterns":["%{IP:client_ip}"],"validate_only":true}}`.

### Attachment ingest size limit

In 9.5.0, use `ingest.attachment.max_field_size` to set the node's attachment field size limit, or `max_field_bytes` on an individual `attachment` processor.

### Rerouting across data stream types

Set `type` on the ingest reroute processor to change the destination data stream type, for example `{"reroute": {"type": "metrics"}}`. [Release note](https://github.com/elastic/elasticsearch/pull/122409)

### Fields API in ingest conditions

In 9.2.0, an ingest processor’s `if` script can read fields through the Fields API. [Release note reference](https://github.com/elastic/elasticsearch/pull/131581)

### Ingest simulation mappings

*Attribution: 9.2.0.*

The ingest simulation API accepts `merge_type` and can report the effective mapping used to simulate indexing.

### Simulate ingest mapping precedence

In 9.0.5 and 9.1.1, simulation with `mapping_addition` uses the destination index’s actual mapping when that index exists. For a destination that has yet to be created, the simulation can use the matching index template. [Release note reference](https://github.com/elastic/elasticsearch/pull/132101)

### Ignored fields in ingest simulation

The simulate ingest API reports fields that would be ignored when the simulated document is indexed. [Release note](https://github.com/elastic/elasticsearch/pull/117214)

### Template and pipeline timestamps

In 9.2.0, index templates, component templates, and ingest pipelines expose creation and modification dates. Index templates and ingest pipelines expose these as `created_date` and `modified_date`. [Index templates](https://github.com/elastic/elasticsearch/pull/132083) · [Component templates](https://github.com/elastic/elasticsearch/pull/131536) · [Ingest pipelines](https://github.com/elastic/elasticsearch/pull/130847)

### Text structure discovery for nested NDJSON

In 9.4.0, the Text Structure APIs can analyze NDJSON samples with nested records.

## OpenTelemetry metrics, histograms, and ingestion

### OTel metrics field limit

*Attribution: 9.0.0.*

The field limit for OTel metrics indices increases to 10,000.

### OTLP metrics ingestion

*Attribution: 9.2.0.*

The `/_otlp/v1/metrics` endpoint accepts OTLP metrics in technical preview.

### Native histogram mappings

*Attribution: 9.3.0.*

Map native OpenTelemetry distributions as `{"type": "exponential_histogram"}`. ES|QL supports `PERCENTILES`, `AVG`, `MIN`, `MAX`, and `SUM` on this field type, and time-series data streams also support a dedicated T-digest histogram metric.

### Time-series metric temporality

In 9.5.0, OTLP counters and histograms can use cumulative or delta temporality. ES|QL `TS` queries honor the stored temporality, downsampling preserves it, and other ingestion paths can identify the dimension carrying it with `index.time_series.temporality_field`.

### OTLP ingestion defaults

In 9.5.0, OTLP logs and traces are enabled by default. In 9.3.8 and 9.4.4, OTLP number data points that omit a value are ignored.

### OTLP metrics writer privileges

In 9.2.1, a writer can send metrics to `/_otlp/v1/metrics` with `create_doc` and `auto_configure` privileges on the destination. [Release note reference](https://github.com/elastic/elasticsearch/pull/137325)

### OTLP metric identity and empty units

*Attribution: 2026-11-elasticsearch-release-notes.*

In 9.5.7, an empty unit on an OTLP metric is omitted from the time-series identifier, `_tsid`. [Release note](https://github.com/elastic/elasticsearch/pull/163955)
