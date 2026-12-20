# JSON and JSONB

## JSON5, object labels, and values

### Literal control characters in JSON5 strings
Version boundary: Changed in 3.46.0

Quoted JSON5 strings can contain literal ASCII control characters. The argument below contains an actual tab between the quotation marks.

```sql
SELECT json('"' || char(9) || '"');
```

Source: <https://www.sqlite.org/changes.html>

### Numeric-looking JSON object keys
Version boundary: Changed in 3.46.0

The `->` and `->>` operators treat a right-hand text operand that looks like an integer as text. The quoted key below selects the object field `"1"`.

```sql
SELECT '{"1":"one"}' ->> '1';
```

Source: <https://www.sqlite.org/changes.html>

### Digits after a JSON5 null escape
Version boundary: Changed in 3.50.0

SQLite now enforces the JSON5 rule that the `\0` escape must not be followed by a digit, so `"\01"` is rejected as JSON5.

Source: <https://www.sqlite.org/changes.html>

### NULL labels in `json_group_object()`
Version boundary: Changed in 3.50.0

`json_group_object(label, value)` omits entries whose label is SQL `NULL`. For example, `SELECT json_group_object(NULL, 1);` returns `{}`.

Source: <https://www.sqlite.org/changes.html>

### Unquoted JSON5 object keys
Version boundary: unversioned, documented as of 2026-12-20

SQLite allows any non-whitespace Unicode character above U+007F in an unquoted JSON5 object key. For example, `SELECT json('{☃:1}');` returns `{"☃":1}`.

Source: sqlite-json-functions.md

### Unicode escapes in JSON value arguments
Version boundary: unversioned, documented as of 2026-12-20

Within a JSON value argument interpreted as a JSON string, SQLite treats Unicode escape sequences as plain text and leaves them untranslated. For example, `SELECT json_object('k', json('"\u0061"'));` returns `{"k":"\u0061"}`.

Source: sqlite-json-functions.md

### Duplicate labels in `json()`
Version boundary: unversioned, documented as of 2026-12-20

Whether `json(X)` preserves duplicate object labels is undefined. It currently preserves them, but a future version may silently remove them.

Source: sqlite-json-functions.md

### Large JSON integers and JSON5 labels
Version boundary: Changed in 3.55.0

The JSON SQL functions accept integer literals outside the signed 64-bit range and treat them as the nearest floating-point value. JSON5 also accepts keywords as unquoted object labels, as in `SELECT json('{Infinity:1}');`.

Source: <https://www.sqlite.org/changes.html>

## Validation and error positions

### Validation of a JSONB input to `jsonb()`
Version boundary: Added in 3.45.0

When a BLOB appears to be JSONB, `jsonb(X)` examines only the outermost element and returns a copy. Use `json_valid(X, 8)` to check the full JSONB structure.

Source: sqlite-json-functions.md

### Error positions in JSONB
Version boundary: Added in 3.45.0

For a well-formed JSONB BLOB, `json_error_position(X)` returns `0`. A positive result gives the approximate 1-based position of the first detected error in the BLOB.

Source: sqlite-json-functions.md

### NULL inputs and out-of-range flags in `json_valid()`
Version boundary: unversioned, documented as of 2026-12-20

`json_valid(X, Y)` returns SQL `NULL` if either argument is SQL `NULL`. The current implementation raises an error for flag values below `1` or above `15`.

Source: sqlite-json-functions.md

## Editing, formatting, and walking JSON

### Insertion into JSON arrays
Version boundary: Added in 3.53.0

SQLite adds `json_array_insert()` for array insertion and the corresponding `jsonb_array_insert()` for JSONB results.

Source: <https://www.sqlite.org/changes.html>

### Custom indentation with `json_pretty()`
Version boundary: Added in 3.46.0

`json_pretty(X, indent)` uses the supplied string at each indentation level. Omitting `indent` or passing SQL `NULL` uses four spaces per level.

```sql
SELECT json_pretty('{"a":1}', '  ');
```

Source: sqlite-json-functions.md

### Removing the root with `json_remove()`
Version boundary: unversioned, documented as of 2026-12-20

Removing path `$` returns SQL `NULL`. Calling `json_remove()` with the JSON argument alone removes excess whitespace.

```sql
SELECT json_remove('[1,2]', '$') IS NULL, json_remove('[ 1, 2 ]'); -- 1, [1,2]
```

Source: sqlite-json-functions.md

### JSON string formatting
Version boundary: Added in 3.54.0

SQLite's built-in `printf()` and SQL `format()` support `%J` and `%j` conversions for rendering JSON strings. For example, `SELECT format('%J', 'a"b'), format('%j', 'a"b');` applies both conversions.

Source: <https://www.sqlite.org/releaselog/current.html>

### Paths in a subtree walk
Version boundary: unversioned, documented as of 2026-12-20

In `json_tree(X, P)`, the row selected by `P` has a SQL `NULL` parent. Its `fullkey` and the `fullkey` of each descendant still give paths from the original document root.

```sql
SELECT fullkey, parent IS NULL AS is_root
FROM json_tree('{"a":[1]}', '$.a');
```

Source: sqlite-json-functions.md
