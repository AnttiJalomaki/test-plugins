# Atomic slot migration

## Starting, monitoring cutover, and cancelling migrations

### Start an atomic slot migration
Version boundary: Added in 9.0.0

Run `CLUSTER MIGRATESLOTS` on the source primary with `SLOTSRANGE start-slot end-slot` and `NODE node-id` for the target. A single command can include multiple slot ranges or queue multiple migrations by repeating the `SLOTSRANGE` and `NODE` arguments.

```text
CLUSTER MIGRATESLOTS SLOTSRANGE 0 10 NODE 4b4f12fdfb58d5e30fef7b9ad3f1651dacbbaba9
```

Source: <https://valkey.io/blog/atomic-slot-migration>

### Authenticated atomic slot migration
Version boundary: Added in 9.2.0

`CLUSTER MIGRATESLOTS` accepts an optional `AUTH username password` per target. The server redacts these credentials from the slow log and `MONITOR`.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

### Atomic slot migration in the CLI
Version boundary: Added in 9.1.0

Pass `--cluster-use-atomic-slot-migration` to `valkey-cli --cluster rebalance` or `valkey-cli --cluster reshard` to select atomic slot migration.

```sh
valkey-cli --cluster rebalance 127.0.0.1:6379 --cluster-use-atomic-slot-migration
```

Source: <https://valkey.io/blog/valkey-9-1-delivers-improvements-in-security-performance-and-more/>

### Client routing during cutover
Version boundary: Added in 9.0.0

The source keeps serving the slots while the target catches up, then briefly pauses mutations before transferring ownership atomically once the target has applied the pending changes. Clients avoid migration-induced `ASK` redirects and retry errors on same-slot multi-key commands.

Source: <https://valkey.io/blog/atomic-slot-migration>

### Cancel migrations and roll back
Version boundary: Added in 9.0.0

`CLUSTER CANCELSLOTMIGRATIONS` cancels all ongoing migrations originating on the node where it runs. Cancellation clears the staged data on the target, and Valkey can automatically roll back failures such as out-of-memory conditions, failover, or a network partition.

Source: <https://valkey.io/blog/atomic-slot-migration>

### Cluster CLI migration failures
Version boundary: Changed in 9.1.4 and 9.2.0

`valkey-cli --cluster reshard` and `valkey-cli --cluster rebalance` exit with a failure status when slot migration fails.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.1.4>, <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

## Migration job status and logs

### Query migration status
Version boundary: Added in 9.0.0

`CLUSTER GETSLOTMIGRATIONS` (`@admin`, `@dangerous`, `@slow`) returns one entry per active or recently completed job started by `CLUSTER MIGRATESLOTS`. The reply is an array of alternating key/value arrays in RESP2 and an array of maps in RESP3.

Source: <https://valkey.io/commands/cluster-getslotmigrations/>

### Migration job identity and slot ranges
Version boundary: Added in 9.0.0

Each entry has a unique 40-byte `name`, an `operation` of `EXPORT` or `IMPORT` on the reporting node, and `slot_ranges` formatted as space-separated inclusive `start-end` ranges such as `0-10 20-30`. Only the participating primaries report `source_node` and `target_node`.

Source: <https://valkey.io/commands/cluster-getslotmigrations/>

### Migration state, timestamps, and counters
Version boundary: Added in 9.0.0

The terminal `state` values are `success`, `failed`, and `cancelled`, and all other states are active. `message` is empty when there is no status detail, `cow_size` is accumulated copy-on-write overhead in bytes, and `create_time`, `last_update_time`, and `last_ack_time` are Unix timestamps in seconds for the start, last status change, and last heartbeat, respectively.

Source: <https://valkey.io/commands/cluster-getslotmigrations/>

### Migration log retention and visibility
Version boundary: Added in 9.0.0

The in-memory log is visible on the source and target primaries and the target replicas, and it is cleared on restart. When `cluster-slot-migration-log-max-len` is reached, Valkey removes the oldest inactive entry and keeps active entries visible even above the limit.

Source: <https://valkey.io/commands/cluster-getslotmigrations/>

### Pending migration bytes
Version boundary: Added in 9.1

In `CLUSTER GETSLOTMIGRATIONS`, `remaining_repl_size` reports the number of bytes still queued in the source node's output buffer for the target.

Source: <https://valkey.io/commands/cluster-getslotmigrations/>

## Migration settings and data movement

### Disabling the slot-migration failover byte limit
Version boundary: Changed in 9.0.5

Set `slot-migration-max-failover-repl-bytes` to `-1` to disable the limit.

```conf
slot-migration-max-failover-repl-bytes -1
```

Source: <https://raw.githubusercontent.com/valkey-io/valkey/9.0.5/00-RELEASENOTES>

### Resetting pooled import connections
Version boundary: Changed in 9.0.6 and 9.1.2

`RESET` clears `CLIENT IMPORT-SOURCE` state, restoring normal key expiration on a connection when the pool reuses it.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.0.6>, <https://github.com/valkey-io/valkey/releases/tag/9.1.2>

### Slot import metadata in RDB snapshots
Version boundary: Changed in 9.0.6 and 9.1.2

RDB loading rejects slot import records with invalid slot ranges or invalid job name lengths.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.0.6>, <https://github.com/valkey-io/valkey/releases/tag/9.1.2>

### Cross-database COPY during slot migration
Version boundary: Changed in 9.0.6 and 9.1.2

During slot migration, `COPY` blocks cross-database copies regardless of the order of its options.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.0.6>, <https://github.com/valkey-io/valkey/releases/tag/9.1.2>

### Evictions on an atomic slot migration target
Version boundary: Changed in 9.0.7 and 9.1.3

The import target propagates evictions to its replicas during atomic slot migration. Missed evictions could previously drive replica memory far above `maxmemory`.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.0.7>, <https://github.com/valkey-io/valkey/releases/tag/9.1.3>

### Atomic slot migration with numbered databases
Version boundary: Changed in 9.0.7 and 9.1.3

With `cluster-databases` greater than 1, the migration target applies writes made during the snapshot to their intended databases.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.0.7>, <https://github.com/valkey-io/valkey/releases/tag/9.1.3>

### MSETEX during cluster routing and migration
Version boundary: Changed in 9.2.0

In cluster mode, `MSETEX` applies `MOVED` and `CROSSSLOT` checks and forwards its writes during atomic slot migration.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>
