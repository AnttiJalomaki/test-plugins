# SQL

## Query scope, parameters, and registered relations

### SQL queries over Python variables (1.0)

`DataFrame.sql` and `LazyFrame.sql` are scoped to the frame. Use top-level `pl.sql("SELECT * FROM df1 CROSS JOIN df2", eager=True)` to resolve DataFrames named `df1` and `df2` from the surrounding Python scope and return an eager result.

### SQL query parameters (2026-11-pola-rs-polars-release-notes)

Polars SQL supports binding values as query parameters, so a query can be reused with different values.

### SQL macros (2026-11-pola-rs-polars-release-notes)

SQL macros let you name reusable SQL logic within a context.

### SQL temporary tables (2026-10-pola-rs-polars-release-notes)

Use `CREATE OR REPLACE TEMP TABLE recent AS SELECT * FROM sales` to create or replace a temporary table in the SQL context.

### SQL writes to registered tables (2026-11-pola-rs-polars-release-notes)

`DELETE` now mutates the table registered in the `SQLContext`. For example, `ctx.execute("DELETE FROM events WHERE expired", eager=True)` removes rows from `events` for subsequent queries. Registered tables also support `INSERT` and `UPDATE`, and an `INSERT` or `DELETE` that reads its target table evaluates that read when it runs.

### SQL views and introspection (2026-11-pola-rs-polars-release-notes)

Use `CREATE VIEW name AS SELECT ...` and `DROP VIEW name` to manage views. Inspect relations with `DESCRIBE`, column metadata with `information_schema.columns`, and available functions with `SHOW FUNCTIONS`.

## File queries and COPY

### SQL file readers (2026-10-pola-rs-polars-release-notes)

The SQL `read_csv`, `read_ipc`, `read_parquet`, and `read_ndjson` table functions accept named options and lists of paths. SQL `read_csv` also supports experimental column and schema options.

### SQL file paths (2026-11-pola-rs-polars-release-notes)

SQL accepts quoted file paths directly in `FROM` and `DESCRIBE`, as in `SELECT * FROM 'events.parquet'`. File reads can be disabled on the `SQLContext`, and the SQL `read_csv` function accepts the `empty_string_is_null` option.

### SQL COPY (2026-11-pola-rs-polars-release-notes)

Use `COPY events FROM 'events.csv'` to load a file into a registered table. Use `COPY events TO 'events.parquet'` to export it.

## Grouping and aggregates

### SQL HAVING errors (1.10.0)

In 1.10.0, a `HAVING` clause outside `GROUP BY` raises `pl.exceptions.SQLSyntaxError`.

### SQL HAVING without GROUP BY (2026-10-pola-rs-polars-release-notes)

In 2.1, `HAVING` can filter a single aggregate group without an explicit `GROUP BY`. For example, `SELECT COUNT(*) AS n FROM sales HAVING COUNT(*) > 0` returns the count only when the table contains rows.

### Computed SQL grouping keys (py-1.43.2-rs-0.55.1-0.55.2)

A computed grouping key can also appear in the projection, as in `SELECT qty + 1 AS bucket, COUNT(*) FROM sales GROUP BY qty + 1`.

### SQL grouping sets (2026-10-pola-rs-polars-release-notes)

SQL supports `GROUPING SETS`, `ROLLUP`, and `CUBE`, plus `GROUPING()` to identify subtotal rows. For example, `SELECT region, GROUPING(region) AS is_total, SUM(amount) AS total FROM sales GROUP BY ROLLUP (region)` produces totals by region and a grand total.

### SQL aggregate filters (1.41.0)

Use `FILTER (WHERE ...)` to restrict the rows that contribute to an individual aggregate. For example, `SELECT SUM(amount) FILTER (WHERE paid) AS paid_total FROM orders` sums amounts from paid orders.

### Discrete SQL quantiles (1.10.0)

`QUANTILE_DISC` returns a quantile drawn from the input values. For example, `SELECT QUANTILE_DISC(score, 0.5) FROM scores` computes a discrete median.

### SQL aggregates over all-null inputs (py-1.43.2-rs-0.55.1-0.55.2)

SQL `SUM` and `CORR` return `NULL` for all-null inputs. Use `TOTAL(amount)` when the sum of all-null input should be zero.

### SQL aggregate functions (2026-11-pola-rs-polars-release-notes)

SQL supports `PERCENTILE_CONT` and `PERCENTILE_DISC` with `WITHIN GROUP`, as in `SELECT PERCENTILE_CONT(0.9) WITHIN GROUP (ORDER BY amount) FROM sales`. New aggregate names include `BOOL_AND`, `BOOL_OR`, `ANY_VALUE`, `COUNT_IF`, `MAX_BY`, `MIN_BY`, and `APPROX_COUNT_DISTINCT`.

### SQL string aggregation (1.41.0)

Use `STRING_AGG` to join values with a separator. For example, `SELECT STRING_AGG(name, ', ') AS names FROM people` creates a comma-separated string.

