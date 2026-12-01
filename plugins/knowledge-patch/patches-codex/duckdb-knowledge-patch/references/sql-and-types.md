# SQL and types

## Parsing SQL

### PEG and legacy parsers

_1.5.0_

Opt in to parsing SQL with `CALL enable_peg_parser();`. The CLI already uses the PEG parser for suggestions, which you can cycle through with Tab.

_2026-10-duckdb-release-notes_

DuckDB 2.0 uses the PEG parser by default and lets extensions add SQL syntax. Use `SET enable_legacy_parser = true;` to switch back through the `legacy_parser` extension.

## Variant and JSON values

### Native `VARIANT` values

_1.5.0_

A `VARIANT` column can hold differently typed values in different rows, and nested field extraction returns another `VARIANT`. Parquet reads support shredded `VARIANT` values, and the type is available in Delta and DuckLake.

```sql
CREATE TABLE events (id INTEGER, data VARIANT);
INSERT INTO events VALUES (1, 42::VARIANT), (2, {'name': 'Alice'}::VARIANT);
SELECT id, variant_typeof(data) FROM events;
SELECT data.name, variant_extract(data, 'name') FROM events WHERE id = 2;
```

### Parquet `VARIANT` writes and inspection

_2026-10-duckdb-release-notes_

Parquet export supports shredded `VARIANT` values. Use `variant_type` to get the value kind and `variant_keys` to list an object's keys.

```sql
SELECT variant_type(v), variant_keys(v)
FROM (SELECT '{"id": 42}'::JSON::VARIANT AS v);
```

### JSON mutation functions

_2026-10-duckdb-release-notes_

`json_set`, `json_insert`, `json_replace`, and `json_remove` return modified copies of JSON documents. [JSON mutation functions](https://duckdb.org/docs/2.0/data/json/json_functions.html#json-mutation-functions)

## Lists, structs, and computed column sets

### Reduction lambda indices

_1.2-1.4_

From 1.2, the optional one-based index in `list_reduce` refers to the right-hand input to the lambda. For example, using 1.3 lambda syntax, `list_reduce(['a', 'b'], lambda x, y, i: x || y || i)` returns `ab2`.

### Altering struct fields

_1.2-1.4_

`ALTER TABLE` accepts dotted field paths for adding, dropping, or renaming struct fields, including structs inside `LIST` and `MAP` columns. In a rename, give the new field name without its parent path.

```sql
CREATE TABLE records (s STRUCT(i INTEGER, j INTEGER));
ALTER TABLE records ADD COLUMN s.k INTEGER;
ALTER TABLE records DROP COLUMN s.i;
ALTER TABLE records RENAME COLUMN s.j TO label;
```

### Unpacking computed column sets

_1.2-1.4_

Use `UNPACK` around the full `COLUMNS` expression when each matched column needs a transformation before expansion. For example, `SELECT [UNPACK(COLUMNS(*)::VARCHAR)] FROM (SELECT 21 AS a, 1.234 AS b);` casts both columns before building the list.

### `UNNEST` in `GROUP BY`

_2026-10-duckdb-release-notes_

Put `UNNEST` in the grouping expression to group exploded values. For example, `SELECT unnest(xs) AS x, count(*) FROM (VALUES ([1, 1, 2])) AS t(xs) GROUP BY unnest(xs);` counts individual list elements.

## Mutations and session variables

### SQL triggers

_2026-10-duckdb-release-notes_

Use an `AFTER` statement trigger with `REFERENCING OLD TABLE` and `NEW TABLE` to process the rows affected by a change. Use `FOR EACH STATEMENT` for `BEFORE` and `UPDATE` triggers in 2.0. DuckDB supports multiple triggers per event and `RETURNING` on tables with triggers.

```sql
CREATE TABLE target (id INTEGER, val INTEGER);
CREATE TABLE audit (id INTEGER, old_val INTEGER, new_val INTEGER);
CREATE TRIGGER trg_audit AFTER UPDATE ON target
    REFERENCING OLD TABLE AS o NEW TABLE AS n
    FOR EACH STATEMENT
    INSERT INTO audit SELECT n.id, o.val, n.val FROM o JOIN n USING (id);
```

### Data-modifying CTEs

_2026-10-duckdb-release-notes_

Use `INSERT`, `UPDATE`, `DELETE`, and `COPY` as CTE steps. For a table `t(x)`, `WITH added AS (INSERT INTO t VALUES (42) RETURNING x) SELECT x FROM added;` inserts a row and queries the returned value.

### Reusing a deleted primary key

_1.2-1.4_

From 1.2, you can delete a row and insert another with the same primary key within the same transaction.

### SQL variable shorthand

_2026-10-duckdb-release-notes_

Use `$name` to reference a session variable in most expression positions. For example, `SET VARIABLE x = 42; SELECT $x;`.

## Query matching, limits, and schemas

### `NEAREST` joins

_2026-10-duckdb-release-notes_

Use `NEAREST` joins for top-k similarity matching, such as joining embedding vectors to their nearest neighbors. [NEAREST join syntax](https://duckdb.org/docs/2.0/sql/query_syntax/from.html#nearest-joins)

### `FETCH FIRST`

_2026-10-duckdb-release-notes_

DuckDB accepts SQL-standard row limits such as `SELECT * FROM range(10) ORDER BY range FETCH FIRST 3 ROWS ONLY;`.

### Nested schemas

_2026-10-duckdb-release-notes_

Schemas can contain other schemas. For example, `CREATE SCHEMA finance; CREATE SCHEMA finance.reports;` creates `reports` inside `finance`.

## Time zones and local dates

### Local time and date require ICU

_1.2-1.4_

In 1.2, `current_time` and `current_date` use the local time zone. ICU must be loaded for these expressions and their aliases `get_current_time()` and `today()`.

### ICU library dependency

_2026-10-duckdb-release-notes_

The `icu` extension now implements time zones, calendars, and collations itself and bundles IANA time-zone data, removing the ICU library dependency.
