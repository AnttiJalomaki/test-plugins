# Engine, SQL, and Schema

## Building database URLs and controlling parameter logging

### Blank values in database URLs

*Source batch: `2026-10-sqlalchemy-sqlalchemy-release-notes`.*

In 2.1.6, pass `keep_blank_values=True` to `make_url()` or `URL.update_query_string()` to retain `key=` as an empty string in `URL.query`. This lets blank values survive a round trip through `URL.render_as_string()` and `make_url()`.

```python
from sqlalchemy.engine import make_url

url = make_url("postgresql://localhost/db?key=", keep_blank_values=True)
assert url.query["key"] == ""
```

### Repeating sequence-valued URL query parameters

*Source batch: `2026-11-sqlalchemy-sqlalchemy-release-notes`.*

In 2.0.58 and 2.1.9, `URL.update_query_pairs()` combines repeated keys with sequence values into a flat sequence that renders as repeated URL parameters. Both `update_query_pairs()` and `update_query_dict()` accept any sequence of strings as a value.

```python
from sqlalchemy.engine import make_url

url = make_url("postgresql://localhost/db").update_query_pairs([
    ("option", ("a", "b")),
    ("option", ("c",)),
])
assert url.query["option"] == ("a", "b", "c")
```

### Parameter hiding for auxiliary SQL

*Source batch: `2026-11-sqlalchemy-sqlalchemy-release-notes`.*

In 2.0.56 and 2.1.7, `create_engine(..., hide_parameters=True)` also redacts bound values logged for separately executed statements, such as a SELECT that evaluates a SQL expression column default before an INSERT.

## Managing connections, transactions, and cancellation

### Raw connection context managers

*Source batch: `2.0.51`.*

Use `with engine.raw_connection() as dbapi_connection:` to return the raw connection to the pool automatically at block exit.

### Inspecting acquired session connections

*Source batch: `2026-11-sqlalchemy-sqlalchemy-release-notes`.*

In 2.1.7, `SessionTransaction.connections` lists already acquired connections and `bound_connection()` looks up an existing connection without checking one out. The root transaction from `session.get_transaction()` reports all connections, while the transaction from `session.begin_nested()` reports only those used within its SAVEPOINT. `AsyncSessionTransaction` provides the same accessors with `AsyncConnection` objects.

### Two-phase transaction errors and recovery

*Source batch: `2.0.51`.*

A prepare failure during a two-phase `Session.commit()` propagates the original database exception and rolls back. The PostgreSQL psycopg dialect uses the DBAPI two-phase API and can recover transaction identifiers created with the psycopg connection's `xid()` method.

### Async cleanup on cancellation

*Source batch: `2026-10-sqlalchemy-sqlalchemy-release-notes`.*

In 2.0.55, async session and connection context managers finish closing before propagating cancellation received during exit, so shutdown can await those tasks before disposing of the engine. In 2.0.55 and 2.1.5, the pool discards invalidated connections even if cancellation repeats during close and propagates `CancelledError` received while cleaning up after a failed `PoolEvents.connect` handler.

### Pool cleanup when `Connection.close()` raises

*Source batch: `2026-10-sqlalchemy-sqlalchemy-release-notes`.*

In 2.1.4, if rollback raises during `Connection.close()`, the DBAPI connection goes back to the pool for reset and the original exception propagates. The pool invalidates the connection if reset fails.

### Cancellation during async pool checkout

*Source batch: `2026-11-sqlalchemy-sqlalchemy-release-notes`.*

In 2.0.56 and 2.1.7 on Python 3.11, a task waiting on `AsyncAdaptedQueuePool` receives its cancellation even when a connection returns to the pool in the same event-loop iteration. The race can still suppress cancellation on Python 3.10 and earlier.

## Consuming and typing results

### DML result typing in Session.execute()

*Source batch: `2.0.51`.*

The return type of `Session.execute()` for DML is now annotated as `Result`. If a particular execution is known to produce a `CursorResult`, use `cast(CursorResult, session.execute(stmt)).rowcount` to access its row count in typed code.

### Ambiguous keys in frozen results

*Source batch: `2.0.51`.*

Key-based access to a duplicate column name now raises `InvalidRequestError` on thawed and pickled results, matching the original cursor result. Give selected columns distinct labels when they will be accessed by name.

### Async result filters and freezing

*Source batch: `2026-10-sqlalchemy-sqlalchemy-release-notes`.*

In 2.1.6, `AsyncResult.scalars()` and `.mappings()` carry forward `.unique()` and `.columns()`, so a collection joined eager load can use `(await session.stream(stmt)).unique().scalars()`. `await result.freeze()` consumes the async result with those filters applied and returns a callable `FrozenResult`.

## Constructing SQL expressions and rendering values

### Bind parameters in SQL template strings

*Source batch: `2026-10-sqlalchemy-sqlalchemy-release-notes`.*

