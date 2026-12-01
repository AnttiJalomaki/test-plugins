# PostgreSQL

For PostgreSQL and SQLite upsert bind parameters, psycopg two-phase recovery,
foreign-key clause validation, and inline value escaping, see
[Engine, SQL, and Schema](engine-sql-and-schema.md).

## Transaction isolation

### asyncpg isolation defaults

*Source batch: `2.0.51`.*

With no client-side `isolation_level` setting, asyncpg now uses the server's transaction isolation default. Set `isolation_level="READ COMMITTED"` explicitly on the async engine if the application depends on that level regardless of the server setting.

## JSONB expression indexes

### PostgreSQL JSONB subscript indexes

*Source batch: `2.0.51`.*

On PostgreSQL 14 and later, SQLAlchemy 2.0.42 emits `data['a']` for JSONB subscripts, so a query such as `data['a'] ->> 'b'` no longer matches an expression index built on `(data -> 'a') ->> 'b'`. Drop and recreate affected expression indexes with the new syntax during the upgrade.

## Constraint options and copied types

### PostgreSQL constraint options

*Source batch: `2.0.51`.*

`UniqueConstraint("email", postgresql_include=["display_name"])` adds a covering column, and `PrimaryKeyConstraint` accepts the same keyword. For a foreign key, pass `ondelete="SET NULL (author_id)"` or `ondelete="SET DEFAULT (author_id)"` to update only the named referencing column when the parent row is deleted.

### Copied domain and enum options

*Source batch: `2026-10-sqlalchemy-sqlalchemy-release-notes`.*

In 2.0.55 and 2.1.4, PostgreSQL `DOMAIN` copies preserve `collation`, `default`, `constraint_name`, `not_null`, and `check`, including when `Table.to_metadata()` or a Declarative mixin copies the type. PostgreSQL `ENUM` copies retain `sort_key_function`, `create_constraint`, and `length`, and generic `Enum` copies retain `sort_key_function`.

## Schema, index, and type reflection

### PostgreSQL reflection details

*Source batch: `2.0.51`.*

Reflected types now carry a `collation` when it differs from the type's default. Reflected indexes report non-default operator classes by column in `dialect_options["postgresql_ops"]`.

### PostgreSQL schema names starting with pg

*Source batch: `2026-09-sqlalchemy-sqlalchemy-release-notes`.*

On PostgreSQL, `Inspector.get_schema_names()` now includes user schemas such as `pgsql` and `pgstats` because the system-schema filter matches the literal `pg_` prefix.

### PostgreSQL invalid index reflection

*Source batch: `2026-09-sqlalchemy-sqlalchemy-release-notes`.*

In 2.1, PostgreSQL's `Inspector.get_indexes()` reports invalid indexes with `postgresql_invalid=True` in each affected entry's `dialect_options`, and autoloaded `Index` objects expose that flag in the read-only `reflect_only_elements` mapping. Dialect authors can register reflection-only options with `DialectKWArgConst.REFLECTED_ONLY` in `DefaultDialect.construct_arguments`.

### PostgreSQL temporal foreign key reflection

*Source batch: `2026-10-sqlalchemy-sqlalchemy-release-notes`.*

In 2.0.55, reflection on PostgreSQL 18 and later returns `PERIOD` foreign keys as plain foreign keys. Use explicit DDL to retain the `PERIOD` designation when recreating a table from its reflection.

### PostgreSQL full-text type reflection

*Source batch: `2026-11-sqlalchemy-sqlalchemy-release-notes`.*

In 2.0.58 and 2.1.9, reflection maps PostgreSQL `tsquery` and `regconfig` columns to `sqlalchemy.dialects.postgresql.TSQUERY` and `REGCONFIG`, respectively.
