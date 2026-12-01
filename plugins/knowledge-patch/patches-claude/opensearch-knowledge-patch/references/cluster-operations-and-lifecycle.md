# Cluster Operations and Data Lifecycle

## Cluster APIs, settings, and scheduled jobs

### CAT row limits (2026-11-opensearch-project-opensearch-release-notes)

In 3.10.0, CAT APIs accept `limit` to cap the result rows and reject invalid limit values. Combine it with a sort to retrieve the top rows.

```http
GET /_cat/indices?s=docs.count:desc&limit=5
```

### Cluster health by awareness attribute (ersion-history)

Starting in 2.5.0, request cluster health grouped by an allocation awareness attribute to inspect health by zone or another configured attribute.

### Cluster setting validation (2026-11-opensearch-project-opensearch-release-notes)

In 3.10.0, out-of-range cluster setting updates fail during validation, before OpenSearch applies them.

### Cluster settings metadata (2026-11-opensearch-project-opensearch-release-notes)

In 3.10.0, `GET /_cluster/settings/_describe` reports whether settings are dynamic, along with their defaults, validation bounds, and descriptions. The receiving node serves the request, and the API supports prefix filtering with wildcards.

### Cluster-state application timing (3.7.0-update-2)

The Node Stats API includes `current_application_duration_ms` in the cluster-state download statistics.

### Completed task result cleanup (2026-09-opensearch-project-opensearch-release-notes)

Use the Tasks API's `DELETE` operation to remove a stored result after the task completes.

### Context-aware index criteria (3.6.0-update-2)

Updates to criteria fields on context-aware indexes are rejected.

### Coordinating-only nodes

**Coordinating-only nodes (3.0.0).**

Set `node.roles: []` in `opensearch.yml` to run a node with only coordinating duties.

**Empty node roles in the environment (breaking-changes).**

In 3.0, the environment entry `node.roles=` configures a coordinating-only node.

### Deployment drain and finish APIs (2026-09-opensearch-project-opensearch-release-notes)

Use the deployment drain and finish APIs to coordinate zero-downtime node deployments. Drain before taking a node out of service and finish the deployment when the node is ready.

### Dotted paths in legacy index templates (github-releases)

In 3.8.0, V1 index template merges preserve inherited dynamic-object settings for dotted field paths.

### Empty list settings (3.0.0-update-2)

List-valued settings now parse the quoted string `"[]"` as an empty list.

### Index read-block auto-release (2026-09-opensearch-project-opensearch-release-notes)

Set `cluster.blocks.read.auto_release` to `false` to prevent automatic removal of user-set index read blocks.

```yaml
cluster.blocks.read.auto_release: false
```

### Indexing-buffer response formats (3.0.0-update-2)

Read `total_indexing_buffer_in_bytes` as a numeric byte count and `total_indexing_buffer` as a human-readable size. Update consumers that accounted for the previously swapped formats.

### Job Scheduler intervals (3.2.0-update-2)

`IntervalSchedule` accepts seconds as a schedule unit.

### Job Scheduler REST inspection APIs

**Job and lock inspection (3.2.0-update-2).**

Job Scheduler REST APIs can list jobs across nodes or per node, list all locks, and retrieve a specific lock. In a job listing, read the delay from the schedule portion of the response.

**Experimental Job Scheduler APIs (version-history).**

The Job Scheduler REST APIs introduced in OpenSearch 3.2.0 are experimental.

### Paginated CAT APIs (ersion-history)

OpenSearch 2.18.0 adds paginated CAT APIs for retrieving large listings in batches.

### Shard pruning metadata (2026-09-opensearch-project-opensearch-release-notes)

Plugins can produce `FieldDomain` metadata for the `can_match` phase to use when deciding which shards to skip.

## Data formats, tiering, and caches

### Bitset filter cache sizing (3.7.0-update-2)

The bitset filter cache is shared at node scope and has a configurable size limit.

### Cluster-wide search cache control (2026-11-opensearch-project-opensearch-release-notes)

