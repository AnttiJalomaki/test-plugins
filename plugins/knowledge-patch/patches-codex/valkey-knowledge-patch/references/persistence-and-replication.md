# Persistence and replication

## Snapshot methods, compression, and schedules

### Forkless snapshots and full sync in 9.2

Source: `2026-11-valkey-io-valkey-release-notes`.

Enable `forkless-infrastructure-enabled` and set `forkless-policy` to `prefer-forkless` to prefer background-thread snapshots for RDB saves and disk-based or diskless replication full syncs. The policy also accepts `require-fork`.

```conf
forkless-infrastructure-enabled yes
forkless-policy prefer-forkless
```

Use `INFO persistence` to inspect the save method and progress, including `forkless_estimated_seconds_remaining` during diskless full sync. The `forkless_fallbacks_*` counters are under `INFO debug`.

### RDB and replication compression in 9.2

Source: `2026-11-valkey-io-valkey-release-notes`.

`rdbcompression` controls the on-disk RDB format and defaults to per-string LZF. Set `rdbcompression lz4` for whole-stream compression or select Zstd for another streaming codec. AOF bases can use streaming-compressed RDB preambles, including compressed full-sync RDB files.

Set `repl-compression` independently for the replication wire format, including full sync. Replication supports LZ4 and Zstd, with capability negotiation allowing uncompressed transfer to replicas that lack support.

### Snapshot schedules and expiration in 9.2

Source: `2026-11-valkey-io-valkey-release-notes`.

Active expiration of keys and hash fields counts toward the change thresholds in `save` directives. Expiration-heavy workloads can reach those thresholds and trigger background saves more often.

## AOF recovery and replay

### AOF recovery of incomplete transactions

Source: `2026-09-valkey-io-valkey-release-notes`.

In 9.0.6 and 9.1.2, recovery from a truncated AOF discards the entire unfinished `MULTI` transaction. Later writes remain replayable after another restart.

### AOF replay with a disabled default user

Source: `2026-09-valkey-io-valkey-release-notes`.

In 9.0.6 and 9.1.2, AOF loading replays commands without ACL checks, including when the default user is disabled.

### AOF recovery from a torn annotation

Source: `2026-11-valkey-io-valkey-release-notes`.

The November maintenance releases and 9.2.0 treat an incomplete annotation at the end of an AOF as a short read. Recover it with `aof-load-truncated yes` or `valkey-check-aof --fix`.

### Multipart AOF validation

Source: `2026-10-valkey-io-valkey-release-notes`.

In 9.0.7 and 9.1.3, `valkey-check-aof` recognizes an RDB base file with the `VALKEY` signature when checking a multipart AOF.

### Repeated expiration options in persistence and replication

Source: `2026-11-valkey-io-valkey-release-notes`.

Version 9.0.8 fixes replay of `HSETEX` with repeated `EX`, `PX`, or `EXAT` options. Versions 9.1.4 and 9.2.0 fix replay for both `HSETEX` and `MSETEX`, preserving these writes in replication and AOF reloads.

## Snapshot validation and compatibility

### RDB and RESTORE payload validation

Source: `2026-09-valkey-io-valkey-release-notes`.

Versions 9.0.6 and 9.1.2 always validate listpacks on RDB load and `RESTORE` and reject malformed stream payloads. The `sanitize-dump-payload` setting is a no-op in both releases, and its associated ACL flags are also no-ops in 9.1.2.

### Slot import metadata in RDB snapshots

Source: `2026-09-valkey-io-valkey-release-notes`.

Versions 9.0.6 and 9.1.2 reject RDB slot-import records with invalid slot ranges or job-name lengths when loading a snapshot.

### Listpack compatibility between 9.0 and 9.1

Source: `2026-10-valkey-io-valkey-release-notes`.

Version 9.1.3 fixes a listpack encoding incompatibility that could cause RDB loads and replication between 9.0 and 9.1.x to fail for entries of certain lengths.

### Persistence and cluster backports to 7.2

Source: `2026-10-valkey-io-valkey-release-notes`.

Version 7.2.15 backports the 9.x AOF transaction recovery and ACL replay changes, RDB and `RESTORE` payload validation, cluster module message type `255` support, and `GEORADIUS` destination-key ACL enforcement.

## Dual-channel replication

### Dual-channel replication in 9.0.5

Source: `9.0.0`.

The RDB connection now advertises `replica-announce-ip` and sends the replica version. This fixes stale replica addresses behind NAT and full-sync failures for data such as hash-field TTLs.

### Dual-channel resynchronization in 9.2.1

Source: `2026-11-valkey-io-valkey-release-notes`.

A replica aborts and resynchronizes if the primary link breaks while it is applying buffered data during dual-channel replication.

