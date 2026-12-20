# SQL Language and Schema

## Column definitions and schema changes

### Large hexadecimal column defaults
Version boundary: Changed in 3.46.0

Column `DEFAULT` clauses can use large hexadecimal integer literals.

```sql
CREATE TABLE flags (mask INTEGER DEFAULT 0x8000000000000000);
```

Source: <https://www.sqlite.org/changes.html>

### `ALTER TABLE` syntax errors
Version boundary: Changed in 3.46.1

`ALTER TABLE` syntax errors should always return `SQLITE_ERROR`. Some cases previously returned `SQLITE_INTERNAL`.

Source: <https://www.sqlite.org/changes.html>

### Generated columns in STRICT tables
Version boundary: Changed in 3.51.0

SQLite enforces `STRICT` typing on generated columns. The insert below fails because the generated value cannot be stored as an `INTEGER`.

```sql
CREATE TABLE t (raw TEXT, n INTEGER AS (raw) STORED) STRICT;
INSERT INTO t (raw) VALUES ('text');
```

Source: <https://www.sqlite.org/changes.html>

### Adding and removing constraints with `ALTER TABLE`
Version boundary: Changed in 3.53.0

Use `ALTER TABLE` to add or remove `NOT NULL` and `CHECK` constraints on an existing table.

Source: <https://www.sqlite.org/changes.html>

### Special column names in `ALTER TABLE`
Version boundary: Changed in 3.54.0

`ALTER TABLE` raises an error on attempts to add, drop, or rename columns with the special names `ROWID`, `_ROWID_`, or `OID`.

Source: <https://www.sqlite.org/releaselog/current.html>

### Renaming columns used in joins
Version boundary: Changed in 3.55.0

`ALTER TABLE RENAME COLUMN` updates a renamed column in the `USING` clause of a self-join. It raises an error if the column is used in a `USING` clause or `NATURAL JOIN` and the rename cannot be done correctly.

Source: <https://www.sqlite.org/changes.html>

### DDL during writes or statement preparation
Version boundary: Changed in 3.55.0

SQLite blocks DDL if another statement on the same connection is partway through writing to the table being modified. It also blocks DDL while the same connection is preparing a statement, including reentrant calls from a virtual table’s `xBestIndex` method.

Source: <https://www.sqlite.org/changes.html>

## Triggers, comments, and defensive mode

### Comments in stored schemas
Version boundary: Changed in 3.50.0

When `SQLITE_DBCONFIG_ENABLE_COMMENTS` is off, comments are blocked only in new SQL. SQLite still allows comments when reading SQL from a pre-existing `sqlite_schema` table.

Source: <https://www.sqlite.org/changes.html>

### Comments in `CREATE TRIGGER` statements
Version boundary: Changed in 3.50.3

The parser now ignores SQL comments throughout a `CREATE TRIGGER` statement. This fixes a regression introduced with `SQLITE_DBCONFIG_ENABLE_COMMENTS` in 3.49.0.

Source: <https://www.sqlite.org/changes.html>

### Access to `main` from TEMP triggers
Version boundary: Changed in 3.53.0

The body of a `TEMP` trigger may now query or modify tables in the `main` schema.

Source: <https://www.sqlite.org/changes.html>

### Trigger definitions that write to shadow tables
Version boundary: Changed in 3.39.4

With `SQLITE_DBCONFIG_DEFENSIVE` enabled, `CREATE TRIGGER` fails if any statement in the trigger body writes to a shadow table.

Source: <https://www.sqlite.org/changes.html>

### TEMP triggers and views under connection-level controls
Version boundary: Changed in 3.35.0

`SQLITE_DBCONFIG_ENABLE_TRIGGER` and `SQLITE_DBCONFIG_ENABLE_VIEW` control their respective objects in `main` and attached database schemas. TEMP triggers and views are always allowed.

Source: <https://www.sqlite.org/changes.html>

### Index creation on shadow tables in defensive mode
Version boundary: Changed in 3.55.0

Defensive mode blocks `CREATE INDEX` on shadow tables.

Source: <https://www.sqlite.org/changes.html>

## Indexes, statistics, and introspection

### Analysis of tables with missing statistics
Version boundary: Changed in 3.46.0

`PRAGMA optimize` automatically reanalyzes tables that have no `sqlite_stat1` entries.

Source: <https://www.sqlite.org/changes.html>

### Average row size in `sqlite_stat1`
Version boundary: Added in 3.8.1

An `sz=NNN` token at the end of `sqlite_stat1.stat` specifies the average row length in bytes for the corresponding table or index.

Source: <https://www.sqlite.org/changes.html>

### Rebuilding expression indexes
Version boundary: Added in 3.53.0

Run `REINDEX EXPRESSIONS;` to rebuild expression indexes and repair stale ones.

Source: <https://www.sqlite.org/changes.html>

### Self-healing expression indexes
Version boundary: Added in 3.53.0

SQLite can repair stale expression indexes automatically through its self-healing index feature.

Source: <https://www.sqlite.org/changes.html>

### Introspection PRAGMAs enabled by default
Version boundary: Changed in 3.30.0

`PRAGMA function_list`, `PRAGMA module_list`, and `PRAGMA pragma_list` are enabled by default in all builds. Compile with `-DSQLITE_OMIT_INTROSPECTION_PRAGMAS` to disable them.

Source: <https://www.sqlite.org/changes.html>

## Query plans and optimizer fixes

### Covering indexes in query plan output
Version boundary: Changed in 3.48.0

`EXPLAIN QUERY PLAN` reports covering indexes differently starting in 3.48.0.

