# SQL Language and Schema

## Schema changes, constraints, and triggers

### Special column names in `ALTER TABLE` (batch `2026-10-sqlite-release-notes`)

SQLite 3.54.0 rejects attempts to add, drop, or rename columns with the special names `ROWID`, `_ROWID_`, or `OID`. [ALTER TABLE reference](https://www.sqlite.org/lang_altertable.html)

### Constraints in `ALTER TABLE` (batch `3.53.0`)

`ALTER TABLE` can add and remove `NOT NULL` and `CHECK` constraints on existing tables. [ALTER TABLE reference](https://www.sqlite.org/lang_altertable.html)

```sql
CREATE TABLE readings (value REAL);
ALTER TABLE readings ALTER COLUMN value SET NOT NULL;
ALTER TABLE readings ALTER COLUMN value DROP NOT NULL;
```

### Generated columns in STRICT tables (batch `3.51.0`)

`STRICT` tables enforce the declared types of generated columns, so a write can fail when a generated expression produces an incompatible value.

```sql
CREATE TABLE readings(raw TEXT, value INTEGER AS (raw) STORED) STRICT;
INSERT INTO readings(raw) VALUES ('invalid'); -- datatype constraint error
```

### Column affinity before `CHECK` evaluation

From 3.32.0, `INSERT` and `UPDATE` always apply column affinity before evaluating `CHECK` constraints. In the example, the check sees an integer even though the input is a quoted string. [Column affinity](https://www.sqlite.org/datatype3.html#affinity) · [CHECK constraints](https://www.sqlite.org/lang_createtable.html#ckconst)

```sql
CREATE TABLE t(x INTEGER CHECK (typeof(x) = 'integer'));
INSERT INTO t VALUES ('42');
```

### Large hexadecimal column defaults (batch `3.46.0`)

Large hexadecimal integer literals can now appear in a column's `DEFAULT` clause.
```sql
CREATE TABLE flags (bits INTEGER DEFAULT 0x8000000000000000);
```

### `ALTER TABLE` syntax errors (batch `3.46.0`)

In 3.46.1, malformed `ALTER TABLE` statements consistently return `SQLITE_ERROR`. Some syntax errors previously returned `SQLITE_INTERNAL`.

### Access to `main` from TEMP triggers (batch `3.53.0`)

A TEMP trigger body can query or modify tables in the `main` schema. [TEMP trigger reference](https://www.sqlite.org/lang_createtrigger.html#temptrig)

## Parsing, expressions, and attached filenames

### SQL parser stack growth (batch `3.46.0`)

When a statement outgrows the initial parser stack, SQLite allocates more stack space on the heap. This lets deeply nested generated SQL parse in cases that previously raised a parser stack overflow.

### Multirow `VALUES` and the compound SELECT limit (batch `3.46.0`)

In 3.46.1, the row count in `VALUES` is independent of `SQLITE_LIMIT_COMPOUND_SELECT`, including when the rows contain double-quoted string literals.

### Aggregate terms beyond the column limit (batch `3.50.0`)

SQLite 3.50.2 reports an error when the number of aggregate terms in a query exceeds the maximum number of columns.

### `rowid` access through views and subqueries

From 3.36.0, referencing the implicit `rowid` of a view or subquery raises an error. Select the underlying table's rowid into a named result column when it is needed, or build with `-DSQLITE_ALLOW_ROWID_IN_VIEW` for legacy behavior. [Rowid reference](https://www.sqlite.org/lang_createtable.html#rowid)

### Extra parentheses around `IN` subqueries

From 3.41.0, SQLite ignores extra parentheses around an `IN` subquery. The example now finds `2` in the full result set. Older versions treated the parenthesized subquery as a scalar with an implied `LIMIT 1`. [Expression reference](https://www.sqlite.org/lang_expr.html)

```sql
SELECT 2 IN ((SELECT 1 UNION ALL SELECT 2)); -- 1
```

### Expressions for attached database filenames

From 3.8.3, the filename in `ATTACH` can come from an expression, including a function call or a scalar subquery. [ATTACH reference](https://www.sqlite.org/lang_attach.html)

```sql
ATTACH DATABASE (SELECT ':memory:') AS scratch;
```

## Query plans, statistics, and expression indexes

### Analysis of tables with missing statistics (batch `3.46.0`)

`PRAGMA optimize` automatically analyzes tables that lack `sqlite_stat1` entries.

### Average row size in `sqlite_stat1`

From 3.8.1, a `sqlite_stat1.stat` entry can end in `sz=NNN` to tell the planner the average length in bytes of a table or index row. For example, `1000 20 sz=64` adds a 64-byte row estimate to two existing index statistics. [Statistics format](https://www.sqlite.org/fileformat2.html#stat1tab)

### Automatic indexes on `WITHOUT ROWID` tables (batch `3.49.0-update-2`)

The query planner can now build automatic indexes at query time for `WITHOUT ROWID` tables.

### Query plans with equal estimated cost (batch `3.49.0-update-2`)

When candidate query plans have the same estimated cost, the planner chooses the one with fewer bytes per row.

### Covering indexes in query plans (batch `3.48.0-update-2`)

SQLite 3.48.0 changes how `EXPLAIN QUERY PLAN` reports covering indexes. Tests that compare the plan text verbatim can see differences after upgrading.

### Scalar function evaluation with `GROUP BY 1` (batch `3.47.0-update-2`)

In queries such as `SELECT func(a) FROM tab GROUP BY 1`, SQLite calls `func(a)` once per input row and reuses the computed grouping value for the result.

### Stale expression indexes (batch `3.53.0`)

Run `REINDEX EXPRESSIONS;` to rebuild expression indexes. SQLite 3.53.0 also adds self-healing for stale expression indexes. [REINDEX reference](https://www.sqlite.org/lang_reindex.html) · [Self-healing indexes](https://www.sqlite.org/staleexpridx.html#selfheal)

## Migrating legacy join and conflict syntax

### Oracle-style outer joins in legacy SQL

SQLite 2.8.7 removed Oracle 8 outer join syntax. Rewrite legacy `(+)` joins using `LEFT OUTER JOIN` before running them on that release.

### Transaction-level conflict policies in SQLite 2

From SQLite 2.8.1, an `ON CONFLICT` clause on `BEGIN` takes precedence over the policy on a constraint. In this example, the transaction ignores the duplicate even though the constraint specifies `ABORT`.

```sql
CREATE TABLE t (x INTEGER UNIQUE ON CONFLICT ABORT);
INSERT INTO t VALUES (1);
BEGIN TRANSACTION ON CONFLICT IGNORE;
INSERT INTO t VALUES (1);
COMMIT;
```
