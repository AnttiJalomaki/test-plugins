# Collections and Writes

## Strict mode and resource quotas

### Collection Strict Mode

*Source: 1.13.0.*

Set `strict_mode_config` to control unindexed filtering and set limits on batch sizes, payload sizes, filter conditions, timeouts, and search parameters such as `hnsw_ef` and `oversampling`. Requests that exceed a configured limit return a client error identifying the limit, and you can toggle `enabled` on an existing collection.

```http
PATCH /collections/{collection_name}
{
  "strict_mode_config": {
    "enabled": true
  }
}
```

### Strict-mode payload index limit

*Source: 1.16.0.*

Configure the maximum number of payload indexes allowed in a collection through strict mode.

### Strict-mode batch search limit

*Source: 1.18.0.*

Set `search_max_batchsize` to cap the number of queries in one batch search request.

```http
PATCH /collections/{collection_name}
{"strict_mode_config": {"enabled": true, "search_max_batchsize": 20}}
```

### Strict-mode scroll limits

*Source: 1.19.1.*

Strict mode enforces `max_query_limit` on scroll requests even when the request omits `limit`.

### Resident memory limits and global quotas

*Source: 1.18.0.*

Set `max_resident_memory_percent` to reject memory-consuming writes when the process's resident memory exceeds the configured percentage of total system memory.

```http
PATCH /collections/{collection_name}
{"strict_mode_config": {"enabled": true, "max_resident_memory_percent": 85}}
```

*Source: 1.19.0-update-2.*