OpenSearch 3.10.0 adds a cluster setting to enable or disable the request and query caches across the cluster.

### Merge scheduler defaults (3.4.0-update-2)

Configure cluster-wide defaults for merge auto-throttling, the maximum merge thread count, and the maximum merge count. The merged segment warmer supports a segment size filter and no longer requires its experimental feature flag.

### Pluggable index data formats (3.7.0-update-2)

The data-format-aware engine supports multi-format indexing with Lucene and a Parquet data-format plugin. Data-format defaults can be set cluster-wide, and Parquet encoding and compression can be configured per column.

### Tiered cache partitions (2026-09-opensearch-project-opensearch-release-notes)

The tiered cache now defaults to 16 partitions.

### Warm-node block cache (3.7.0-update-2)

Warm nodes can use the Foyer block cache plugin. REST APIs can prune the block cache and report detailed file-cache statistics.

### Writable warm tiering (3.7.0-update-2)

The server implements `HotToWarm`, `WarmToHot`, and `CancelTiering` for migrations and `GetTieringStatus` and `ListTieringStatus` for status checks. Hot-to-warm migration of data-format-aware indexes enforces a write block.

## Index lifecycle and rollups

### Applied ISM policy in Explain (ersion-history)

Starting in 1.3.0, the Index State Management Explain API can include the policy applied to an index when requested.

### Data stream backing indexes (3.8.0-update-2)

Use `POST /_data_stream/_modify` to change the backing indexes of an existing data stream.

### HyperLogLog rollup fields (3.5.0-update-2)

The `hll` field mapper supports cardinality rollups by storing HyperLogLog sketches for distinct counts.

### Index creation timestamps (3.4.0-update-2)

Set `index.creation_date` in epoch milliseconds when creating an index or in `index_settings` when restoring a snapshot. This lets migrations preserve the original creation time.

```http
PUT /events-v2
{
  "settings": {"index.creation_date": 1765843200000}
}
```

### Index Management history indexes (3.2.0-update-2)

Index Management registers its history index pattern as a system index descriptor.

### Index State Management transition conditions (3.2.0-update-2)

Use `no_alias` to test for an absent alias or `min_state_age` to wait until the index has spent a minimum time in its current state. For example, set `"conditions": {"min_state_age": "7d"}` on a transition.

### ISM index exclusions (3.4.0)

Index State Management policy templates support exclusion patterns. Use them to keep selected indexes out of automatic policy attachment when those indexes also match an inclusion pattern.

### ISM policy removal (3.4.0-update-2)

Explicitly removing an Index State Management policy from an index now prevents the automatic attachment sweep from reattaching it when the index still matches the template.

### ISM policy simulation (3.7.0)

Use the ISM Simulate API to evaluate all policy transition conditions against live index metrics and see the next state without changing the cluster.

### ISM reader and writer separation (3.5.0)

Use the `search_only` ISM action to make an index search-only. The `convert_index_to_remote` action accepts an optional `rename_pattern` for the conversion.

### ISM rollups (3.5.0)

Rollups support `cardinality` as a metric. ISM supports multi-tier rollups and requires OpenSearch 3.5.0 or later to use the source-index option for ISM rollups.

### Mixed ISM rollover conditions (3.8.0-update-2)

Use `any_of` groups in an Index State Management rollover action to combine OR alternatives with conditions that must all be met.

### Rollover and index blocks (3.8.0-update-2)

For alias rollover, the block check applies only to the write index. Blocks on other indexes in the alias no longer prevent rollover.

### Search-only indexes on remote storage (3.0.0)

Remote store clusters can scale indexing and search separately. Use the `_scale` API to turn off all writers for a write-once index and keep serving searches.

### Stop replication from an ISM policy (3.0.0)

Use the Index State Management `unfollow` action to stop cross-cluster replication for a follower index. The `index_management_full_access` role includes the stop-replication permission.

## Ingestion and message mapping

### Adaptive shard selection for pull-based ingestion (version-history)

