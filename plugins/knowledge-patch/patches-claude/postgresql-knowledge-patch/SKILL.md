---
name: postgresql-knowledge-patch
description: Use when upgrading PostgreSQL or checking release changes and documented behavior in SQL, clients, maintenance, extensions, monitoring, and replication.
---

# PostgreSQL Knowledge Patch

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

[Upgrade compatibility](references/migration-and-compatibility.md#upgrade-compatibility) and [Reindexing after an upgrade or update](references/migration-and-compatibility.md#reindexing-after-an-upgrade-or-update) cover more changes to check before upgrading.

### Standard string syntax and old dumps
Version boundary: Changed in 19.0

The server keeps `standard_conforming_strings` on and removes `escape_string_warning`, while clients still support servers with `standard_conforming_strings = off`. Dumps made with pre-19 `pg_dump` or `pg_dumpall` and `standard_conforming_strings = off` will fail to load correctly into 19 and later, so users should use 19 or later dump tools or set `standard_conforming_strings = on` when creating dumps.

Source: <https://www.postgresql.org/docs/19/release-19.html>

### MULE_INTERNAL encoding
Version boundary: Removed in 19.0

Databases using `MULE_INTERNAL` must be dumped and restored with a different encoding.

Source: <https://www.postgresql.org/docs/19/release-19.html>

### RADIUS authentication
Version boundary: Removed in 19.0

The server no longer supports RADIUS authentication.

Source: <https://www.postgresql.org/docs/19/release-19.html>

### libpq fast-path calls
Version boundary: Deprecated in 18.4

`PQfn()` is deprecated because its interface cannot check the output buffer size for non-integer results.

Source: <https://www.postgresql.org/docs/release/18.4/>

## Common workflows

- [COPY and restore scripts](references/copy-backup-and-maintenance.md#copy-and-restore-scripts)
- [Path expressions and SQL/JSON queries](references/json.md#path-expressions-and-sqljson-queries)
- [Publications and subscriptions](references/replication-and-recovery.md#publications-and-subscriptions)

### Optimizer statistics during pg_upgrade
Version boundary: Changed in 18.0

`pg_upgrade` now preserves optimizer statistics by default, except for extended statistics. Use `--no-statistics` to skip preservation.

Source: <https://www.postgresql.org/docs/18/release-18.html>

### Upgrading to 18.4 from before 18.2
Version boundary: Changed in 18.4

When upgrading to 18.4 from a version earlier than 18.2, consult the 18.2 release notes.

Source: <https://www.postgresql.org/docs/release/18.4/>

## Release availability and support

### August 2026 release availability
Version boundary: unversioned, documented as of 2026-12-20

The August 13, 2026 announcement includes maintenance releases 18.6, 17.11, 16.15, and 15.19. PostgreSQL 19 Beta 3 was released alongside them as a prerelease.

Source: <https://www.postgresql.org/docs/release/>

### Release archive entries
Version boundary: unversioned, documented as of 2026-12-21

The release archive lists PostgreSQL 19.0 and maintenance releases 18.7, 17.12, 16.16, 15.20, and 14.25.

Source: <https://www.postgresql.org/docs/release/>

### PostgreSQL 14 end of support
Version boundary: unversioned, documented as of 2026-12-20

November 12, 2026 was the scheduled end of fixes for PostgreSQL 14. The release announcement recommends planning an upgrade to a newer, supported version for production deployments.

Source: <https://www.postgresql.org/about/news/postgresql-186-1711-1615-1519-1424-and-19-beta-3-released-3365/>
