# Core Scalar Functions

## Conditional evaluation and comparisons

### Additional forms of `iif()`

SQLite 3.48.0 adds two-argument `iif(test, value)` and the `if()` alias. From 3.49.0, either spelling takes multiple test/value pairs and an optional final fallback, with short-circuit evaluation and a `NULL` result if no test succeeds and no fallback is supplied. [Function reference](https://www.sqlite.org/lang_corefunc.html#iif)

```sql
SELECT iif(0, 'yes');                           -- NULL
SELECT if(0, 'first', 1, 'second', 'fallback'); -- second
```

### Collation in scalar comparisons

Multi-argument `min()` and `max()`, and `nullif()`, use the first argument with a collating sequence for all text comparisons. They default to `BINARY` when no argument supplies a collation. [Function reference](https://www.sqlite.org/lang_corefunc.html#nullif)

```sql
SELECT nullif('A' COLLATE BINARY, 'a' COLLATE NOCASE); -- A
SELECT nullif('A', 'a' COLLATE NOCASE);                -- NULL
```

### Text arguments to `min()` and `max()` in SQLite 2

From SQLite 2.8.13, `min()` and `max()` distinguish `TEXT` and `NUMERIC` inputs. Earlier SQLite 2 builds treated all inputs to those functions as numeric.

## Formatting and serializing text

### SQL literals with `unistr_quote()`

*Source batch: 3.50.0-update-2.*

Use `unistr_quote()` to serialize a value for inclusion in generated SQL. For text with control characters such as U+0001, it emits a `unistr()` expression that reconstructs the original text from escapes. [SQL function reference](https://www.sqlite.org/lang_corefunc.html#unistr_quote)

```sql
SELECT unistr_quote('a' || char(1)); -- unistr('a\u0001')
```

### Unicode escapes in `unistr()`

`unistr()` decodes `\XXXX` and `\uXXXX` with four hex digits, `\+XXXXXX` with six, and `\UXXXXXXXX` with eight. Use `\\` for a literal backslash. [Function reference](https://www.sqlite.org/lang_corefunc.html#unistr)

```sql
SELECT unistr('\0041\u00E9\+01F600'); -- Aé😀
```

### Control character escapes in SQLite format strings

*Source batch: 3.50.0.*

Use `%#q` or `%#Q` with SQLite's `format()` or `sqlite3_mprintf()` to escape control characters in a form that `unistr()` can decode. [Format string reference](https://www.sqlite.org/printf.html#percentq)

```sql
SELECT format('%#Q', 'a' || char(1) || 'b');
```

### JSON string formatting

*Source batch: 2026-10-sqlite-release-notes.*

SQLite's built-in printf and SQL `format()` support `%J` and `%j` for JSON string escaping. [Format conversions](https://www.sqlite.org/printf.html#pj)

```sql
SELECT format('%J', 'He said "hello"'), format('%j', 'He said "hello"');
```

### Missing arguments and special conversions in `format()`

Missing arguments are treated as `NULL`, which formats as zero in numeric conversions and as an empty string with `%s`. In SQL, `%n` consumes no argument, `%p` behaves like `%X`, and `%z` behaves like `%s`. [Function reference](https://www.sqlite.org/lang_corefunc.html#format)

```sql
SELECT format('%n%p|%d|%s', 255); -- FF|0|
```

### Negative values that format as zero

*Source batch: 3.51.0.*

SQLite's `printf()` and SQL `format()` omit the minus sign on a floating-point value when all displayed digits are zero, the `#` flag is present, and the `+` flag is absent. [Formatting reference](https://www.sqlite.org/printf.html)

```sql
SELECT format('%#.2f', -0.001); -- 0.00
```

### Floating-point text precision

*Source batch: 3.53.0.*

Floating-point to text conversion now rounds to 17 significant digits by default. Use `SQLITE_DBCONFIG_FP_DIGITS` with `sqlite3_db_config()` to select a different precision, such as the previous 15 digits. [Connection configuration reference](https://www.sqlite.org/c3ref/c_dbconfig_defensive.html#sqlitedbconfigfpdigits)

## String lengths, binary conversion, and soundex

### Text length and database encoding

`octet_length(text)` counts bytes in the database encoding, so the same text can have different lengths in UTF-8 and UTF-16 databases. `length(text)` counts code points up to the first U+0000, while both functions count bytes for BLOBs. [Function reference](https://www.sqlite.org/lang_corefunc.html#octet_length)

### Separators in `unhex()`

Pass allowed separator characters as the second argument to `unhex()`. Only listed non-hex characters are ignored, and splitting the two digits of any byte returns `NULL`. [Function reference](https://www.sqlite.org/lang_corefunc.html#unhex)

```sql
SELECT unhex('CA:FE', ':'); -- X'CAFE'
SELECT unhex('C:AFE', ':'); -- NULL
```

### Optional `soundex()` support

Build SQLite with `SQLITE_SOUNDEX` to enable `soundex()`. It returns `'?000'` for `NULL` and for input containing no ASCII letters. [Function reference](https://www.sqlite.org/lang_corefunc.html#soundex)

## Numeric conversion and rounding

### Negative precision in `round()`

`round(x, n)` treats a negative precision as zero and returns a floating-point value. [Function reference](https://www.sqlite.org/lang_corefunc.html#round)

```sql
SELECT round(125.4, -1); -- 125.0
```

### Input conversion in `sign()`

`sign()` returns `NULL` for BLOBs and for text that cannot be converted losslessly to a number. [Function reference](https://www.sqlite.org/lang_corefunc.html#sign)

### Text-to-float conversion on x64 and i386

*Source batch: 3.47.0.*

SQLite 3.47.2 fixes a 3.47.0 regression on x64 and i386 that could misconvert numeric text between `1.8446744073709550592eNNN` and `1.8446744073709551609eNNN` for any exponent `NNN`.

## Concatenation and empty inputs

### Empty arguments in `concat_ws()`

*Source batch: 3.50.0.*

SQLite 3.50.2 retains empty strings in `concat_ws()` output, including the separators around them. [SQL function reference](https://www.sqlite.org/lang_corefunc.html#concat_ws)

```sql
SELECT concat_ws('|', 'a', '', 'b'); -- a||b
```

### Large separators in `concat_ws()`

*Source batch: 3.49.0.*

SQLite 3.49.1 fixes a memory error that could occur when the separator passed to `concat_ws()` exceeds two megabytes.

### Empty input strings in aggregate `group_concat()`

*Source batch: 3.47.0.*

An aggregate call to `group_concat()` returns an empty string when its sole input value is an empty string.
```sql
SELECT group_concat('') = ''; -- 1
```

### Empty strings in windowed `group_concat()`

*Source batch: 3.46.0.*

In 3.46.1, a window frame containing a single empty string produces an empty string.
```sql
SELECT group_concat(value) OVER () = '' FROM (SELECT '' AS value); -- 1
```

## Date and time modifiers

### Repeated time zone conversion

*Source batch: 3.46.0.*

The `utc` and `localtime` date modifiers leave the value unchanged when SQLite already knows the value is in the requested time zone.

### Backward weekday shifts and period ends

*Source batch: 2026-10-sqlite-release-notes.*

Use `weekday -N` to shift backward to weekday `N` and `end of month` to select the month's last day. [Weekday modifier](https://www.sqlite.org/lang_datefunc.html#wdmod) and [end-of modifier](https://www.sqlite.org/lang_datefunc.html#eomod)

```sql
SELECT date('2026-10-16', 'weekday -1');
SELECT date('2026-10-16', 'end of month');
```

## Physical record offsets

### Physical record offsets

Build SQLite with `SQLITE_ENABLE_OFFSET_SQL_FUNC` to use `sqlite_offset(column)`, which returns the byte offset of the record supplying an ordinary table column. The offset can point to an index record if the query reads the column from an index. [Function reference](https://www.sqlite.org/lang_corefunc.html#sqlite_offset)
