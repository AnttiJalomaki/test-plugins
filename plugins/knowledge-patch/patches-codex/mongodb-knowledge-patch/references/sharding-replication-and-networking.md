# Sharding, replication, and networking

## Secondary reads during orphan cleanup

From batch `8.2`: `terminateSecondaryReadsOnOrphanCleanup` defaults to `true`. A secondary read that started before a chunk migration committed can be terminated before orphaned documents are deleted, so clients must handle a read error. The default `orphanCleanupDelaySecs` is now `3600`, up from `900`.

## Pending range deletion without a shard key index

From batch `8.2`: `RangeDeletionMissingShardKeyIndex` identifies a sharded collection with a pending range deletion task and no index compatible with its shard key.

## Compound wildcard shard key indexes

From batch `8.2`: 8.2.2 disallows using compound wildcard indexes as shard key indexes.

## Sharding metadata inconsistency types

From batch `2026-09-mongodb-release-notes`: `checkMetadataConsistency` adds `AuthoritativeShardCatalogCollectionsPresent`, `IncompatibleUniqueIndexOnShardedCollection`, `InconsistentShardCatalogCollectionMetadata`, and `LegacyShardCacheCollectionsPresent`. It drops `ShardCatalogCacheCollectionMetadataMismatch`.

## Strict chunk check threshold

From batch `2026-09-mongodb-release-notes`: with `performStrictChunkChecksIfBelowThreshold`, `checkMetadataConsistency` compares full chunk metadata for a shard below the given chunk count and compares only counts at or above it.

```javascript
db.adminCommand({ checkMetadataConsistency: 1, performStrictChunkChecksIfBelowThreshold: 10000 })
```

## Targeted mirrored reads

From batch `8.2`: configure `mirrorReads.targetedMirroring` to mirror reads to tagged replica set members, including hidden members, to warm their caches. Both primaries and secondaries can send these reads.

## Initial sync phase tracking

From batch `2026-09-mongodb-release-notes`: during logical initial sync, `replSetGetStatus.initialSyncStatus` reports `phase`, `totalAttempts`, and `bytesPerSecond`. Each entry in `initialSyncStatus.initialSyncAttempts` reports its `phase`, `nodeUptimeSecs`, and `phaseDurations`.

## Ingress connection establishment rate limit

From batch `8.2`: enable the limiter and set the establishment rate, burst allowance, and queue depth with these server parameters. Monitor the queue and rejections in `serverStatus` under `connections.queuedForEstablishment` and `connections.establishmentRateLimit`.

```yaml
setParameter:
  ingressConnectionEstablishmentRateLimiterEnabled: true
  ingressConnectionEstablishmentRatePerSec: 100
  ingressConnectionEstablishmentBurstCapacitySecs: 1
  ingressConnectionEstablishmentMaxQueueDepth: 100
```

## Auditing clients behind load balancers

From batch `8.2`: for a client connecting to `mongos` through a load balancer, audit events record the originating client and load balancer IP addresses and ports. This behavior was introduced in 8.1.

## Audit log TCP peer

From batch `2026-09-mongodb-release-notes`: for the literal TCP peer address of an audited session, read `directRemote` in the `mongo` audit schema or `direct_endpoint` in OCSF. These fields are independent of any client address asserted in a PROXY protocol header.

## Client connection UUID

From batch `8.2`: the 8.1 changes expose the current client's connection UUID as `connectionStatus.authInfo.UUID`.
