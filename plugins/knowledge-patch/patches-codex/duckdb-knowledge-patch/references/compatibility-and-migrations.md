# Compatibility and migrations

## Changed query behavior

### Lambda syntax migration

_1.2-1.4_

In 1.3 and 1.4, `lambda_syntax = 'DEFAULT'` accepts both `lambda x: x + 1` and `x -> x + 1`. Set `lambda_syntax = 'DISABLE_SINGLE_ARROW'` to catch remaining arrow lambdas during migration, or choose `'ENABLE_SINGLE_ARROW'` to allow them explicitly.

_1.5.0_

Under the default `lambda_syntax` setting, arrow lambdas now emit a deprecation warning. Suppress it with `SET lambda_syntax = 'ENABLE_SINGLE_ARROW';`.

_2026-10-duckdb-release-notes_

The 2.0 default disables single-arrow lambdas. Both the old syntax and its opt-in setting are scheduled for removal in 2.1.

### `date_trunc` on a `DATE`

_1.5.0_

`date_trunc` with a `DATE` input now returns a `TIMESTAMP`. Cast the result back to `DATE` when a caller expects the old type, for example `date_trunc('month', DATE '2026-03-27')::DATE`.

### Multiple source matches in `MERGE` and `UPDATE ... FROM`

_2026-10-duckdb-release-notes_

DuckDB 2.0.1 restores the 1.x behavior after the change in 2.0.0. When a target row matches multiple source rows, 2.0.1 updates it once per match.

### Seeded random sequences

_1.2-1.4_

A fixed seed produces different `random()` values in 1.2 than in earlier releases. Regenerate expected outputs for tests that assert specific values.

### Nested string serialization

_1.2-1.4_

From 1.3, string values in serialized lists are quoted and escaped so they can be parsed back. If a consumer expects the old unquoted representation, build it explicitly with `printf('[%s]', array_to_string(values_list, ', '))`.

### Identifier keywords

_1.2-1.4_

In 1.3, quote `"AT"` and `"LAMBDA"` when using those words as identifiers. `GRANT` is no longer reserved.

### Default CTE materialization

_1.2-1.4_

1.4 materializes common table expressions by default.

## Database and runtime fixes

### Filtering tables in 1.x databases

_2026-11-duckdb-release-notes_

Use 2.0.1 when querying databases written by 1.x. DuckDB 2.0.0 could omit rows with `NULL` values during filtering, and 2.0.1 also fixes compatibility issues with stored views and macros.

### Linux allocator workaround

_2026-11-duckdb-release-notes_

DuckDB 2.0.1 changes its bundled allocator to prevent silent data loss on affected Linux kernels. If you need to stay on an earlier version that uses the bundled allocator, apply the same setting when launching DuckDB. [CVE-2026-97945](https://app.opencve.io/cve/CVE-2026-97945)

```sh
DUCKDB_JE_MALLOC_CONF=muzzy_decay_ms:0 duckdb
```

## Release support

### LTS cadence and support end dates

Community support for DuckDB 1.4 LTS ended on November 17, 2026. DuckDB extended 1.5 support until March 2027. The 2.0 LTS line has community support through at least October 2027. [2.0 announcement](https://duckdb.org/2026/10/21/announcing-duckdb-200.html) · [2.0.1 support update](https://duckdb.org/2026/11/20/announcing-duckdb-201.html)

DuckDB introduced an every-other-release LTS cadence with 1.4 and originally planned one year of community support for each LTS line (`1.2-1.4`). The earlier release calendar listed September 16, 2026 for 1.4 and September 1, 2026 for 1.5 (`1.5.0`). The later announcements supersede both dates.