Starting in 2.1.2, `tstring()` preserves `:name` and `\:` verbatim in the literal portions of a Python template string. Interpolate `bindparam()` to add a bound parameter.

```python
from sqlalchemy import bindparam, tstring

stmt = tstring(t"SELECT {bindparam('p')}")
```

### Text SQL and parameter-like literals

*Source batch: `2026-10-sqlalchemy-sqlalchemy-release-notes`.*

In 2.0.55, `text()` treats `:foo$bar` as bind `foo` followed by literal `$bar`, and treats `:val::int` as literal SQL. Use `text("SELECT CAST(:val AS int)")` to bind and cast a value. With positional paramstyles, literal `%(name)s` text is preserved in `text()`, `literal_column()`, and values rendered with `literal_binds`.

### Chained CTE aliases

*Source batch: `2026-09-sqlalchemy-sqlalchemy-release-notes`.*

`cte.alias("first").alias("second")` now renders `second` as an alias of the original CTE, so the resulting SQL references a name defined in the `WITH` clause.

### Decimal return scale without native decimals

*Source batch: `2.0.52`.*

When a DBAPI lacks native decimal support, `Numeric` now honors `decimal_return_scale` when converting results to `Decimal`. For example, `Numeric(precision=12, scale=6, decimal_return_scale=2)` requests two fractional digits in the converted values while keeping the column scale at six.

### Inline bind value validation and escaping

*Source batch: `2.0.52`.*

With `bindparam("amount", type_=Numeric(), literal_execute=True)`, numeric types now coerce values to numbers and reject nonnumeric input before rendering it inline. SQL Server `Uuid` and `UNIQUEIDENTIFIER` and PostgreSQL `JSONPATH` now escape inline values correctly.

### Equality and ordering operator classes

*Source batch: `2026-11-sqlalchemy-sqlalchemy-release-notes`.*

In 2.1.9, code declaring supported operators uses `OperatorClass.EQUALITY` and `OperatorClass.ORDERING` in place of `OperatorClass.COMPARISON`. `HSTORE` and the type produced by `FunctionElement.table_valued()` support `EQUALITY`. Since 2.1.7, `is_()` and `is_not()` belong to `OperatorClass.BASE` and work for every SQL datatype.

## Executing DML with defaults and per-row parameters

### DML defaults with cached statements

*Source batch: `2026-10-sqlalchemy-sqlalchemy-release-notes`.*

In 2.1.6, statements with the same SQL structure can independently configure `Insert.from_select(include_defaults=...)` and `return_defaults(supplemental_cols=...)` with the compiled cache enabled. `return_defaults()` also keeps its own behavior when an otherwise equivalent statement omits the call.

### Bound parameters in PostgreSQL and SQLite upserts

*Source batch: `2.0.51`.*

Executemany upserts can now supply per-row bind parameters in the `set_` mapping of `on_conflict_do_update()`. This also works with `RETURNING`, where SQLAlchemy runs those parameter sets one row at a time.

## Creating, copying, and reflecting schema objects

### Standalone constraint DDL

*Source batch: `2.0.51`.*

`AddConstraint(constraint)` and `DropConstraint(constraint)` default to isolating the constraint from inline `CREATE TABLE` DDL. Pass `isolate_from_table=False` to either construct to keep the constraint eligible for inline creation.

### Independent defaults on copied tables

*Source batch: `2.0.52`.*

`Table.to_metadata()` now copies default and on-update objects, including sequences and server defaults. The original and copied objects each stay associated with their own columns and metadata.

### Dialect options on copied constraints

*Source batch: `2026-10-sqlalchemy-sqlalchemy-release-notes`.*

In 2.0.55 and 2.1.5, `Table.to_metadata()` preserves dialect options on `ForeignKey`, `ForeignKeyConstraint`, and `CheckConstraint`, so options such as `postgresql_not_valid` survive when the copied table emits DDL.

### Foreign keys with repeated source columns

*Source batch: `2026-09-sqlalchemy-sqlalchemy-release-notes`.*

When reflecting a table with a constraint such as `FOREIGN KEY (a, a) REFERENCES r (b, c)`, 2.0.53 warns and skips the constraint so it can reflect the rest of the table. The 2.1 series supports both reflecting and constructing these constraints.

### Foreign key clause validation

*Source batch: `2026-11-sqlalchemy-sqlalchemy-release-notes`.*

In 2.0.56 and 2.1.7, `ForeignKeyConstraint` accepts keyword sequences for `ondelete`, `onupdate`, `initially`, and `match`, and the database checks which sequences it supports. Punctuation or quotes in the keyword phrase raise `CompileError`. PostgreSQL additionally accepts comma-separated plain or double-quoted column names for `SET NULL` and `SET DEFAULT`, as in `ondelete='SET NULL ("author id", reviewer_id)'`.
