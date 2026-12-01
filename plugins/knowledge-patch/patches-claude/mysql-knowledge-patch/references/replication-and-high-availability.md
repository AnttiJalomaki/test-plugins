# Replication and High Availability

## Replica configuration and retries

### Minimum replica worker count

Attribution: `9.2-9.3`.

In 9.3, `replica_parallel_workers` has a minimum of `1`. Change any configuration that sets it to `0` before upgrading.

### Replication TLS and GTID defaults

Attribution: `9.4-9.6`.

In 9.5, replication defaults to `SOURCE_SSL=1`, `group_replication_ssl_mode=REQUIRED`, and `group_replication_recovery_use_ssl=ON`. `gtid_mode` defaults to `ON`, which requires `enforce_gtid_consistency=ON`.

### Replicating from a newer source

Attribution: `9.7.0`.

Set `replica_allow_higher_version_source=ON` to allow a lower-version replica to replicate from a higher-version source.

### Unlimited replication retries

Attribution: `9.7.2`.

With `SOURCE_RETRY_COUNT=0`, the replication receiver now continues retrying indefinitely after repeated transient connection losses.

### Database-level grants for replication appliers

Attribution: `9.7.2`.

When a replication channel uses an applier user, privilege checks for replicated `CREATE` and `DROP` statements now accept the corresponding privileges granted at database scope.

## Binary logs, cascades, and generated values

### Binary-log dependency history

Attribution: `9.4-9.6`.

In 9.5, `binlog_transaction_dependency_history_size` defaults to `1000000` and accepts up to `10000000`.

### SQL-layer foreign-key enforcement

Attribution: `9.4-9.6`.

In 9.6, the SQL layer handles foreign-key checks and cascades by default, so cascade changes appear in the binary log and are replicated. Start with `--innodb-native-foreign-keys=ON` to keep InnoDB handling them.

### Generated timestamp defaults during replication

Attribution: `9.7.2`.

With `explicit_defaults_for_timestamp=OFF`, row-based replication and `mysqlbinlog` replay apply the row using the field default and emit a warning when recomputing a stored generated `TIMESTAMP NOT NULL` column would produce `NULL`.

## Group membership, failover, and ordering

### Group Replication variable deprecations

Attribution: `9.7.2`.

`group_replication_communication_stack` and `group_replication_ip_allowlist` are deprecated and scheduled for removal in a later release.

### Group Replication Resource Manager

Attribution: `9.2-9.3`.

In 9.2, the Enterprise component can expel a secondary that exceeds `group_replication_resource_manager.applier_channel_lag`, `group_replication_resource_manager.recovery_channel_lag`, or `group_replication_resource_manager.memory_used_limit`. It checks every five seconds, and an expelled member can attempt to rejoin if `group_replication_autorejoin_tries` is nonzero.

### Group Replication primary election

Attribution: `9.2-9.3`.

In 9.3, the Enterprise Primary Election component lets failover prefer the most up-to-date secondary. Install it alongside the Group Replication plugin on every member and set `group_replication_elect_prefers_most_updated.enabled=ON` on each member.

### Group Replication commit order at view changes

Attribution: `9.2-9.3`.

In 9.2, to resolve a deadlock around a `View_change_log_event`, the inbound channel on a Group Replication primary may commit nonconflicting transactions out of order even with `replica_preserve_commit_order` enabled.

### Group Replication on a multihomed host

Attribution: `2026-10-mysql-release-notes`.

With the MySQL communication stack, local group members can share a SQL port when their configured IP addresses differ. XCom requires distinct `localAddress` ports.

## Cloning and transaction recovery

### Cloning between LTS releases

Attribution: `9.7.0`.

The Clone plugin supports cloning between consecutive LTS releases above 9.7.0.

### XA recovery visibility and GTIDs

Attribution: `2026-10-mysql-release-notes`.

Once an `XA PREPARE` GTID is visible in `gtid_executed`, another session can see the prepared XID in `XA RECOVER`. For `XA COMMIT` and `XA ROLLBACK`, `XA RECOVER` stops listing the finalized XID before the GTID becomes visible.
