---
name: sqlite-knowledge-patch
description: SQLite version-specific changes and documented behavior for SQL, the CLI, C APIs, extensions, and storage. Use when checking compatibility or choosing syntax, options, or APIs for a SQLite task.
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

## Breaking changes and deprecations

### Release withdrawal
Version boundary: Changed in 3.52.0

SQLite withdrew 3.52.0 due to backward-compatibility issues with some new features. All features originally scheduled for 3.52.0 moved to 3.53.0.

Source: <https://www.sqlite.org/changes.html>

### Upgrade checks

- Database compatibility and integrity. [OPFS SAHPool downgrade compatibility](references/storage-locking-and-correctness.md#opfs-sahpool-downgrade-compatibility), [WAL-reset database corruption](references/storage-locking-and-correctness.md#wal-reset-database-corruption), [Automatic database format conversion](references/storage-locking-and-correctness.md#automatic-database-format-conversion)
- Schema compatibility. [Generated columns in STRICT tables](references/sql-language-and-schema.md#generated-columns-in-strict-tables), [Special column names in `ALTER TABLE`](references/sql-language-and-schema.md#special-column-names-in-alter-table), [DDL during writes or statement preparation](references/sql-language-and-schema.md#ddl-during-writes-or-statement-preparation), [Oracle8 outer joins](references/sql-language-and-schema.md#oracle8-outer-joins)
- CLI scripts and output. [CLI output defaults](references/cli-build-and-utilities.md#cli-output-defaults), [Index-name matching in `.indexes`](references/cli-build-and-utilities.md#index-name-matching-in-indexes), [Column headers and row counts in the CLI](references/cli-build-and-utilities.md#column-headers-and-row-counts-in-the-cli), [Legacy CLI statement terminators](references/cli-build-and-utilities.md#legacy-cli-statement-terminators)
- Platform and build compatibility. [Autosetup in the amalgamation tarball](references/cli-build-and-utilities.md#autosetup-in-the-amalgamation-tarball), [Windows RT support](references/cli-build-and-utilities.md#windows-rt-support), [Windows build requirements](references/cli-build-and-utilities.md#windows-build-requirements)
- Deprecated or removed APIs and tools. [Custom page-cache configuration](references/c-api-and-configuration.md#custom-page-cache-configuration), [Disk usage reporting](references/cli-build-and-utilities.md#disk-usage-reporting), [Final release including `sqlite3_analyzer`](references/cli-build-and-utilities.md#final-release-including-sqlite3_analyzer), [`dbdump.c` and `vtshim.c` extensions](references/fts5-sessions-and-extensions.md#dbdumpc-and-vtshimc-extensions)

## Common workflows

- Alter tables and maintain indexes. [Adding and removing constraints with `ALTER TABLE`](references/sql-language-and-schema.md#adding-and-removing-constraints-with-alter-table), [Indexes, statistics, and introspection](references/sql-language-and-schema.md#indexes-statistics-and-introspection)
- Investigate query plans and results. [Query plans and optimizer fixes](references/sql-language-and-schema.md#query-plans-and-optimizer-fixes)
- Validate and modify JSON. [Validating JSON and JSONB](references/json-and-jsonb.md#validating-json-and-jsonb), [Reading and modifying values](references/json-and-jsonb.md#reading-and-modifying-values)
- Format SQL values. [Text formatting and escaping](references/core-scalar-functions.md#text-formatting-and-escaping), [Numeric conversion and precision](references/core-scalar-functions.md#numeric-conversion-and-precision)
- Inspect, copy, or recover a database. [WAL checkpoints and integrity](references/storage-locking-and-correctness.md#wal-checkpoints-and-integrity), [Database copies and serialization](references/storage-locking-and-correctness.md#database-copies-and-serialization), [Dumps, archives, and recovery scripts](references/cli-build-and-utilities.md#dumps-archives-and-recovery-scripts)
- Configure connections and validate SQL. [Connection settings and limits](references/c-api-and-configuration.md#connection-settings-and-limits), [Statement preparation and input](references/c-api-and-configuration.md#statement-preparation-and-input)
- Configure FTS5 and apply session changesets. [FTS5 table and tokenizer configuration](references/fts5-sessions-and-extensions.md#fts5-table-and-tokenizer-configuration), [Session changesets and changegroups](references/fts5-sessions-and-extensions.md#session-changesets-and-changegroups)
