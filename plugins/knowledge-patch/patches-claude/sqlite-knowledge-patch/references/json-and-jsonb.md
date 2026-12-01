# JSON and JSONB

## Validation, input syntax, and legacy storage

### Validating the full JSONB structure

`jsonb(X)` can return a BLOB after checking only its outermost element. Use `json_valid(X, 8)` to check the full JSONB structure, since flag `4` checks only the outer wrapper. [JSONB conversion](https://www.sqlite.org/json1.html#the_jsonb_function) · [Validation flags](https://www.sqlite.org/json1.html#the_json_valid_function)

```sql
SELECT json_valid(jsonb('{"a":1}'), 8); -- 1
```

### Validation flags and SQL NULL

`json_valid(X, flags)` raises an error for flags outside the range `1` through `15`. It returns SQL `NULL` if either argument is SQL `NULL`. [Validation reference](https://www.sqlite.org/json1.html#the_json_valid_function)

### Legacy JSON text stored as BLOBs

SQLite 3.45.1 restored interpreting JSON-looking BLOBs as text when they cannot be interpreted as JSONB. A BLOB can have different values under the two interpretations, so convert values known to contain legacy JSON text to `TEXT`. [BLOB compatibility](https://www.sqlite.org/json1.html#the_json_blob_input_bug)

```sql
SELECT json(x'33343535') <> json(CAST(x'33343535' AS TEXT)); -- 1
```

### SQLite-specific JSON5 syntax

SQLite accepts `Inf` and `Infinity` in any letter case, and reads case-insensitive `NaN`, `QNaN`, and `SNaN` as JSON `null`. It also permits non-whitespace characters above U+007F in unquoted object keys. [JSON5 extensions](https://www.sqlite.org/json1.html#json5_extensions)

```sql
SELECT json('[qNaN,sNaN]'); -- [null,null]
```

### Literal control characters in JSON5 strings

*Source batch: 3.46.0.*

SQLite accepts unescaped ASCII control characters inside JSON5 string literals.
```sql
SELECT json_valid('["a' || char(1) || 'b"]', 2); -- 1
```

### JSON5 validation of `\0` escapes

*Source batch: 3.50.0.*

SQLite now rejects a JSON5 `\0` escape immediately followed by a digit.

```sql
SELECT json_valid('["\01"]', 2); -- 0
```

### Error positions in JSONB

`json_error_position(X)` returns `0` for valid input and a 1-based position for the first detected error. For text this is a character position, and for JSONB it is an approximate byte position. [Error position reference](https://www.sqlite.org/json1.html#the_json_error_position_function)

## Object labels and SQL extraction

### Numeric-looking JSON object keys

*Source batch: 3.46.0.*

The `->` and `->>` operators treat a right-hand SQL string that looks like an integer as an object key.
```sql
SELECT '{"0":"zero"}' ->> '0'; -- zero
```

### NULL labels in `json_group_object()`

*Source batch: 3.50.0.*

`json_group_object()` skips rows whose label is SQL `NULL`. [JSON aggregate reference](https://www.sqlite.org/json1.html#jgroupobject)

```sql
WITH entries(label, value) AS (VALUES ('a', 1), (NULL, 2))
SELECT json_group_object(label, value) FROM entries; -- {"a":1}
```

### Duplicate object labels

`json()` currently preserves duplicate labels, but preservation is undefined. `json_object()` currently accepts duplicate labels, so ensure labels are unique when the output needs to behave consistently across versions. [JSON normalization](https://www.sqlite.org/json1.html#the_json_function) · [Object construction](https://www.sqlite.org/json1.html#the_json_object_function)

## Editing, removing, and formatting JSON

### Inserting JSON array elements

*Source batch: 3.53.0.*

`json_array_insert()` inserts an element at an array index and shifts subsequent elements. `jsonb_array_insert()` returns JSONB. [JSON function reference](https://www.sqlite.org/json1.html#jarrayins)

```sql
SELECT json_array_insert('[10,30]', '$[1]', 20); -- [10,20,30]
```

### Order of JSON path edits

`json_insert()`, `json_replace()`, and `json_set()` apply path/value pairs from left to right. A later path can refer to an object created by an earlier pair. [JSON editing reference](https://www.sqlite.org/json1.html#the_json_insert_json_replace_and_json_set_functions)

```sql
SELECT json_set('{}', '$.a', json_object(), '$.a.b', 1); -- {"a":{"b":1}}
```

### JSON removal with no paths

`json_remove(X)` with no path arguments returns minified JSON, which matters when a generated call has an empty list of removals. [Removal reference](https://www.sqlite.org/json1.html#the_json_remove_function)

```sql
SELECT json_remove('[ 1, 2 ]'); -- [1,2]
```

### Custom indentation with `json_pretty()`

`json_pretty(X, indent)` accepts JSON text or JSONB and uses the supplied string for each indentation level. Omitting `indent` or passing SQL `NULL` uses four spaces per level. [Pretty-printing reference](https://www.sqlite.org/json1.html#the_json_pretty_function)

```sql
SELECT json_pretty(jsonb('{"a":1}'), '  ');
```

### JSONB update correctness

*Source batch: 3.50.1.*

SQLite 3.50.1 fixes a long-standing bug in `jsonb_set()` and related functions that surfaced with the 3.50.0 optimization for edits inside large JSONB objects.

## Traversing JSON and JSONB

### JSONB table-valued traversal

*Source batch: 3.51.0-update-2.*

Use `jsonb_each()` to walk immediate children and `jsonb_tree()` to walk recursively. The `value` column returns JSONB blobs for arrays and objects and the usual SQL values for scalars. [JSONB traversal reference](https://www.sqlite.org/json1.html#jbeach)

```sql
SELECT type, typeof(value)
FROM jsonb_each('[{"x":1},2]');
-- object | blob
-- integer | integer
```

### Paths when traversing a subtree

In `json_tree(X, P)`, the row at `P` has a SQL `NULL` parent, and `fullkey` still gives each row's path from the original document root. `path` gives the container path, or the value's own path when the walk starts on a primitive. [Traversal reference](https://www.sqlite.org/json1.html#jtree)

```sql
SELECT fullkey, parent
FROM json_tree('{"a":{"b":1}}', '$.a')
WHERE parent IS NULL; -- $.a | NULL
```
