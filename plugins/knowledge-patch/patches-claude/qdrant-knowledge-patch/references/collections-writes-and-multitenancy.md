# Collections, Writes, and Multitenancy

## Collection controls and schema

### Collection Strict Mode

(1.13.0) Set `strict_mode_config` to control unindexed filtering and set limits on batch sizes, payload sizes, filter conditions, timeouts, and search parameters such as `hnsw_ef` and `oversampling`. Requests that exceed a configured limit return a client error identifying the limit, and you can toggle `enabled` on an existing collection.

```http
PATCH /collections/{collection_name}
{
  "strict_mode_config": {
    "enabled": true
  }
}
```

### Strict-mode payload index limit

(1.16.0) Configure the maximum number of payload indexes allowed in a collection through strict mode.

### Strict-mode batch search limit

(1.18.0) Set `search_max_batchsize` to cap the number of queries in one batch search request.

```http
PATCH /collections/{collection_name}
{"strict_mode_config": {"enabled": true, "search_max_batchsize": 20}}
```

### Strict-mode scroll limits

(1.19.1) Strict mode enforces `max_query_limit` on scroll requests even when the request omits `limit`.

### Global quotas and the deprecated strict-mode memory limit

(1.19.0-update-2) Manage resource limits through the global quota API or the Web UI. The quota API supersedes the deprecated collection strict-mode setting `max_resident_memory_percent`. [Global quotas](https://qdrant.tech/documentation/ops-configuration/quotas/)

(1.18.0) Set `max_resident_memory_percent` to reject memory-consuming writes when the process's resident memory exceeds the configured percentage of total system memory.

```http
PATCH /collections/{collection_name}
{"strict_mode_config": {"enabled": true, "max_resident_memory_percent": 85}}
```

### Collection metadata and creation time

(1.16.0) Attach custom metadata to a collection to record application-level information such as the embedding model used for its vectors.

(2026-10-qdrant-qdrant-release-notes) Collection info returns the recorded creation timestamp in `created_at`. [Collection info](https://qdrant.tech/documentation/manage-data/collections/#collection-info)

### Adding and removing named vectors

(1.18.0) Add a named vector field to an existing collection and populate it with embeddings from a new model. Remove the old vector field once the migration is complete.

### Collection name restrictions

(1.19.1) The server rejects `.` and `..` as collection names.

### Vector dimensions and names

(1.19.1) The server rejects vector sizes above 65,536 dimensions.

(1.19.1) The server rejects zero-length dense vectors.

(1.18.0-update-2) Sparse vector definitions require a nonempty name.

(2026-10-qdrant-qdrant-release-notes) Version 1.20.0 rejects vector names that resolve outside the segment directory and reserves the names `.` and `..`. [Vector name validation](https://github.com/qdrant/qdrant/pull/11275) · [Reserved names](https://github.com/qdrant/qdrant/pull/11290)

## Tenant routing and shard keys

### Tiered multitenancy and tenant promotion

(1.16.0) Use user-defined sharding with a shared fallback shard for small tenants and dedicated shards for large tenants. Supply a shard key selector when inserting or querying points so requests route to the tenant's dedicated shard when present and to the shared shard otherwise. Use a tenant payload filter on queries that can reach the shared shard. A tenant can move to a dedicated shard while reads and writes continue through the same selector.

### User-defined shard-key listing

(1.17.0) Use the shard-key listing API to enumerate the user-defined shard keys in a collection.

### Replicated shard keys for tiered multitenancy

(1.17.1) Creating an uninitialized shard key for a tiered multitenancy setup now works with a replication factor greater than one.

### Payload indexes in empty sharded collections

(1.17.0-update-2) You can create a payload index in an empty collection that uses user-defined sharding.

### Automatic shard count in small clusters

(2026-10-qdrant-qdrant-release-notes) In clusters with at least three nodes, automatic sharding assigns two shards per node while the cluster has fewer collections than nodes. [Automatic shard distribution](https://github.com/qdrant/qdrant/pull/11255)

### Aliases when expanding a single-node deployment

(2026-11-qdrant-qdrant-release-notes) Starting in 1.20.1, peers joining the cluster can resolve collection aliases created while the deployment ran in single-node mode. [Alias resolution](https://github.com/qdrant/qdrant/pull/11031)

## Point update semantics

### Upsert modes

(1.17.0) Use insert-only mode to create points whose IDs are absent, or update-only mode to change points whose IDs already exist.

(github-releases) The `update_mode` parameter added in 1.17.0 accepts `upsert`, `update`, and `insert`. [Update mode](https://qdrant.tech/documentation/concepts/points/#update-mode)

### Conditional point updates

(1.16.0) Supply an update filter to check the existing point's payload before applying a change. For optimistic concurrency, require the stored `version` to equal the value the caller read and increment it in the same update. A stale write then leaves the point unchanged.

### Dimension validation for asynchronous upserts

(1.18.1) Asynchronous upserts now reject vector dimension mismatches before writing the update to the write-ahead log (WAL).

### Filter-based updates in the write-ahead log

(1.19.0-update-2) The server resolves filter-based updates to point IDs before writing the operation to the write-ahead log, so replay uses the IDs selected for the original update.

### Segment size limits for filter-based updates

(1.19.1) Filter-based updates now honor the optimizer's `max_segment_size` setting.

### Update request timeout

(1.18.0-update-2) Update requests have a default timeout of 60 seconds.

## Write concurrency and indexing backpressure

### Update queue capacity and backpressure

(1.17.0) The update queue tracks up to one million pending changes. When the queue fills, it slows incoming writes.

(1.19.0-update-2) The default update queue capacity drops from 1,000,000 to 200 pending updates, so writes encounter queue backpressure sooner at the default setting.

### Parallel updates per shard

(github-releases) Version 1.17.0 caps parallel updates at 64 per shard. This limits how much write concurrency a single shard can use.

### Throttling for indexed-only search

(1.17.0) Enable the `prevent_unoptimized` optimizer setting to throttle updates to the indexing rate. This limits the buildup of large unoptimized segments whose points indexed-only queries can temporarily miss.

### Deferred updates and queue processing

(1.17.1) With `prevent_unoptimized` enabled, the server can defer point updates before applying and optimizing them.

(1.18.0-update-2) The update queue can keep processing other operations while waiting for deferred point updates.

## Resharding and collection operations

### Resharding retries and scale-down writes

(1.18.0-update-2) Resharding operations are idempotent and can be repeated after a crash. Once scale-down commits its write hash ring, writes route to the shards in the new ring.

### Retrying a shard transfer abort during resharding

(1.18.2) Aborting a shard transfer during resharding is now idempotent, so an abort can be retried.

### Shard-key queries during resharding

(1.18.3-update-2) This release fixes errors that could occur when queries specify shard keys during resharding, so applications can keep using shard keys while the operation runs.

### Collection operations during shard transfers

(1.17.1) Collection-level operations now handle locking during shard transfers correctly. They can also run when the collection contains a dummy shard.
