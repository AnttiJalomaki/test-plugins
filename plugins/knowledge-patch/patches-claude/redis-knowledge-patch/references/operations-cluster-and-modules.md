# Operations, Cluster, and Modules

## Slot migration and metrics

### Atomic cluster slot migration
Version boundary: Added in 8.4.0

`CLUSTER MIGRATION` performs atomic slot migration. During a migration in 8.4.0, `FT.SEARCH`, `FT.AGGREGATE`, `FT.CURSOR`, `FT.HYBRID`, `TS.MGET`, `TS.MRANGE`, `TS.MREVRANGE`, and `TS.QUERYINDEX` may return partial results or duplicates.

Source: <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.4-release-notes>

### Slot usage and key-size metrics
Version boundary: Added in 8.2

`CLUSTER SLOT-STATS` reports per-slot key count, CPU time, and network I/O. `INFO KEYSIZES` reports key-size distributions for basic data types. Starting in 8.6.0, `cluster-slot-stats-enabled` selects which per-slot resource statistics to collect.

Source: <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.2-release-notes> <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.4-release-notes> <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.6-release-notes>

## Memory and hot keys

### Least-recently-modified eviction
Version boundary: Added in 8.6.0

Set `maxmemory-policy volatile-lrm` to evict by last modification among keys with expiration, or `maxmemory-policy allkeys-lrm` to apply the policy to all keys.

Source: <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.6-release-notes>

### Hot-key detection
Version boundary: Added in 8.6.0

`HOTKEYS` detects and reports hot keys. `HOTKEYS HELP` is available starting in 8.6.1.

Source: <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.6-release-notes>

### Key memory histograms
Version boundary: Added in 8.6.0

`key-memory-histograms` controls collection of memory consumption histograms by data type. The reported metrics include `db0_distrib_lists_sizes`, `db0_distrib_sets_sizes`, `db0_distrib_hashes_sizes`, and `db0_distrib_zsets_sizes`.

Source: <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.6-release-notes>

### Runtime memory tracking
Version boundary: Changed in 8.8.0

Memory tracking can be enabled at runtime in non-clustered mode.

Source: <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.8-release-notes/>

## Persistence and failover

### Multi-part AOF backup and restore
Version boundary: Added in 8.10.0

The `BACKUP` command provides node-side backup and restore using multi-part AOF (MP-AOF).

Source: <https://github.com/redis/redis/releases/tag/8.10.0>

### Cuckoo filter failover durability
Version boundary: Changed in 8.2.8, 8.4.5, and 8.6.5

`CF.LOADCHUNK` now replicates the loaded data chunks, preventing silent loss of restored Cuckoo filter data on failover.

Source: <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.2-release-notes> <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.4-release-notes> <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.6-release-notes>

## Notifications

### Overwrite and type-change notifications
Version boundary: Added in 8.2

Keyspace notifications can distinguish a complete overwrite of a key's value (`OVERWRITTEN`) from a change of its type (`TYPE_CHANGED`). Module code can unregister specific subscriptions with `RM_UnsubscribeFromKeyspaceEvents`.

Source: <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.2-release-notes>

### Hash field notifications
Version boundary: Added in 8.8.0

Subkey notifications for hashes can report events at the field level.

Source: <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.8-release-notes/>