## Window evaluation, values, and frames

### Partitioned row counts in SQL (1.30.0)

`COUNT(*)` works with SQL window partitions. For example, `COUNT(*) OVER (PARTITION BY account_id)` gives each row the size of its account's partition.

### SQL window evaluation (2026-10-pola-rs-polars-release-notes)

In grouped queries, SQL window functions operate on the aggregated rows. `QUALIFY` runs before the final projection, and tied ordering keys share the same running aggregate in ordered windows.

### SQL window values and ranking (2026-10-pola-rs-polars-release-notes)

`FIRST_VALUE` and `LAST_VALUE` accept window frames, and SQL adds `NTH_VALUE`, `PERCENT_RANK`, `CUME_DIST`, and `NTILE`. Pass a fallback as the third argument to `LAG` or `LEAD`, as in `LAG(amount, 1, 0) OVER (ORDER BY ts)`.

### SQL window frame bounds (2026-11-pola-rs-polars-release-notes)

SQL window frames can end before the current row, as in `SUM(amount) OVER (ORDER BY ts ROWS BETWEEN 3 PRECEDING AND 1 PRECEDING)`. `RANGE` frames also support offsets, such as `ORDER BY id RANGE BETWEEN 10 PRECEDING AND CURRENT ROW`.

## Joins and lateral relations

### Implicit SQL joins (py-1.43.2-rs-0.55.1-0.55.2)

Polars SQL accepts comma-separated tables with the join predicate in `WHERE`. For example, `SELECT a.id FROM a, b WHERE a.id = b.id` joins the tables on their IDs.

### SQL as-of joins (2026-10-pola-rs-polars-release-notes)

SQL accepts `ASOF JOIN`, as in `SELECT * FROM trades AS t ASOF JOIN quotes AS q ON t.ts >= q.ts` to match each trade with a quote at or before its timestamp.

### SQL join keys (2026-11-pola-rs-polars-release-notes)

Use `ON l.key IS NOT DISTINCT FROM r.key` to match null keys in a SQL join. When numeric join keys differ in dtype, Polars compares them in a common numeric type, and date and timestamp keys are coerced to a common temporal type.

### SQL pivoting and positional joins (2026-11-pola-rs-polars-release-notes)

SQL supports `PIVOT` and `UNPIVOT`, as in `SELECT * FROM sales PIVOT (SUM(amount) FOR region IN ('east', 'west'))`. Use `SELECT * FROM left_rows POSITIONAL JOIN right_rows` to join rows by position.

### SQL lateral joins (2026-11-pola-rs-polars-release-notes)

A `LATERAL` derived table can reference relations that precede it in `FROM`. For example, `SELECT u.id, x.n FROM users AS u, LATERAL (SELECT COUNT(*) AS n FROM events AS e WHERE e.user_id = u.id) AS x` returns an event count per user.

## CTEs, subqueries, and membership

### Recursive SQL CTEs (2026-10-pola-rs-polars-release-notes)

SQL supports recursive common table expressions, as in `WITH RECURSIVE seq AS (SELECT 1 AS n UNION ALL SELECT n + 1 AS n FROM seq WHERE n < 3) SELECT n FROM seq`. `WITH RECURSIVE` also accepts CTEs without a reference to themselves.

### SQL subqueries in joins and scalar expressions (2026-10-pola-rs-polars-release-notes)

A SQL `JOIN ... ON` condition can use uncorrelated subqueries and correlated subqueries, including `IN` and `EXISTS` that reference both join inputs. Correlated scalar subqueries support queries without an aggregate and queries with `LIMIT 1`.

### SQL correlated subqueries (2026-11-pola-rs-polars-release-notes)

A `WHERE` comparison with `ANY` or `ALL` can use a correlated subquery. Correlated subqueries can use `GROUP BY`, `LIMIT`, and outer columns in `ORDER BY`, and correlated `EXISTS` can use `HAVING`. Row-valued membership is also supported, as in `WHERE (region, id) IN (SELECT region, id FROM allowed)`.

### SQL `NOT IN` with nulls (py-1.43.2-rs-0.55.1-0.55.2)

When an ID has no match and a `NOT IN` subquery returns a `NULL`, the predicate evaluates to unknown. A `WHERE id NOT IN (...)` filter therefore drops that row.

## Expressions, aliases, and arithmetic

### SQL expression inputs (2026-11-pola-rs-polars-release-notes)

`VALUES` rows can contain expressions, as in `VALUES (1 + 2)`. `LIMIT`, `OFFSET`, and `FETCH` accept expressions such as scalar subqueries, as in `SELECT * FROM events LIMIT (SELECT max_rows FROM settings)`.

### SQL projection aliases (2026-11-pola-rs-polars-release-notes)

A `SELECT` expression can refer to an earlier alias in the same projection. For example, `SELECT amount * 2 AS doubled, doubled + 1 AS adjusted FROM sales` reuses `doubled`.

