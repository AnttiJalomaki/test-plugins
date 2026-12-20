# Replication and Recovery

## Logical replication

### Replica identity for `MERGE` and upserts
Version boundary: Changed in 17.7

`MERGE` requires a replica identity if it can update or delete and the target publishes updates or deletes. `INSERT ... ON CONFLICT DO UPDATE` requires one if the target publishes inserts or updates.

Source: postgres-17.7.md

### Logical replication without a server restart
Version boundary: Changed in 19.0

You can enable logical replication without restarting the server when `wal_level` is set to `replica`.

Source: <https://www.postgresql.org/docs/19/release-19.html>

### Logical replication of sequence values
Version boundary: Added in 19.0

Logical replication can replicate sequence values.

Source: <https://www.postgresql.org/docs/19/release-19.html>

### Binary transfer for the initial logical replication copy
Version boundary: unversioned, documented as of 2026-12-20

Set `binary = true` on a subscription to request binary transfer for the initial table copy.

```sql
CREATE SUBSCRIPTION inventory_sub
  CONNECTION 'host=publisher dbname=inventory'
  PUBLICATION inventory_pub
  WITH (binary = true);
```

Source: <https://www.postgresql.org/about/featurematrix/>

### Excluding tables from a publication
Version boundary: unversioned, documented as of 2026-12-21

Use `FOR ALL TABLES EXCEPT` in `CREATE PUBLICATION` to publish all tables except the ones you specify.

Source: <https://www.postgresql.org/about/featurematrix/>

### Named servers for subscriptions
Version boundary: unversioned, documented as of 2026-12-21

`CREATE SUBSCRIPTION` can use a named server through its `SERVER` clause, for example `CREATE SUBSCRIPTION sales_sub SERVER primary_server PUBLICATION sales_pub;`.

Source: <https://www.postgresql.org/about/featurematrix/>

### Subscription synchronization statistics
Version boundary: Changed in 19.0

In `pg_stat_subscription_stats`, `sync_error_count` is now `sync_table_error_count`. Sequence synchronization errors are tracked separately.

Source: <https://www.postgresql.org/docs/19/release-19.html>

## Standbys, recovery, and WAL

### Standby WAL replay across minor versions
Version boundary: Changed in 14.24

A regression in the previous minor release could leave a standby stuck replaying WAL from a primary on an older minor version. PostgreSQL 14.24 fixes that replay deadlock.

Source: <https://www.postgresql.org/about/news/postgresql-186-1711-1615-1519-1424-and-19-beta-3-released-3365/>

### WAL names at segment boundaries
Version boundary: Changed in 17.0

For an LSN exactly on a WAL segment boundary, `pg_walfile_name()` and `pg_walfile_name_offset()` now report the segment starting at that boundary. Earlier releases reported the preceding segment.

Source: postgres-17.0.md

### Read-your-writes consistency on standbys
Version boundary: Added in 19.0

The `WAIT` command supports read-your-writes consistency on standbys.

Source: <https://www.postgresql.org/docs/19/release-19.html>

### Recovery statistics
Version boundary: unversioned, documented as of 2026-12-21

Query the `pg_stat_recovery` system view for recovery statistics.

Source: <https://www.postgresql.org/about/featurematrix/>

## Notifications

### Notification processing errors
Version boundary: Changed in 17.8

An error while a backend processes a `NOTIFY` message is now fatal and closes the listening connection. The disconnect signals that the listener may have missed notifications.

Source: <https://www.postgresql.org/docs/17/release-17-8.html>
