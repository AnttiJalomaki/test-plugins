---
name: sqlite-knowledge-patch
description: Use when checking SQLite compatibility, release-specific behavior, or documented SQL, CLI, C API, extension, and storage workflows.
---

# SQLite knowledge patch

## Reference files

- [C APIs and Configuration](references/c-api-and-configuration.md)
- [CLI, Builds, and Utilities](references/cli-build-and-utilities.md)
- [Core Scalar Functions](references/core-scalar-functions.md)
- [FTS5, Sessions, and Extensions](references/fts5-sessions-and-extensions.md)
- [JSON and JSONB](references/json-and-jsonb.md)
- [SQL Language and Schema](references/sql-language-and-schema.md)
- [Storage, Locking, and Correctness](references/storage-locking-and-correctness.md)

## Breaking changes and deprecations

### Release withdrawal
Version boundary: Changed in 3.52.0

SQLite withdrew 3.52.0 due to backward-compatibility issues with some new features. All features originally scheduled for 3.52.0 moved to 3.53.0.

Source: <https://www.sqlite.org/changes.html>

### Related compatibility changes

- [CLI output defaults](references/cli-build-and-utilities.md#cli-output-defaults), [Column headers and row counts in the CLI](references/cli-build-and-utilities.md#column-headers-and-row-counts-in-the-cli), [Index-name matching in `.indexes`](references/cli-build-and-utilities.md#index-name-matching-in-indexes), [Legacy CLI statement terminators](references/cli-build-and-utilities.md#legacy-cli-statement-terminators), [Disk usage reporting](references/cli-build-and-utilities.md#disk-usage-reporting)
- [Windows RT support](references/cli-build-and-utilities.md#windows-rt-support), [Windows build requirements](references/cli-build-and-utilities.md#windows-build-requirements), [OPFS SAHPool downgrade compatibility](references/storage-locking-and-correctness.md#opfs-sahpool-downgrade-compatibility)
- [Default floating-point text precision](references/core-scalar-functions.md#default-floating-point-text-precision), [Special column names in `ALTER TABLE`](references/sql-language-and-schema.md#special-column-names-in-alter-table)
- [Autosetup in the amalgamation tarball](references/cli-build-and-utilities.md#autosetup-in-the-amalgamation-tarball), [Custom page-cache configuration](references/c-api-and-configuration.md#custom-page-cache-configuration), [Built-in defaults for `synchronous`](references/storage-locking-and-correctness.md#built-in-defaults-for-synchronous)
- [File compatibility with `SQLITE_ENABLE_NULL_TRIM`](references/storage-locking-and-correctness.md#file-compatibility-with-sqlite_enable_null_trim), [Automatic database format conversion](references/storage-locking-and-correctness.md#automatic-database-format-conversion), [Oracle8 outer joins](references/sql-language-and-schema.md#oracle8-outer-joins), [In-memory driver in SQLite 1](references/storage-locking-and-correctness.md#in-memory-driver-in-sqlite-1)

## Common workflows

- [Table definitions and constraints](references/sql-language-and-schema.md#table-definitions-and-constraints), [Indexes and query plans](references/sql-language-and-schema.md#indexes-and-query-plans)
- [Statement preparation and text APIs](references/c-api-and-configuration.md#statement-preparation-and-text-apis), [Connection settings and limits](references/c-api-and-configuration.md#connection-settings-and-limits)
- [Opening databases and running scripts](references/cli-build-and-utilities.md#opening-databases-and-running-scripts), [Output and formatting](references/cli-build-and-utilities.md#output-and-formatting), [Timing statements](references/cli-build-and-utilities.md#timing-statements)
- [JSON input and validation](references/json-and-jsonb.md#json-input-and-validation), [JSON paths, traversal, and mutation](references/json-and-jsonb.md#json-paths-traversal-and-mutation)
- [Formatting and quoting](references/core-scalar-functions.md#formatting-and-quoting), [Date and time modifiers](references/core-scalar-functions.md#date-and-time-modifiers)
- [FTS5 tokenizers and table configuration](references/fts5-sessions-and-extensions.md#fts5-tokenizers-and-table-configuration), [Session changesets and changegroups](references/fts5-sessions-and-extensions.md#session-changesets-and-changegroups)
- [Database copying with sqlite3_rsync](references/cli-build-and-utilities.md#database-copying-with-sqlite3_rsync), [Journaling, checkpoints, and recovery](references/storage-locking-and-correctness.md#journaling-checkpoints-and-recovery), [File copies, compatibility, and size](references/storage-locking-and-correctness.md#file-copies-compatibility-and-size)
