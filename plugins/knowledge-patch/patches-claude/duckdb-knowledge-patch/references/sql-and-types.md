# SQL and types

## VARIANT values and Parquet

### Native `VARIANT` values

(1.5.0) A `VARIANT` column can hold differently typed values in different rows, and nested field extraction returns another `VARIANT`. Parquet reads support shredded `VARIANT` values, and the type is available in Delta and DuckLake.

```sql
CREATE TABLE events (id INTEGER, data VARIANT);
INSERT INTO events VALUES (1, 42::VARIANT), (2, {'name': 'Alice'}::VARIANT);
SELECT id, variant_typeof(data) FROM events;
SELECT data.name, variant_extract(data, 'name') FROM events WHERE id = 2;
```

(2026-10-duckdb-release-notes) Parquet export supports shredded `VARIANT` values. Use `variant_type` to get the value kind and `variant_keys` to list an object's keys.

```sql
SELECT variant_type(v), variant_keys(v)
FROM (SELECT '{"id": 42}'::JSON::VARIANT AS v);
```

## Nested fields and schemas

### Altering struct fields (1.2-1.4)

`ALTER TABLE` accepts dotted field paths for adding, dropping, or renaming struct fields, including structs inside `LIST` and `MAP` columns. In a rename, give the new field name without its parent path.

```sql
CREATE TABLE records (s STRUCT(i INTEGER, j INTEGER));
ALTER TABLE records ADD COLUMN s.k INTEGER;
ALTER TABLE records DROP COLUMN s.i;
ALTER TABLE records RENAME COLUMN s.j TO label;
```

### Nested schemas (2026-10-duckdb-release-notes)

Schemas can contain other schemas. For example, `CREATE SCHEMA finance; CREATE SCHEMA finance.reports;` creates `reports` inside `finance`.

## Data changes, triggers, and CTEs

### Reusing a deleted primary key (1.2-1.4)

From 1.2, you can delete a row and insert another with the same primary key within the same transaction.

### SQL triggers (2026-10-duckdb-release-notes)

Use an `AFTER` statement trigger with `REFERENCING OLD TABLE` and `NEW TABLE` to process the rows affected by a change. Use `FOR EACH STATEMENT` for `BEFORE` and `UPDATE` triggers in 2.0. DuckDB supports multiple triggers per event and `RETURNING` on tables with triggers.

```sql
CREATE TABLE target (id INTEGER, val INTEGER);
CREATE TABLE audit (id INTEGER, old_val INTEGER, new_val INTEGER);
CREATE TRIGGER trg_audit AFTER UPDATE ON target
    REFERENCING OLD TABLE AS o NEW TABLE AS n
    FOR EACH STATEMENT
    INSERT INTO audit SELECT n.id, o.val, n.val FROM o JOIN n USING (id);
```

### Data-modifying CTEs (2026-10-duckdb-release-notes)

Use `INSERT`, `UPDATE`, `DELETE`, and `COPY` as CTE steps. For a table `t(x)`, `WITH added AS (INSERT INTO t VALUES (42) RETURNING x) SELECT x FROM added;` inserts a row and queries the returned value.

## Query expressions, joins, and grouping

### Unpacking computed column sets (1.2-1.4)

Use `UNPACK` around the full `COLUMNS` expression when each matched column needs a transformation before expansion. For example, `SELECT [UNPACK(COLUMNS(*)::VARCHAR)] FROM (SELECT 21 AS a, 1.234 AS b);` casts both columns before building the list.

### SQL variable shorthand (2026-10-duckdb-release-notes)

Use `$name` to reference a session variable in most expression positions. For example, `SET VARIABLE x = 42; SELECT $x;`.

### `NEAREST` joins (2026-10-duckdb-release-notes)

Use `NEAREST` joins for top-k similarity matching, such as joining embedding vectors to their nearest neighbors. [NEAREST join syntax](https://duckdb.org/docs/2.0/sql/query_syntax/from.html#nearest-joins)

### `FETCH FIRST` (2026-10-duckdb-release-notes)

DuckDB accepts SQL-standard row limits such as `SELECT * FROM range(10) ORDER BY range FETCH FIRST 3 ROWS ONLY;`.

### `UNNEST` in `GROUP BY` (2026-10-duckdb-release-notes)

Put `UNNEST` in the grouping expression to group exploded values. For example, `SELECT unnest(xs) AS x, count(*) FROM (VALUES ([1, 1, 2])) AS t(xs) GROUP BY unnest(xs);` counts individual list elements.

## JSON mutation

### JSON mutation functions (2026-10-duckdb-release-notes)

`json_set`, `json_insert`, `json_replace`, and `json_remove` return modified copies of JSON documents. [JSON mutation functions](https://duckdb.org/docs/2.0/data/json/json_functions.html#json-mutation-functions)
