---
name: postgresql-knowledge-patch
description: PostgreSQL release changes and documented behavior for upgrades, SQL, clients, and operations.
---

# PostgreSQL Knowledge Patch

Load this skill when checking version-specific behavior, preparing an upgrade, or using one of the PostgreSQL workflows below.

## References

- [Clients, Authentication, and Command-Line Tools](references/clients-and-cli.md)
- [COPY, Backup, and Maintenance](references/copy-backup-and-maintenance.md)
- [Extensions, Modules, and Foreign Data Wrappers](references/extensions-and-fdw.md)
- [SQL/JSON and JSON Processing](references/json.md)
- [Migration and Compatibility](references/migration-and-compatibility.md)
- [Observability, Statistics, and Planning](references/observability-and-planning.md)
- [Replication and Recovery](references/replication-and-recovery.md)
- [SQL, Types, and Schema Design](references/sql-and-schema.md)

## Breaking changes

- [Upgrade and dump compatibility](references/migration-and-compatibility.md#upgrade-and-dump-compatibility)
- [Reindexing and stored values](references/migration-and-compatibility.md#reindexing-and-stored-values)
- [RADIUS authentication](references/clients-and-cli.md#radius-authentication) and [session authorization](references/clients-and-cli.md#session-authorization-after-a-privilege-change)
- [CSV end markers](references/copy-backup-and-maintenance.md#csv-end-markers) and [system columns in COPY filters](references/copy-backup-and-maintenance.md#system-columns-in-copy-filters)
- [Empty query results in JSON arrays](references/json.md#empty-query-results-in-json-arrays)
- [Transaction modes in postgres_fdw](references/extensions-and-fdw.md#transaction-modes-in-postgres_fdw)
- [I/O and WAL monitoring queries](references/observability-and-planning.md#io-and-wal-monitoring-queries) and [buffer wait events](references/observability-and-planning.md#buffer-wait-events)

## Deprecations

- [libpq fast-path calls](references/clients-and-cli.md#libpq-fast-path-calls)

## Common workflows

- [Check release availability and support](references/migration-and-compatibility.md#release-availability-and-support).
- [Review upgrade settings and statistics](references/migration-and-compatibility.md#upgrade-settings-and-statistics).
- [Work with constraints and partitions](references/sql-and-schema.md#constraints-and-partitions).
- [Construct JSON and populate records](references/json.md#json-construction-and-record-population) or [evaluate SQL/JSON paths](references/json.md#path-evaluation-and-sqljson-queries).
- [Back up](references/copy-backup-and-maintenance.md#backup), [restore](references/copy-backup-and-maintenance.md#copy-and-restore), or [maintain tables](references/copy-backup-and-maintenance.md#vacuum-repacking-and-relation-files).
- [Configure logical replication](references/replication-and-recovery.md#logical-replication) or [work with WAL and standbys](references/replication-and-recovery.md#wal-and-standbys).
