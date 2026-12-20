# Persistence and replication

## Snapshots and payload validation

### Sorted-set validation on load
Version boundary: Changed in 7.2.14

RDB loads and `RESTORE` reject `NaN` scores in listpack- and ziplist-encoded sorted sets.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/7.2.14/00-RELEASENOTES>

### RDB and RESTORE payload validation
Version boundary: Changed in 9.0.6 and 9.1.2

RDB loads and `RESTORE` always validate listpacks and reject stream payloads with invalid lengths or field counts or mismatched live and deleted entry counts. In 9.0.6, `sanitize-dump-payload` is a deprecated no-op, and the 9.1.2 notes specify that the setting and its ACL flags have no effect.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.0.6>, <https://github.com/valkey-io/valkey/releases/tag/9.1.2>

### Listpack compatibility between 9.0 and 9.1
Version boundary: Changed in 9.1.3

This release fixes a listpack encoding mismatch for entries of certain lengths that could break RDB loading and replication between 9.0 and 9.1.x.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.1.3>

### Forkless snapshots and replica full sync
Version boundary: Added in 9.2.0

Forkless RDB snapshots and disk or diskless replica full syncs can take a snapshot in a background thread. Opt in with `forkless-infrastructure-enabled` and use the GA `forkless-policy` setting, which accepts `require-fork` and `prefer-forkless`. `INFO persistence` reports the save method and progress, including during diskless forkless full sync.

```conf
forkless-infrastructure-enabled yes
forkless-policy prefer-forkless
```

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

### RDB and replication compression
Version boundary: Added in 9.2.0

`rdbcompression lz4` selects whole-stream LZ4 for on-disk RDB files. The default still uses per-string LZF. Streaming compression also supports Zstd for RDB and replication, and a streaming-compressed RDB can serve as an AOF base preamble.

`repl-compression` controls the replication wire format independently of `rdbcompression`, including during full sync. Steady-state LZ4 is negotiated per replica, with uncompressed streams for older and opted-out replicas. Full-sync LZ4 requires support from every attaching replica and otherwise falls back to an uncompressed stream.

```conf
rdbcompression lz4
```

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

### Active expiration and snapshot schedules
Version boundary: Changed in 9.2.0

Active expiration of keys and hash fields increments the dirty counter, so configured save points can trigger `BGSAVE` more often.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

## AOF recovery and validation

### AOF recovery of incomplete transactions
Version boundary: Changed in 9.0.6 and 9.1.2

When an AOF ends partway through a transaction, recovery truncates the file back to the start of the `MULTI` block. This lets a later restart replay writes appended after recovery.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.0.6>, <https://github.com/valkey-io/valkey/releases/tag/9.1.2>

### AOF replay with a disabled default user
Version boundary: Changed in 9.0.6 and 9.1.2

AOF replay skips ACL checks, so it can recover writes even when the default user is disabled.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.0.6>, <https://github.com/valkey-io/valkey/releases/tag/9.1.2>

### September fixes available on the 7.2 line
Version boundary: Changed in 7.2.15

The 7.2 line gains the earlier fixes for incomplete AOF transactions, AOF replay with a disabled default user, listpack and stream payload validation, module timers that stop themselves, cluster module message type `255`, and `GEORADIUS` destination ACL checks. In 7.2, `sanitize-dump-payload` and its ACL flags become no-ops with this release.

Source: <https://github.com/valkey-io/valkey/releases/tag/7.2.15>

### Multipart AOF validation
Version boundary: Changed in 9.0.7 and 9.1.3

`valkey-check-aof` accepts RDB base files with the `VALKEY` signature when checking a multipart AOF.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.0.7>, <https://github.com/valkey-io/valkey/releases/tag/9.1.3>

### AOF recovery from a torn annotation
Version boundary: Changed in 7.2.16, 8.0.13, 8.1.12, 9.0.8, 9.1.4, and 9.2.0

An incomplete annotation at the end of an AOF is handled as a short read. `aof-load-truncated` or `valkey-check-aof --fix` can truncate it so the AOF can load.

Source: <https://github.com/valkey-io/valkey/releases/tag/7.2.16>, <https://github.com/valkey-io/valkey/releases/tag/8.0.13>, <https://github.com/valkey-io/valkey/releases/tag/8.1.12>, <https://github.com/valkey-io/valkey/releases/tag/9.0.8>, <https://github.com/valkey-io/valkey/releases/tag/9.1.4>, <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

## Replication and AOF replay

### Expired hash fields in replication and AOF
Version boundary: Changed in 9.0.7 and 9.1.3

`HDEL`, `HGETDEL`, `HPERSIST`, and `HEXPIRE` omit fields they treat as expired when propagating the command. This keeps replica and AOF replay behavior in sync.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.0.7>, <https://github.com/valkey-io/valkey/releases/tag/9.1.3>

### Copying hashes with expired fields
Version boundary: Changed in 9.0.7 and 9.1.3

`COPY` includes expired hash fields that still await cleanup so their subsequent deletion propagates to replicas.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.0.7>, <https://github.com/valkey-io/valkey/releases/tag/9.1.3>

### Repeated expiration options in persistence and replication
Version boundary: Changed in 9.0.8, 9.1.4, and 9.2.0

`HSETEX` writes with repeated `EX`, `PX`, or `EXAT` options can be replayed by replicas and during AOF loading. The same fix applies to `MSETEX` in 9.1.4 and 9.2.0.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.0.8>, <https://github.com/valkey-io/valkey/releases/tag/9.1.4>, <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

## Replication connections and full sync

### Dual-channel replication metadata
Version boundary: Changed in 9.0.5

The RDB connection in dual-channel replication announces the configured `replica-announce-ip`, avoiding stale replica entries behind NAT. It also sends the replica version so full sync can handle data such as hash-field TTLs.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/9.0.5/00-RELEASENOTES>

### Replication throttling
Version boundary: Added in 9.2.0

`repl-throttling-enabled` optionally slows client writes when a replica falls behind to avoid disconnects and full syncs.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

### Full-sync duration metric
Version boundary: Added in 9.2.0

`INFO replication` reports the replica's most recent full-sync duration in `last_successful_sync_duration_ms`.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

### Dual-channel resynchronization
Version boundary: Changed in 9.2.1

A replica aborts and resynchronizes if the primary link breaks while the replica is applying its local buffer during dual-channel replication.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.1>
