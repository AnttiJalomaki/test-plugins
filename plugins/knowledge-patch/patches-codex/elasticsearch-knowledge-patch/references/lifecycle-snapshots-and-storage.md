# Lifecycle, Snapshots, Reindexing, and Repositories

## ILM actions and data stream lifecycle

### Skipping individual indices in ILM

*Attribution: 9.1.0.*

Set `index.lifecycle.skip` to `true` in an index's settings to have ILM skip that index while retaining its policy assignment. For example, send `PUT /my-index/_settings` with `{"index.lifecycle.skip":true}`.

### ILM age and read-only state

*Attribution: 9.2.0.*

ILM Explain includes `age_in_millis`. The ILM `readonly` action also sets `index.lifecycle.indexing_complete` to `true`.

### Enabling ILM history at runtime

In 9.5.1, enabling ILM history through the dynamic `indices.lifecycle.history_index_enabled` setting also activates management of the history index templates at runtime.

### Frozen tier in data stream lifecycle

In 9.5.0, set `{"frozen_after":"30d"}` in the data stream lifecycle to move eligible backing indices to partially mounted searchable snapshots in the cluster's default snapshot repository. This requires an Enterprise license on a non-serverless deployment, and failure-store lifecycle policies reject `frozen_after`.

### Data stream downsampling cap

In 9.5.0, the dynamic cluster setting `data_streams.lifecycle.downsampling.max_indices_in_progress` defaults to 10 backing indices per data stream per run. Deferred indices produce warnings in the lifecycle error store and are retried on later runs.

### ILM downsampling of follower indices

*Attribution: 9.1.0.*

ILM unfollows a follower before downsampling it. A time-series follower waits until the time-series end time passes before unfollowing.

### Downsampling methods and force merge

*Attribution: 9.3.0.*

The Downsample API, data stream lifecycle, and ILM can select last-value downsampling. Force-merge control moves from the downsampling request to the ILM `downsample` action, where it can be disabled.

### Counter resets in downsampling

*Attribution: 9.4.0.*

The default `aggregate` method stores the first counter value in each bucket and records resets in auxiliary documents, allowing rate calculations to account for them. Select `last_value` to retain only the last counter value per bucket.

### Downsampling aggregate metrics

