---
name: duckdb-knowledge-patch
description: DuckDB
version: "2.0.1"
license: MIT
metadata:
  author: Nevaberry
---


# DuckDB knowledge patch

Load this skill when working on DuckDB SQL compatibility, database files,
CLI workflows, extensions, spatial data, or connected catalogs. Use the
topic references for complete guidance and examples.

## Reference index

| Reference | Topics |
| --- | --- |
| [Compatibility and migrations](references/compatibility-and-migrations.md) | Lambda migration, changed query behavior, database fixes, allocator workaround, release support |
| [SQL and types](references/sql-and-types.md) | Parsers, VARIANT, JSON, lists, structs, triggers, CTEs, variables, joins, schemas, local dates |
| [Storage, security, and remote files](references/storage-security-and-remote-files.md) | File compatibility, storage versions, encryption, compression, CSV, Parquet, Azure, secrets, extension trust, Quack |
| [CLI and platforms](references/cli-and-platforms.md) | Installation, interactive results, agent mode, safe mode, remote CLI sessions, builds, extension APIs, clients |
| [Lakehouses and connectors](references/lakehouses-and-connectors.md) | Iceberg, Delta, DuckLake, Glue, ODBC, PostgreSQL, Sirius GPU execution |
| [Spatial and geometry](references/spatial-and-geometry.md) | Core GEOMETRY, CRS declarations, geometry operations, axis-order settings |

## Breaking changes and deprecations

### Single-arrow lambdas

The 2.0 default disables single-arrow lambdas. The old syntax and its opt-in
setting are scheduled for removal in 2.1.

In 1.3 and 1.4, `lambda_syntax = 'DEFAULT'` accepts both `lambda x: x + 1`
and `x -> x + 1`. Set `lambda_syntax = 'DISABLE_SINGLE_ARROW'` to catch
remaining arrow lambdas during migration. In 1.5, the default emits a
deprecation warning for arrow lambdas; suppress it with
`SET lambda_syntax = 'ENABLE_SINGLE_ARROW';`.

### Database compatibility and filtering

Files created by 2.0 require a 2.0 or later reader. DuckDB 2.0 can read and
write existing database files while preserving their readability by older
versions. `ATTACH ... (STORAGE_VERSION ...)` sets the minimum DuckDB version
that can open the written file. Inspect `duckdb_databases().tags` for
`storage_version`; copy into a new file to target an older format.

Use 2.0.1 when querying databases written by 1.x. DuckDB 2.0.0 could omit
rows with `NULL` values during filtering; 2.0.1 also fixes compatibility
issues with stored views and macros.

### Linux allocator fix

DuckDB 2.0.1 changes its bundled allocator to prevent silent data loss on
affected Linux kernels. If you need an earlier version that uses the
bundled allocator, apply the same setting when launching DuckDB:

```sh
DUCKDB_JE_MALLOC_CONF=muzzy_decay_ms:0 duckdb
```

### Changed SQL results

- In 1.5, `date_trunc` with a `DATE` input returns a `TIMESTAMP`. Cast back
  when the caller expects the old type: `date_trunc('month', DATE '2026-03-27')::DATE`.
- DuckDB 2.0.1 restores the 1.x behavior after the 2.0.0 change: when a
  target row matches multiple source rows in `MERGE` or `UPDATE ... FROM`,
  it is updated once per match.
- From 1.2, the optional one-based `list_reduce` index refers to the lambda's
  right-hand input. With 1.3 syntax,
  `list_reduce(['a', 'b'], lambda x, y, i: x || y || i)` returns `ab2`.
- A fixed seed produces different `random()` values in 1.2 than in earlier
  releases. Regenerate expected outputs that assert specific values.
- From 1.3, string values in serialized lists are quoted and escaped. For a consumer
  expecting the old unquoted representation, build it explicitly with
  `printf('[%s]', array_to_string(values_list, ', '))`.
- In 1.3, quote `"AT"` and `"LAMBDA"` as identifiers; `GRANT` is no longer reserved.
- 1.4 materializes common table expressions by default.

### CSV, Parquet, and secret scopes

The CSV reader defaults to `strict_mode = true` in 1.2, so mixed newline
styles can fail dialect detection. Use the supported option as shown:

```sql
FROM read_csv('mixed-newlines.csv', strict_mode = false);
```

Run `SET parquet_can_have_nan = true;` when reading Parquet files whose
statistics omit `NaN` values.

A URL matches a host or bucket `SECRET` scope only if it equals the scope
or continues with `/`. Use the complete host or bucket name, including any
explicit port. `s3://bucket-1` matches `s3://bucket-1/data.parquet`.

### Platform and build migrations

Building DuckDB 2.0 requires a C++17 compiler. The single-header,
single-source amalgamation build is deprecated in 2.0. DuckDB and core
extensions support `osx_amd64` in 2.0, with community builds on a best-effort
basis; DuckDB 2.1 will drop this platform.

