# Core Scalar Functions

## Formatting numbers and strings

### Missing arguments and special conversions in SQL `format()`
Version boundary: unversioned, documented as of 2026-12-20

In SQL `format()`, `%n` is ignored and consumes no argument, `%p` is an alias for `%X`, and `%z` is equivalent to `%s`. A missing or NULL format string yields NULL, and missing value arguments render as `0` or `0.0` in numeric conversions and as an empty string in `%s`. For example, `SELECT format('%n%d/%s', 7);` returns `'7/'`.

Source: sqlite-core-functions.md

### Control-character escaping in SQLite format strings
Version boundary: Changed in 3.50.0

Use `%#Q` or `%#q` with SQLite's SQL `format()` function or C `sqlite3_mprintf()` API to convert control characters to backslash escapes suitable for `unistr()`. For example, `SELECT format('%#Q', char(27));` quotes and escapes the ESC character.

Source: <https://www.sqlite.org/changes.html>

### Minus signs on floating-point values displayed as zero
Version boundary: Changed in 3.51.0

SQLite's built-in `printf()` and SQL `format()` omit the minus sign when the `#` flag is present, the `+` flag is absent, and every displayed digit of the negative floating-point value is zero. For example, `SELECT format('%#.2f', -0.001);` returns `0.00`.

Source: <https://www.sqlite.org/changes.html>

### `printf()` field width with the `#` flag
Version boundary: Changed in 3.55.0

The built-in `printf()` counts the `0` or `0x` prefix toward the field width for these `#` conversions. For example, `SELECT printf('[%#6x]', 42);` returns `[  0x2a]`.

Source: <https://www.sqlite.org/changes.html>

### Default floating-point text precision
Version boundary: Changed in 3.53.0

The default when converting floating-point values to text rises from 15 to 17 significant digits. Use `SQLITE_DBCONFIG_FP_DIGITS` with `sqlite3_db_config()` to change the precision.

Source: <https://www.sqlite.org/changes.html>

### Floating-point precision option
Version boundary: Changed in 3.55.0

`SQLITE_DBCONFIG_FP_DIGITS` is now a no-op. Passing it to `sqlite3_db_config()` no longer changes conversion precision.

Source: <https://www.sqlite.org/changes.html>

### Unicode escapes with `unistr()`
Version boundary: Added in 3.50.0

`unistr(X)` decodes `\XXXX`, `\uXXXX`, `\+XXXXXX`, and `\UXXXXXXXX`, with one hex digit per `X`. Write `\\` for a literal backslash. For example, `SELECT unistr('\+01F600');` returns `😀`.

Source: sqlite-core-functions.md

### Quoting control characters with `unistr_quote()`
Version boundary: unversioned, documented as of 2026-12-20

`unistr_quote(X)` usually produces the same SQL literal as `quote(X)`. If the text contains a character from U+0001 through U+001F, it uses JSON-style escapes for those control characters and any backslashes and wraps the result in `unistr(...)`. For example, `SELECT unistr_quote(char(27));` produces an SQL expression for the escape character.

Source: sqlite-core-functions.md

## Concatenating values

### Empty strings in windowed `group_concat()`
Version boundary: Changed in 3.46.1

A window frame whose only input is `''` now yields an empty string from `group_concat()`.

Source: <https://www.sqlite.org/changes.html>

### A single empty string in aggregate `group_concat()`
Version boundary: Changed in 3.47.0

An ordinary `group_concat()` aggregate with a single input of `''` returns `''`.

```sql
SELECT group_concat('');
```

Source: <https://www.sqlite.org/changes.html>

### Large separators in `concat_ws()`
Version boundary: Changed in 3.49.1

SQLite fixes a memory error in `concat_ws()` that could occur when the separator string exceeds two megabytes.

Source: <https://www.sqlite.org/changes.html>

### Empty strings in `concat_ws()`
Version boundary: Changed in 3.50.2

`concat_ws()` includes empty strings in the concatenation. For example, `SELECT concat_ws(',', 'a', '', 'b');` returns `a,,b`.

Source: <https://www.sqlite.org/changes.html>

## Dates and time zones

### Repeated time zone conversion
Version boundary: Changed in 3.46.0

The `utc` and `localtime` date and time modifiers leave the value unchanged if SQLite knows it is already in UTC or local time, respectively.

Source: <https://www.sqlite.org/changes.html>

### Backward weekday shifts and period ends
Version boundary: Added in 3.54.0

Use `weekday -N` to shift backward to a weekday and `end of` to move to a period end. For example, `SELECT date('2026-10-16', 'weekday -1'), date('2026-10-16', 'end of month');` selects a Monday and a month end.

Source: <https://www.sqlite.org/releaselog/current.html>

### End-of-month dates in December 9999
Version boundary: Changed in 3.55.0

`SELECT date('9999-12-01', 'end of month');` now returns `9999-12-31` instead of `NULL`.

Source: <https://sqlite.org/news.html>

## Numeric conversion and rounding

### Text-to-floating-point conversion on x64 and i386
Version boundary: Changed in 3.47.2

On x64 and i386, 3.47.0 introduced a conversion error for some numeric text values whose first 16 significant digits are `1844674407370955`. SQLite corrected the conversion in 3.47.2.

Source: <https://www.sqlite.org/changes.html>

### Negative precision in `round()`
Version boundary: unversioned, documented as of 2026-12-20

`round(X,Y)` treats negative precision as zero and returns a floating-point result. For example, `SELECT round(125.4, -1);` returns `125.0`.

Source: sqlite-core-functions.md

### Input conversion in `sign()`
Version boundary: unversioned, documented as of 2026-12-20

`sign()` returns NULL for BLOBs, NULL, and text that cannot be losslessly converted to a number. For example, `SELECT sign('-12'), sign('12x');` returns `-1` and NULL.

Source: sqlite-core-functions.md

## Collations, BLOBs, and text functions

### Collation selection in `nullif()`
Version boundary: unversioned, documented as of 2026-12-20

`nullif(X,Y)` uses the collation of the first argument that defines one, scanning from left to right and defaulting to BINARY. For example, `SELECT nullif('A', 'a' COLLATE NOCASE);` returns NULL.

Source: sqlite-core-functions.md

### Minimum size of `randomblob()`
Version boundary: unversioned, documented as of 2026-12-20

`randomblob(N)` returns a one-byte BLOB when `N` is less than 1. For example, `SELECT length(randomblob(0));` returns `1`.

Source: sqlite-core-functions.md

### `soundex()` availability and fallback code
Version boundary: unversioned, documented as of 2026-12-20

`soundex()` is available only in SQLite builds compiled with `SQLITE_SOUNDEX`. It returns `'?000'` for NULL input or input with no ASCII letters.

Source: sqlite-core-functions.md

### Table and index offsets from `sqlite_offset()`
Version boundary: unversioned, documented as of 2026-12-20

With the `SQLITE_ENABLE_OFFSET_SQL_FUNC` compile-time option, `sqlite_offset(X)` returns the byte offset of the record used to read an ordinary table column, which may be a table or index record depending on the query. Other arguments return NULL.

Source: sqlite-core-functions.md

### Separator handling in `unhex()`
Version boundary: unversioned, documented as of 2026-12-20

The optional second argument to `unhex()` lists non-hex characters the function can ignore, and the two digits of each byte must be adjacent. An unlisted non-hex character, an incomplete or split pair, or a NULL argument yields NULL. For example, `SELECT hex(unhex('aB:cD', ':')), unhex('a:B', ':');` returns `'ABCD'` and NULL.

Source: sqlite-core-functions.md