OpenSearch 3.6.0 adds adaptive shard selection for indexes that use pull-based ingestion.

### Bulk request compatibility (3.0.0)

Bulk document IDs are limited to 512 bytes. Remove the deprecated `batch_size` parameter from `/_bulk` calls.

### Experimental pull-based ingestion (3.0.0)

OpenSearch can pull records directly from Kafka or Kinesis and handle backpressure. Enable the feature explicitly before configuring a streaming source.

### Field mapping for ingestion messages (3.6.0-update-2)

Select the `field_mapping` message mapper to map fields from incoming records and supply its configuration in `mapper_settings`.

### Hive pull-based ingestion (3.8.0-update-2)

The `ingestion-hive` plugin lets OpenSearch pull ingestion data from Hive tables.

### Object-store pull-based ingestion (2026-11-opensearch-project-opensearch-release-notes)

In 3.10.0, pull-based ingestion can read from an object-store source.

### Pull-based ingestion availability (3.6.0-update-2)

Pull-based ingestion is now a public API. A warmup phase lets the index catch up with its streaming source before serving searches.

### Pull-based ingestion payload decoders (2026-09-opensearch-project-opensearch-release-notes)

The pull-based ingestion framework supports custom decoders for incoming message payloads.

### Pull-based ingestion payloads and consumer settings (3.4.0-update-2)

Pull-based ingestion accepts raw payloads and supports message mappers. Consumer configuration can be updated dynamically, and a pointer-based lag metric exposes ingestion backlog.

### Pull-based ingestion settings (3.7.0-update-2)

Pull-based ingestion can configure the strategy that maps shards to source partitions. For Kafka ingestion, the metadata lookup timeout is also configurable.

### Splitting values in ingest pipelines (3.7.0-update-2)

Use `SplitToFieldsProcessor` to distribute parts of a split value into separate target fields.

## Mappings, analyzers, and document source

### Cartesian field mappings (ersion-history)

OpenSearch 2.4.0 adds `xy_point` and `xy_shape` for indexing Cartesian coordinates.

### Derived document source (version-history)

OpenSearch 3.2.0 introduces derived source for documents. When enabled, OpenSearch reconstructs `_source` from indexed data on retrieval.

### Derived source with match-only text (2026-11-opensearch-project-opensearch-release-notes)

In 3.10.0, OpenSearch stores `match_only_text` fields when derived source is enabled.

### Dotted fields in mappings with disabled objects (github-releases)

OpenSearch 3.8.0 preserves literal dotted field names when parsing arrays with `disable_objects` and resolves those field names in queries. A literal key such as `service.name` can be addressed by its full name.

### Dynamic mapping for pluggable data formats (github-releases)

Starting in 3.7.0, indexes that use pluggable data formats support dynamic mapping of incoming fields.

### Field capabilities with disabled objects (3.6.0-update-2)

The `_field_caps` API returns field capabilities for `disable_objects` mappings and preserves the mapped field names.

### Field mapping metadata (3.7.0-update-2)

Field-level `meta` accepts any number of entries with string values.

### Geopoint copying (3.6.0-update-2)

`copy_to` works with `geo_point` values supplied in object or array form.

### Geospatial coordinate limits (3.5.0-update-2)

Geospatial validates coordinate limits for lines and polygons, including polygon holes.

### Hunspell dictionary packages (3.6.0-update-2)

Use `ref_path` to load a packaged Hunspell dictionary with tenant isolation.

### Hybrid store mmap extensions (breaking-changes-update-2)

OpenSearch 3.0 removes the `index.store.hybrid.mmap.extensions` setting. Remove the key from index settings and templates before upgrading.

### Indexing fields outside the source (3.7.0-update-2)

Indexing supports `extra_fields` for values such as vectors that are indexed outside `_source`.

### IP2Geo redirects (3.2.0-update-2)

IP2Geo rejects redirects. Configure the source URL to serve the data directly.

### Literal dots in field names (3.5.0-update-2)

