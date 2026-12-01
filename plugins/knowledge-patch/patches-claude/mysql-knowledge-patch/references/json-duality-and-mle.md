# JSON Duality Views and MLE

## Document views, keys, and metadata

### JSON duality views

Attribution: `9.4-9.6`.

9.4 exposes relational rows as documents through `CREATE JSON DUALITY VIEW`, `ALTER JSON DUALITY VIEW`, `SHOW CREATE VIEW`, and `DROP VIEW`. A read such as `SELECT data FROM jdv1;` includes a 128-bit hash at `_metadata.etag`, and Enterprise Edition supports `INSERT`, `UPDATE`, and `DELETE` on the view.

### JSON duality view writes in Community Edition

Attribution: `9.7.0`.

Community Edition now supports `INSERT`, `UPDATE`, and `DELETE` on JSON duality views.

### Auto-increment keys in JSON duality views

Attribution: `9.7.0`.

Inserts through a JSON duality view can use a base table's `AUTO_INCREMENT` column to generate primary key values.

### JSON duality view metadata

Attribution: `9.4-9.6`.

Inspect definitions and their base tables, columns, and parent-child links in `information_schema.JSON_DUALITY_VIEWS`, `JSON_DUALITY_VIEW_TABLES`, `JSON_DUALITY_VIEW_COLUMNS`, and `JSON_DUALITY_VIEW_LINKS`.

## Document write controls and ordering

### JSON duality view write restrictions

Attribution: `9.4-9.6`.

9.5 rejects deletion of a singleton child under a nested child. In 9.6, combine `INSERT`, `UPDATE`, and `DELETE` with their `NO INSERT`, `NO UPDATE`, and `NO DELETE` forms in a view definition to allow or deny each operation per base table.

### JSON duality view delete order

Attribution: `9.7.2`.

An update to a JSON duality view runs deletes in reverse binding order before inserts and updates. This avoids foreign-key violations when removing rows from a nested child base table.

### JSON duality view ETAG and field annotations

Attribution: `2026-10-mysql-release-notes`.

Columns inherit table annotations unless overridden, with `CHECK` the table default and effective `CHECK` fields both required by DML and included in the ETAG. Control field writes with column-level `UPDATE` and `NO UPDATE` (`UPDATE` is rejected for primary keys), inspect `ALLOW_CHECK` and `ALLOW_UPDATE` in `information_schema.JSON_DUALITY_VIEW_COLUMNS`, and upgrade replicas before replicating DDL with the new annotations, which `mysqldump` wraps in `/*!261000 ... */` comments.

```sql
JSON_DUALITY_OBJECT(
  WITH (UPDATE, CHECK)
  "status": status WITH (NO UPDATE, NO CHECK)
)
```

## JavaScript types, runtime, and memory

### MLE SQL type support

Attribution: `9.2-9.3`.

JavaScript stored routines accept `ENUM` and `SET` arguments in 9.2 and support `DECIMAL` and `NUMERIC` for inputs, outputs, prepared-statement binds, and return values in 9.3. SQL decimals arrive as JavaScript strings by default for precision, and setting `decimalType` to `mysql.DecimalType.NUMBER` converts them to numbers.

### MLE types and language versions

Attribution: `9.4-9.6`.

9.4 adds `BIT` support to JavaScript stored routines and moves the language runtime to ECMAScript 2024. 9.5 moves it to ECMAScript 2025.

### MLE memory sizing

Attribution: `9.4-9.6`.

In 9.5, on-premises `mle.memory_max` defaults to 5% of physical memory, bounded to 0.4–32 GB.

## Routine calls, transactions, and session state

### MLE routine and transaction APIs

Attribution: `9.2-9.3`.

In 9.2, a JavaScript `Schema` object's `getFunction()` and `getProcedure()` return callables, with `mysql.arg()` placeholders for `OUT` and `INOUT` arguments. The transaction API supports transaction start, commit, rollback, autocommit, and savepoints, and SQL user variables can be read or set as properties such as `session.myvar`.

### MLE locale lifetime

Attribution: `9.2-9.3`.

In 9.3, JavaScript `Intl` derives its default locale from `lc_time_names`, such as `ja-JP` for `ja_JP`, and each stored program retains its first-call locale until the session is reset. Pass an explicit locale to `Intl` or `toLocaleString()` to override it.

### Selective MLE output reset

Attribution: `9.2-9.3`.

In 9.3, `SELECT mle_session_reset('stdout');` clears standard output, `'stderr'` clears standard error, and `'output'` clears both. Calling with no argument clears both streams, resets the session time zone, and clears the stack trace.

## Stored libraries and imports

### Stored JavaScript libraries

Attribution: `9.2-9.3`.

In 9.2, `CREATE LIBRARY` and `DROP LIBRARY` manage reusable modules, and JavaScript routines declare dependencies and aliases with `USING` to call exports as `library_name.function_name()`. Inspect definitions with `SHOW CREATE LIBRARY lib_report;` and dependencies via `information_schema.ROUTINE_LIBRARIES`.

### Dynamic JavaScript library imports

Attribution: `9.2-9.3`.

In 9.3, a JavaScript routine can load a library at runtime with `await import('/db1/lib_report')`.

### JavaScript library alteration and metadata

Attribution: `9.2-9.3`.

In 9.3, `ALTER FUNCTION` and `ALTER PROCEDURE` accept `USING` to change or remove their library dependencies. `CREATE LIBRARY` and `ALTER LIBRARY` support comments, visible in `information_schema.LIBRARIES.LIBRARY_COMMENT` and commands such as `SHOW LIBRARY STATUS LIKE 'lib%';`.

### Stored WebAssembly libraries

Attribution: `9.4-9.6`.

In 9.4, create a `LANGUAGE WASM` library from compiled bytes encoded as base64 or hexadecimal and load it with `USING` in a JavaScript routine. Keep base64 on a single line, use `SHOW CREATE LIBRARY` to retrieve the stored code, and keep SQL session and WASI calls outside the module.

```sql
CREATE LIBRARY wasm_arithmetic LANGUAGE WASM
AS $$AGFzbQEAAAABBwFgAn9/AX8DAgEABwcBA2FkZAAACgkBBwAgACABags=$$;

CREATE PROCEDURE show_wasm_sum() LANGUAGE JAVASCRIPT USING (wasm_arithmetic)
AS $$ console.log(wasm_arithmetic.add(2, 3)) $$;

CALL show_wasm_sum();
SELECT mle_session_state('stdout');
```
