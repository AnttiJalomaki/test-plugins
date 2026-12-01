---
name: mongodb-knowledge-patch
description: MongoDB
version: "9.0.8"
license: MIT
metadata:
  author: Nevaberry
---


# MongoDB compatibility guidance

Use this skill when upgrading MongoDB, adapting queries or validation,
configuring replication and storage, or updating operational diagnostics.
The topic references contain the full guidance; the sections below provide
quick access to compatibility changes and commonly used features.

## Topic index

| Reference | Topics |
| --- | --- |
| [Compatibility, upgrades, and known issues](references/compatibility-upgrades-and-known-issues.md) | FCV, downgrades, index compatibility, platform startup failures, upgrade and recovery issues, archive paths |
| [Encryption, validation, and Stable API](references/encryption-validation-and-stable-api.md) | Encrypted queries, shared library requirements, X.509, BSON and schema validation, geospatial errors, Stable API |
| [Aggregation, queries, and search](references/aggregation-queries-and-search.md) | Memory and transaction limits, query settings and statistics, expressions, time series, search indexes on views |
| [Sharding, replication, and networking](references/sharding-replication-and-networking.md) | Orphan cleanup, shard key indexes, metadata checks, mirrored reads, initial sync phases, connection limiting, audit addresses |
| [Storage, configuration, and observability](references/storage-configuration-and-observability.md) | Initial sync memory, WiredTiger, session partitions, spill metrics, change streams, server status fields |

## Breaking changes and deprecations

### Feature compatibility and downgrades

Upgrading from 8.0 to 8.2 requires FCV `8.0`. Downgrades are limited to one
release step, and FCV cannot be downgraded to or from a minor release.
Community Edition binary downgrades are unsupported. Enterprise binary
downgrades after an FCV change require support assistance.

### Encryption query analysis and string queries

`mongocryptd` is deprecated in 9.0. Use the Automatic Encryption Shared Library
for automatic encryption query analysis.
Queryable Encryption prefix, suffix, and substring queries are generally
available in 9.0; using them in `mongosh` requires that library at 9.0 or later.

The 8.2 encrypted string query preview is only for use outside production.
Plan to drop affected collections before adopting the generally available
feature. For the preview in `mongosh`, separately install Automatic Encryption
Shared Library 8.2 or later and pass its path with `--cryptSharedLibPath`.

### BSON ingestion validation

The server validates all incoming BSON objects by default and rejects invalid
data. `net.wireObjectCheck` and its corresponding CLI flags are deprecated.

### Geospatial and shard key indexes

When geospatial index generation encounters both GeoJSON and legacy numeric
coordinates, it uses GeoJSON. Rebuild affected indexes if queries rely on
legacy coordinates that appeared first.
8.2.2 disallows compound wildcard indexes as shard key indexes.

### Secondary read errors during orphan cleanup

`terminateSecondaryReadsOnOrphanCleanup` defaults to `true`. A secondary read
that started before a chunk migration committed can be terminated before
orphaned documents are deleted; clients must handle a read error.
`orphanCleanupDelaySecs` now defaults to `3600`, up from `900`.

### Query and server status consumers

For `$queryStats`, read cursor and batch data from `metrics.cursor`, execution
data from `metrics.queryExec`, planner data from `metrics.queryPlanner`, and
write data from `metrics.writes`.
Read `metrics.changeStreams.option.showExpandedEvents` in place of
`metrics.changeStreams.showExpandedEvents`.
`shardingStatistics.databaseVersionUpdateCounters` moves to
`shardingStatistics.databaseShardingMetadataStatistics` with a new set of fields.

## Upgrade and deployment checks

### Index listings and Mongoose

At FCV 9.0, `listIndexes` reports `collation: { locale: "simple" }` for
simple-collation indexes, which can cause Mongoose `syncIndexes()` to rebuild
unchanged indexes. Upgrade Mongoose to 9.10.4 or 8.24.5 on the corresponding
release line, or replace startup `syncIndexes()` with `createIndexes()` and
run index synchronization as an explicit deployment step.

### Config servers and time series collections

Before upgrading a sharded cluster with dedicated config servers to an
affected 9.0 release, set `ShardingTaskExecutorPoolMinSizeForConfigServers` to
`1` if `ShardingTaskExecutorPoolMinSize` exceeds `1`. For embedded config
servers, obtain deployment-specific configuration guidance from support.
A database with more than 5,000 time series collections can prolong a 9.0
upgrade and cause write latency spikes. Drop unused time series collections
before upgrading to reduce the impact.

### Version-specific incidents

The compatibility reference details these version-specific issues:

- `mongocryptd` messages are capped at 16 KiB in 8.2.4 and 8.2.5, which can
  break larger commands using automatic Client-Side Field Level Encryption
  or Queryable Encryption. Skip those versions for `mongocryptd` or use
  `crypt_shared`.
- In 8.2.0, `mongocryptd`, `mongod`, and `mongos` fail to start on Windows
  with `--logpath NUL`.
