# Queries and Runtime

## SQL and query behavior

### SQL identifier and alias escaping
Version boundary: Changed in 0.45.2

Drizzle ORM now correctly escapes identifiers passed to `sql.identifier()` and aliases passed to `sql.as()`, fixing a potential SQL injection vulnerability.

Source: <https://github.com/drizzle-team/drizzle-orm/releases/tag/0.45.2>

### Nullability in typed SQL expressions
Version boundary: Changed in v1.0.0-rc.4

`sql<T | null>` infers `T` for the `.mapWith()` callback and retains `null` in the result type. Use `.nullable()` to explicitly add `null` to an expression’s output type.

```ts
const mapped = sql<number | null>`nullif(1, 1)`.mapWith((value) => String(value));
const nullable = sql`nullif(1, 1)`.mapWith(Number).nullable();
```

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### Insert from select
Version boundary: Changed in v1.0.0-rc.4

The fields selected by `db.insert(table).select(...)` can appear in a different order from the target columns. The selection can omit nullable columns and columns with defaults.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### SQLcommenter query tags
Version boundary: Added in v1.0.0-beta.19

PostgreSQL and MySQL query builders accept a tag object or raw string through `.comment()` and append it to the SQL. Comments can only be used with unprepared queries.

```ts
await db.select().from(users).comment({ category: 'analytics' });
```

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

## Schema and column types

### Entity-level casing
Version boundary: Changed in v1.0.0-rc.1

Set casing on tables and views, including PostgreSQL materialized views, through `snakeCase` or `camelCase` from the dialect’s core module. To set casing for all entities in a schema, use `snakeCase.schema()` or `camelCase.schema()`.

```ts
import { snakeCase, text } from 'drizzle-orm/pg-core';

const users = snakeCase.table('users', { fullName: text() }); // full_name
```

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### PostgreSQL array utility imports
Version boundary: Changed in v1.0.0-rc.1

Import `makePgArray` and `parsePgArray` from `drizzle-orm/pg-core/array`.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### Codecs for custom PostgreSQL columns
Version boundary: Changed in v1.0.0-rc.2

Custom columns use a codec only if explicitly selected, for example with a callback that reads the column configuration like `codec: (config) => config?.withTimeZone ? 'timestamptz' : 'timestamp'`. The PostGIS selectors `geometry` and `geometry:tuple` became `geometry(point)` and `geometry(point):tuple`.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### Codecs in PostgreSQL and MySQL set operations
Version boundary: Changed in v1.0.0-rc.4

Drizzle decodes a result field only when the left side has a codec, choosing the combined type’s codec when both sides have codecs and keeping the left codec otherwise. The database’s own conversion to the combined type may be lossy.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

## Query mapping and execution

### Opt-in JIT mappers
Version boundary: Added in v1.0.0-rc.1

Enable JIT row mapping with `jit: true` in the `drizzle()` options. Preparing a query generates a mapper that subsequent executions reuse.

```ts
const db = drizzle({ ...config, jit: true });
const query = db.select().from(users).prepare();
```

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### Synchronous SQLite counts
Version boundary: Added in v1.0.0-rc.4

On synchronous SQLite drivers, use `db.$count(users).sync()` to execute the count synchronously.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### SQLite query errors
Version boundary: Changed in v1.0.0-rc.4

SQLite query failures now use `DrizzleQueryError` wrapping, except for `db.batch()`.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### MySQL iterators on non-streaming drivers
Version boundary: Changed in v1.0.0-rc.3

MySQL iterators fall back to regular queries when the driver cannot stream results.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

## Drivers and integrations

### Effect version and PostgreSQL API
Version boundary: Changed in v1.0.0-rc.1 (Effect v4 beta) and v1.0.0-rc.4 (minimum beta and PostgreSQL API)

`effect-schema` and `effect-postgres` require Effect v4 beta, bumped to `4.0.0-beta.83` in rc.4. In rc.4, import `EffectDrizzlePgConfig` from `drizzle-orm/pg-core/effect/utils` and expect the raw driver response from `db.execute()` with `@effect/sql-pg`.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### Additional Effect SQL drivers
Version boundary: Added in v1.0.0-rc.4

Drizzle supports `@effect/sql-pglite`, `@effect/sql-sqlite-node`, `@effect/sql-sqlite-bun`, `@effect/sql-sqlite-do`, `@effect/sql-sqlite-wasm`, `@effect/sql-libsql`, `@effect/sql-d1`, and `@effect/sql-mysql2`.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### Turso driver and migrator support
Version boundary: Added in v1.0.0-rc.4

Drizzle adds support for `@tursodatabase/serverless` and `@tursodatabase/sync`. It updates `@tursodatabase/database` and `@tursodatabase/database-wasm` to v0.6.0 with nested transaction support and adds a filesystem-free migrator for the WASM driver.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### PostgreSQL proxy dialect config
Version boundary: Changed in v1.0.0-rc.4

The optional dialect creator callback in `pg-proxy` receives the dialect configuration.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### SQL Server peer dependencies
Version boundary: Changed in v1.0.0-beta.22

`mssql` and `@types/mssql` are optional peer dependencies.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>
