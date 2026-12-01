# Compatibility and migrations

## Data correctness fixes

### Linux allocator workaround (2026-11-duckdb-release-notes)

DuckDB 2.0.1 changes its bundled allocator to prevent silent data loss on affected Linux kernels. If you need to stay on an earlier version that uses the bundled allocator, apply the same setting when launching DuckDB. [CVE-2026-97945](https://app.opencve.io/cve/CVE-2026-97945)

```sh
DUCKDB_JE_MALLOC_CONF=muzzy_decay_ms:0 duckdb
```

### Filtering tables in 1.x databases (2026-11-duckdb-release-notes)

Use 2.0.1 when querying databases written by 1.x. DuckDB 2.0.0 could omit rows with `NULL` values during filtering, and 2.0.1 also fixes compatibility issues with stored views and macros.

## Lambda syntax migration

(1.2-1.4) In 1.3 and 1.4, `lambda_syntax = 'DEFAULT'` accepts both `lambda x: x + 1` and `x -> x + 1`. Set `lambda_syntax = 'DISABLE_SINGLE_ARROW'` to catch remaining arrow lambdas during migration, or choose `'ENABLE_SINGLE_ARROW'` to allow them explicitly.

(1.5.0) In 1.5.0, under the default `lambda_syntax` setting, arrow lambdas emit a deprecation warning. Suppress it with `SET lambda_syntax = 'ENABLE_SINGLE_ARROW';`.

(2026-10-duckdb-release-notes) The 2.0 default disables single-arrow lambdas. Both the old syntax and its opt-in setting are scheduled for removal in 2.1.

## SQL behavior and result changes

### Reduction lambda indices (1.2-1.4)

From 1.2, the optional one-based index in `list_reduce` refers to the right-hand input to the lambda. For example, using 1.3 lambda syntax, `list_reduce(['a', 'b'], lambda x, y, i: x || y || i)` returns `ab2`.

### Seeded random sequences (1.2-1.4)

A fixed seed produces different `random()` values in 1.2 than in earlier releases. Regenerate expected outputs for tests that assert specific values.

### `date_trunc` on a `DATE` (1.5.0)

`date_trunc` with a `DATE` input now returns a `TIMESTAMP`. Cast the result back to `DATE` when a caller expects the old type, for example `date_trunc('month', DATE '2026-03-27')::DATE`.

### Nested string serialization (1.2-1.4)

From 1.3, string values in serialized lists are quoted and escaped so they can be parsed back. If a consumer expects the old unquoted representation, build it explicitly with `printf('[%s]', array_to_string(values_list, ', '))`.

### Identifier keywords (1.2-1.4)

In 1.3, quote `"AT"` and `"LAMBDA"` when using those words as identifiers. `GRANT` is no longer reserved.

### Default CTE materialization (1.2-1.4)

1.4 materializes common table expressions by default.

### Multiple source matches in `MERGE` and `UPDATE ... FROM` (2026-10-duckdb-release-notes)

DuckDB 2.0.1 restores the 1.x behavior after the change in 2.0.0. When a target row matches multiple source rows, 2.0.1 updates it once per match.

## Database and input-file compatibility

### 2.0 database file compatibility (2026-10-duckdb-release-notes)

Database files created by 2.0 require a 2.0 or later reader. DuckDB 2.0 can read and write existing database files while preserving their readability by older versions.

### CSV parser compatibility (1.2-1.4)

The CSV reader defaults to `strict_mode = true` in 1.2, so mixed newline styles can fail dialect detection. The reader also supports Latin-1 and UTF-16, accepts delimiters up to four bytes, and lifts the previous 8 MB row-size ceiling.

```sql
FROM read_csv('mixed-newlines.csv', strict_mode = false);
FROM read_csv('latin1.csv', encoding = 'latin-1', sep = '||');
```

### Parquet statistics and `NaN` (2026-11-duckdb-release-notes)

Run `SET parquet_can_have_nan = true;` when reading Parquet files whose statistics omit `NaN` values.

## Local time and ICU dependencies

### Local time and date require ICU (1.2-1.4)

In 1.2, `current_time` and `current_date` use the local time zone. ICU must be loaded for these expressions and their aliases `get_current_time()` and `today()`.

### ICU library dependency (2026-10-duckdb-release-notes)

The `icu` extension now implements time zones, calendars, and collations itself and bundles IANA time-zone data, removing the ICU library dependency.

## Release support and later extensions

Community support for DuckDB 1.4 LTS ended on November 17, 2026. DuckDB extended 1.5 support until March 2027. The 2.0 LTS line has community support through at least October 2027. [2.0 announcement](https://duckdb.org/2026/10/21/announcing-duckdb-200.html) · [2.0.1 support update](https://duckdb.org/2026/11/20/announcing-duckdb-201.html)

DuckDB introduced an every-other-release LTS cadence with 1.4 and originally planned one year of community support for each LTS line (`1.2-1.4`). The earlier release calendar listed September 16, 2026 for 1.4 and September 1, 2026 for 1.5 (`1.5.0`). The later announcements supersede both dates.
