---
name: postgresql-knowledge-patch
description: "PostgreSQL"
---

# PostgreSQL knowledge patch

Load this skill when checking PostgreSQL release boundaries or working with the SQL and administration features indexed below.

## References

- [Clients, Authentication, and Command-Line Tools](references/clients-and-cli.md)
- [COPY, Backup, and Maintenance](references/copy-backup-and-maintenance.md)
- [Extensions, Modules, and Foreign Data Wrappers](references/extensions-and-fdw.md)
- [SQL/JSON and JSON Processing](references/json.md)
- [Migration and Compatibility](references/migration-and-compatibility.md)
- [Observability, Statistics, and Planning](references/observability-and-planning.md)
- [Replication and Recovery](references/replication-and-recovery.md)
- [SQL, Types, and Schema Design](references/sql-and-schema.md)

## Breaking changes and deprecations

- [Upgrade compatibility for dumps, names, encodings, and lock capacity](references/migration-and-compatibility.md#upgrade-compatibility)
- [Index compatibility and reindexing after upgrades](references/migration-and-compatibility.md#indexes-and-search)
- [CSV end markers and COPY filters](references/copy-backup-and-maintenance.md#copy)
- [RADIUS authentication removal](references/clients-and-cli.md#radius-authentication) and [libpq fast-path deprecation](references/clients-and-cli.md#libpq-fast-path-calls)
- [I/O worker configuration](references/copy-backup-and-maintenance.md#io-worker-configuration) and [JIT default](references/observability-and-planning.md#jit-default)

## Common workflows

- [Check constraint and trigger behavior or repair foreign keys](references/sql-and-schema.md#constraints-and-triggers)
- [Construct JSON and query it with SQL/JSON](references/json.md)
- [Back up and restore](references/copy-backup-and-maintenance.md#backup-and-restore) or [repack and vacuum tables](references/copy-backup-and-maintenance.md#repacking-and-vacuum)
- [Configure and monitor logical replication](references/replication-and-recovery.md#logical-replication)
- [Check I/O and shared statistics](references/observability-and-planning.md#statistics-and-io)
- [Check PostgreSQL 14 support](references/migration-and-compatibility.md#postgresql-14-end-of-support)

## Release availability

### August 2026 release availability
Version boundary: unversioned, documented as of 2026-12-20

The August 13, 2026 announcement includes maintenance releases 18.6, 17.11, 16.15, and 15.19. PostgreSQL 19 Beta 3 was released alongside them as a prerelease.

Source: <https://www.postgresql.org/docs/release/>