Source: <https://www.sqlite.org/releaselog/3_48_0.html>

### Incorrect results for certain `IN` queries
Version boundary: Changed in 3.47.1

Certain uncommon `IN` queries could return incorrect results because of query optimizations introduced in 3.47.0. This release corrects those results.

Source: <https://sqlite.org/releaselog/3_47_1.html>

### DISTINCT queries and the count-of-view optimization
Version boundary: Changed in 3.49.2

SQLite corrects results for `DISTINCT` queries affected by the count-of-view optimization.

Source: <https://www.sqlite.org/changes.html>

### IN with a UNIQUE constraint containing the primary key
Version boundary: Changed in 3.49.2

SQLite fixes a possible incorrect result when an `IN` operator uses a table's `UNIQUE` constraint that includes its `PRIMARY KEY` column.

Source: <https://www.sqlite.org/changes.html>

### Memory error in the `NOT NULL` optimization
Version boundary: Changed in 3.49.2

SQLite fixes a bug in the `NOT NULL` optimization introduced in 3.40.0 that could cause a memory error if abused.

Source: <https://sqlite.org/releaselog/3_49_2.html>

### Transitive `IS` constraints in `RIGHT JOIN` queries
Version boundary: Changed in 3.50.2

SQLite corrects its handling of transitive `IS` constraints in `RIGHT JOIN` queries.

Source: <https://sqlite.org/releaselog/3_50_2.html>

### Incorrect results from an `AND` optimization
Version boundary: Changed in 3.50.3

SQLite fixes incorrect query results caused by over-optimizing an `AND` expression.

Source: <https://sqlite.org/releaselog/3_50_3.html>

### Scalar subquery evaluation
Version boundary: Changed in 3.51.0

SQLite can skip evaluating a scalar subquery if its result does not change the value of the enclosing expression.

Source: <https://sqlite.org/releaselog/3_51_0.html>

### Nested `EXISTS` query results
Version boundary: Changed in 3.51.1

SQLite fixes incorrect results in nested `EXISTS` queries caused by the 3.51.0 optimization that detects joins with an empty input table early.

Source: <https://sqlite.org/releaselog/3_51_1.html>

### `EXISTS`-to-`JOIN` optimization
Version boundary: Changed in 3.51.2

SQLite fixes multiple issues in the `EXISTS`-to-`JOIN` optimization introduced in 3.51.0 as part of early detection of joins with an empty input table.

Source: <https://sqlite.org/releaselog/3_51_2.html>

## SQL syntax, expression evaluation, and aggregates

### SQL parser stack overflow
Version boundary: Changed in 3.46.0

When the SQL parser stack fills up, SQLite can allocate more stack space so that statement preparation can continue past the old `parser stack overflow` failure point.

Source: <https://www.sqlite.org/changes.html>

### Multirow `VALUES` and the compound SELECT limit
Version boundary: Changed in 3.46.1

The number of rows in a `VALUES` clause is exempt from `SQLITE_LIMIT_COMPOUND_SELECT`, including when double-quoted string literals make some elements look like variables to SQLite.

Source: <https://www.sqlite.org/changes.html>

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

### Function evaluation in `GROUP BY` queries
Version boundary: Changed in 3.47.0

In a query such as `SELECT func(a) FROM tab GROUP BY 1`, SQLite invokes `func()` only once per row.

Source: <https://www.sqlite.org/releaselog/3_47_0.html>

### Limit on aggregate terms
Version boundary: Changed in 3.50.2

SQLite reports an error early if a query contains more aggregate terms than the maximum number of columns.

Source: <https://www.sqlite.org/changes.html>

### Extra parentheses around an IN subquery
Version boundary: Changed in 3.41.0

Extra parentheses around a subquery on the right of `IN` preserve its full result set. `SELECT 2 IN ((SELECT 1 UNION ALL SELECT 2));` returns `1`. Earlier versions treated the parenthesized subquery as a scalar expression with an implied `LIMIT 1`.

Source: <https://www.sqlite.org/changes.html>

### Table-valued functions on the right of `IN`
Version boundary: Added in 3.14

A table-valued function with one output column can appear directly on the right of `IN`. For example, with table-valued PRAGMAs available, `SELECT 'THREADSAFE=1' IN pragma_compile_options();` tests for that build option.

Source: <https://www.sqlite.org/changes.html>

### Oracle8 outer joins
Version boundary: Removed in 2.8.7

SQLite 2.8.7 removed support for Oracle8 outer join syntax.

Source: <https://www.sqlite.org/changes.html>

### NULLs and escaped newlines in `COPY` input
Version boundary: Changed in 2.3.0

`COPY` imports a field containing `\N` as SQL NULL. A backslash can escape a newline in the input.

Source: <https://www.sqlite.org/changes.html>

## Constraints and conflict policies

### Deferring foreign-key `RESTRICT` actions
Version boundary: Changed in 3.12.0

`PRAGMA defer_foreign_keys = ON;` also disables immediate foreign-key `RESTRICT` actions.

Source: <https://www.sqlite.org/changes.html>

### Transaction-level conflict policy
Version boundary: Changed in 2.8.1

In SQLite 2.8.1, an `ON CONFLICT` policy on `BEGIN` takes precedence over a policy on a constraint. This transaction ignores the duplicate even though the constraint specifies `ABORT`.

```sql
CREATE TABLE t(x INTEGER UNIQUE ON CONFLICT ABORT);
BEGIN ON CONFLICT IGNORE;
INSERT INTO t VALUES (1);
INSERT INTO t VALUES (1);
COMMIT;
```

Source: <https://www.sqlite.org/changes.html>
