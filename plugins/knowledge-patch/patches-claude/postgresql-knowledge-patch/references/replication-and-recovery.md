# Replication and Recovery

## WAL boundaries and standby replay

### WAL names at segment boundaries

*Source batch: `17.0`.*

At an LSN exactly on a segment boundary, `pg_walfile_name()` and `pg_walfile_name_offset()` now identify the segment that starts at that LSN. Update archive scripts that relied on getting the preceding segment.

### Standby WAL replay across minor versions

*Source batch: `14.24`.*

14.24 fixes a regression in the previous minor release that could make a standby hang while replaying WAL from a primary on an older minor version.

### Read-your-writes on standbys

*PostgreSQL 19; source batch: `2026-11-postgresql-release-notes`.*

Use `WAIT` on a standby to wait for replay to reach the primary's write before reading the result. [WAIT command](https://www.postgresql.org/docs/19/sql-wait.html)

## Logical replication setup, failover, and upgrade

### Logical replication without a restart

*PostgreSQL 19; source batch: `2026-11-postgresql-release-notes`.*

A server already running with `wal_level = replica` can enable logical replication without restarting.

### Logical slot synchronization

*Source batch: `17.0`.*

Mark a subscription with `WITH (failover = true)` at creation or pass `true` as the fifth argument to `pg_create_logical_replication_slot()`. Use `sync_replication_slots` on the standby for automatic synchronization or call `pg_sync_replication_slots()` there, and use `synchronized_standby_slots` on the publisher to hold logical delivery until the specified physical slots confirm WAL.

### Preserving logical replication during upgrades

*Source batch: `17.0`.*

`pg_upgrade` can carry forward valid publisher slots and subscriber state when the source cluster is already on 17 or later. Starting in 17.6, the target can use a nondefault `max_slot_wal_keep_size` during the upgrade.

### Replication origin capacity

*Source batch: `18.0`.*

Set `max_active_replication_origins` to size the replication origin limit independently of `max_replication_slots`. Check the origin limit on subscribers that need many origins and few slots.

## Replicated values

### Publishing stored generated columns

*Source batch: `18.0`.*

Include stored generated columns in a publication's explicit table column list or use `publish_generated_columns = 'stored'` for tables without a list. For example, `CREATE PUBLICATION order_pub FOR TABLE orders WITH (publish_generated_columns = 'stored');` includes the table's stored generated values.

### Logical replication of sequences

*PostgreSQL 19; source batch: `2026-11-postgresql-release-notes`.*

PostgreSQL 19 can replicate sequence values through logical replication.
