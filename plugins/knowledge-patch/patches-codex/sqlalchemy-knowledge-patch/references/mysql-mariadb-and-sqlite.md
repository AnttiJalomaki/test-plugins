# MySQL, MariaDB, and SQLite

For PostgreSQL and SQLite upsert bind parameters, see
[Engine, SQL, and Schema](engine-sql-and-schema.md#bound-parameters-in-postgresql-and-sqlite-upserts).

## MySQL and MariaDB driver configuration

### MySQL-Connector/Python support

*Source batch: `2.0.51`.*

The `mysql+mysqlconnector://` URL works again with modern MySQL and with MariaDB. For MariaDB, provide both `charset` and `collation` explicitly in the connection options. Server-side cursors are disabled for this driver.

## MySQL and MariaDB DML and locking

### MySQL and MariaDB DELETE limits

*Source batch: `2.0.51`.*

Use `table.delete().with_dialect_options(mysql_limit=100)` for MySQL or `mariadb_limit=100` for the MariaDB dialect. Both limit options require an integer for `UPDATE` and `DELETE` and raise `ValueError` for other values.

### MySQL shared locking reads

*Source batch: `2.0.51`.*

On MySQL 8.0.1 and later, `stmt.with_for_update(read=True, skip_locked=True)` emits `FOR SHARE SKIP LOCKED`. Use `nowait=True` with `read=True` for `FOR SHARE NOWAIT`.

## MySQL and MariaDB index and type DDL

### MariaDB index option prefixes

*Source batch: `2.0.51`.*

For the `mariadb://` dialect, set `mariadb_using` and `mariadb_with_parser` on indexes. Code targeting both dialects can pass both prefixes, since supplying only the corresponding `mysql_` options on MariaDB is deprecated.

### Backslashes in MySQL ENUM and SET values

*Source batch: `2026-10-sqlalchemy-sqlalchemy-release-notes`.*

In 2.1.6, MySQL `ENUM` and `SET` values with backslashes are escaped in emitted DDL under the default SQL mode. With `NO_BACKSLASH_ESCAPES` in effect, the dialect emits backslashes literally.

## SQLite reflection

### SQLite table options on reflection

*Source batch: `2026-09-sqlalchemy-sqlalchemy-release-notes`.*

`inspect(engine).get_table_options("events")` now reports `sqlite_with_rowid=False` for `WITHOUT ROWID` and `sqlite_strict=True` for `STRICT`. Autoloaded tables also retain these options in `Table.kwargs`, so recreating a table from its reflection preserves them.

### SQLite constraint names in multiline DDL

*Source batch: `2026-09-sqlalchemy-sqlalchemy-release-notes`.*

SQLite reflection now recovers `PRIMARY KEY`, `UNIQUE`, and `FOREIGN KEY` constraint names when a newline follows `CONSTRAINT <name>`. It also accepts line breaks between tokens in foreign-key `ON UPDATE`, `ON DELETE`, `DEFERRABLE`, and `INITIALLY` clauses.
