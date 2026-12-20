# Queries and Runtime

## Relational queries

- [Relational Queries v1 removal](../SKILL.md#relational-queries-v1-removal)

### Empty relational filters
Version boundary: Changed in v1.0.0-rc.5

An `undefined` value in a relational `where` field throws. Use `EmptyFilter` for an intentionally omitted condition. A relation filter containing only empty conditions, including `{}`, is skipped. Use `true` to require a related row and `false` to require its absence.

```ts
import { EmptyFilter } from 'drizzle-orm/relations';

const authors = await db.query.users.findMany({
  where: { isActive: params.isActive ?? EmptyFilter, posts: true },
});
```

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### Relational query strategy and root config
Version boundary: Changed in v1.0.0-rc.5

The new default strategy for MySQL, PostgreSQL, CockroachDB, and SQL Server may make relation aliases unreachable from raw SQL in `where` and `orderBy`. Opt out per query with `db.query.posts.findMany({ strategy: 'basic' })`. The root config type is now `DBQueryConfigRoot`, replacing `DBQueryConfigWithComment` and containing root options such as `strategy`, `comment`, and `withCache`, subject to dialect support.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### Relational query caching
Version boundary: Changed in v1.0.0-rc.5

Caches using the `all` strategy (`global: true`) now include relational queries. Pass `withCache: false` to opt out per query.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### Empty relational query callbacks
Version boundary: Changed in v1.0.0-rc.5

Callback forms of relational `orderBy`, `extras`, and `RAW` now accept empty returns.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### Relational SQL builder return values
Version boundary: Changed in v1.0.0-rc.5

`relationsFilterToSQL` and `relationExtrasToSQL` now return `SQLChunk[] | undefined` in `.sql`, `relationsOrderToSQL` returns `SQLChunk[] | undefined` directly, and `getTableAsAliasSQL` returns `SQLChunk[]`. These functions accept a trailing collector array. `relationsOrderEntriesToSQL` takes `collectTo: SQLChunk[]` in place of `parts: SQL[]` and accepts `start?: number`. In `RelationsOrderSource`, `from` is now `SQLChunk[]` and `filters` is `SQLChunk[][]`. `relationToSQL` returns chunk arrays in `filter` and `joinCondition` and accepts `filterTo` and `joinConditionTo`. Wrap chunks in `new SQL(chunks)` before embedding them into `sql`. Direct interpolation renders them as a value list.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

## Schema definitions and SQL helpers

### Entity-level casing
Version boundary: Changed in v1.0.0-rc.1

Set casing on tables and views, including PostgreSQL materialized views, through `snakeCase` or `camelCase` from the dialect’s core module. To set casing for all entities in a schema, use `snakeCase.schema()` or `camelCase.schema()`.

```ts
import { snakeCase, text } from 'drizzle-orm/pg-core';

const users = snakeCase.table('users', { fullName: text() }); // full_name
```

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### View and SQL exports
Version boundary: Changed in v1.0.0-rc.5

Import `View` from `drizzle-orm/view` and `StringChunk` and `commonStringChunks` from `drizzle-orm/sql/common-chunks` when replacing imports from `drizzle-orm/sql/sql`. The two chunk exports also remain available from `drizzle-orm/sql`. `View` now takes a table-like object config as its type argument and has a typed `schema` property.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### Table and view unique names
Version boundary: Changed in v1.0.0-rc.5

`getTableUniqueName` omits the schema prefix for aliased tables and views. Entities without a schema no longer receive a `public.` prefix.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### CockroachDB array declarations
Version boundary: Changed in v1.0.0-rc.5

CockroachDB column builders now use the same array syntax as PostgreSQL, such as `column.array('[][]')` for two dimensions.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### PostgreSQL array utility imports
Version boundary: Changed in v1.0.0-rc.1

Import `makePgArray` and `parsePgArray` from `drizzle-orm/pg-core/array`.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### PostgreSQL array delimiters
Version boundary: Added in v1.0.0-rc.5

`makePgArray` and `parsePgArray` accept a custom delimiter. Drizzle uses the correct delimiters for `geometry`, `geography`, and `box` arrays so multiple elements survive the round trip.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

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

## Inserts, joins, and counts

### Insert from select
Version boundary: Changed in v1.0.0-rc.4

The fields selected by `db.insert(table).select(...)` can appear in a different order from the target columns. The selection can omit nullable columns and columns with defaults.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### Explicit insert columns
Version boundary: Added in v1.0.0-rc.5

Pass column keys as positional arguments after the table to specify the insert column list.

```ts
await db.insert(users, 'name', 'email').values([{ name: 'Ada', email: 'ada@example.com' }]);
```

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### SQLite runtime insert defaults
Version boundary: Changed in v1.0.0-rc.5

On SQLite inserts, `.$defaultFn(...)` now runs when a column also has `.default(...)`.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### Nullification of nested join results
Version boundary: Changed in v1.0.0-rc.5

Nested select join nullification now considers data from `SQL` fields.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### Synchronous SQLite counts
Version boundary: Added in v1.0.0-rc.4

On synchronous SQLite drivers, use `db.$count(users).sync()` to execute the count synchronously.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

## Prepared queries, raw results, and errors

### Prepared and raw query APIs
Version boundary: Removed in v1.0.0-rc.2 (`typings`) and v1.0.0-rc.4 (result mapping methods)

Prepared query builders no longer expose `typings`. The `PreparedQuery` interface drops `mapResult`, and PostgreSQL and SQLite raw queries drop both `mapResult` and `mapBatchResult`.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### Explicitly prepared `postgres-js` queries
Version boundary: Changed in 0.45.4

Calling `.prepare(name)` explicitly now uses a prepared query with `postgres-js`.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### Opt-in JIT mappers
Version boundary: Added in v1.0.0-rc.1

Enable JIT row mapping with `jit: true` in the `drizzle()` options. Preparing a query generates a mapper that subsequent executions reuse.

```ts
const db = drizzle({ ...config, jit: true });
const query = db.select().from(users).prepare();
```

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### Raw row modes and SQLite `get` results
Version boundary: Changed in v1.0.0-rc.5

Raw `db.execute()` and SQLite `db.all()` and `db.get()` support `objects` and `arrays` result modes. SQLite `db.get(sql)` is typed as a single result or `undefined` when no row matches.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### SQLite query errors
Version boundary: Changed in v1.0.0-rc.4

SQLite query failures now use `DrizzleQueryError` wrapping, except for `db.batch()`.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### Query parameters in errors
Version boundary: Changed in v1.0.0-rc.5

`DrizzleQueryError` omits query parameters by default. Set `paramsInErrors: true` in the `drizzle()` options to include them.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### MySQL iterators on non-streaming drivers
Version boundary: Changed in v1.0.0-rc.3

MySQL iterators fall back to regular queries when the driver cannot stream results.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### SQLcommenter query tags
Version boundary: Added in v1.0.0-beta.19

PostgreSQL and MySQL query builders accept a tag object or raw string through `.comment()` and append it to the SQL. Comments can only be used with unprepared queries.

```ts
await db.select().from(users).comment({ category: 'analytics' });
```

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

## Driver parsing and codecs

### Driver configuration and raw results
Version boundary: Changed in v1.0.0-rc.5 (MySQL connection options) and v1.0.0-rc.6 (driver parsing)

Rc.5 decouples column mapping from connection configuration and stops forcing `bigint` parameters in `bun-sql/mysql`, `mysql2`, and `singlestore`. In rc.6, raw `db.execute(sql...)` results honor driver configuration. Constructors stop forcing `client.options.bigint` for Bun SQL PostgreSQL and MySQL, installing transparent decoders for `postgres-js` and global type parsers for `neon-http` and `netlify-db`, and applying parser overrides to raw and other non-codec queries.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### Cast codecs and proxy parsing
Version boundary: Changed in v1.0.0-rc.5 and Removed in v1.0.0-rc.6

Rc.5 established `withCastCodecs` defaults of `false` for non-relational `getSQL()` and `true` for `toSQL()`. Rc.6 removes the switch and casts on selected columns, and removes the `drizzle_union` wrapper around set operations except in SingleStore. Mapped queries request lossless output per query, while raw `db.execute()` and `db.call()` use driver output. Proxy servers apply the corresponding exported override in their own callbacks.

- PostgreSQL and CockroachDB overrides include `nodePgRawTextTypes`, `nodePgDsqlRawTextTypes`, `neonServerlessRawTextTypes`, `neonHttpRawTextTypes`, `vercelPgRawTextTypes`, `netlifyDbRawTextTypes`, `nodeCockroachRawTextTypes`, `pgliteRawTextParsers`, `decodePostgresJsRawRows`, and `awsDataApiRawTextResultSetOptions`.
- MySQL and SingleStore overrides include `makeMySql2RawTextTypeCast`, `makeSingleStoreRawTextTypeCast`, `makePlanetscaleRawTextCast`, and `tidbRawTextDecoders`.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### Codecs for custom PostgreSQL columns
Version boundary: Changed in v1.0.0-rc.2

Custom columns use a codec only if explicitly selected, for example with a callback that reads the column configuration like `codec: (config) => config?.withTimeZone ? 'timestamptz' : 'timestamp'`. The PostGIS selectors `geometry` and `geometry:tuple` became `geometry(point)` and `geometry(point):tuple`.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### Client parsers and custom codecs
Version boundary: Changed in v1.0.0-rc.6

Built-in codecs handle predictable client output options such as `safeIntegers`, `intMode`, and `decimalNumbers`. Custom parsers still require matching codecs when they change the output of types Drizzle leaves to the client. Disable the codec's numeric-to-boolean normalization when a `mysql2` client's `typeCast` already returns a boolean for `tinyint(1)`.

```ts
import { refineCodecs } from 'drizzle-orm/codecs';
import { drizzle, mysql2Codecs } from 'drizzle-orm/mysql2';
import { createPool } from 'mysql2/promise';

const client = createPool({
  uri: process.env.DATABASE_URL,
  typeCast: (field, next) => {
    if (field.type === 'TINY' && field.length === 1) return field.string() === '1';
    return next();
  },
});
const db = drizzle({
  client,
  codecs: refineCodecs(mysql2Codecs, { boolean: { normalize: undefined } }),
});
```

For `postgres-js`, start from `postgresJsCodecs(client)`. Set `normalize` and `normalizeArray` to `undefined` when the parser already returns the final shape, or use `arrayCompatNormalize` to adapt array elements. If the driver expects a different parameter shape, set `normalizeParam` and use `arrayCompatNormalizeInput` for arrays. In `postgres.js` 4, use `client.typed(...)` for tuple-valued elements in that input normalizer so they are serialized as elements of the chosen type.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### PostgreSQL codecs for JSON values
Version boundary: Changed in v1.0.0-rc.5

Generic PostgreSQL codecs now contain only in-JSON codecs. For `bytea` inside JSON, the codec decodes PostgreSQL's native hex output and the generated SQL no longer adds a Base64 encoding cast.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### `postgres-js` JSON and temporal parameters
Version boundary: Changed in v1.0.0-rc.5 (JSON) and v1.0.0-rc.6 (temporal serializers)

In rc.5, remove manual `JSON.stringify()` workarounds in raw SQL and raw driver calls to avoid double stringification. In Drizzle `sql` templates, wrap a JSON array with `sql.param(jsonArrayValue)` to pass it as one parameter. In rc.6, Drizzle still replaces client-wide serializers for `timestamptz`, `timestamp`, `date`, `time`, and their arrays, including user-configured serializers. It sends `Date` values as ISO strings and passes strings through unchanged for the server to parse.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### SQLite integer decoding in mapped queries
Version boundary: Changed in v1.0.0-rc.6

SQLite integer-based codecs, including boolean and both timestamp modes, accept numbers, bigints, and integer strings regardless of the driver's safe-integer setting. Mapped queries on `better-sqlite3`, `node-sqlite`, `bun-sqlite`, the three `tursodatabase` drivers, `effect-sqlite-node`, and `effect-sqlite-bun` request integers as bigints. This preserves integers past the safe range in `numeric` fields and makes integer `sql` fields without `.mapWith()` return bigints on those drivers.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### Column types limited by driver output
Version boundary: Changed in v1.0.0-rc.6

Drizzle throws a driver-specific unsupported-column error when a driver has already lost data. Restrictions in the release include the following.

- PostgreSQL and CockroachDB text decoders require ISO `DateStyle` for temporal values.
- String-mode `timestamptz` is unsupported with `bun-sql/postgres`, `effect-postgres`, `effect-pglite`, `aws-data-api/pg`, and `postgres/aurora` because the session offset is lost. `effect-pglite` also has a process-local-time limitation for `timestamp`.
- With `effect-postgres`, `macaddr`, `macaddr8`, `enum[]`, `geometry`, `vector`, `halfvec`, and `sparsevec` have corrupted text output. `point`, `line`, `bit`, `interval[]`, and multidimensional arrays fail in the driver.
- `aws-data-api/pg` and `postgres/aurora` lose the offset for `timetz` and return `bytea[]` as empty. `node-mssql` lacks string-mode `decimal` and `numeric` support and cannot preserve bigint-mode values past the safe range.
- `d1`, `sql-js`, `expo-sqlite`, `op-sqlite`, `durable-sqlite`, `sqlite-cloud`, `effect-d1`, and `effect-sqlite-do` cannot preserve `numeric` integers past the safe range. Such values fail in the driver with `libsql` and `effect-libsql` when `intMode: 'number'`.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### Driver precision and date handling
Version boundary: Changed in v1.0.0-rc.6

Where Drizzle decodes driver output as returned, these driver quirks carry through to results.

- `mysql2`, `singlestore`, and `planetscale-serverless` round `float` to six significant digits. So does `bun-sql/mysql` when the query has no bound parameters.
- `aws-data-api/pg` and `postgres/aurora` cut `time` to milliseconds, drop BC from fractional timestamps, and drop null array elements.
- `effect-pglite` returns BC dates as invalid dates and reads years 1–99 of `timestamptz` as 19xx.
- `bun-sql/postgres` returns infinity dates and timestamps as invalid `Date` objects in date mode or `'infinity'` and `'-infinity'` in string mode.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

## Set-operation codecs

### Codecs in PostgreSQL and MySQL set operations
Version boundary: Changed in v1.0.0-rc.4

Drizzle decodes a result field only when the left side has a codec, choosing the combined type’s codec when both sides have codecs and keeping the left codec otherwise. The database’s own conversion to the combined type may be lossy.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### Set-operation result codecs
Version boundary: Changed in v1.0.0-rc.6

Set operations decode fields with the left side's codec in PostgreSQL, CockroachDB, SQL Server, and SingleStore, and with the combined type's codec in MySQL and SQLite. A SQLite union of `blob` and bigint-valued `numeric` fields decodes each row according to its storage class.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

## Driver setup and transactions

### Netlify DB driver
Version boundary: Added in 0.45.3

Install `@netlify/db` and import `drizzle` from `drizzle-orm/netlify-db`. Calling `drizzle()` without arguments reads `NETLIFY_DB_URL` and `NETLIFY_DB_DRIVER`.

```bash
npm i @netlify/db
```

```typescript
import { drizzle } from 'drizzle-orm/netlify-db';

const db = drizzle();
const result = await db.execute('select 1');
```

You can also pass a connection URL with `drizzle(process.env.DATABASE_URL)` or control the driver by supplying your own client with `drizzle({ client: netlifyDbClient })`.

Source: <https://github.com/drizzle-team/drizzle-orm/releases/tag/0.45.3>

### Effect version and PostgreSQL API
Version boundary: Changed in v1.0.0-rc.1 (Effect v4 beta) and v1.0.0-rc.4 (minimum beta and PostgreSQL API)

`effect-schema` and `effect-postgres` require Effect v4 beta, bumped to `4.0.0-beta.83` in rc.4. In rc.4, import `EffectDrizzlePgConfig` from `drizzle-orm/pg-core/effect/utils` and expect the raw driver response from `db.execute()` with `@effect/sql-pg`.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### Additional Effect SQL drivers
Version boundary: Added in v1.0.0-rc.4

Drizzle supports `@effect/sql-pglite`, `@effect/sql-sqlite-node`, `@effect/sql-sqlite-bun`, `@effect/sql-sqlite-do`, `@effect/sql-sqlite-wasm`, `@effect/sql-libsql`, `@effect/sql-d1`, and `@effect/sql-mysql2`.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### Effect MySQL and Bun SQLite client requirements
Version boundary: Changed in v1.0.0-rc.6

`effect-mysql2`'s `make` requires clients created with `dateStrings: true` in `poolConfig` or `?dateStrings=true` in the URL, and rejects `decimalNumbers: true`. `bun-sql/sqlite`'s `drizzle()` requires supplied `SQL` clients to enable `safeIntegers: true` or `bigint: true`.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### SQL Server peer dependencies
Version boundary: Changed in v1.0.0-beta.22

`mssql` and `@types/mssql` are optional peer dependencies.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### Expo SQLite async driver
Version boundary: Added in v1.0.0-rc.5

Import `drizzle` from `drizzle-orm/expo-sqlite/async` to use the async Expo SQLite driver.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### OP SQLite driver version and transactions
Version boundary: Changed in v1.0.0-rc.5

The integration moves to OP SQLite v17 and handles transactions asynchronously.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### Turso driver and migrator support
Version boundary: Added in v1.0.0-rc.4

Drizzle adds support for `@tursodatabase/serverless` and `@tursodatabase/sync`. It updates `@tursodatabase/database` and `@tursodatabase/database-wasm` to v0.6.0 with nested transaction support and adds a filesystem-free migrator for the WASM driver.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### Transaction configuration by driver
Version boundary: Changed in v1.0.0-rc.5

PostgreSQL gains transaction snapshot support. Effect PostgreSQL and Turso database drivers accept transaction configuration, `bun-sql/mysql` accepts `isolationLevel`, and `libsql` and `tidb` have partial support. Effect SQLite and Effect MySQL drop transaction configuration because their drivers lack support. Unsupported transaction settings throw explicitly.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### Replica routing
Version boundary: Changed in v1.0.0-rc.5

With `withReplicas`, every query goes to the primary by default. Call `db.$replica` explicitly to query a replica.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

## Proxy executors and dialects

### PostgreSQL proxy dialect config
Version boundary: Changed in v1.0.0-rc.4

The optional dialect creator callback in `pg-proxy` receives the dialect configuration.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### SQLite proxy executors
Version boundary: Changed in v1.0.0-rc.5

Pass a `SqliteProxyExecutors` object with required `run`, `all`, and `get` handlers and an optional `batch` handler in place of the old callbacks. Handlers return their results directly. `all` and `get` receive `rowMode: 'array' | 'object'`, with array-mode `all` replacing `values`. Batch items carry their own row mode and their results must match the corresponding handlers' return types. `SqliteRemoteDatabase` now takes a `TRunResult` type argument inferred from `run`.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>