A dotted name such as `service.name` can identify a single literal field. This lets you keep dotted keys from incoming documents as field names.

### MinHash analyzer parameter limits (2026-11-opensearch-project-opensearch-release-notes)

OpenSearch 3.10.0 and 2.19.8 enforce bounds on `min_hash` token filter parameters.

### Nested and flat object fields in data formats (2026-11-opensearch-project-opensearch-release-notes)

In 3.10.0, pluggable data formats have extension points for `nested` and `flat_object` fields.

### Path hierarchy tokenizer (3.0.0-update-2)

The camel-case `PathHierarchy` tokenizer name is deprecated. Use `"tokenizer": "path_hierarchy"` in analyzer definitions.

### Pattern-based field definitions (3.7.0-update-2)

Dynamic properties let a mapping define fields by pattern. Indexing a new field that matches a pattern can use the definition without updating the cluster-state mapping.

### Reloading analyzer resources (3.7.0)

Use `_refresh_search_analyzers?reload_cached_resources=true` to reload cached resources such as Hunspell dictionaries without restarting nodes. The refresh API also works on indexes with a metadata-write block, such as replication followers.

### Romanian analyzer normalization (breaking-changes)

In 3.0, the `romanian` analyzer normalizes cedilla letters such as `ş` and `ţ` to `ș` and `ț`. Reindex existing Romanian documents to apply the same analysis to stored terms.

### Scripted source access (2026-11-opensearch-project-opensearch-release-notes)

OpenSearch 3.10.1 restores scripted source reads on compound segments when the Java agent is active.

### Timestamp skip lists on upgrade (3.3.1)

The date mapping parameter `skip_list` defaults to `true` for new `@timestamp` fields created with 3.3.0 or later. When older indexes are upgraded, their `@timestamp` fields and date fields used for index sorting retain `skip_list: false`.

### Truncation in keyword normalizers (3.4.0-update-2)

Custom keyword normalizers can use the `truncate` token filter. This index configuration limits normalized `code` values to eight characters.

```http
PUT /catalog
{
  "settings": {
    "analysis": {
      "filter": {"code_length": {"type": "truncate", "length": 8}},
      "normalizer": {"short_code": {"type": "custom", "filter": ["code_length"]}}
    }
  },
  "mappings": {
    "properties": {"code": {"type": "keyword", "normalizer": "short_code"}}
  }
}
```

### Wildcard field doc values (3.4.0-update-2)

New `wildcard` field mappings default to `doc_values: true`. Set `doc_values` to `false` explicitly if the field should omit doc values.

## Replication, allocation, and remote storage

### Autofollow follower names (3.8.0-update-2)

Set `follower_index_pattern` in an autofollow rule to rename follower indexes. For example, `"follower_index_pattern": "replica-{{leader_index}}"` prefixes each leader index name with `replica-` on the follower cluster.

### Bulk cross-cluster replication (3.8.0-update-2)

Start, stop, pause, or resume replication on multiple indexes in one call by supplying an index pattern.

### Cross-cluster replication controls (3.7.0)

All replication REST APIs accept `cluster_manager_timeout`, and start, stop, pause, and resume can clear stale persistent tasks. A follower with `auto_expand_replicas` active keeps its own replica count.

### Default replica counts (3.8.0-update-2)

OpenSearch honors the default replica count from `opensearch.yml` when resolving the replica count for a new index.

### Default segment replication (ersion-history)

Starting in 2.8.0, segment replication can be configured as the default replication type.

### Local and remote shard limits (3.4.0-update-2)

Shard-limit validation checks local and remote indexes separately. Account for the limit that applies to the index when adding shards.

### Pausing cross-cluster replication (3.4.0)

The pause replication API accepts a request with no body, for example `POST /_plugins/_replication/follower-index/_pause`.

### Primary promotion during rolling upgrades (2026-09-opensearch-project-opensearch-release-notes)

For document replication, primary failover promotes the eligible replica running the lowest OpenSearch version. This keeps older replicas able to follow the new primary during an upgrade.

