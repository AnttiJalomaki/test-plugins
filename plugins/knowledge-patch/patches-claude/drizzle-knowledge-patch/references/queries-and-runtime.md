# Queries and Runtime

## Identifier and alias escaping

Drizzle ORM 0.45.2 corrects escaping for names passed to `sql.identifier()` and
SQL expression aliases set with `.as()`. Upgrade to 0.45.2 to get the fix for
a potential SQL injection vulnerability in these APIs.

## Entity casing and relational API migration

### Entity-level casing constructors

In `1.0.0-rc.1`, replace instance-level `casing` with `snakeCase` or `camelCase`
constructors for tables, views, materialized views, and schemas. A schema created
this way also supplies casing-aware constructors for its entities.

```ts
import { snakeCase, text } from 'drizzle-orm/pg-core';

export const users = snakeCase.table('users', { fullName: text() });
// The database column is full_name.
```

### Relational Queries v2

Drizzle drops `db._query` for PostgreSQL in `1.0.0-rc.1`, MySQL in
`1.0.0-rc.3`, and SQLite in `1.0.0-rc.4`. Move callers to Relational Queries v2
via `db.query`, and remove SQLite's v1 `TSchema` and `TFullSchema` generic
arguments.

### PostgreSQL array utility imports

In `1.0.0-rc.1`, import `makePgArray` and `parsePgArray` from
`drizzle-orm/pg-core/array`. The previous entry points were
`drizzle-orm/pg-core/utils` and `drizzle-orm/pg-core/utils/array`.

## Mapping query results

### Opt-in JIT mappers

Starting in `1.0.0-rc.1`, pass `jit: true` in the `drizzle()` config to generate
row mappers. A prepared query reuses its mapper on subsequent executions.

### PostgreSQL custom column codecs

In `1.0.0-rc.2`, select a codec explicitly for PostgreSQL custom columns with
`codec`. It accepts callbacks such as
`codec: (config) => config?.withTimeZone ? 'timestamptz' : 'timestamp'`.
Update point codec names from `geometry` and `geometry:tuple` to
`geometry(point)` and `geometry(point):tuple`.

### PostgreSQL and MySQL set-operation codecs

In `1.0.0-rc.4`, a PostgreSQL or MySQL set operation uses the codec for the
database's resulting type when both input columns have codecs. Otherwise, the
result inherits the left column's codec behavior, including the absence of a
codec. Database coercion can still lose information.

### Nullability in typed SQL expressions

In `1.0.0-rc.4`, `mapWith()` on a `sql<T>` expression infers the mapper input
from `T` and carries through `null` in the expression's result type. Use
`.nullable()` to add `null` to an expression's result type explicitly.

```ts
import { sql } from 'drizzle-orm';

const value = sql<number | null>`nullif(1, 1)`.mapWith((n) => String(n));
// n has type number and the mapped expression has type string | null.
```

## Query construction and execution

### Insert from select

In `1.0.0-rc.4`, selections passed to `db.insert(table).select(...)` can use a
different column order from the target table and omit nullable columns or
columns with defaults.

### MySQL iterators without streaming

In `1.0.0-rc.3`, iterator queries fall back to regular queries when a MySQL
driver lacks streaming support.

### Synchronous SQLite counts

In `1.0.0-rc.4`, synchronous SQLite drivers can execute counts with
`db.$count(users).sync()`.

### SQLite dialect and migrator exports

In `1.0.0-rc.4`, `SQLiteSyncDialect` and `SQLiteAsyncDialect` are removed.
Import the generic migrators `migrateSync` and `migrateAsync` from
`drizzle-orm/sqlite-core/async/session`.

### SQLite query errors

In `1.0.0-rc.4`, SQLite query failures are wrapped in `DrizzleQueryError`, with
`db.batch()` as an exception.

### Prepared and raw query API removals

In `1.0.0-rc.2`, prepared query builders drop `typings`. In `1.0.0-rc.4`,
`PreparedQuery` drops `mapResult`, and PostgreSQL and SQLite raw queries drop
`mapResult` and `mapBatchResult`.

### Query tags

Starting in `1.0.0-beta.19`, PostgreSQL and MySQL query builders can append SQL
comments with `.comment({ priority: 'high' })` or `.comment("priority='high'")`
before execution. Apply comments on the builder, since prepared statements lack
`.comment()` and the builder's string overload was restored in `1.0.0-rc.4`.

## Effect integrations

### Dependency upgrade and response shape

`effect-schema` and `effect-postgres` switch from Effect v3 to the v4 beta in
`1.0.0-rc.1`, and `1.0.0-rc.4` requires `effect@4.0.0-beta.83`.
In rc.4, import `EffectDrizzlePgConfig` from
`drizzle-orm/pg-core/effect/utils`, and expect the raw driver response from
`db.execute()` with `@effect/sql-pg`.

### Additional SQL drivers

`1.0.0-rc.4` adds support for:

- `@effect/sql-pglite`
- `@effect/sql-sqlite-node`
- `@effect/sql-sqlite-bun`
- `@effect/sql-sqlite-do`
- `@effect/sql-sqlite-wasm`
- `@effect/sql-libsql`
- `@effect/sql-d1`
- `@effect/sql-mysql2`

## Database adapters and driver configuration

### Managed PostgreSQL adapter

For the `1.0.0-rc.1` adapter at `drizzle-orm/netlify-db`, install
`@netlify/database`. Its `drizzle()` factory accepts no arguments, a database
URL, or `{ client: netlifyDbClient }` to reuse an existing client.

### Netlify DB installation and environment variables

Drizzle ORM 0.45.3 adds the Netlify DB adapter with the `@netlify/db` package
(batch `2026-09-drizzle-orm-release-notes`). Calling `drizzle()` without
arguments reads `NETLIFY_DB_URL` and `NETLIFY_DB_DRIVER`.

```bash
npm i @netlify/db
```

### Serverless, sync, and WASM database drivers

`1.0.0-rc.4` adds support for `@tursodatabase/serverless` and
`@tursodatabase/sync`, and updates `@tursodatabase/database` and
`@tursodatabase/database-wasm` to v0.6.0 with nested transactions.
The WASM integration also has a filesystem-free migrator.

### PostgreSQL proxy dialect config

In `1.0.0-rc.4`, `pg-proxy` passes the dialect config to the optional dialect
creator callback.

### SQL Server peer dependencies

In `1.0.0-beta.22`, `mssql` and `@types/mssql` become optional peer dependencies.
