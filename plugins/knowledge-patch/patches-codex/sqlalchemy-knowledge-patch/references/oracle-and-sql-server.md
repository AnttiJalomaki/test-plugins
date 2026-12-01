# Oracle and SQL Server

For SQL Server inline value escaping, see
[Engine, SQL, and Schema](engine-sql-and-schema.md#inline-bind-value-validation-and-escaping).

## Oracle vectors and async connections

### Oracle vector columns and search

*Source batch: `2.0.51`.*

Oracle's `VECTOR` type exposes `l2_distance()`, `cosine_distance()`, and `inner_product()`. Configure vector indexes through `Index(..., oracle_vector=...)`, request approximate results with `fetch(..., oracle_fetch_approximate=True)`, and use `VectorStorageType` and `SparseVector` for sparse storage and values.

```python
from sqlalchemy import column, select, table
from sqlalchemy.dialects.oracle import VECTOR

items = table("items", column("id"), column("embedding", VECTOR()))
stmt = select(items.c.id).order_by(
    items.c.embedding.cosine_distance(query_vector)
).fetch(5, oracle_fetch_approximate=True)
```

### Async Oracle connection cleanup

*Source batch: `2026-09-sqlalchemy-sqlalchemy-release-notes`.*

With oracledb 26.0.0 or later, SQLAlchemy automatically uses the driver's `terminate()` support to clean up async connections that are garbage collected outside their event loop.

## SQL Server connection strings and bulk execution

### SQL Server ODBC parameter quoting

*Source batch: `2.0.52`.*

The `mssql+pyodbc` dialect now brace-quotes driver names, pass-through parameter names, and values containing `}` when it builds an ODBC connection string.

### Async SQL Server bulk execution

*Source batch: `2.0.51`.*

The `mssql+aioodbc` dialect now honors `create_async_engine(url, fast_executemany=True)` for pyodbc executemany operations.

## SQL Server numeric and datetime values

### SQL Server Decimal binding with mssql-python

*Source batch: `2026-09-sqlalchemy-sqlalchemy-release-notes`.*

With mssql-python 1.15, the `mssql+mssqlpython` dialect binds even very large and very small `Decimal` values as `SQL_NUMERIC`. This avoids arithmetic overflows from implicit conversions when a multirow insert mixes decimals of different magnitudes.

### SQL Server division with untyped divisors

*Source batch: `2026-10-sqlalchemy-sqlalchemy-release-notes`.*

In 2.0.55 and 2.1.4, true division by an expression with an unknown return type, such as `func.nullif(...)`, preserves the fractional part of the divisor. The SQL Server dialect renders the divisor as `(... + 0.0)` to promote it to a decimal.

### Early years in SQL Server timezone-aware datetimes

*Source batch: `2026-10-sqlalchemy-sqlalchemy-release-notes`.*

In 2.0.55, `mssql+pyodbc` zero-pads years below 1000 when binding timezone-aware datetimes to `DATETIMEOFFSET` or `DateTime(timezone=True)`, including on platforms where earlier Python versions formatted years without padding.

## SQL Server DDL and reflection

### Conditional SQL Server index drops

*Source batch: `2.0.51`.*

On SQL Server 2016 (13.x) and later, `connection.execute(DropIndex(index, if_exists=True))` emits `DROP INDEX IF EXISTS`.

### SQL Server TEXT and NTEXT reflection

*Source batch: `2026-09-sqlalchemy-sqlalchemy-release-notes`.*

Reflected SQL Server `TEXT` and `NTEXT` types now have `length=None`, so recreating a reflected table emits valid DDL for those columns.

### SQL Server local temporary table reflection

*Source batch: `2026-11-sqlalchemy-sqlalchemy-release-notes`.*

In 2.0.56 and 2.1.7, local temporary table reflection resolves names within the current SQL Server session even when concurrent sessions use the same name. To reflect `#tmp`, call `inspect(conn).get_columns("#tmp")` on the connection that created it.