Manage resource limits through the global quota API or the Web UI. The quota API supersedes the deprecated collection strict-mode setting `max_resident_memory_percent`. [Global quotas](https://qdrant.tech/documentation/ops-configuration/quotas/)

## Collection schema and metadata

### Adding and removing named vectors

*Source: 1.18.0.*

Add a named vector field to an existing collection and populate it with embeddings from a new model. Remove the old vector field once the migration is complete.

### Sparse vector names

*Source: 1.18.0-update-2.*

Sparse vector definitions require a nonempty name.

### Maximum vector size

*Source: 1.19.1.*

The server rejects vector sizes above 65,536 dimensions.

### Empty dense vectors

*Source: 1.19.1.*

The server rejects zero-length dense vectors.

### Vector name restrictions

*Source: 2026-10-qdrant-qdrant-release-notes.*

Version 1.20.0 rejects vector names that resolve outside the segment directory and reserves the names `.` and `..`. [Vector name validation](https://github.com/qdrant/qdrant/pull/11275) · [Reserved names](https://github.com/qdrant/qdrant/pull/11290)

### Collection name restrictions

*Source: 1.19.1.*

The server rejects `.` and `..` as collection names.

### Optional `on_disk_payload`

*Source: 1.19.0-update-2.*

The REST schema now makes the deprecated `on_disk_payload` field optional.

### Collection metadata

*Source: 1.16.0.*

Attach custom metadata to a collection to record application-level information such as the embedding model used for its vectors.

*Source: 1.19.0-update-2.*

View and edit collection metadata in the Web UI.

### Collection creation time

*Source: 2026-10-qdrant-qdrant-release-notes.*

Collection info returns the recorded creation timestamp in `created_at`. [Collection info](https://qdrant.tech/documentation/manage-data/collections/#collection-info)

### Collection creation command preview

*Source: 1.17.0-update-2.*

The Web UI's Create Collection dialog previews the exact command it will run.

### Web UI bulk collection deletion

*Source: 1.19.0-update-2.*

Select multiple collections in the Web UI to delete them together.

## Point updates and write limits

### Conditional point updates

*Source: 1.16.0.*

Supply an update filter to check the existing point's payload before applying a change. For optimistic concurrency, require the stored `version` to equal the value the caller read and increment it in the same update. A stale write then leaves the point unchanged.

### Insert-only, update-only, and upsert modes

*Source: 1.17.0.*

Use insert-only mode to create points whose IDs are absent, or update-only mode to change points whose IDs already exist.

*Source: github-releases.*

The `update_mode` parameter added in 1.17.0 accepts `upsert`, `update`, and `insert`. [Update mode](https://qdrant.tech/documentation/concepts/points/#update-mode)

### Dimension validation for asynchronous upserts

*Source: 1.18.1.*

Asynchronous upserts now reject vector dimension mismatches before writing the update to the write-ahead log (WAL).

### Filter-based updates in the write-ahead log

*Source: 1.19.0-update-2.*

The server resolves filter-based updates to point IDs before writing the operation to the write-ahead log, so replay uses the IDs selected for the original update.

### Segment size limits for filter-based updates

*Source: 1.19.1.*

Filter-based updates now honor the optimizer's `max_segment_size` setting.

### Parallel updates per shard

*Source: github-releases.*

Version 1.17.0 caps parallel updates at 64 per shard. This limits how much write concurrency a single shard can use.

### Update request timeout

*Source: 1.18.0-update-2.*

Update requests have a default timeout of 60 seconds.

## Write queues and indexing pressure

### Update queue backpressure and default capacity

*Source: 1.17.0.*

The update queue tracks up to one million pending changes. When the queue fills, it slows incoming writes.

*Source: 1.19.0-update-2.*

The default update queue capacity drops from 1,000,000 to 200 pending updates, so writes encounter queue backpressure sooner at the default setting.

### Throttling for indexed-only search

*Source: 1.17.0.*

Enable the `prevent_unoptimized` optimizer setting to throttle updates to the indexing rate. This limits the buildup of large unoptimized segments whose points indexed-only queries can temporarily miss.

### Deferred point updates

*Source: 1.17.1.*

With `prevent_unoptimized` enabled, the server can defer point updates before applying and optimizing them.

*Source: 1.18.0-update-2.*

The update queue can keep processing other operations while waiting for deferred point updates.

### Multivector optimization with `prevent_unoptimized`

*Source: 1.18.2.*

The optimizer can now process multivectors with `prevent_unoptimized` enabled without getting stuck in the previous loop.

## Tenant sharding and resharding

### Tiered multitenancy and tenant promotion

*Source: 1.16.0.*

Use user-defined sharding with a shared fallback shard for small tenants and dedicated shards for large tenants. Supply a shard key selector when inserting or querying points so requests route to the tenant's dedicated shard when present and to the shared shard otherwise. Use a tenant payload filter on queries that can reach the shared shard. A tenant can move to a dedicated shard while reads and writes continue through the same selector.

### User-defined shard-key listing

*Source: 1.17.0.*

Use the shard-key listing API to enumerate the user-defined shard keys in a collection.

### Replicated shard keys for tiered multitenancy

*Source: 1.17.1.*

Creating an uninitialized shard key for a tiered multitenancy setup now works with a replication factor greater than one.

### Automatic shard count in small clusters

*Source: 2026-10-qdrant-qdrant-release-notes.*

In clusters with at least three nodes, automatic sharding assigns two shards per node while the cluster has fewer collections than nodes. [Automatic shard distribution](https://github.com/qdrant/qdrant/pull/11255)

### Web UI resharding and progress

*Source: 1.17.0.*

In managed cloud deployments, collections can be resharded from the Web UI.

*Source: 1.19.0-update-2.*

The Web UI displays progress for ongoing resharding operations.

### Resharding retries and scale-down writes

*Source: 1.18.0-update-2.*

Resharding operations are idempotent and can be repeated after a crash. Once scale-down commits its write hash ring, writes route to the shards in the new ring.

### Shard-key queries during resharding

*Source: 1.18.3-update-2.*

This release fixes errors that could occur when queries specify shard keys during resharding, so applications can keep using shard keys while the operation runs.

### Retrying a shard transfer abort during resharding

*Source: 1.18.2.*

Aborting a shard transfer during resharding is now idempotent, so an abort can be retried.

### Collection operations during shard transfers

*Source: 1.17.1.*

Collection-level operations now handle locking during shard transfers correctly. They can also run when the collection contains a dummy shard.

## Payload index maintenance

### Payload indexes in empty sharded collections

*Source: 1.17.0-update-2.*

You can create a payload index in an empty collection that uses user-defined sharding.

### Changing payload index storage

*Source: 1.18.2.*

Changing a payload index's `on_disk` flag no longer triggers an index rebuild.

### Per-element indexes for arrays of objects

*Source: 2026-10-qdrant-qdrant-release-notes.*

Set the new `nested` parameter when creating a payload index on an array of objects to index individual elements for nested conditions. [Per-element payload indexes](https://qdrant.tech/documentation/manage-data/indexing/#per-element-index-for-arrays-of-objects)

### Web UI payload index management

*Source: 1.19.0-update-2.*

Use the Web UI to manage payload indexes and their configuration.

## Structured payload filters

### Integer payload indexes and floating-point values

*Source: 1.17.0-update-2.*

An integer payload index now includes whole-number JSON values written as floats, such as `3.0`.

*Source: 1.18.1.*

Range filters on fields with an integer payload index now handle floating-point values correctly.

### Empty exclusion lists with a payload index

*Source: 1.18.1.*

An empty `match.except` list now matches any indexed value for the field. For example, `{"key": "category", "match": {"except": []}}` allows every indexed category value.

### Empty `match.any` lists on integer indexes

*Source: 1.18.2.*

A field condition with an empty `match.any` list is now accepted for a field with an integer payload index.

```json
{"key": "category_id", "match": {"any": []}}
```

### Large and empty min_should filters

*Source: 1.17.1.*

A `min_should` filter can now contain a large list of conditions without triggering the previous server panic.

*Source: 1.19.0-update-2.*

An empty `min_should` condition list with a positive `min_count` matches no points.

### Null matching on unindexed payload fields

*Source: 1.19.1.*

An `is_null` condition now matches explicit JSON nulls on unindexed payload fields.

### Minute-precision datetimes

*Source: 1.18.0-update-2.*

The datetime parser accepts values in `YYYY-MM-DDTHH:MM` format, such as `2026-05-11T15:04`.

### Slice filtering

*Source: 1.19.0-update-2.*

Use a slice condition to divide a scroll into deterministic subsets or to take a repeatable sample of points. [Slice filtering](https://qdrant.tech/documentation/search/filtering/#slice)
