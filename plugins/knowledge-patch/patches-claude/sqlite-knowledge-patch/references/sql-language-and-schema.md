# SQL Language and Schema

## Changing tables, constraints, and triggers

### Special column names in `ALTER TABLE`

*Source batch: 2026-10-sqlite-release-notes.*

SQLite 3.54.0 rejects attempts to add, drop, or rename columns with the special names `ROWID`, `_ROWID_`, or `OID`. [ALTER TABLE reference](https://www.sqlite.org/lang_altertable.html)

### Constraints in `ALTER TABLE`

*Source batch: 3.53.0.*

`ALTER TABLE` can add and remove `NOT NULL` and `CHECK` constraints on existing tables. [ALTER TABLE reference](https://www.sqlite.org/lang_altertable.html)

```sql
CREATE TABLE readings (value REAL);
ALTER TABLE readings ALTER COLUMN value SET NOT NULL;
ALTER TABLE readings ALTER COLUMN value DROP NOT NULL;
```

### Generated columns in STRICT tables

*Source batch: 3.51.0.*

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

### Large hexadecimal column defaults

*Source batch: 3.46.0.*

Large hexadecimal integer literals can now appear in a column's `DEFAULT` clause.
```sql
CREATE TABLE flags (bits INTEGER DEFAULT 0x8000000000000000);
```

### Access to `main` from TEMP triggers

*Source batch: 3.53.0.*

A TEMP trigger body can query or modify tables in the `main` schema. [TEMP trigger reference](https://www.sqlite.org/lang_createtrigger.html#temptrig)

### `ALTER TABLE` syntax errors

*Source batch: 3.46.0.*

In 3.46.1, malformed `ALTER TABLE` statements consistently return `SQLITE_ERROR`. Some syntax errors previously returned `SQLITE_INTERNAL`.

## Maintaining indexes and planner statistics

### Stale expression indexes

*Source batch: 3.53.0.*

Run `REINDEX EXPRESSIONS;` to rebuild expression indexes. SQLite 3.53.0 also adds self-healing for stale expression indexes. [REINDEX reference](https://www.sqlite.org/lang_reindex.html) · [Self-healing indexes](https://www.sqlite.org/staleexpridx.html#selfheal)

### Analysis of tables with missing statistics

*Source batch: 3.46.0.*

`PRAGMA optimize` automatically analyzes tables that lack `sqlite_stat1` entries.

### Average row size in `sqlite_stat1`

From 3.8.1, a `sqlite_stat1.stat` entry can end in `sz=NNN` to tell the planner the average length in bytes of a table or index row. For example, `1000 20 sz=64` adds a 64-byte row estimate to two existing index statistics. [Statistics format](https://www.sqlite.org/fileformat2.html#stat1tab)

### Automatic indexes on `WITHOUT ROWID` tables

*Source batch: 3.49.0-update-2.*

The query planner can now build automatic indexes at query time for `WITHOUT ROWID` tables.

### Query plans with equal estimated cost

*Source batch: 3.49.0-update-2.*

When candidate query plans have the same estimated cost, the planner chooses the one with fewer bytes per row.

### Covering indexes in query plans

*Source batch: 3.48.0-update-2.*

SQLite 3.48.0 changes how `EXPLAIN QUERY PLAN` reports covering indexes. Tests that compare the plan text verbatim can see differences after upgrading.

## Expression evaluation and query limits

### SQL parser stack growth

*Source batch: 3.46.0.*

When a statement outgrows the initial parser stack, SQLite allocates more stack space on the heap. This lets deeply nested generated SQL parse in cases that previously raised a parser stack overflow.

### Multirow `VALUES` and the compound SELECT limit

*Source batch: 3.46.0.*

In 3.46.1, the row count in `VALUES` is independent of `SQLITE_LIMIT_COMPOUND_SELECT`, including when the rows contain double-quoted string literals.

### Aggregate terms beyond the column limit

*Source batch: 3.50.0.*

SQLite 3.50.2 reports an error when the number of aggregate terms in a query exceeds the maximum number of columns.

### Scalar function evaluation with `GROUP BY 1`

*Source batch: 3.47.0-update-2.*

In queries such as `SELECT func(a) FROM tab GROUP BY 1`, SQLite calls `func(a)` once per input row and reuses the computed grouping value for the result.

### Extra parentheses around `IN` subqueries

From 3.41.0, SQLite ignores extra parentheses around an `IN` subquery. The example now finds `2` in the full result set. Older versions treated the parenthesized subquery as a scalar with an implied `LIMIT 1`. [Expression reference](https://www.sqlite.org/lang_expr.html)

```sql
SELECT 2 IN ((SELECT 1 UNION ALL SELECT 2)); -- 1
```

### `rowid` access through views and subqueries

From 3.36.0, referencing the implicit `rowid` of a view or subquery raises an error. Select the underlying table's rowid into a named result column when it is needed, or build with `-DSQLITE_ALLOW_ROWID_IN_VIEW` for legacy behavior. [Rowid reference](https://www.sqlite.org/lang_createtable.html#rowid)

## Attaching databases and controlling transactions

### Expressions for attached database filenames

From 3.8.3, the filename in `ATTACH` can come from an expression, including a function call or a scalar subquery. [ATTACH reference](https://www.sqlite.org/lang_attach.html)

```sql
ATTACH DATABASE (SELECT ':memory:') AS scratch;
```

### Immediate and exclusive transactions with read-only attachments

From 3.34.0, `BEGIN IMMEDIATE` and `BEGIN EXCLUSIVE` can start with one or more read-only database files attached. [Transaction modes](https://www.sqlite.org/lang_transaction.html#immediate)

### Deferring foreign-key `RESTRICT` checks

From 3.12.0, `PRAGMA defer_foreign_keys=ON` also suppresses the immediate check imposed by `ON DELETE RESTRICT` or `ON UPDATE RESTRICT`. The foreign key must still be satisfied at commit. [Deferral pragma](https://www.sqlite.org/pragma.html#pragma_defer_foreign_keys) · [Foreign-key actions](https://www.sqlite.org/foreignkeys.html#fk_actions)

### Pending reads through `ROLLBACK`

SQLite 3.8.7.2 allows pending reads to continue through `ROLLBACK` if it leaves the schema unchanged. If rollback changes the schema, stepping an affected statement can return `SQLITE_ABORT` or `SQLITE_ABORT_ROLLBACK`. [Transaction reference](https://www.sqlite.org/lang_transaction.html)

## Query correctness fixes

### Results of queries using `IN`

*Source batch: 3.47.0.*

SQLite 3.47.1 fixes incorrect results for some `IN` queries affected by the new optimizations in 3.47.0.

### DISTINCT results with the count-of-view optimization

*Source batch: 3.49.0.*

SQLite 3.49.2 fixes incorrect results for queries with `DISTINCT` when the count-of-view optimization applies.

### IN results when using a UNIQUE constraint

*Source batch: 3.49.0.*

SQLite 3.49.2 fixes incorrect results that could occur when an `IN` operator uses a `UNIQUE` constraint that includes the table's primary-key column.

### `IS` constraints in `RIGHT JOIN` queries

*Source batch: 3.50.2.*

SQLite corrects query results when transitive `IS` constraints are applied to a `RIGHT JOIN`.

### Results of queries using `AND`

*Source batch: 3.50.3.*

SQLite 3.50.3 fixes incorrect query results caused by over-optimizing an `AND` expression. [Forum report](https://sqlite.org/forum/forumpost/f4878de3e7dd4764)

### Nested EXISTS query results

*Source batch: 3.51.0.*

SQLite 3.51.1 fixes incorrect results in nested `EXISTS` queries affected by the new optimizer. SQLite 3.51.2 fixes additional problems in the `EXISTS`-to-join optimization.

### Memory error in the `NOT NULL` optimization

*Source batch: 3.49.2.*

SQLite 3.49.2 fixes a memory error that could occur in the `NOT NULL` optimization introduced in 3.40.0.

## SQLite 2 SQL compatibility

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

### Integrity-check pragma in early SQLite 2

SQLite 2.4.0 renamed `PRAGMA sanity_check` to `PRAGMA integrity_check` and made it available in all builds.
