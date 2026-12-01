# Operations, Cluster, and Modules

## Cluster migration and resource statistics

### Atomic cluster slot migration

Source batch: 8.0-8.6.

Redis 8.4 adds `CLUSTER MIGRATION` for atomic slot migration. During a migration in 8.4.0, `FT.SEARCH`, `FT.AGGREGATE`, `FT.CURSOR`, `FT.HYBRID`, `TS.MGET`, `TS.MRANGE`, `TS.MREVRANGE`, and `TS.QUERYINDEX` may return partial or duplicate results.

### Slot usage and key-size metrics

Source batch: 8.0-8.6.

`CLUSTER SLOT-STATS` reports per-slot key count, CPU time, and network I/O, and Redis 8.6 uses `cluster-slot-stats-enabled` to select which resource statistics to collect. `INFO KEYSIZES` reports key-size distributions, and 8.6 adds `key-memory-histograms` for memory consumption per data type.

## Memory, eviction, and hot keys

### Runtime memory tracking

Source batch: 8.8.1.

Memory tracking can be enabled at runtime in non-clustered mode.

### Least-recently-modified eviction

Source batch: 8.0-8.6.

Redis 8.6 adds `volatile-lrm` for keys with expiration and `allkeys-lrm` for all keys. For example, `CONFIG SET maxmemory-policy allkeys-lrm` evicts based on least recent modification.

### Hot-key detection

Source batch: 8.0-8.6.

Redis 8.6 adds `HOTKEYS` to detect and report hot keys. Run `HOTKEYS HELP` for command syntax starting in 8.6.1.

## Backup and failover durability

### Multi-part AOF backup and restore

Source batch: 8.10.0.

`BACKUP` provides node-side backup and restore based on multi-part AOF.

### Cuckoo filter failover durability

Source batch: 8.0-8.6.

Redis 8.2.8, 8.4.5, and 8.6.5 replicate `CF.LOADCHUNK` data chunks so a failover preserves the loaded filter data.

## Notifications and module APIs

### Keyspace notification events

Source batch: 8.0-8.6.

Redis 8.2 adds `OVERWRITTEN` for complete replacement of a key's value and `TYPE_CHANGED` for a change in its data type.

### Hash field notifications

Source batch: 8.8.1.

Subkey notifications let subscribers observe changes at the level of individual hash fields.

### Module configuration and notification APIs

Source batch: 8.0-8.6.

Redis 8.2 lets modules access server configuration through the `RedisModule_Get*` and `RedisModule_Set*` APIs. `RM_UnsubscribeFromKeyspaceEvents` unregisters specific keyspace notifications.