Downsampling preserves the `metrics` and `default_metric` mapping properties of `aggregate_metric_double` fields. [Release note](https://github.com/elastic/elasticsearch/pull/121727)

### Rollover with blocked backing indices

Data stream rollover checks blocks on the current write index. Older backing indices can remain blocked during rollover. [Release note](https://github.com/elastic/elasticsearch/pull/122905)

### Backing-index deletion

In 9.5.0, the modify data streams API can delete a backing index from storage.

### Lifecycle snapshots during recovery

In 9.5.0, index lifecycle and data stream lifecycle create snapshots with `partial: true` so those snapshots can proceed without blocking cluster recovery actions.

## Snapshot mounting, restore, and archives

### Temporary replicas for searchable snapshots

*Attribution: 9.0.0.*

Set `replicate_for` in the ILM `searchable_snapshot` action to keep a replica of the mounted index for a limited time, for example `{"searchable_snapshot":{"snapshot_repository":"backups","replicate_for":"7d"}}`.

### ILM searchable snapshot force merges

In 9.2.0, the ILM `searchable_snapshot` action force-merges a zero-replica clone before taking the snapshot. In 9.2.1, the action can skip the force merge on the clone and strips `index.auto_expand_replicas` from the clone. [Clone force merge](https://github.com/elastic/elasticsearch/pull/133954) · [Force-merge opt-out](https://github.com/elastic/elasticsearch/pull/137375) · [Replica setting](https://github.com/elastic/elasticsearch/pull/137111)

### Filtering snapshots by state

*Attribution: 9.1.0.*

Use the Get Snapshots API's `state` query parameter to narrow the response, for example `GET /_snapshot/my-repo/_all?state=SUCCESS`.

### Restoring system data streams

*Attribution: 9.0.0.*

Restoring system features requires a complete snapshot of the relevant system data streams. A partial snapshot of those streams cannot restore the features.

### Searchable snapshot identity on restore

*Attribution: 2026-11-elasticsearch-release-notes.*

In 9.4.10 and 9.5.7, a restore request for an index backed by a searchable snapshot must preserve the searchable snapshot's identity. [Release note](https://github.com/elastic/elasticsearch/pull/164229)

### Archive and searchable snapshot compatibility

*Attribution: 9.0.0.*

Archive and searchable snapshot indices may come from two major versions back, allowing 7.x indices in those modes on 9.0.

### Archiving indices with mixed codecs

Indices created in 6.x and later updated in 7.x can be opened as archives even if their segments use different codecs. [Release note](https://github.com/elastic/elasticsearch/pull/119503)

## Reindexing and index blocks

### Data stream migration reindex controls

*Attribution: 9.0.0.*

Migration reindexing exposes status and cancellation APIs. The reindex rate can be throttled with `requests_per_second`, and closed backing indices are skipped.

### Index blocks on create-from-source

*Attribution: 9.0.0.*

The `_create_from` API removes index blocks from the new index by default. Set `remove_index_block=false` to preserve them.

### Removing index blocks

*Attribution: 9.1.0.*

Use `DELETE /my-index/_block/write` to clear the index's write block. The endpoint takes the block name as its last path segment.

### Remote reindex and index exclusions

*Attribution: 9.3.0.*

Remote reindex accepts an API key directly in the remote source configuration. Index resolution consistently applies exclusions such as `-index` and `-logs-*`, and a standalone `-` is rejected.

### Remote reindex blocklist

*Attribution: 9.4.0.*

Remote reindex supports a blocklist for remote source hosts.

### Asynchronous reindex resilience

In 9.5.0, asynchronous reindexing survives graceful shutdown of the node running the job, and reindexing normally paginates with a point in time. Dedicated reindex management APIs provide monitoring and control of these jobs.

### Reindex tasks that cannot relocate

*Attribution: 2026-09-elasticsearch-release-notes.*

In 9.5.3, a reindex task fails if its node is shutting down and the task cannot relocate. Check the task outcome before assuming the reindex will resume on another node. [Release note](https://github.com/elastic/elasticsearch/pull/150342)

### Cross-cluster update and delete by query

In stateful deployments, 9.2.5 and 9.3.0 reject cross-cluster targets for `_update_by_query` and `_delete_by_query`.

## Repository clients, writes, and statistics

### S3 snapshot repository SDK migration

*Attribution: 8.19.0.*

The `repository-s3` plugin moves from SDK v1 to v2. Test existing production repository settings before upgrading because the SDK versions differ in behavior and configuration.

### S3 instance metadata

*Attribution: 9.0.0.*

The S3 snapshot repository supports IMDSv2 for obtaining instance credentials on EC2.

### S3 snapshot repository writes

*Attribution: 9.2.0.*

The `s3` snapshot repository uses conditional writes to prevent accidental object overwrites. This protection also applies to S3-compatible storage that supports conditional writes.

### Snapshot repository overwrite protection

In 9.5.0, repository analysis verifies that the backing store protects objects against overwrites. Use repository analysis to check that an S3-compatible backend honors those writes.

### Snapshot repository storage tiers

In 9.5.0, Azure repositories accept separate `data_access_tier` and `metadata_access_tier` settings, and GCS repositories accept `data_storage_class` and `metadata_storage_class`. S3 repositories also support distinct storage classes for data and metadata.

### Chunked encoding in snapshot repositories

In 9.2.4, an S3 repository accepts `"disable_chunked_encoding": true` in its repository settings for backends that require chunked encoding to be disabled.

### Idle connections for S3 repositories

In 9.2.0, the S3 repository client exposes a setting for how long an idle connection may remain open. [Release note reference](https://github.com/elastic/elasticsearch/pull/125552)

### Legacy MD5 checksums for S3 clients

*Attribution: 2026-11-elasticsearch-release-notes.*

In 9.5.6, set `s3.client.default.legacy_content_md5: true` in `elasticsearch.yml` to enable legacy `Content-MD5` checksums for the default snapshot client. Replace `default` with the repository's client name when it uses a named client. [Release note](https://github.com/elastic/elasticsearch/pull/162197)

### Omitting S3 request body checksums

*Attribution: 2026-11-elasticsearch-release-notes.*

Version 9.5.7 adds a per-client option to omit S3 request body checksums. The client setting takes precedence over `AWS_REQUEST_CHECKSUM_CALCULATION` and the `aws.requestChecksumCalculation` system property. [Release note](https://github.com/elastic/elasticsearch/pull/164634)

### Fatal S3 multipart upload errors

*Attribution: 2026-09-elasticsearch-release-notes.*

In 9.4.6, a fatal error during an S3 snapshot multipart upload halts the node. [Release note](https://github.com/elastic/elasticsearch/pull/156765)

### Snapshot repository statistics

Repository statistics expose operation counts separately from request counts. Use the request count to measure repository traffic. [Release note](https://github.com/elastic/elasticsearch/pull/117530)
