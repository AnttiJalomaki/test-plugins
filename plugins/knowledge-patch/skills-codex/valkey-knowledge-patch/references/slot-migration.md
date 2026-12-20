# Atomic slot migration

## Start, authenticate, and cancel migrations

### Start an atomic slot migration

Source: `9.0-atomic-slot-migration`.

Run `CLUSTER MIGRATESLOTS` on the source primary. Repeat `SLOTSRANGE <start> <end> NODE <target-node-id>` to queue multiple migrations in one command.

```text
CLUSTER MIGRATESLOTS SLOTSRANGE 0 99 NODE <target-a-id> SLOTSRANGE 200 299 NODE <target-b-id>
```

The source keeps serving the slots while the target catches up, then briefly pauses mutations before transferring ownership atomically. Same-slot multi-key commands avoid migration-related retry errors, and clients avoid `ASK` redirects during the copy.

### Authenticated slot migration in 9.2

Source: `2026-11-valkey-io-valkey-release-notes`.

Add `AUTH username password` to a target's `NODE` clause in `CLUSTER MIGRATESLOTS` to authenticate to that target. The slow log and `MONITOR` redact these credentials.

### Atomic slot migration in the CLI

Source: `9.1.0`.

Add `--cluster-use-atomic-slot-migration` to `valkey-cli --cluster reshard` or `--cluster rebalance` to use atomic slot migration.

```sh
valkey-cli --cluster reshard 127.0.0.1:6379 --cluster-use-atomic-slot-migration
```

### Cancel migrations and roll back

Source: `9.0-atomic-slot-migration`.

`CLUSTER CANCELSLOTMIGRATIONS` cancels all ongoing migrations originating on the node that receives the command. Valkey automatically discards staged data on cancellation or failure.

## Status, retention, and failover limits

### Query migration status

Source: `9.0-atomic-slot-migration`.

`CLUSTER GETSLOTMIGRATIONS` returns one entry per active or recently completed job. The outer reply is an array, with each entry encoded as an alternating field/value array in RESP2 or a map in RESP3. The command belongs to the `@admin`, `@dangerous`, and `@slow` ACL categories.

- `state` is terminal when it is `success`, `failed`, or `cancelled`. All other values indicate an active job. `message` contains human-readable status text or an empty string.
- `name` is a unique 40-byte job identifier. `operation` is `EXPORT` or `IMPORT` from the queried node's perspective. `slot_ranges` is a space-separated string of inclusive ranges, such as `0-99 200-299`.
- `create_time`, `last_update_time`, and `last_ack_time` are Unix timestamps in seconds for job start, last status change, and last heartbeat, respectively. `cow_size` reports copy-on-write overhead in bytes.

### Migration log retention and visibility

Source: `9.0-atomic-slot-migration`.

`cluster-slot-migration-log-max-len` controls how many entries the node keeps in memory. At the limit Valkey evicts the oldest inactive entry, while active jobs stay visible even above the limit. The log is cleared on restart.

Query either participating primary or a replica of the target shard. Entries on the participating primaries also include `source_node` and `target_node`.

### Slot migration failover limit in 9.0.5

Source: `9.0.0`.

Set `slot-migration-max-failover-repl-bytes` to `-1` to disable the replication byte limit for slot migration failover.

## Connections, databases, and replication

### Resetting pooled import connections

Source: `2026-09-valkey-io-valkey-release-notes`.

In 9.0.6 and 9.1.2, `RESET` clears `CLIENT IMPORT-SOURCE` state so pooled connections resume normal key expiration behavior when reused.

### Cross-database COPY during slot migration

Source: `2026-09-valkey-io-valkey-release-notes`.

During slot migration, 9.0.6 and 9.1.2 reject cross-database `COPY` regardless of option order.

### Atomic slot migration with numbered databases

Source: `2026-10-valkey-io-valkey-release-notes`.

In 9.0.7 and 9.1.3, with `cluster-databases` greater than one, writes made during the migration snapshot go to the corresponding database on the import target.

### MSETEX during cluster routing and migration

Source: `2026-11-valkey-io-valkey-release-notes`.

Version 9.2 applies `MOVED` and `CROSSSLOT` checks to `MSETEX` and forwards its writes during atomic slot migration.

### Eviction on a slot migration target

Source: `2026-10-valkey-io-valkey-release-notes`.

In 9.0.7 and 9.1.3, evictions on the import target during atomic slot migration propagate to its replicas.

