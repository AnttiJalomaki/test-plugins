# SQL/JSON and JSON Processing

## JSON construction and record population

### Query-fed `json_array`
Version boundary: unversioned, documented as of 2024-09-26

`json_array(SELECT ...)` requires a single-column query and always skips SQL NULLs.

```sql
SELECT json_array(SELECT x FROM (VALUES (1), (NULL)) AS v(x)); -- [1]
```

Source: <https://www.postgresql.org/docs/17/functions-json.html>

### Empty query results in JSON arrays
Version boundary: Changed in 19.0

When its query returns zero rows, `json_array(SELECT ...)` now returns `[]`. Earlier versions returned SQL `NULL`.

```sql
SELECT json_array(SELECT 1 WHERE false);
```

Source: <https://www.postgresql.org/docs/19/release-19.html>

### Key types in `json_object`
Version boundary: unversioned, documented as of 2024-09-26

`json_object` converts keys to `text`, rejects SQL NULL keys, and rejects key expressions of types that have a cast to `json`. To use a string from a JSON field as a key, extract it as text with `->>`.

Source: <https://www.postgresql.org/docs/17/functions-json.html>

### Preflight for `jsonb_populate_record`
Version boundary: unversioned, documented as of 2024-09-26

`jsonb_populate_record_valid` checks whether a JSON object can populate the target record without an error, including whether field values fit the target types.

```sql
CREATE TYPE label_pair AS (label char(2));
SELECT jsonb_populate_record_valid(NULL::label_pair, '{"label":"abc"}'); -- false
```

Source: <https://www.postgresql.org/docs/17/functions-json.html>

## Path expressions and SQL/JSON queries

### Lax path unwrapping
Version boundary: unversioned, documented as of 2024-09-26

In lax mode, `.**` can visit an array and its elements, so an accessor that implicitly unwraps the array can yield duplicate matches. Use strict mode with `.**` to avoid those duplicates.

```sql
SELECT jsonb_path_query_array('{"segments":[{"HR":72}]}', 'lax $.**.HR'), -- [72, 72]
       jsonb_path_query_array('{"segments":[{"HR":72}]}', 'strict $.**.HR'); -- [72]
```

Source: <https://www.postgresql.org/docs/17/functions-json.html>

### Typed `jsonpath` conversions
Version boundary: unversioned, documented as of 2024-09-26

In a path, `.decimal(precision, scale)` rounds a JSON number or numeric string using integer precision and scale, and `.boolean()` accepts JSON booleans, numbers, and strings. The `.time_tz()` and `.timestamp_tz()` methods parse strings as time and timestamp with time zone, respectively, and accept a fractional-second precision.

```sql
SELECT jsonb_path_query('1234.5678', '$.decimal(6, 2)'); -- 1234.57
```

Source: <https://www.postgresql.org/docs/17/functions-json.html>

### String methods in SQL/JSON paths
Version boundary: unversioned, documented as of 2026-12-21

SQL/JSON path expressions can call string methods on values selected by the path.

Source: <https://www.postgresql.org/about/featurematrix/>

### SQL/JSON errors during parsing and evaluation
Version boundary: unversioned, documented as of 2024-09-26

For `JSON_EXISTS`, `JSON_QUERY`, and `JSON_VALUE`, parsing errors from the implicit cast of the input document to `jsonb` are always raised, regardless of `ON ERROR`. In `JSON_QUERY`, `ON ERROR` handles path evaluation errors, result coercion errors, and errors evaluating the `ON EMPTY` expression.

Source: <https://www.postgresql.org/docs/17/functions-json.html>

### `JSON_QUERY` wrapping and quotes
Version boundary: unversioned, documented as of 2024-09-26

Multiple matches trigger `ON ERROR` under the default `WITHOUT WRAPPER`. `WITH WRAPPER` wraps even a single match, while `WITH CONDITIONAL WRAPPER` wraps only multiple matches, and neither wrapper can be combined with `OMIT QUOTES`.

```sql
SELECT JSON_QUERY(jsonb '[1,2]', '$[*]' WITH CONDITIONAL WRAPPER); -- [1, 2]
```

Source: <https://www.postgresql.org/docs/17/functions-json.html>

### `JSON_TABLE` column semantics and error scope
Version boundary: unversioned, documented as of 2024-09-26

A regular `JSON_TABLE` column uses `JSON_VALUE` semantics for scalar types by default and switches to `JSON_QUERY` semantics for nonscalar types or when `FORMAT JSON`, a wrapper, or a quote clause is specified. Table-level `ON ERROR` applies only to the top-level row path, and column evaluation and coercion errors follow the individual column's `ON ERROR`.

Source: <https://www.postgresql.org/docs/17/functions-json.html>

### Sibling `NESTED PATH` rows and ordinality
Version boundary: unversioned, documented as of 2024-09-26

Sibling `NESTED PATH` clauses emit separate rows with NULLs in the other sibling's columns. Each nested path has its own `FOR ORDINALITY` counter starting at 1.

```sql
SELECT * FROM JSON_TABLE(jsonb '{"a":[10,20],"b":[30]}', '$'
  COLUMNS (
    NESTED PATH '$.a[*]' COLUMNS (a_pos FOR ORDINALITY, a int PATH '$'),
    NESTED PATH '$.b[*]' COLUMNS (b_pos FOR ORDINALITY, b int PATH '$')
  )) AS jt;
```

Source: <https://www.postgresql.org/docs/17/functions-json.html>

## JSON functions in indexes

### JSON null-stripping functions in index expressions
Version boundary: Changed in 18.3

New clusters and clusters upgraded with `pg_upgrade` to 18.3 or later mark `json_strip_nulls()` and `jsonb_strip_nulls()` immutable again. On an existing cluster created with 18.0 through 18.2, if the volatility marking affects your use of these functions, run this catalog update as superuser in each affected database and in `template0` and `template1`.

```sql
UPDATE pg_catalog.pg_proc SET provolatile = 'i' WHERE oid IN ('3261','3262');
```

Source: <https://www.postgresql.org/docs/18/release-18-3.html>
