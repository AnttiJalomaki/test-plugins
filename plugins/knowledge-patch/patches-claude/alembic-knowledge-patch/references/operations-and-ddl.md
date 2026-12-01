# Operations and DDL

## Updating existing operation calls

### Removed operation keyword aliases

Alembic 1.5.0 removes legacy keyword aliases from migration operations. Update keyword calls in existing revisions using these replacements.

- Constraint operations use `constraint_name` for `name`. In `drop_constraint()`, use `type_` for `type`. In `create_primary_key()`, use `columns` for `cols`.
- In `create_unique_constraint()`, use `table_name` for `source` and `columns` for `local_cols`. In `create_check_constraint()`, use `table_name` for `source`.
- In `create_foreign_key()`, use `source_table` for `source` and `referent_table` for `referent`. The `referent_table` replacement also applies in batch mode.
- Index operations use `index_name` for `name`. In `drop_index()`, use `table_name` for `tablename`. In `create_table()` and `drop_table()`, use `table_name` for `name`. In `alter_column()`, use `new_column_name` for the rename keyword `name`.

## Adding columns and conditional DDL

### Conditional column and constraint DDL (Alembic 1.16.0)

On supporting backends, `add_column(if_not_exists=True)`, `drop_column(if_exists=True)`, and `drop_constraint(if_exists=True)` emit conditional DDL. Autogenerate also renders these flags when a `Rewriter` sets them on the corresponding operation.

```python
from alembic.autogenerate import rewriter
from alembic.operations import ops

writer = rewriter.Rewriter()


@writer.rewrites(ops.AddColumnOp)
def add_column_if_missing(context, revision, operation):
    operation.if_not_exists = True
    return operation
```

Pass `writer` as `process_revision_directives` in `context.configure()`.

### Inline foreign key references

Starting in 1.18.2, `op.add_column(..., inline_references=True)` emits the foreign key reference within `ADD COLUMN` on PostgreSQL, Oracle, MySQL 5.7+, and MariaDB 10.5+. Starting in 1.18.5, the inline clause also includes options such as `ON DELETE` and `ON UPDATE` from the foreign key.

```python
from alembic import op
import sqlalchemy as sa

op.add_column(
    "orders",
    sa.Column("account_id", sa.Integer, sa.ForeignKey("account.id")),
    inline_references=True,
)
```

### Inline primary keys

Alembic 1.18.2 began emitting an inline `PRIMARY KEY` from `Column(primary_key=True)` in `add_column()`. Starting in 1.18.4, pass `inline_primary_key=True` as well to emit the clause, subject to your backend's rules for adding primary keys.

```python
from alembic import op
import sqlalchemy as sa

op.add_column(
    "account",
    sa.Column("id", sa.Integer, primary_key=True),
    inline_primary_key=True,
)
```

## Batch recreation and column ordering

### Named CHECK constraints in batch migrations

SQLite batch migrations can drop named column-level CHECK constraints starting in 1.4.3. Starting in 1.7.0, batch recreation carries over named CHECK constraints and skips unnamed ones, so explicitly drop a named check before dropping or renaming the column it references.

```python
from alembic import op

with op.batch_alter_table("account") as batch_op:
    batch_op.drop_constraint("ck_account_credit", type_="check")
    batch_op.drop_column("credit")
```

### Unnamed CHECK warnings in batch recreation (Alembic 1.20.0)

Batch recreation now warns when it omits an unnamed CHECK constraint from a reflected table. Supply the checks you want to keep in `table_args`, since including any `CheckConstraint` there suppresses the warning.

```python
import sqlalchemy as sa
from alembic import op

with op.batch_alter_table(
    "account",
    recreate="always",
    table_args=(sa.CheckConstraint("balance >= 0"),),
) as batch_op:
    batch_op.drop_column("legacy_status")
```

### Type-generated CHECK names in batch recreation

In 1.20.0, batch recreation emits each type-generated CHECK once and resolves naming conventions against the original table name. If the convention uses `%(constraint_name)s`, give the type a name, as in `sa.Boolean(create_constraint=True, name="active_bool")`, to avoid a warning and an unnamed CHECK.

### Reflected constraint names in batch mode

In 1.20.0, `batch_alter_table(naming_convention=...)` applies the convention only to constraints reflected without a name. Existing names stay intact even when the convention includes `%(constraint_name)s`.

### Positioning existing columns in batch migrations

Starting in 1.11.0, batch `alter_column()` honors `insert_before` and `insert_after`. Use a table recreation to apply the order change.

```python
from alembic import op

with op.batch_alter_table("orders", recreate="always") as batch_op:
    batch_op.alter_column("status", insert_before="created_at")
```

### SQLite batch recreation for expression defaults

Starting in 1.7.0, batch mode with `recreate="auto"` recreates a SQLite table when adding a column whose expression default prevents SQLite from using `ALTER TABLE … ADD COLUMN`.

### Casts during SQLite batch copies

Starting in 0.8.9, batch copies skip `CAST()` for an explicit `type_` change within the same type affinity. Starting in 1.4.3, the SQLite implementation also skips casts when copying JSON columns to avoid corrupting the copied data.

