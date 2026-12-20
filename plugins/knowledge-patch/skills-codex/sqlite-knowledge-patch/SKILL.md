---
name: sqlite-knowledge-patch
description: "SQLite"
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

## Breaking changes and upgrade compatibility

### Release withdrawal
Version boundary: Changed in 3.52.0

SQLite withdrew 3.52.0 due to backward-compatibility issues with some new features. All features originally scheduled for 3.52.0 moved to 3.53.0.

Source: <https://www.sqlite.org/changes.html>

### WAL-reset database corruption
Version boundary: Changed in 3.51.3

SQLite fixes a bug that could corrupt a database when resetting its write-ahead log (WAL).

Source: <https://sqlite.org/releaselog/3_51_3.html>

### OPFS SAHPool downgrade compatibility
Version boundary: Changed in 3.50.0

Older OPFS SAHPool VFS versions cannot read databases created in that VFS by SQLite 3.50.0 or later. SQLite 3.50.0 can still open existing databases created by older versions of the VFS.

Source: <https://www.sqlite.org/changes.html>

## Deprecations

### Disk usage reporting
Version boundary: Added in 3.54.0

The optional `diskused()` SQL extension powers the CLI's `.diskused` command. The command replaces the standalone `sqlite3_analyzer` utility, which is now deprecated.

Source: <https://www.sqlite.org/releaselog/current.html>

### Custom page-cache configuration
Version boundary: Deprecated in 3.7.10

The `sqlite3_pcache_methods` structure and the `SQLITE_CONFIG_PCACHE` and `SQLITE_CONFIG_GETPCACHE` options are deprecated. Their replacements are `sqlite3_pcache_methods2`, `SQLITE_CONFIG_PCACHE2`, and `SQLITE_CONFIG_GETPCACHE2`.

Source: <https://www.sqlite.org/changes.html>

## Common workflows

- Adjust table constraints or repair expression indexes. [Adding and removing constraints with `ALTER TABLE`](references/sql-language-and-schema.md#adding-and-removing-constraints-with-alter-table) · [Rebuilding expression indexes](references/sql-language-and-schema.md#rebuilding-expression-indexes)
- Run scripts or configure tabular output in the CLI. [Running SQL and CLI scripts](references/cli-build-and-utilities.md#running-sql-and-cli-scripts) · [CLI output and display](references/cli-build-and-utilities.md#cli-output-and-display)
- Validate SQL or prepare SQL derived from the schema. [Preparing SQL for validation without log warnings](references/c-api-and-configuration.md#preparing-sql-for-validation-without-log-warnings) · [Preparing SQL derived from the schema](references/c-api-and-configuration.md#preparing-sql-derived-from-the-schema)
- Check JSONB structure or edit JSON arrays. [Validation of a JSONB input to `jsonb()`](references/json-and-jsonb.md#validation-of-a-jsonb-input-to-jsonb) · [Insertion into JSON arrays](references/json-and-jsonb.md#insertion-into-json-arrays)
- Configure FTS5 tokenizers or look up tokens for prefix queries. [Locale-aware FTS5 tokenizers](references/fts5-sessions-and-extensions.md#locale-aware-fts5-tokenizers) · [FTS5 token lookup for prefix queries](references/fts5-sessions-and-extensions.md#fts5-token-lookup-for-prefix-queries)
- Get WAL checkpoint status or copy a database. [WAL status without a checkpoint](references/storage-locking-and-correctness.md#wal-status-without-a-checkpoint) · [Database transfers with `sqlite3_rsync`](references/cli-build-and-utilities.md#database-transfers-with-sqlite3_rsync)