### True division in SQL (1.41.0)

SQL `/` uses true division, including for integer operands. `SELECT 3 / 2 AS quotient` returns `1.5`.

### Exact SQL decimals and truncated division (2026-10-pola-rs-polars-release-notes)

A SQL literal such as `1.25` has dtype `Decimal`. SQL `DIV` truncates toward zero and `%` uses the corresponding remainder, so `SELECT -7 DIV 3 AS q, -7 % 3 AS r` yields `-2` and `-1`.

### SQL bit operations (1.10.0)

SQL supports `bit_count` and the bitwise operators `&`, `|`, and `XOR` on integers. For example, `SELECT bit_count(flags) AS nbits, flags & 3 AS masked, flags | 4 AS set_bits, flags XOR 1 AS toggled FROM data` counts, masks, sets, and toggles bits.

## Strings, temporal values, and nested data

### Unicode normalization in SQL (1.20.0)

Use `SELECT NORMALIZE(label) FROM data` to normalize Unicode strings before comparing them.

### Multiline SQL pattern matching (1.20.0)

`LIKE` and `ILIKE` match across line breaks. For example, `body LIKE 'a%b'` matches a string with `a` and `b` on separate lines.

### SQL pattern and string syntax (2026-11-pola-rs-polars-release-notes)

`LIKE` accepts row-dependent patterns, as in `WHERE label LIKE '%' || keyword || '%'`. SQL supports escape string literals such as `E'\n'` and adds `REGEXP_SUBSTR`, `REGEXP_MATCHES`, and `REGEXP_EXTRACT`.

### SQL string and date-part result types (2026-11-pola-rs-polars-release-notes)

SQL string length, position, and date part functions now return `Int64`.

### SQL JSON and nested values (2026-11-pola-rs-polars-release-notes)

SQL supports Struct and Map literals and JSON operators after a cast to `JSON`, as in `CAST(payload AS JSON) ->> 'name'`. `JSON_EXTRACT_PATH` and `JSON_EXTRACT_PATH_TEXT` are also available.

### SQL casting and temporal functions (2026-11-pola-rs-polars-release-notes)

SQL casts support Categorical, Enum, and named time zones. `TRY_STRPTIME` returns null for unparseable input, `MAKE_DATE` constructs a date from its components, and `TO_TIMESTAMP` accepts numeric input.

### SQL temporal values (2026-10-pola-rs-polars-release-notes)

SQL supports time-zone-aware timestamps and the expressions `CURRENT_DATE`, `CURRENT_TIME`, and `CURRENT_TIMESTAMP`.

### SQL unnesting with ordinality (2026-11-pola-rs-polars-release-notes)

`UNNEST ... WITH ORDINALITY` adds a one-based position to the expanded rows. For example, `SELECT * FROM UNNEST(ARRAY[10, 20]) WITH ORDINALITY` pairs the values with positions `1` and `2`. Unnesting a null or empty list produces zero rows.

## Attached Iceberg catalogs

### Iceberg catalogs in SQL (2026-10-pola-rs-polars-release-notes)

Attach an Iceberg catalog with `SQLContext.register_catalog` and refer to its tables by qualified name. The attached catalog supports `CREATE TABLE` with column definitions and `DROP TABLE` with optional `PURGE`.

### Iceberg catalog DDL (2026-11-pola-rs-polars-release-notes)

Attached Iceberg catalogs support SQL `CREATE SCHEMA`, `DROP SCHEMA`, `ALTER TABLE`, and creation from a query, as in `CREATE TABLE lake.ns.daily AS SELECT * FROM daily`. Use `PARTITION BY` when creating a table or `SET PARTITIONED BY` to change its partition spec. Both accept struct fields as partition sources, and the sort order can also be changed through SQL.

### Iceberg catalog writes (2026-11-pola-rs-polars-release-notes)

Attached Iceberg tables support SQL `INSERT INTO`, `INSERT OVERWRITE`, `UPDATE`, `DELETE`, `MERGE INTO`, and `TRUNCATE`. A SQL `DELETE` on an Iceberg table commits one copy-on-write snapshot.

### Iceberg catalog maintenance (2026-11-pola-rs-polars-release-notes)

SQL procedures on attached Iceberg tables include `CALL add_files`, `CALL rewrite_data_files` for compaction, and `CALL rewrite_manifests`. `add_files` rejects files that a scan of the table cannot read.

### Iceberg snapshots, tags, and branches (2026-11-pola-rs-polars-release-notes)

SQL supports time travel, tags, and branches on attached Iceberg tables. Query a table's snapshot metadata with `SELECT * FROM lake.ns.t$snapshots`.

## Related expression guidance

See [Data types and expressions](data-types-and-expressions.md) for approximate quantiles, row-column references in SQL lambdas, format specifications, and Unicode code points. See [I/O and serialization](io-and-serialization.md) for Map data in JSON and SQL, Iceberg sinks, and Iceberg Map columns.