The `wasm_mvp` target was discontinued. Use `wasm_eh` for slim deployments
or `wasm_threads` for threads and SIMD. The `aws` and `glue` extensions are
available in DuckDB-Wasm.

## SQL and type quick reference

### Parsers and session variables

DuckDB 2.0 uses the PEG parser by default and lets extensions add SQL
syntax. `SET enable_legacy_parser = true;` switches back through the
`legacy_parser` extension. In 1.5, SQL parsing with PEG is experimental
and opt-in through `CALL enable_peg_parser();`.

Use `$name` to reference a session variable in most expression positions:

```sql
SET VARIABLE x = 42; SELECT $x;
```

### VARIANT values

A `VARIANT` column can hold differently typed values in different rows;
nested field extraction returns another `VARIANT`. Parquet reads and
exports support shredded `VARIANT` values. Use `variant_type` for the
value kind and `variant_keys` for an object's keys:

```sql
SELECT variant_type(v), variant_keys(v)
FROM (SELECT '{"id": 42}'::JSON::VARIANT AS v);
```

### Data-modifying CTEs and triggers

Use `INSERT`, `UPDATE`, `DELETE`, and `COPY` as CTE steps. For a table `t(x)`:

```sql
WITH added AS (INSERT INTO t VALUES (42) RETURNING x) SELECT x FROM added;
```

Use an `AFTER` statement trigger with `REFERENCING OLD TABLE` and `NEW TABLE`
to process affected rows. Use `FOR EACH STATEMENT` for `BEFORE` and `UPDATE`
triggers in 2.0. Multiple triggers per event and `RETURNING` on tables with
triggers are supported. See the SQL reference for a complete trigger example.

## Storage, extensions, and remote access

### Encryption and in-memory space

Open or create an encrypted database with
`ATTACH 'encrypted.db' AS enc (ENCRYPTION_KEY 'example-key');`.
Default AES-256-GCM encryption covers the database, write-ahead log, and
temporary files.

Checkpoint an in-memory database to reclaim space from deleted rows.
Opt in to compression with `ATTACH ':memory:' AS mem (COMPRESS);` and
create tables in `mem`.

### Trusted extension repositories

Register by publisher hostname; DuckDB reads
`/.well-known/duckdb-extension-repo.json` on that host over verified HTTPS
and follows its pointer to the repository publishing the signing keys:

```sql
CREATE EXTENSION REPOSITORY duckdb.org;
INSTALL AND LOAD spatial FROM duckdb.org;
```

The `allow_extension_repositories` default, `hosts`, permits hostname
registration. `allowed` also permits prefix registration. `hosts_only`
permits registration and trust only for host-resolved repositories;
`forbidden` disables custom repositories. Replace the removed `undecided`
value. The repository syntax may change in a later release.

The `httpfs` extension defaults to curl. Once loaded with that backend,
subsequent extension installs use HTTPS, with `https://extensions.duckdb.org`
as the default core repository.

### Quack servers and remote catalogs

Start a server with `quack_serve`; use `CONNECT` to switch to an attached
remote catalog, including Quack, PostgreSQL, and MySQL. The Quack server
listens on localhost by default. For access from other machines, put it
behind a TLS-terminating reverse proxy. Use `duckdb -serve` in one terminal
and `duckdb -connect` in another for a local server and client.

Queries touching only one attached PostgreSQL database run entirely in
PostgreSQL. To disable this behavior, run
`SET pg_enable_remote_pushdown = false;` before attaching the database.

## CLI and spatial quick reference

### CLI results and agent mode

In the interactive CLI, query `_` to work with the previous query's result
without rerunning it. Pass a Parquet, CSV, or JSON file as the database
argument to expose it through `file` and basename views in a temporary
in-memory database.

The CLI detects agents and switches to agent mode. Force it with
`duckdb -agent` or disable it with `duckdb -no-agent`. It prints compact
Markdown tables, marks truncation, emits JSON errors, estimates the cost
of long queries before execution, and can stop runaway queries early.

### Geometry and axis order

`GEOMETRY` is a core type; `spatial` provides most geometry operations.
Declare a CRS with a type such as `GEOMETRY('OGC:CRS84')`. Spatial functions
enforce matching input CRSs, and loading `spatial` registers EPSG definitions.

Set `geometry_always_xy = true` for longitude as X and latitude as Y in
`ST_Distance_Spheroid`, `ST_Perimeter_Spheroid`, `ST_Area_Spheroid`,
`ST_Distance_Sphere`, `ST_DWithin_Spheroid`, and `ST_Transform`. Set it to
`false` to keep latitude first in the distance, perimeter, and area
functions and use CRS-defined axis order in `ST_Transform`. Leaving it
unset preserves the old behavior and emits a warning.