- 8.2 binaries can crash at startup on Linux kernel 6.19 due to a TCMalloc
  incompatibility, including in container deployments on that kernel.
- In 9.0.0 through 9.0.2, an interrupted chunk operation can block recovery
  during shard step-up. Restart the hung node to let another member become
  primary, and upgrade to 9.0.4 for the fix.
- On affected 9.0 versions, an unclean shutdown followed by file-copy initial
  sync can cause a crash loop. On self-managed deployments, restart the
  affected node with `initialSyncMethod` set to `logical` to complete sync.
- In 9.0.8, cross-compiled archive directory names use the target architecture;
  scripts constructing paths into those archives should use that architecture.

## Query limits and settings

### Memory and transaction limits

A query exceeding the greater of 1 GB or 20% of the memory available to the
server process fails by default with `ExceededMemoryLimit` or
`QueryExceededMemoryLimitNoDiskUseAllowed`.
Change the query limit with `internalQueryMaxMemoryUsageBytesPerOperation`
at startup, at runtime, or through query settings.
The separate per-expression evaluation limit is 100 MB; change it with
`internalQueryMaxSingleExpressionMemoryUsageBytes` at startup or runtime.

`maxConcurrentMultiDocumentTransactions` defaults to 10,000 open
multi-document transactions for external clients. At the limit, attempts to
start another transaction return `TooManyOpenTransactions`.
Starting in 8.1 and 8.0.5, queries that spill to disk fail when free space is low.

### One execution or one query shape

Pass `querySettings` to `find`, `distinct`, or `aggregate` for one execution.
The server merges these with stored query-shape settings; stored values take
precedence for conflicting fields.
At FCV 9.0 or later, use `settings.maxTimeMS` in `setQuerySettings` to impose
a query-shape time limit, or `queryKnobs` to override supported internal server
parameters for a query shape. The query reference includes a time-limit example.

### Statistics sampling and memory diagnostics

`$queryStats` collects statistics for `insert`, `update`, and `delete` and
samples reads and writes by default. `internalQueryStatsSampleRate` and
`internalQueryStatsWriteCmdSampleRate` both default to `0.01` (1%).
Monitor query memory limits in `serverStatus` using
`metrics.query.operationsFailedDueToMemoryLimit` and
`metrics.query.peakMemoryUsageOperation`.

## Validation and query features

### Collection constraints and logged failures

Set `validationLevel: "constraint"` to apply the validator to all inserts and
updates and guarantee that every document in the collection satisfies it.
Use `validationAction: "errorAndLog"`, introduced in 8.1, to reject invalid
writes and record errors in the `mongod` log.
The validation reference includes examples and geospatial error diagnostics.

### Search indexes on views

Starting in 8.1, `createSearchIndexes`, `updateSearchIndex`, `dropSearchIndex`,
and `$listSearchIndexes` work on standard views whose pipelines use only
`$addFields`, `$set`, or `$match` wrapping `$expr`.
A suitably indexed view supports `$search` and `$searchMeta` with a search
index or `$vectorSearch` with a vector search index.

### Expressions and time series

`aggregate()` can use `$currentDate` to return the server's current time.
Starting in 8.2.8, `chars` for `$trim`, `$ltrim`, and `$rtrim` is limited to
4096 characters.
`$accumulator`, `$function`, and `$where` come out of deprecation and run on
a WebAssembly-based engine; server-side JavaScript excludes `ppc64le`.
On time series collections, `find`, `aggregate`, and `listIndexes` return the
user-facing namespace in `cursor.ns`; `renameCollection` supports these collections.

## Replication, storage, and diagnostics

### Cache warming and initial sync memory

Configure `mirrorReads.targetedMirroring` to mirror reads to tagged replica
set members, including hidden members, to warm their caches. Both primaries
and secondaries can send these reads.
Initial sync index builds default to 10% of available RAM, bounded by 200 MB
and 16 GB. Set `initialSyncIndexBuildMemoryPercentage` for the percentage and
`initialSyncIndexBuildMemoryMinMB` or `initialSyncIndexBuildMemoryMaxMB` for bounds.

### WiredTiger settings

Use `storage.wiredTiger.engineConfig.cacheSizePct` to size the internal cache
as a percentage of available memory, or pass `mongod --wiredTigerCacheSizePct 40`.
`storage.wiredTiger.engineConfig.zstdCompressionLevel` accepts `-7` to `22`;
negative levels favor compression and decompression speed over compression ratio.

### Network and change stream diagnostics

The networking reference provides the ingress connection establishment
limiter configuration and its queue and rejection metrics.
For the literal TCP peer address in audit events, use `directRemote` in the
`mongo` schema or `direct_endpoint` in OCSF, independently of any client
address asserted in a PROXY protocol header.
On each `mongod` and `mongos`, `serverStatus.metrics.changeStreams.cursor`
reports open, pinned, total-opened, and lifespan information. Use
`cursor.changeStreams.optime` from `currentOp` or `$currentOp` for oplog position.
The observability reference details these fields and pre-image purge estimates.