## PostgreSQL operations and schema quoting

### PostgreSQL identity-column alterations (Alembic 1.20.1)

`op.alter_column()` now handles an omitted `existing_server_default` when altering a PostgreSQL identity column. Earlier releases could emit an incomplete `ALTER TABLE ... ALTER COLUMN` statement for that call.

### Dropping PostgreSQL exclusion constraints

Starting in 1.12.0, pass only the constraint and table names to `op.drop_constraint()` to drop a PostgreSQL exclusion constraint. Autogenerate omits `type_` when the resolved constraint type is `None`.

```python
from alembic import op

op.drop_constraint("booking_no_overlap", "booking")
```

### Dropping PostgreSQL indexes concurrently

Starting in 0.9.5, `op.drop_index()` accepts `postgresql_concurrently=True`. The example uses the autocommit block added in 1.2.0, which requires driver support for `AUTOCOMMIT` and commits the current transaction before entering the block.

```python
from alembic import op

with op.get_context().autocommit_block():
    op.drop_index("ix_account_email", postgresql_concurrently=True)
```

### Quoting a schema name with a literal dot

Starting in 0.7.0, Alembic operations accept a SQLAlchemy `quoted_name` for `schema`. Use it to treat a name containing a dot as a single identifier.

```python
import sqlalchemy as sa
from alembic import op
from sqlalchemy.sql import quoted_name

op.create_table(
    "account",
    sa.Column("id", sa.Integer, primary_key=True),
    schema=quoted_name("tenant.us", True),
)
```

## MySQL and MariaDB operations

### Default-only column changes on MySQL

Starting in 0.6.4, when only the server default changes, Alembic emits MySQL's `SET DEFAULT` or `DROP DEFAULT` without redefining the column. Use `op.alter_column("account", "status", server_default=None)` to drop the default.

### Dropping CHECK constraints on MySQL

Starting in 1.0.11, `op.drop_constraint("account_credit_check", "account", type_="check")` emits `DROP CHECK` on MySQL 8.0.16 and later. The same call emits `DROP CONSTRAINT` on MariaDB.

## SQLite column renames

### Native SQLite column renames

Starting in 1.14.1, a rename-only `op.alter_column()` call emits SQLite's native `ALTER TABLE … RENAME COLUMN` on SQLite versions that support that DDL.

```python
from alembic import op

op.alter_column("account", "full_name", new_column_name="display_name")
```

## SQL Server operations

### SQL Server type changes with existing defaults

Starting in 1.17.2, when `op.alter_column()` on SQL Server emits a drop for an
existing default constraint, Alembic runs the drop before changing the column
type in the same call.

### SQL Server column comments (Alembic 1.18.0)

On SQL Server, use `op.alter_column("account", "name", comment="Display name")` to add or update a column comment. Pass `comment=None` to remove it.

### Dropping a SQL Server column with a foreign key

Starting in 0.6.2, `mssql_drop_foreign_key=True` tells `op.drop_column()` to look up and drop a single foreign key on the column before dropping it. If the column has multiple foreign keys, drop them by name with `op.drop_constraint()` before dropping the column.

```python
from alembic import op

op.drop_column("orders", "account_id", mssql_drop_foreign_key=True)
```

## Table operations and events

### Table drop events

Starting in 1.8.0, `op.drop_table()` fires the table-level `before_drop` and `after_drop` events. The `Table` passed to the listener carries only the name and optional schema.

### Type-generated CHECKs in directly invoked table operations (Alembic 1.20.1)

Directly invoking a `CreateTableOp` built with `CreateTableOp.from_table(table)` emits each type-generated CHECK once, including checks from `Enum` and `Boolean` configured with `create_constraint=True`.

## Execution, transactions, and offline SQL

### Implicit RETURNING in single-row bulk inserts

Starting in 0.3.1, the default online `op.bulk_insert()` uses SQLAlchemy's inline insert mode even when the list contains a single row, suppressing implicit `RETURNING`.

### Execution options for `op.execute()`

Starting in 0.2.2, `op.execute()` accepts `execution_options` for the online connection. For SQL with no bound parameters, `no_parameters=True` lets drivers such as psycopg2 and MySQLdb skip parameter interpolation on literal percent signs.

```python
from alembic import op

op.execute(
    "UPDATE account SET status = 'inactive' WHERE email LIKE '%@example.com'",
    execution_options={"no_parameters": True},
)
```

### Open transactions on nontransactional backends

Starting in 0.9.0, with `transactional_ddl=False`, Alembic raises `CommandError` if a revision opens a transaction and leaves it open. Close each transaction that the migration opens before returning.

### Literal percent signs in offline scripts

Starting in 1.1.0, set `dialect_opts={"paramstyle": "named"}` in the offline `context.configure()` call to avoid doubled percent signs in generated SQL from dialects such as psycopg2.

### Final SQL Server batch separator in offline scripts

Starting in 0.6.2, SQL Server scripts generated with `--sql` emit the batch separator, such as `GO`, after the final `COMMIT` so batch clients execute it.

Release-note attribution: Alembic 1.20.0: `2026-09-alembic-release-notes`; Alembic 1.20.1: `2026-10-alembic-release-notes`.
