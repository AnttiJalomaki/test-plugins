# Data Streams, Lifecycle, Reindexing, and Ingest

## Stream modes, routing, backing indices, and rollover

### LogsDB eligibility by default

In 9.0.0, data streams matching `logs-*-*` can default to LogsDB when eligible. Check the effective index mode if your templates rely on standard-mode behavior.

### Child-stream writes

**9.2.0.** Enabling `streams` requires that there be no conflicting indices. Once enabled, indexing requests must target child streams.

### Log data streams

**9.4.0.** Log streams support the `logs.otel` and `logs.ecs` types. The `::failures` selector works in cross-cluster search, and LogsDB enables doc-values skippers by default.

### Data stream index modes

Starting in 9.1.0, `GET /_data_stream/<name>` reports the data stream’s index mode. [Release note reference](https://github.com/elastic/elasticsearch/pull/122486)

### Settings for the next data stream backing index

In 9.4.9 and 9.5.6, `GET /_data_stream/<name>` reports the effective index mode and settings for the next backing index. Explicit requests to unset settings are honored. [Release note](https://github.com/elastic/elasticsearch/pull/161250)

*Batch attribution: 2026-11-elasticsearch-release-notes.*

### Auto-sharding for lookup data streams

In 9.0.5 and 9.1.1, data streams in lookup index mode are excluded from auto-sharding. [Release note reference](https://github.com/elastic/elasticsearch/pull/131429)

### Rollover with blocked backing indices

Data stream rollover checks blocks on the current write index. Older backing indices can remain blocked during rollover. [Release note](https://github.com/elastic/elasticsearch/pull/122905)

### Rollover into time-series index mode

Versions 9.4.9 and 9.5.6 reject a rollover that would migrate a data stream from a non-standard index mode to `time_series`. [Release note](https://github.com/elastic/elasticsearch/pull/161992)

*Batch attribution: 2026-11-elasticsearch-release-notes.*

### Backing-index deletion

In 9.5.0, the modify data streams API can delete a backing index from storage.

### Time-series look-ahead default

In 9.5.0, `index.look_ahead_time` defaults to `9m` instead of `30m`, so time-series data streams reject documents with `@timestamp` more than nine minutes in the future under the new default. If producers send future-dated documents, set `index.look_ahead_time: 30m` or another suitable value in the data stream's composable or component template.

### Time-series backfills

In 9.5.0, enable the cluster setting `data_stream.past_tsdb_index_creation_enabled: true` to let bulk `create` writes create missing backing indices for past timestamps within the data stream's eligible write window. The setting defaults to `false`, and timestamps outside that window remain ineligible for backfill.

### Logs stream request options

In 9.2.2, logs streams reject a pipeline in the bulk request body. In 9.3.1, logs stream writes accept the `include_source_on_error` request parameter.

## Failure stores and rejected documents

### Data-stream failure stores

**8.19.0.** A data stream can retain documents rejected by ingest pipelines or mapping conflicts in a separate failure store. Enable it in an index template for new streams or through the data stream options endpoint for an existing stream, then query it with the `::failures` selector.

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

**9.1.0.** Failure-store indices have a default retention period and their own lifecycle configuration. You can manage their retention independently of the data stream's regular backing indices.

### Failure-store defaults

**9.2.0.** Failure stores are enabled by default for newly created `logs-*-*`, OpenTelemetry, and APM data streams. When an invalid document is written to the failure store, the indexing response is HTTP `201 Created` with `"failure_store": "used"`.

### Failure-store document recovery

**9.2.0.** Use the `recover_failure_document` ingest processor to recover the original document from a failure-store record for remediation.

### Failure stores and indexing backpressure

In 9.3.5 and 9.4.1, indexing backpressure exceptions bypass the failure store. Producers must handle the write rejection directly.

### Time-series failure stores and invalid timestamps

Versions 9.4.9 and 9.5.6 fix cases where a document with an invalid timestamp bypassed the time-series data stream's configured failure store. [Release note](https://github.com/elastic/elasticsearch/pull/161117)

*Batch attribution: 2026-11-elasticsearch-release-notes.*

### Document source in parse errors

**9.0.0.** The create, index, update, and bulk APIs include document source in parse errors by default. Pass `?include_source_on_error=false` to omit the source from those errors.

### Expanded document size limit

**9.1.0.** Indexing enforces a document size limit that accounts for document expansion. A document can hit the limit even when its serialized request body is small.

### Bulk document parse failures

In 9.1.9, 9.2.2, and 9.2.3, a document parse failure in a bulk request with an ingest pipeline is reported on the individual item.

## Lifecycle actions, downsampling, and snapshots

### Skipping individual indices in ILM

**9.1.0.** Set `index.lifecycle.skip` to `true` in an index's settings to have ILM skip that index while retaining its policy assignment. For example, send `PUT /my-index/_settings` with `{"index.lifecycle.skip":true}`.

### ILM age and read-only state

**9.2.0.** ILM Explain includes `age_in_millis`. The ILM `readonly` action also sets `index.lifecycle.indexing_complete` to `true`.

### ILM allocation clears automatic replica expansion

In 9.4.5 and 9.5.1, the ILM `allocate` action removes `index.auto_expand_replicas` from an index when the action specifies `number_of_replicas`. Omit `number_of_replicas` from the action if the index should keep automatic replica expansion.

### ILM downsampling of follower indices

**9.1.0.** ILM unfollows a follower before downsampling it. A time-series follower waits until the time-series end time passes before unfollowing.

### Downsampling methods and force merge

**9.3.0.** The Downsample API, data stream lifecycle, and ILM can select last-value downsampling. Force-merge control moves from the downsampling request to the ILM `downsample` action, where it can be disabled.

### ILM downsampling force merge

In 9.4.0, ILM's `downsample` action stops force-merging by default. Set `"force_merge_index": true` in the action or add a separate force-merge action in the same or a later phase.

### Counter resets in downsampling

**9.4.0.** The default `aggregate` method stores the first counter value in each bucket and records resets in auxiliary documents, allowing rate calculations to account for them. Select `last_value` to retain only the last counter value per bucket.

### Downsampling aggregate metrics

Downsampling preserves the `metrics` and `default_metric` mapping properties of `aggregate_metric_double` fields. [Release note](https://github.com/elastic/elasticsearch/pull/121727)

### Data stream downsampling cap

In 9.5.0, the dynamic cluster setting `data_streams.lifecycle.downsampling.max_indices_in_progress` defaults to 10 backing indices per data stream per run. Deferred indices produce warnings in the lifecycle error store and are retried on later runs.

### Temporary replicas for searchable snapshots

**9.0.0.** Set `replicate_for` in the ILM `searchable_snapshot` action to keep a replica of the mounted index for a limited time, for example `{"searchable_snapshot":{"snapshot_repository":"backups","replicate_for":"7d"}}`.

### ILM searchable snapshot force merges

In 9.2.0, the ILM `searchable_snapshot` action force-merges a zero-replica clone before taking the snapshot. In 9.2.1, the action can skip the force merge on the clone and strips `index.auto_expand_replicas` from the clone. [Clone force merge](https://github.com/elastic/elasticsearch/pull/133954) · [Force-merge opt-out](https://github.com/elastic/elasticsearch/pull/137375) · [Replica setting](https://github.com/elastic/elasticsearch/pull/137111)

### Frozen tier in data stream lifecycle

In 9.5.0, set `{"frozen_after":"30d"}` in the data stream lifecycle to move eligible backing indices to partially mounted searchable snapshots in the cluster's default snapshot repository. This requires an Enterprise license on a non-serverless deployment, and failure-store lifecycle policies reject `frozen_after`.

### Lifecycle snapshots during recovery

In 9.5.0, index lifecycle and data stream lifecycle create snapshots with `partial: true` so those snapshots can proceed without blocking cluster recovery actions.

### Enabling ILM history at runtime

In 9.5.1, enabling ILM history through the dynamic `indices.lifecycle.history_index_enabled` setting also activates management of the history index templates at runtime.

## Reindexing and index operations

### Data stream migration reindex controls

**9.0.0.** Migration reindexing exposes status and cancellation APIs. The reindex rate can be throttled with `requests_per_second`, and closed backing indices are skipped.

### Remote reindex and index exclusions

**9.3.0.** Remote reindex accepts an API key directly in the remote source configuration. Index resolution consistently applies exclusions such as `-index` and `-logs-*`, and a standalone `-` is rejected.

### Remote reindex blocklist

**9.4.0.** Remote reindex supports a blocklist for remote source hosts.

### Asynchronous reindex resilience

In 9.5.0, asynchronous reindexing survives graceful shutdown of the node running the job, and reindexing normally paginates with a point in time. Dedicated reindex management APIs provide monitoring and control of these jobs.

### Reindex tasks that cannot relocate

In 9.5.3, a reindex task fails if its node is shutting down and the task cannot relocate. Check the task outcome before assuming the reindex will resume on another node. [Release note](https://github.com/elastic/elasticsearch/pull/150342)

*Batch attribution: 2026-09-elasticsearch-release-notes.*

### Index blocks on create-from-source

**9.0.0.** The `_create_from` API removes index blocks from the new index by default. Set `remove_index_block=false` to preserve them.

### Removing index blocks

**9.1.0.** Use `DELETE /my-index/_block/write` to clear the index's write block. The endpoint takes the block name as its last path segment.

### Cross-cluster update and delete by query

In stateful deployments, 9.2.5 and 9.3.0 reject cross-cluster targets for `_update_by_query` and `_delete_by_query`.

## Ingest processors and simulation

### Removed ingest processor options

In 9.0.0, remove `ecs` from `user_agent` processors and `fallback` from GeoIP processors.

### Appending values from another field

**9.2.0.** The `append` ingest processor can read values from another field with `copy_from` and skip empty values with `ignore_empty_values`.

```json
{"append": {"field": "tags", "copy_from": "extra_tags", "ignore_empty_values": true}}
```

### CEF ingest processor

**9.3.0.** The `cef` processor parses Common Event Format messages into structured fields, including the device header, event severity, and extensions. Use `{"cef": {"field": "message"}}` in an ingest pipeline to parse the `message` field.

### Grok validation without extraction

**9.4.0.** Use `validate_only` to check that an input matches a Grok pattern without writing captures into the document, for example `{"grok":{"field":"message","patterns":["%{IP:client_ip}"],"validate_only":true}}`.

### Rerouting across data stream types

Set `type` on the ingest reroute processor to change the destination data stream type, for example `{"reroute": {"type": "metrics"}}`. [Release note](https://github.com/elastic/elasticsearch/pull/122409)

### Attachment ingest size limit

In 9.5.0, use `ingest.attachment.max_field_size` to set the node's attachment field size limit, or `max_field_bytes` on an individual `attachment` processor.

### Fields API in ingest conditions

In 9.2.0, an ingest processor’s `if` script can read fields through the Fields API. [Release note reference](https://github.com/elastic/elasticsearch/pull/131581)

### Template and pipeline timestamps

In 9.2.0, index templates, component templates, and ingest pipelines expose creation and modification dates. Index templates and ingest pipelines expose these as `created_date` and `modified_date`. [Index templates](https://github.com/elastic/elasticsearch/pull/132083) · [Component templates](https://github.com/elastic/elasticsearch/pull/131536) · [Ingest pipelines](https://github.com/elastic/elasticsearch/pull/130847)

### Ingest simulation mappings

**9.2.0.** The ingest simulation API accepts `merge_type` and can report the effective mapping used to simulate indexing.

### Ignored fields in ingest simulation

The simulate ingest API reports fields that would be ignored when the simulated document is indexed. [Release note](https://github.com/elastic/elasticsearch/pull/117214)

### Simulate ingest mapping precedence

In 9.0.5 and 9.1.1, simulation with `mapping_addition` uses the destination index’s actual mapping when that index exists. For a destination that has yet to be created, the simulation can use the matching index template. [Release note reference](https://github.com/elastic/elasticsearch/pull/132101)

### Ingest simulation errors

In 9.2.0, ingest simulation returns HTTP 400 for invalid processors.

### Text structure discovery for nested NDJSON

In 9.4.0, the Text Structure APIs can analyze NDJSON samples with nested records.

## Transforms

### Transform deletion through a destination alias

**9.0.0.** If a transform writes to an alias, `DELETE /_transform/<id>?delete_dest_index=true` deletes the write index behind that alias.

### Transform upgrade mode

Use `POST /_transform/_set_upgrade_mode?enabled=true` to pause transform tasks during an upgrade. Send the same request with `enabled=false` to resume them. [Release note](https://github.com/elastic/elasticsearch/pull/117858)

### Extended statistics in pivot transforms

Pivot transforms accept `extended_stats` in `pivot.aggregations`, as in `{"latency_stats": {"extended_stats": {"field": "latency_ms"}}}`. [Release note](https://github.com/elastic/elasticsearch/pull/120340)

### Running transform frequency

In 9.1.6, a running transform can change its polling frequency. Send `POST /_transform/my-transform/_update` with `{"frequency":"30s"}`. [Release note reference](https://github.com/elastic/elasticsearch/pull/136757)

### Transforms with remote sources

In 9.2.6 and 9.3.1, creating or starting a transform checks the caller's permissions on its remote source indices.

### Transform indexer request timeout

Versions 9.4.9 and 9.5.6 add `settings.indexer_request_timeout` to transform configuration, for example `{"settings":{"indexer_request_timeout":"30s"}}`. The checkpoint request timeout also applies to the requests sent to individual nodes. [Release note](https://github.com/elastic/elasticsearch/pull/157746)

*Batch attribution: 2026-11-elasticsearch-release-notes.*

## Connectors

### Connector deletion

**9.0.0.** Connector deletion supports soft deletion and permanent removal. Use `DELETE /_connector/<id>?hard=true` to permanently remove a connector.

### Index names for managed connectors

When assigning a destination index to a managed connector, use a name beginning with `search-`, such as `search-catalog`. [Release note](https://github.com/elastic/elasticsearch/pull/117778)

### Connector description length

Versions 9.4.8 and 9.5.5 enforce a maximum length for connector descriptions. [Release note](https://github.com/elastic/elasticsearch/pull/159638)

*Batch attribution: 2026-10-elasticsearch-release-notes.*
