# SQL/JSON and JSON Processing

## Construction, serialization, and nulls

### Query-fed `json_array`

*Source batch: `17-json-guide`.*

The query form takes a single-column `SELECT` and always skips SQL `NULL` rows. The expression-list form gives you a choice with `NULL ON NULL` or `ABSENT ON NULL`.

```sql
SELECT json_array(SELECT n FROM (VALUES (1), (NULL), (2)) AS t(n) RETURNING jsonb);
```

### Empty query results in JSON arrays

*PostgreSQL 19; source batch: `2026-11-postgresql-release-notes`.*

`SELECT json_array(SELECT 1 WHERE false);` now returns `[]`. Update callers that handled an empty result by testing for SQL `NULL`.

### JSON object keys and duplicate-key validation

*Source batch: `17-json-guide`.*

`json_object` accepts `VALUE` or `:` between key and value, rejects SQL `NULL` keys, and keeps null-valued pairs unless you specify `ABSENT ON NULL`. `WITH UNIQUE KEYS` rejects duplicates in the constructor, while `IS JSON ... WITH UNIQUE KEYS` checks every object in the input, including objects inside arrays.

```sql
SELECT json_object('id' VALUE 3, 'note' VALUE NULL ABSENT ON NULL WITH UNIQUE KEYS),
       '[{"id":1,"id":2}]' IS JSON ARRAY WITH UNIQUE KEYS;
```

### Binary JSON serialization

*Source batch: `17-json-guide`.*

`json_serialize` defaults to `text` and also accepts character types and `bytea` in `RETURNING`. For UTF-8 bytes, use `json_serialize(jsonb '{"id": 3}' RETURNING bytea)`.

### JSON null conversion and removal

*Source batch: `18.0`.*

`SELECT 'null'::jsonb::integer;` now returns SQL `NULL`. Pass `true` as the second argument to `json_strip_nulls` or `jsonb_strip_nulls` to strip null array elements as well as null-valued object fields.

## Composite-record validation

### Preflight for `jsonb_populate_record`

*Source batch: `17-json-guide`.*

`jsonb_populate_record_valid` checks whether populating a particular composite type would succeed, including checks such as the target field's length limit.

```sql
CREATE TYPE short_code AS (code char(2));
SELECT jsonb_populate_record_valid(NULL::short_code, '{"code":"ABC"}'); -- false
```

## Path evaluation and conversions

### Path matches and predicate results

*Source batch: `17-json-guide`.*

Use `@?` or `jsonb_path_exists` with a path that emits matching items. Use `@@` or `jsonb_path_match` for a predicate check that itself emits one Boolean or null result, since even a false result counts as an item for an existence check. Inside a strict path, `exists(@.name)` yields unknown on a missing field, so it can guard subsequent access.

```sql
SELECT jsonb_path_query_array('{"id":1}', 'strict $ ? (exists (@.name)).name'); -- []
```

### Lax unwrapping with recursive descent and filters

*Source batch: `17-json-guide`.*

Lax mode unwraps arrays one level per evaluation step. This can duplicate matches when `.**` finds both an array and its elements, or make a filter return matching elements of arrays the preceding step selected. Use `strict` when you need recursive descent without that implicit unwrapping.

```sql
SELECT jsonb_path_query_array('{"segments":[{"HR":73}]}', 'strict $.**.HR'); -- [73]
```

### Typed `jsonpath` conversions

*Source batch: `17-json-guide`.*

For JSON numbers or strings, `.number()` produces `numeric`, and `.decimal(precision, scale)` can round to a specified scale. `.datetime(template)` infers a temporal type from the template fields and requires exact separator matches. Use the `jsonb_path_*_tz` functions for comparisons that require conversion using the session `TimeZone`.

```sql
SELECT jsonb_path_query('1234.5678', '$.decimal(6, 2)'); -- 1234.57
```

### `jsonpath` regular expression literals

*Source batch: `17-json-guide`.*

