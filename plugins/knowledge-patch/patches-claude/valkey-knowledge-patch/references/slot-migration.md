# Atomic slot migration

Batch attributions: `9.0-atomic-slot-migration`, `9.0.0`, `2026-09-valkey-io-valkey-release-notes`, `2026-10-valkey-io-valkey-release-notes`, `2026-11-valkey-io-valkey-release-notes`.

## Starting and cancelling migrations in Valkey 9.0

### Start an atomic slot migration

Run `CLUSTER MIGRATESLOTS` on the source primary. Repeat `SLOTSRANGE <start> <end> NODE <target-node-id>` to queue multiple migrations in one command.

```text
CLUSTER MIGRATESLOTS SLOTSRANGE 0 99 NODE <target-a-id> SLOTSRANGE 200 299 NODE <target-b-id>
```

The source keeps serving the slots while the target catches up, then briefly pauses mutations before transferring ownership atomically. Same-slot multi-key commands avoid migration-related retry errors, and clients avoid `ASK` redirects during the copy.

### Cancel migrations and roll back

`CLUSTER CANCELSLOTMIGRATIONS` cancels all ongoing migrations originating on the node that receives the command. Valkey automatically discards staged data on cancellation or failure.

## Status and retention in Valkey 9.0

### Query migration status

`CLUSTER GETSLOTMIGRATIONS` returns one entry per active or recently completed job. The outer reply is an array, with each entry encoded as an alternating field/value array in RESP2 or a map in RESP3. The command belongs to the `@admin`, `@dangerous`, and `@slow` ACL categories.

- `state` is terminal when it is `success`, `failed`, or `cancelled`. All other values indicate an active job. `message` contains human-readable status text or an empty string.
- `name` is a unique 40-byte job identifier. `operation` is `EXPORT` or `IMPORT` from the queried node's perspective. `slot_ranges` is a space-separated string of inclusive ranges, such as `0-99 200-299`.
- `create_time`, `last_update_time`, and `last_ack_time` are Unix timestamps in seconds for job start, last status change, and last heartbeat, respectively. `cow_size` reports copy-on-write overhead in bytes.

### Migration log retention and visibility

`cluster-slot-migration-log-max-len` controls how many entries the node keeps in memory. At the limit Valkey evicts the oldest inactive entry, while active jobs stay visible even above the limit. The log is cleared on restart.

Query either participating primary or a replica of the target shard. Entries on the participating primaries also include `source_node` and `target_node`.

## Authentication and connection reuse

### Authenticated slot migration in 9.2

Add `AUTH username password` to a target's `NODE` clause in `CLUSTER MIGRATESLOTS` to authenticate to that target. The slow log and `MONITOR` redact these credentials.

### Resetting pooled import connections

In 9.0.6 and 9.1.2, `RESET` clears `CLIENT IMPORT-SOURCE` state so pooled connections resume normal key expiration behavior when reused.

## Migration behavior and failover controls

### Cross-database COPY during slot migration

During slot migration, 9.0.6 and 9.1.2 reject cross-database `COPY` regardless of option order.

### Atomic slot migration with numbered databases

In 9.0.7 and 9.1.3, with `cluster-databases` greater than one, writes made during the migration snapshot go to the corresponding database on the import target.

### Eviction on a slot migration target

In 9.0.7 and 9.1.3, evictions on the import target during atomic slot migration propagate to its replicas.

### Slot migration failover limit in 9.0.5

Set `slot-migration-max-failover-repl-bytes` to `-1` to disable the replication byte limit for slot migration failover.
