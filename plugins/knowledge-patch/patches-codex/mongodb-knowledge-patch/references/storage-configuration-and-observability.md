# Storage, configuration, and observability

## Initial sync index-build memory

From batch `8.2`: initial sync index builds default to 10% of available RAM, bounded by 200 MB and 16 GB. Set `initialSyncIndexBuildMemoryPercentage` to change the percentage and `initialSyncIndexBuildMemoryMinMB` or `initialSyncIndexBuildMemoryMaxMB` to change the bounds.

## WiredTiger cache percentage

From batch `8.2`: use `storage.wiredTiger.engineConfig.cacheSizePct` to size the internal cache as a percentage of available memory, or pass `mongod --wiredTigerCacheSizePct 40` on the command line.

## Fast zstd compression

From batch `8.2`: `storage.wiredTiger.engineConfig.zstdCompressionLevel` accepts levels from `-7` to `22`. Negative levels favor compression and decompression speed over compression ratio.

## Session catalog partitions

From batch `2026-09-mongodb-release-notes`: starting in 9.0.1, set `sessionCatalogPartitions` to control how many partitions the session catalog uses for deployments with many concurrent sessions.

## Operation feature compatibility

From batch `8.2`: `$currentOp.versionContext` reports feature compatibility version information for the operation.

## Disk spilling diagnostics

From batch `8.2`: explain output standardizes spill metrics as `spills`, `spilledBytes`, `spilledRecords`, and `spilledDataStorageSize`. Slow query logs use stage-prefixed fields for the same measurements, such as `sortSpills` for the sort stage.

## Change stream field emission

From batch `8.2`: 8.2.1 restores the pre-8.2 behavior for emitting `collectionUUID` and `updateDescription.disambiguatedPaths` in change stream events.

## Renamed server status fields

From batch `2026-09-mongodb-release-notes`: read `metrics.changeStreams.option.showExpandedEvents` in place of `metrics.changeStreams.showExpandedEvents`. The `shardingStatistics.databaseVersionUpdateCounters` document moves to `shardingStatistics.databaseShardingMetadataStatistics` with a new set of fields.

## Pre-image purge counts

From batch `2026-09-mongodb-release-notes`: the `serverStatus` counters `changeStreamPreImages.purgingJob.docsDeleted` and `changeStreamPreImages.purgingJob.bytesDeleted` can report estimates when `config.system.preimages` lacks size and count information.

## Change stream cursor diagnostics

From batch `2026-09-mongodb-release-notes`: on each `mongod` and `mongos`, `serverStatus.metrics.changeStreams.cursor` reports `open.total`, `open.pinned`, `totalOpened` (including cursors created on resume), and `lifespan` (closed cursor count and average lifetime in microseconds). Use `cursor.changeStreams.optime` from `currentOp` or `$currentOp` to see a cursor's oplog position.