### Remote-store flush controls (2026-09-opensearch-project-opensearch-release-notes)

Remote-backed shards again flush based on size. Cluster-level settings control flushing of uncommitted segments, and changes to `index.periodic_flush_interval` take effect on running shards.

```http
PUT /logs/_settings
{"index.periodic_flush_interval": "1m"}
```

### Remote-store primary recovery (2026-09-opensearch-project-opensearch-release-notes)

OpenSearch automatically restores a remote-backed primary after node loss if no valid shard copy survives.

### Remote-store segment replication (2026-11-opensearch-project-opensearch-release-notes)

In 3.10.0, segment replication works in `segments_only` remote-store mode. Segment replication lag metrics exclude recovering replicas.

### Routing in change data capture (2026-09-opensearch-project-opensearch-release-notes)

`Translog.Delete` preserves document routing for replication consumers that process delete records.

### Shard allocation settings (3.8.0-update-2)

Set the cluster-wide default delay after a node leaves with `cluster.routing.allocation.unassigned.node_left.delayed_timeout`. The two allocation balance factors cannot both be zero, and index templates validate `total_primary_shards_per_node` against the cluster configuration.

### Zone awareness and replica expansion (3.7.0-update-2)

Replica allocation bypasses zone awareness when the upper bound of `index.auto_expand_replicas` is `all`, as in `{"index.auto_expand_replicas": "0-all"}`.

### Zone awareness during node exclusion (2026-11-opensearch-project-opensearch-release-notes)

In 3.10.0, allocation excludes filtered-out nodes from zone awareness counts, allowing shards to drain from a fully excluded zone.

## Snapshots, repositories, and storage encryption

### Azure repository blob operations (2026-11-opensearch-project-opensearch-release-notes)

In 3.10.0, Azure Blob Storage repositories support conditional blob writes. Blob existence checks propagate storage failures to the caller.

### Deletion-only snapshot policies (3.8.0)

Dashboards can open Snapshot Management policies that specify deletion without creation.

### Full-copy snapshots for pluggable formats (2026-11-opensearch-project-opensearch-release-notes)

OpenSearch 3.10.0 supports full-copy snapshots of shards that use a pluggable data format.

### Index-level encryption for snapshots and remote storage (3.5.0-update-2)

Index-level encryption supports snapshots and remote-store indexes. Crypto store settings are immutable once configured.

### Listing repositories with legacy snapshots (github-releases)

In 3.8.0, you can list snapshots in a repository that also contains legacy Elasticsearch snapshots.

### Repository and analyzer paths (3.8.0-update-2)

An FS snapshot repository's `base_path` must stay within `path.repo`. Analyzer file paths are also checked against their allowed directory.

### S3 API call timeout (2026-11-opensearch-project-opensearch-release-notes)

In 3.10.0, `s3.client.<name>.api_call_timeout` caps the total duration of an S3 API call for the named client.

```yaml
s3.client.default.api_call_timeout: 30s
```

### S3 repository address resolution (3.5.0-update-2)

The `repository-s3` plugin lets the S3 SDK resolve the service URL from the supplied bucket name or ARN.

### S3 repository checksums (3.4.0-update-2)

The `repository-s3` plugin recognizes the legacy MD5 checksum calculation setting defined by `S3Repository.LEGACY_MD5_CHECKSUM_CALCULATION`.

### S3 repository encryption compatibility (breaking-changes-update-2)

If S3-compatible storage rejects uploads after a 3.8.0 upgrade with `Server side encryption specified but KMS is not configured`, set `server_side_encryption_type` to `bucket_default` to omit the upload encryption header. Set it in the repository's settings when registering or updating a snapshot repository, or use the node attribute in `opensearch.yml` for remote-backed storage.

```json
{
  "type": "s3",
  "settings": {
    "bucket": "snapshot-bucket",
    "server_side_encryption_type": "bucket_default"
  }
}
```

```yaml
node.attr.remote_store.repository.my-repository.settings.server_side_encryption_type: bucket_default
```

