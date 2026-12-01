# Sharding, replication, and networking

## Chunk migration and shard key indexes

### Secondary reads during orphan cleanup [^8.2]

`terminateSecondaryReadsOnOrphanCleanup` defaults to `true`. A secondary read that started before a chunk migration committed can be terminated before orphaned documents are deleted, so clients must handle a read error. The default `orphanCleanupDelaySecs` is now `3600`, up from `900`.

### Compound wildcard shard key indexes [^8.2]

8.2.2 disallows using compound wildcard indexes as shard key indexes.

### Pending range deletion without a shard key index [^8.2]

`RangeDeletionMissingShardKeyIndex` identifies a sharded collection with a pending range deletion task and no index compatible with its shard key.

## Sharding metadata checks

### Sharding metadata inconsistency types [^2026-09-mongodb-release-notes]

`checkMetadataConsistency` adds `AuthoritativeShardCatalogCollectionsPresent`, `IncompatibleUniqueIndexOnShardedCollection`, `InconsistentShardCatalogCollectionMetadata`, and `LegacyShardCacheCollectionsPresent`. It drops `ShardCatalogCacheCollectionMetadataMismatch`.

### Strict chunk check threshold [^2026-09-mongodb-release-notes]

With `performStrictChunkChecksIfBelowThreshold`, `checkMetadataConsistency` compares full chunk metadata for a shard below the given chunk count and compares only counts at or above it.

```javascript
db.adminCommand({ checkMetadataConsistency: 1, performStrictChunkChecksIfBelowThreshold: 10000 })
```

## Replica set reads and initial sync

### Targeted mirrored reads [^8.2]

Configure `mirrorReads.targetedMirroring` to mirror reads to tagged replica set members, including hidden members, to warm their caches. Both primaries and secondaries can send these reads.

### Initial sync index-build memory [^8.2]

Initial sync index builds default to 10% of available RAM, bounded by 200 MB and 16 GB. Set `initialSyncIndexBuildMemoryPercentage` to change the percentage and `initialSyncIndexBuildMemoryMinMB` or `initialSyncIndexBuildMemoryMaxMB` to change the bounds.

### Initial sync phase tracking [^2026-09-mongodb-release-notes]

During logical initial sync, `replSetGetStatus.initialSyncStatus` reports `phase`, `totalAttempts`, and `bytesPerSecond`. Each entry in `initialSyncStatus.initialSyncAttempts` reports its `phase`, `nodeUptimeSecs`, and `phaseDurations`.

## Client connections

### Ingress connection establishment rate limit [^8.2]

Enable the limiter and set the establishment rate, burst allowance, and queue depth with these server parameters. Monitor the queue and rejections in `serverStatus` under `connections.queuedForEstablishment` and `connections.establishmentRateLimit`.

```yaml
setParameter:
  ingressConnectionEstablishmentRateLimiterEnabled: true
  ingressConnectionEstablishmentRatePerSec: 100
  ingressConnectionEstablishmentBurstCapacitySecs: 1
  ingressConnectionEstablishmentMaxQueueDepth: 100
```

### Client connection UUID [^8.2]

The 8.1 changes expose the current client's connection UUID as `connectionStatus.authInfo.UUID`.

[^8.2]: Source batch: `8.2`.
[^2026-09-mongodb-release-notes]: Source batch: `2026-09-mongodb-release-notes`.
