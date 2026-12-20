---
name: sqlite-knowledge-patch
description: "SQLite"
---

# SQLite Knowledge Patch

## Reference index

- [C APIs and Configuration](references/c-api-and-configuration.md)
- [CLI, Builds, and Utilities](references/cli-build-and-utilities.md)
- [Core Scalar Functions](references/core-scalar-functions.md)
- [FTS5, Sessions, and Extensions](references/fts5-sessions-and-extensions.md)
- [JSON and JSONB](references/json-and-jsonb.md)
- [SQL Language and Schema](references/sql-language-and-schema.md)
- [Storage, Locking, and Correctness](references/storage-locking-and-correctness.md)

## Breaking changes and compatibility

### Release withdrawal
Version boundary: Changed in 3.52.0

SQLite withdrew 3.52.0 due to backward-compatibility issues with some new features. All features originally scheduled for 3.52.0 moved to 3.53.0.

Source: <https://www.sqlite.org/changes.html>

- [OPFS SAHPool downgrade compatibility](references/storage-locking-and-correctness.md#opfs-sahpool-downgrade-compatibility)
- [WAL-reset database corruption](references/storage-locking-and-correctness.md#wal-reset-database-corruption)
- [Special column names in `ALTER TABLE`](references/sql-language-and-schema.md#special-column-names-in-alter-table)
- [CLI output defaults](references/cli-build-and-utilities.md#cli-output-defaults) and [legacy CLI statement terminators](references/cli-build-and-utilities.md#legacy-cli-statement-terminators)

## Deprecations and removals

- [Disk usage reporting](references/cli-build-and-utilities.md#disk-usage-reporting) and [final release including `sqlite3_analyzer`](references/cli-build-and-utilities.md#final-release-including-sqlite3_analyzer)
- [Windows RT support](references/cli-build-and-utilities.md#windows-rt-support) and [Windows build requirements](references/cli-build-and-utilities.md#windows-build-requirements)
- [Custom page-cache configuration](references/c-api-and-configuration.md#custom-page-cache-configuration)
- [`dbdump.c` and `vtshim.c` extensions](references/fts5-sessions-and-extensions.md#dbdumpc-and-vtshimc-extensions)

## Common workflows

- [Change a table schema](references/sql-language-and-schema.md#column-definitions-and-schema-changes) or [rebuild an expression index](references/sql-language-and-schema.md#rebuilding-expression-indexes).
- [Validate JSON and JSONB](references/json-and-jsonb.md#validation-and-error-positions) or [edit and format JSON](references/json-and-jsonb.md#editing-formatting-and-walking-json).
- [Prepare SQL and set limits](references/c-api-and-configuration.md#preparing-sql-setting-limits-and-tracing).
- [Check WAL status](references/storage-locking-and-correctness.md#wal-status-without-a-checkpoint) or [set a blocking-lock timeout](references/storage-locking-and-correctness.md#blocking-lock-timeout).
- [Run CLI scripts and tests](references/cli-build-and-utilities.md#scripts-timing-and-tests) or [copy databases with `sqlite3_rsync`](references/cli-build-and-utilities.md#replicating-databases).
- [Set up FTS tokenizers](references/fts5-sessions-and-extensions.md#tokenizers-and-token-matching) or [capture and apply session changes](references/fts5-sessions-and-extensions.md#capturing-and-applying-session-changes).
