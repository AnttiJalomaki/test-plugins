# Storage, configuration, and observability

## Storage and concurrency configuration

### WiredTiger cache percentage [^8.2]

Use `storage.wiredTiger.engineConfig.cacheSizePct` to size the internal cache as a percentage of available memory, or pass `mongod --wiredTigerCacheSizePct 40` on the command line.

### Fast zstd compression [^8.2]

`storage.wiredTiger.engineConfig.zstdCompressionLevel` accepts levels from `-7` to `22`. Negative levels favor compression and decompression speed over compression ratio.

### Concurrent multi-document transactions [^2026-09-mongodb-release-notes]

`maxConcurrentMultiDocumentTransactions` defaults to 10,000 open multi-document transactions for external clients. Once the server reaches the limit, attempts to start another transaction return `TooManyOpenTransactions`.

### Session catalog partitions [^2026-09-mongodb-release-notes]

Starting in 9.0.1, set `sessionCatalogPartitions` to control how many partitions the session catalog uses for deployments with many concurrent sessions.

## Query statistics and execution diagnostics

### Query statistics coverage [^8.2]

In 8.2, `$queryStats` reports slow execution-ticket acquisitions in `metrics.delinquentAcquisitions`, `metrics.totalAcquisitionDelinquencyMillis`, and `metrics.maxAcquisitionDelinquencyMillis`. The 8.1 changes also extend query statistics collection to `count` and `distinct`.

### Default query statistics sampling [^2026-09-mongodb-release-notes]

`$queryStats` now collects statistics for `insert`, `update`, and `delete` and samples both reads and writes by default. The read parameter `internalQueryStatsSampleRate` and the write parameter `internalQueryStatsWriteCmdSampleRate` both default to `0.01` (1%).

### Query statistics output [^2026-09-mongodb-release-notes]

Update consumers of `$queryStats` to read cursor and batch data from `metrics.cursor`, execution data from `metrics.queryExec`, planner data from `metrics.queryPlanner`, and write data from `metrics.writes`.

### Query memory diagnostics [^2026-09-mongodb-release-notes]

Use `serverStatus` fields `metrics.query.operationsFailedDueToMemoryLimit` and `metrics.query.peakMemoryUsageOperation` to monitor the operation limit. For supported stages such as `$project` and `$lookup`, classic-engine explain output at `executionStats` verbosity or higher includes `expressionEvaluationPeakMemoryBytes`.

### Disk spilling diagnostics [^8.2]

Explain output standardizes spill metrics as `spills`, `spilledBytes`, `spilledRecords`, and `spilledDataStorageSize`. Slow query logs use stage-prefixed fields for the same measurements, such as `sortSpills` for the sort stage.

### Operation feature compatibility [^8.2]

`$currentOp.versionContext` reports feature compatibility version information for the operation.

## Auditing network addresses

### Auditing clients behind load balancers [^8.2]

For a client connecting to `mongos` through a load balancer, audit events record the originating client and load balancer IP addresses and ports. This behavior was introduced in 8.1.

### Audit log TCP peer [^2026-09-mongodb-release-notes]

For the literal TCP peer address of an audited session, read `directRemote` in the `mongo` audit schema or `direct_endpoint` in OCSF. These fields are independent of any client address asserted in a PROXY protocol header.

## Change streams and server status compatibility

### Change stream field emission [^8.2]

8.2.1 restores the pre-8.2 behavior for emitting `collectionUUID` and `updateDescription.disambiguatedPaths` in change stream events.

### Renamed server status fields [^2026-09-mongodb-release-notes]

Read `metrics.changeStreams.option.showExpandedEvents` in place of `metrics.changeStreams.showExpandedEvents`. The `shardingStatistics.databaseVersionUpdateCounters` document moves to `shardingStatistics.databaseShardingMetadataStatistics` with a new set of fields.

### Pre-image purge counts [^2026-09-mongodb-release-notes]

The `serverStatus` counters `changeStreamPreImages.purgingJob.docsDeleted` and `changeStreamPreImages.purgingJob.bytesDeleted` can report estimates when `config.system.preimages` lacks size and count information.

### Change stream cursor diagnostics [^2026-09-mongodb-release-notes]

On each `mongod` and `mongos`, `serverStatus.metrics.changeStreams.cursor` reports `open.total`, `open.pinned`, `totalOpened` (including cursors created on resume), and `lifespan` (closed cursor count and average lifetime in microseconds). Use `cursor.changeStreams.optime` from `currentOp` or `$currentOp` to see a cursor's oplog position.

[^8.2]: Source batch: `8.2`.
[^2026-09-mongodb-release-notes]: Source batch: `2026-09-mongodb-release-notes`.