`like_regex` runs on PostgreSQL's POSIX engine and takes a JSON path string literal, so double regex backslashes inside the pattern. The `q` flag quotes the entire pattern for a literal substring search.

```sql
SELECT jsonb_path_query_array('["123", "x12"]', $p$$[*] ? (@ like_regex "^\\d+$")$p$);
```

## SQL/JSON query functions

### `JSON_EXISTS` and error handling

*Source batch: `17-json-guide`.*

`JSON_EXISTS` tests whether a path yields an item. Path evaluation errors default to `FALSE ON ERROR`, with `TRUE`, `UNKNOWN` (SQL `NULL`), and `ERROR` also available. All three SQL/JSON query functions support named `PASSING` variables, and errors casting the input document to `jsonb` propagate before their `ON ERROR` clauses apply.

```sql
SELECT JSON_EXISTS(jsonb '{"a":[1,2]}', 'strict $.a[*] ? (@ > $x)'
                   PASSING 1 AS x ERROR ON ERROR);
```

### `JSON_QUERY` result shape and fallbacks

*Source batch: `17-json-guide`.*

`JSON_QUERY` defaults to `jsonb` without a wrapper, so multiple matches trigger `ON ERROR`. `WITH WRAPPER` always wraps and `WITH CONDITIONAL WRAPPER` wraps multiple results. Scalar strings keep their quotes by default, and `OMIT QUOTES` requires an unwrapped result. `ON EMPTY` and `ON ERROR` default to SQL `NULL` and also accept `ERROR`, `EMPTY ARRAY`, `EMPTY OBJECT`, or `DEFAULT` with an expression.

```sql
SELECT JSON_QUERY(jsonb '[1,2]', '$[*]' WITH CONDITIONAL WRAPPER EMPTY ARRAY ON EMPTY);
```

### `JSON_VALUE` scalar coercion

*Source batch: `17-json-guide`.*

`JSON_VALUE` requires a single scalar, removes string quotes, and defaults to `text` unless you specify `RETURNING`. A JSON null becomes SQL `NULL` in `JSON_VALUE` and stays JSON null in `JSON_QUERY`. `DEFAULT` can supply a typed fallback on a missing result or an error such as a failed conversion.

```sql
SELECT JSON_VALUE(jsonb '"unknown"', '$' RETURNING integer DEFAULT 0 ON ERROR);
```

## Relational projection with JSON_TABLE

### `JSON_TABLE` columns and error scope

*Source batch: `17-json-guide`.*

`JSON_TABLE` emits one row per row-path match and can reference a preceding `FROM` item directly. A column without `PATH` uses its name as the JSON key. Scalar columns use `JSON_VALUE` semantics, while `FORMAT JSON`, wrapper or quotes options, and non-scalar types use `JSON_QUERY` semantics. An `EXISTS` column uses `JSON_EXISTS` semantics. Table-level `EMPTY ON ERROR` applies to the row path, and columns have their own error clauses.

```sql
SELECT jt.*
FROM (VALUES ('[{"id":3,"parts":[1,2]}]'::jsonb)) AS src(doc),
     JSON_TABLE(src.doc, '$[*]' COLUMNS (
       id integer ERROR ON ERROR,
       parts jsonb,
       has_parts boolean EXISTS PATH '$.parts'
     ) EMPTY ON ERROR) AS jt;
```

### Sibling `NESTED PATH` rows and ordinality

*Source batch: `17-json-guide`.*

Each child match repeats the parent columns, and sibling paths contribute separate rows with `NULL` in the other sibling's columns. `FOR ORDINALITY` starts at 1 and each nested path has its own counter.

```sql
SELECT * FROM JSON_TABLE(jsonb '{"a":[1,2],"b":[3]}', '$' COLUMNS (
  parent_pos FOR ORDINALITY,
  NESTED PATH '$.a[*]' COLUMNS (a_pos FOR ORDINALITY, a integer PATH '$'),
  NESTED PATH '$.b[*]' COLUMNS (b_pos FOR ORDINALITY, b integer PATH '$')
));
```