### S3 server-side encryption default (2026-09-opensearch-project-opensearch-release-notes)

The default S3 `server_side_encryption_type` is `bucket_default` in 3.9.0.

### Searchable snapshot node role (breaking-changes)

Before upgrading to 3.0, assign the `warm` role to nodes that host searchable snapshot shards. Searchable snapshot support moves from the `search` role to `warm`.

### Shallow snapshots for pluggable data formats (github-releases)

In 3.7.0, shallow snapshots v2 support indexes that use the data-format-aware engine.

### Shallow snapshots of remote-backed indexes (ersion-history)

Starting in 2.11.0, shallow snapshots can reference index data already in remote-backed storage.

### Shard failure on snapshot corruption (2026-11-opensearch-project-opensearch-release-notes)

In 3.10.0, OpenSearch fails the shard when a snapshot encounters a corrupt commit.

### Snapshot deletion patterns (3.4.0)

Snapshot Management accepts comma-separated snapshot patterns for deletion, such as `daily-*,weekly-*`.

### Snapshot Management behavior (3.3.0)

Snapshot Management can delete snapshots that were created manually. Its snapshot creation step excludes cluster global state.

### Snapshot repository encryption (3.4.0-update-2)

Snapshot repositories can combine server-side and client-side encryption when the corresponding option is enabled.

### Snapshot repository settings (3.8.0-update-2)

Snapshot repository resilience controls include `snapshot.repository.io_timeout`, `max_outstanding_ops`, and `cleanup_stale_blobs`. The synchronous S3 client honors `request_timeout`, and the default S3 server-side encryption type sends the `AES256` header.

## Workload groups, admission, and concurrency

### Adaptive action concurrency limits (2026-09-opensearch-project-opensearch-release-notes)

OpenSearch supports adaptive concurrency limits per action using Vegas, Gradient2, or AIMD.

### Cluster manager task throttling (ersion-history)

Starting in 2.5.0, cluster manager tasks can be throttled to limit load on the cluster manager.

### Coordinating-node search backpressure (ersion-history)

In 2.6.0, search backpressure extends to coordinating nodes.

### I/O-based admission control (ersion-history)

OpenSearch 2.13.0 adds admission control that can limit requests based on I/O load.

### Index-based workload tagging (3.1.0)

Workload Management can assign searches to workload groups using rules based on the indexes being searched. Clients can use those rules without sending a workload-group header.

### Native memory pressure (3.7.0-update-2)

Native memory pressure can throttle transport requests and cancel searches. The Node Stats API exposes native-memory and task-cancellation statistics, and the JMX CLI can trigger jemalloc heap profiling on demand.

### Workload group API and settings (breaking-changes)

In 3.0, switch calls from `wlm/query_group` to `wlm/workload_group` and read `workloadGroupID` from the response in place of `queryGroupID`. Workload management cluster settings use the `wlm.workload_group` prefix.

### Workload group request precedence (3.7.0-update-2)

Use `override_request_values` to control whether workload group search settings take precedence over values explicitly supplied in a request.

### Workload group search overrides (3.7.0)

Workload groups can override the cancellation interval and maximum bucket count for search requests routed to the group.

### Workload group search timeouts (3.6.0-update-2)

Set `timeout` in a workload group's `search_settings` to apply a search timeout to that group.

### Workload Management request throttling (2026-11-opensearch-project-opensearch-release-notes)

Workload Management in 3.10.0 supports per-node request throttling and a shared cluster-wide request limit.

### Workload Management threshold validation (2026-09-opensearch-project-opensearch-release-notes)

Workload Management rejects out-of-range updates to node thresholds during validation.

### Workload rules and live queries (3.3.0)

Workload auto-tagging rules can match principal attributes such as username and role. Filter the Live Queries API by workload group and navigate between a workload group and its live queries in Dashboards.

### Workload tagging for scroll searches (3.6.0-update-2)

Workload Management's rule-based auto-tagging applies to Scroll API requests.
