---
name: postgresql-knowledge-patch
description: "PostgreSQL"
---

# PostgreSQL knowledge patch

## Reference index

- [Clients, Authentication, and Command-Line Tools](references/clients-and-cli.md)
- [COPY, Backup, and Maintenance](references/copy-backup-and-maintenance.md)
- [Extensions, Modules, and Foreign Data Wrappers](references/extensions-and-fdw.md)
- [SQL/JSON and JSON Processing](references/json.md)
- [Migration and Compatibility](references/migration-and-compatibility.md)
- [Observability, Statistics, and Planning](references/observability-and-planning.md)
- [Replication and Recovery](references/replication-and-recovery.md)
- [SQL, Types, and Schema Design](references/sql-and-schema.md)

## Breaking changes and deprecations

- [Major-version upgrade checks](references/migration-and-compatibility.md#major-version-upgrade-checks), [reindexing and index expressions](references/migration-and-compatibility.md#reindexing-and-index-expressions), and [release availability and minor upgrades](references/migration-and-compatibility.md#release-availability-and-minor-upgrades)
- [Standard string syntax and old dumps](references/copy-backup-and-maintenance.md#standard-string-syntax-and-old-dumps), [CSV end markers](references/copy-backup-and-maintenance.md#csv-end-markers), and [system columns in COPY filters](references/copy-backup-and-maintenance.md#system-columns-in-copy-filters)
- [RADIUS authentication removal](references/clients-and-cli.md#radius-authentication), [session authorization](references/clients-and-cli.md#session-authorization-after-a-privilege-change), [libpq fast-path deprecation](references/clients-and-cli.md#libpq-fast-path-calls), and [`pgbench` options](references/clients-and-cli.md#pgbench-database-and-debug-options)
- [Role for deferred triggers](references/sql-and-schema.md#role-for-deferred-triggers) and [foreign keys and partition detach](references/sql-and-schema.md#constraints-and-triggers)
- [Replica identity for `MERGE` and upserts](references/replication-and-recovery.md#replica-identity-for-merge-and-upserts) and [transaction modes in `postgres_fdw`](references/extensions-and-fdw.md#transaction-modes-in-postgres_fdw)
- [I/O worker configuration](references/copy-backup-and-maintenance.md#io-worker-configuration), [JIT default](references/observability-and-planning.md#jit-default), [locks and wait events](references/observability-and-planning.md#locks-and-wait-events), and [I/O and vacuum statistics](references/observability-and-planning.md#io-and-vacuum-statistics)
- [Binary receive functions in C extensions](references/extensions-and-fdw.md#binary-receive-functions-in-c-extensions), [index access method handlers](references/extensions-and-fdw.md#index-access-method-handlers), and [relation planner hooks](references/extensions-and-fdw.md#relation-planner-hooks)
- [Empty query results in JSON arrays](references/json.md#empty-query-results-in-json-arrays)

## Common workflows

- [COPY and restore](references/copy-backup-and-maintenance.md#copy-and-restore-compatibility), [base backups](references/copy-backup-and-maintenance.md#base-backups), and [storage and table maintenance](references/copy-backup-and-maintenance.md#storage-and-table-maintenance)
- [Logical replication](references/replication-and-recovery.md#logical-replication) and [standbys, recovery, and WAL](references/replication-and-recovery.md#standbys-recovery-and-wal)
- [Query planning and diagnostics](references/observability-and-planning.md#query-planning-and-diagnostics) and [inspecting server settings in psql](references/clients-and-cli.md#inspecting-server-settings-in-psql)
- [JSON constructors and records](references/json.md#constructors-and-records), [path evaluation and methods](references/json.md#path-evaluation-and-methods), and [SQL/JSON query and table functions](references/json.md#sqljson-query-and-table-functions)
- [Inserts and window functions](references/sql-and-schema.md#inserts-and-window-functions), [dates, times, and time zones](references/sql-and-schema.md#dates-times-and-time-zones), and [UUIDs](references/sql-and-schema.md#uuids)
