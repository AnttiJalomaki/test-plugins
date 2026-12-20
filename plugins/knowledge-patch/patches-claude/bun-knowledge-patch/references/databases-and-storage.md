# Databases and storage

- [SQL adapters and query construction](#sql-adapters-and-query-construction)
- [PostgreSQL connections and queries](#postgresql-connections-and-queries)
- [MySQL and MariaDB](#mysql-and-mariadb)
- [SQLite databases and statements](#sqlite-databases-and-statements)
- [Redis, Valkey, and pub/sub](#redis-valkey-and-pubsub)
- [S3 objects and transfers](#s3-objects-and-transfers)
- [Credential storage](#credential-storage)

Related topics

- [TLS and certificates](http-and-networking.md#tls-and-certificates)

## SQL adapters and query construction

### Tagged PostgreSQL query calls
Version boundary: Changed in Bun 1.2.3

Execute queries with a tagged template, or call `sql.unsafe(query)` explicitly to execute a raw SQL string. A plain query call such as `sql("SELECT 1")` throws `ERR_POSTGRES_NOT_TAGGED_CALL`.

Source: <https://bun.sh/blog/bun-v1.2.3#sql-must-be-called-as-a-tagged-template-literal>

### Nested PostgreSQL query fragments
Version boundary: Changed in Bun 1.2.3

Interpolate a tagged SQL fragment into another tagged query to compose the queries and their bound parameters.

```ts
import { sql } from "bun"

const filter = sql`WHERE id = ${42}`
const users = await sql`SELECT * FROM users ${filter}`
```

Source: <https://bun.sh/blog/bun-v1.2.3#fixed-sql-template-literal-fragments>

### Dynamic SQL columns and lists
Version boundary: Added in Bun 1.2.5

Pass column names after an object to select keys for an `INSERT` or `UPDATE SET`. An `UPDATE SET` can also use all keys via `sql(user)`, and `IN` can take an array of values or one selected property from an array of objects.

```js
const { sql } = Bun;
const user = { id: 1, name: "Ada", email: "ada@example.com" };

await sql`INSERT INTO users ${sql(user, "name", "email")}`;
await sql`UPDATE users SET ${sql(user, "name", "email")} WHERE id = ${user.id}`;
await sql`SELECT * FROM users WHERE id IN ${sql([1, 2, 3])}`;
await sql`SELECT * FROM users WHERE id IN ${sql([{ id: 1 }, { id: 2 }], "id")}`;
```

Source: <https://bun.sh/blog/bun-v1.2.5#dynamic-column-support-in-bun-sql>

### TypeScript overloads for SQL inserts
Version boundary: Changed in Bun 1.2.13

Bun SQL's TypeScript declarations support `sql(user)` for a row object and column selection with `sql(user, "name")` or `sql(users, "name")` for one or more rows in an `INSERT`.

Source: <https://bun.sh/blog/bun-v1.2.13>

### MySQL and MariaDB in Bun.SQL
Version boundary: Added in Bun 1.2.21

Pass a `mysql://` URL or an options object with `adapter: "mysql"` to `SQL` for either MySQL or MariaDB.

```js
import { SQL } from "bun";

const db = new SQL("mysql://user:password@127.0.0.1:3306/app");
console.log(await db`SELECT 1 AS value`);
```

Source: <https://bun.sh/blog/bun-v1.2.21>

### SQLite in Bun.SQL
Version boundary: Added in Bun 1.2.21

Pass `":memory:"` to `SQL` for an in-memory database or a URL such as `sqlite://path/to/db.sqlite` for a file. Interpolate `SQL.values(rows)` after `VALUES` for a multi-row insert.

```js
import { SQL } from "bun";

const db = new SQL(":memory:");
await db`CREATE TABLE users (name TEXT)`;
await db`INSERT INTO users (name) VALUES ${SQL.values([["Ada"], ["Lin"]])}`;
```

Source: <https://bun.sh/blog/bun-v1.2.21>

### Bun.SQL error classes
Version boundary: Added in Bun 1.2.21

Check errors with `instanceof` against `Bun.SQL.PostgresError`, `Bun.SQL.SQLiteError`, or `Bun.SQL.MySQLError`. All three extend `Bun.SQL.SQLError`, which can be used to catch errors across adapters.

Source: <https://bun.sh/blog/bun-v1.2.21>

### Database defaults and columns in SQL inserts
Version boundary: Changed in Bun 1.3.6

In an `INSERT`, the object helper `sql({ id, foo: undefined })` omits `foo`, allowing the database to apply its default. For bulk inserts, the helper includes columns found only in later rows, such as `bar` in `sql([{ foo: "a" }, { foo: "b", bar: "c" }])`.

Source: <https://bun.sh/blog/bun-v1.3.6>

### UTC decoding for SQL timestamps
Version boundary: Changed in Bun 1.4.0

`Bun.sql` interprets MySQL `DATETIME` and `TIMESTAMP` and PostgreSQL `timestamp` read through `.simple()` as UTC. Remove compensating local offset corrections.

Source: <https://bun.sh/blog/bun-v1.4>

### Query cancellation
Version boundary: Changed in Bun 1.4.4

`query.cancel()` asks PostgreSQL to cancel a running query, which rejects with the server's error. Unsent queries are suppressed and reject with `ERR_POSTGRES_QUERY_CANCELLED`, `ERR_MYSQL_QUERY_CANCELLED` or `ERR_SQLITE_QUERY_CANCELLED` for the respective adapter. A running MySQL or MariaDB query still runs to completion.

Source: <https://bun.com/blog/bun-v1.4.4>

### SQL column name transforms
Version boundary: Added in Bun 1.4.4

`SQL.camel`, `SQL.pascal` and `SQL.kebab` convert column names in both directions. `SQL.toCamel` only transforms result names and `SQL.fromCamel` only transforms names passed to `sql()` helpers. Pascal and kebab case have the same variants, and you can supply custom `from` and `to` functions.

```js
const sql = new Bun.SQL({ column: Bun.SQL.camel });
```

Source: <https://bun.com/blog/bun-v1.4.4>

### SQL result metadata
Version boundary: Added in Bun 1.4.4

Results expose `columns` and `statement`. PostgreSQL, MySQL and MariaDB report column metadata from the server, so `result.columns` can distinguish different SQL types that produce the same JavaScript value, such as PostgreSQL `jsonb` and `text[]`. `affectedRows` on PostgreSQL and SQLite now counts rows written and is `0` for a `SELECT`.

Source: <https://bun.com/blog/bun-v1.4.4>

### Database pools during hot reload
Version boundary: Changed in Bun 1.4.4

Under `bun --hot`, creating a new `SQL` instance with the same settings after a reload reuses the previous PostgreSQL or MySQL connections.

Source: <https://bun.com/blog/bun-v1.4.4>

### SQL connection options
Version boundary: Changed in Bun 1.4.4

PostgreSQL `channelBinding` accepts `"disable"` (default), `"prefer"` and `"require"`, also via `?channel_binding=` or `PGCHANNELBINDING`. On PostgreSQL, MySQL and MariaDB, `tls.checkServerIdentity(hostname, cert)` replaces the built-in hostname check and raises SSL modes below `verify-ca` to `verify-full`. MySQL and MariaDB accept `foundRows: true` or `?foundRows=true` to count matched rows in `affectedRows` for an `UPDATE`.

PostgreSQL and MySQL URLs accept `connect_timeout`, `idle_timeout`, `max_lifetime` and `max`. PostgreSQL URLs also accept libpq keys `host`, `port`, `user`, `password`, `dbname`, `sslrootcert`, `sslcert`, `sslkey` and `sslpassword`. Bun reads `PGAPPNAME`, `PGOPTIONS` and `PGCONNECT_TIMEOUT` for PostgreSQL, and no longer reads the generic `PASSWORD` variable. Use `PGPASSWORD`, `MYSQL_PASSWORD`, the URL or the `password` option instead.

Source: <https://bun.com/blog/bun-v1.4.4>

### SQL template literals and loose transpilation
Version boundary: Changed in Bun 1.4.4

`Bun.SQL` throws a `TypeError` for tagged SQL templates compiled in Babel's or swc's loose mode. Disable loose mode for template literals.

Source: <https://bun.com/blog/bun-v1.4.4>

## PostgreSQL connections and queries

### Multi-statement PostgreSQL queries
Version boundary: Added in Bun 1.2.3

Call ``await sql`SELECT 1; SELECT 2;`.simple()`` to run multiple statements in one round trip using PostgreSQL's simple query protocol. Simple queries cannot bind parameters with `${value}`. If you need parameters, you must execute separate statements.

Source: <https://bun.sh/blog/bun-v1.2.3#simple-multi-statement-queries>

### Configurable PostgreSQL prepared statements
Version boundary: Added in Bun 1.2.3

Pass `prepare: false` in the connection options to disable prepared statements, as in `new Bun.SQL({ url: "postgres://localhost/mydb", prepare: false })`. This can be used with PgBouncer in transaction mode.

Source: <https://bun.sh/blog/bun-v1.2.3#prepare-false-configurable-prepared-statements>

### PostgreSQL array results
Version boundary: Changed in Bun 1.2.3

Bun SQL can read PostgreSQL arrays of types such as integers, text, dates, and timestamps. SQL `NULL` elements become JavaScript `null`, so `` await sql`SELECT ARRAY[1, NULL]::integer[] AS items` `` returns a row with `items: [1, null]`.

Source: <https://bun.sh/blog/bun-v1.2.3#improved-arrays-support-in-bun-sql>

### PostgreSQL numeric results in binary format
Version boundary: Changed in Bun 1.2.3

Bun SQL always returns PostgreSQL `numeric` values as strings in binary format. For example, `SELECT 1.23::numeric` returns the value `"1.23"`.

Source: <https://bun.sh/blog/bun-v1.2.3#fixed-binary-numeric-values-in-bun-sql>

### PostgreSQL binary values and custom types
Version boundary: Changed in Bun 1.2.4

Bun’s PostgreSQL client handles binary data such as `bytea` and custom type OIDs in query results.

Source: <https://bun.sh/blog/bun-v1.2.4#fixed-binary-data-types-in-postgresql>

### PostgreSQL over Unix sockets
Version boundary: Added in Bun 1.2.6

Pass the full socket path, as in `new Bun.SQL({ path: "/tmp/.s.PGSQL.5432", user: "postgres", database: "mydb" })`. If you pass a directory such as `path: "/tmp"`, Bun appends `/.s.PGSQL.{port}`.

Source: <https://bun.sh/blog/bun-v1.2.6#connect-to-postgresql-via-unix-sockets-with-bun-sql>

### PostgreSQL connection parameters
Version boundary: Changed in Bun 1.2.6

Set a PostgreSQL runtime parameter such as `search_path` by appending `?search_path=information_schema` to the connection URL or by calling `new Bun.SQL(url, { connection: { search_path: "information_schema" } })`.

Source: <https://bun.sh/blog/bun-v1.2.6#bun-sql-query-parameter-options>

### PostgreSQL connection flushing
Version boundary: Changed in Bun 1.2.11

Bun's PostgreSQL client now implements `sql.flush()`, so you can explicitly flush the connection through the client.

Source: <https://bun.sh/blog/bun-v1.2.11>

### PostgreSQL connection at startup
Version boundary: Added in Bun 1.2.19

With `DATABASE_URL` set, run `bun --sql-preconnect index.js` to have Bun attempt a PostgreSQL connection before application code runs. If the attempt fails, the application continues and Bun retries on the first query.

Source: <https://bun.sh/blog/bun-v1.2.19>

### Typed PostgreSQL array parameters
Version boundary: Added in Bun 1.2.23

Pass the PostgreSQL element type as the second argument to `sql.array(values, type)`, as in `` await sql`SELECT ${sql.array([1, 2], "INTEGER")} AS numbers` ``. The helper also works in SQL object notation and accepts objects as elements of a `JSONB` array.

Source: <https://bun.sh/blog/bun-v1.2.23>

### PostgreSQL parameter limit error
Version boundary: Changed in Bun 1.3.11

A `bun:sql` PostgreSQL query with more than 65,535 parameters now throws a `PostgresError` with code `ERR_POSTGRES_TOO_MANY_PARAMETERS`.

Source: <https://bun.sh/blog/bun-v1.3.11>

### PostgreSQL connection settings
Version boundary: Changed in Bun 1.4.0

`Bun.sql` now honors `PGSSLMODE`, with the URL's `sslmode` taking precedence and `ssl` and `ssl-mode` accepted as aliases. `tls: { caFile }` enables verification like `ca`, and `connectionTimeout` bounds the entire handshake.

Source: <https://bun.sh/blog/bun-v1.4>

### PostgreSQL infinite date values
Version boundary: Changed in Bun 1.4.0

For PostgreSQL `date`, `timestamp`, and `timestamptz`, `Bun.sql` decodes `infinity` and `-infinity` to the numbers `Infinity` and `-Infinity`. Check for these before calling `Date` methods.

Source: <https://bun.sh/blog/bun-v1.4>

### PostgreSQL bytea parameter types
Version boundary: Changed in Bun 1.4.3

Binding a `number[]`, a plain object, or a `Date` to a PostgreSQL `bytea` parameter in `Bun.SQL` rejects with a `TypeError`. Strings, buffers, and typed arrays are accepted.

Source: <https://bun.com/blog/bun-v1.4.3>

### PostgreSQL commit rollbacks
Version boundary: Changed in Bun 1.4.3

If a `sql.begin()` callback catches a failed PostgreSQL query and the server rolls back the transaction when Bun tries to commit, `sql.begin()` rejects with `ERR_POSTGRES_COMMIT_ROLLED_BACK`.

Source: <https://bun.com/blog/bun-v1.4.3>

### PostgreSQL COPY streams
Version boundary: Added in Bun 1.4.4

Use `query.writable()` with `COPY ... FROM STDIN` and `query.readable()` with `COPY ... TO STDOUT`. Both use Web Streams with backpressure. Executing these COPY commands as ordinary queries without a stream rejects with `ERR_POSTGRES_COPY_NOT_SUPPORTED`.

```js
const output = await sql`COPY (SELECT 1) TO STDOUT`.readable();
```

Source: <https://bun.com/blog/bun-v1.4.4>

### PostgreSQL array parameters
Version boundary: Added in Bun 1.4.4

Bind JavaScript arrays or an `Int32Array` directly when PostgreSQL expects a built-in array type, including JavaScript arrays with nested arrays or `null` elements.

```js
await sql`SELECT ${[1, 2, null]}::int4[]`;
```

Source: <https://bun.com/blog/bun-v1.4.4>

## MySQL and MariaDB

### MySQL write result metadata
Version boundary: Added in Bun 1.2.22

Read `result.affectedRows` from the MySQL query result to get the number of rows changed. For an insert, `result.lastInsertRowid` gives the ID of the last inserted row.

Source: <https://bun.sh/blog/bun-v1.2.22>

### MySQL integer and bit column results
Version boundary: Changed in Bun 1.2.22

Bun decodes `TINYINT` as a JavaScript number and `BIT(1)` as a boolean. With the binary protocol, it decodes `BIT(N)` for `N > 1` as a number.

Source: <https://bun.sh/blog/bun-v1.2.22>

### TLS connections for MySQL
Version boundary: Added in Bun 1.2.22

Pass the `tls` option to the `Bun.SQL` constructor to connect to MySQL over TLS. The option works the same way as for the PostgreSQL adapter.

Source: <https://bun.sh/blog/bun-v1.2.22>

### MySQL native password authentication
Version boundary: Changed in Bun 1.2.22

The MySQL adapter handles `mysql_native_password` and authentication switching.

Source: <https://bun.sh/blog/bun-v1.2.22>

### MySQL binary query results
Version boundary: Changed in Bun 1.3.6

The Bun SQL MySQL driver returns `Buffer` values for `BINARY`, `VARBINARY`, and `BLOB` columns.

Source: <https://bun.sh/blog/bun-v1.3.6>

### MySQL text columns with binary collations
Version boundary: Changed in Bun 1.3.7

The Bun SQL MySQL driver returns strings for `VARCHAR`, `CHAR`, and `TEXT` columns with binary collations such as `utf8mb4_bin`.

Source: <https://bun.sh/blog/bun-v1.3.7>

### MySQL query results from compatible databases
Version boundary: Changed in Bun 1.3.12

The `Bun.SQL` MySQL adapter handles legacy EOF packets from MySQL-compatible servers without `CLIENT_DEPRECATE_EOF`, so SELECT queries can return rows from servers such as StarRocks, TiDB, and SingleStore.

Source: <https://bun.sh/blog/bun-v1.3.12>

### MariaDB JSON decoding
Version boundary: Changed in Bun 1.4.0

With MariaDB 10.5 or later, `Bun.sql` returns parsed values for `JSON` columns and JSON function results such as `JSON_OBJECT()` and `JSON_EXTRACT()`. Remove the extra `JSON.parse()` on those results.

Source: <https://bun.sh/blog/bun-v1.4>

## SQLite databases and statements

### SQLite row mapping to classes
Version boundary: Added in Bun 1.2

Call `db.query("SELECT * FROM users").as(User).all()` to receive rows with the `User` prototype and column values assigned as properties. Constructors, default field initializers, and private fields are unsupported.

Source: <https://bun.sh/blog/bun-v1.2#orm-less-object-mapping>

### SQLite integer precision per statement
Version boundary: Added in Bun 1.2

Use `db.query("SELECT id FROM users").safeIntegers(true)` to read SQLite integers as `bigint` for one statement. Use `new Database("app.db", { safeIntegers: true })` to enable it for the database connection.

Source: <https://bun.sh/blog/bun-v1.2#bigint-support>

### SQLite deserialization options
Version boundary: Changed in Bun 1.2.6

Pass database settings as the second argument to `Database.deserialize()` from `bun:sqlite`. For example, `Database.deserialize(bytes, { readonly: true, strict: true, safeIntegers: true })` applies all three settings as the database opens.

Source: <https://bun.sh/blog/bun-v1.2.6#improved-database-deserialize-in-bun-sqlite>

### Custom SQLite library load failures
Version boundary: Changed in Bun 1.2.10

Bun handles failures to load a custom SQLite shared library without crashing the process.

Source: <https://bun.sh/blog/bun-v1.2.10#fixed-error-handling-for-overriding-sqlite>

### SQLite statement column types
Version boundary: Added in Bun 1.2.17

Call `stmt.get()` to populate the statement before reading either property. `stmt.declaredTypes` reports the schema types, with `null` for expressions without a declared type, while `stmt.columnTypes` reports the types of the values in the first result row.

```js
import { Database } from "bun:sqlite";

const stmt = new Database(":memory:").query("SELECT 1 AS value");
stmt.get();
console.log(stmt.declaredTypes, stmt.columnTypes);
```

Source: <https://bun.sh/blog/bun-v1.2.17>

### SQLite transaction callback types
Version boundary: Changed in Bun 1.2.20

In `bun:sqlite`, the callable returned by `db.transaction(fn)` uses the parameter and return types of `fn`.

Source: <https://bun.sh/blog/bun-v1.2.20>

### Named SQLite parameters in `Bun.sql`
Version boundary: Added in Bun 1.4.0

`sql.unsafe()` and `sql.file()` accept named parameter objects on SQLite connections. Keep the `:`, `$`, or `@` prefix in each key unless the connection sets `strict: true`.

```js
const db = new Bun.SQL(":memory:");
const rows = await db.unsafe("SELECT :id AS id", { ":id": 1 });
```

Source: <https://bun.sh/blog/bun-v1.4>

### Statement lifetime when closing a SQLite database
Version boundary: Changed in Bun 1.4.0

In `bun:sqlite`, `db.close()` finalizes every `db.query()` statement, including uncached statements. Statements from `db.prepare()` remain usable until finalized, and `db.close(true)` finalizes those too.

Source: <https://bun.sh/blog/bun-v1.4>

### `node:sqlite` compatibility
Version boundary: Changed in Bun 1.4.0

`node:sqlite`, introduced in Bun 1.3.2, supports `DatabaseSync`, `StatementSync`, `backup()`, sessions and changesets, user-defined scalar, aggregate, and window functions, and the authorizer callback. The SQLite version is in `process.versions.sqlite`, and Apple's system SQLite on macOS omits some features.

```js
import { DatabaseSync } from "node:sqlite";
const db = new DatabaseSync(":memory:");
console.log(db.prepare("SELECT 1 AS n").get());
```

Source: <https://bun.sh/blog/bun-v1.4>

### Generic SQLite error codes
Version boundary: Changed in Bun 1.4

`bun:sqlite` sets `error.code` to `SQLITE_ERROR` for generic SQLite errors, including query syntax errors and unknown tables or columns.

Source: <https://bun.sh/blog/bun-v1.4>

### SQLite user-defined functions and aggregates
Version boundary: Added in Bun 1.4.4

`bun:sqlite` supports user-defined scalar and aggregate functions with `varargs`, `deterministic`, `directOnly` and `safeIntegers` options. Supply `inverse` to use an aggregate as a window function. Function errors propagate to the `get()`, `all()` or `run()` call that ran the query.

Source: <https://bun.com/blog/bun-v1.4.4>

### SQLite update hooks and statement metadata
Version boundary: Added in Bun 1.4.4

`bun:sqlite` supports update hooks. `stmt.reader` indicates a statement returns rows, while `stmt.readonly` indicates it has no direct database writes. Libraries can identify the database class with `db[Symbol.for("sqlite-type")] === "bun:sqlite"`.

Source: <https://bun.com/blog/bun-v1.4.4>

### SQLite write counts and errors
Version boundary: Changed in Bun 1.4.4

In `bun:sqlite`, `changes` counts only the rows written by the statement itself, excluding trigger writes, foreign-key cascades and FTS5 shadow tables. For multiple statements passed to `db.run()` or `db.exec()`, the first runtime error is thrown and the remaining statements are skipped.

Source: <https://bun.com/blog/bun-v1.4.4>

### Reserved SQLite column names in `ALTER TABLE`
Version boundary: Changed in Bun 1.4.5

SQLite 3.54 rejects `ALTER TABLE` operations that add, rename, or drop a column named `rowid`, `oid`, or `_rowid_`. Bun bundles SQLite 3.54.1 and uses the system SQLite on macOS.

Source: <https://bun.sh/blog/bun-v1.4.5>

### SQLite authorizer callbacks for column defaults
Version boundary: Changed in Bun 1.4.5

The `setAuthorizer()` callback in Bun's bundled SQLite 3.54.1 now runs for functions used in `DEFAULT` expressions.

Source: <https://bun.sh/blog/bun-v1.4.5>

### SQLite backups, paths, and builds
Version boundary: unversioned, documented as of 2026-12-20

`node:sqlite` `backup()` blocks the event loop until the copy completes, and database paths passed as a `Buffer` or `Uint8Array` must be valid UTF-8 to avoid `ERR_INVALID_ARG_VALUE`. `loadExtension()` requires a full SQLite build, as do `createSession()` and `applyChangeset()` on older macOS releases.

Select a full build with `require("bun:sqlite").Database.setCustomSQLite(path)` before opening a database.

Source: <https://bun.sh/docs/runtime/nodejs-compat>

## Redis, Valkey, and pub/sub

### Experimental Redis and Valkey client
Version boundary: Added in Bun 1.2.9

From `bun`, import `redis` for the experimental built-in Redis and Valkey client that reads `REDIS_URL`, or import `RedisClient` to configure a separate client with `new RedisClient(url, options)`. For commands without a wrapper, call `redis.send(command, args)`.

Source: <https://bun.sh/blog/bun-v1.2.9#bun-redis-is-bun-s-builtin-redis-client>

### Redis client idle timeout
Version boundary: Changed in Bun 1.2.10

Bun's Redis client defaults to an idle timeout of `0`, which disables idle expiration. The previous default was 30 seconds.

Source: <https://bun.sh/blog/bun-v1.2.10#fixed-connection-close-error-in-redis-client>

### Binary values from Redis
Version boundary: Added in Bun 1.2.13

Use `await redis.getBuffer("image")` on the `redis` client imported from `bun` to retrieve a binary value as `Uint8Array | null`.

Source: <https://bun.sh/blog/bun-v1.2.13>

### Multiple Redis keys in TypeScript
Version boundary: Changed in Bun 1.2.16

The TypeScript declaration for `RedisClient.del()` accepts one or more keys as separate arguments, as in `await client.del("first", "second")`.

Source: <https://bun.sh/blog/bun-v1.2.16>

### Redis database selection in the connection URL
Version boundary: Added in Bun 1.2.22

Put the database number in the Redis URL path. For example, `new RedisClient("redis://localhost:6379/2")` selects database 2 without a separate `SELECT` command.

Source: <https://bun.sh/blog/bun-v1.2.22>

### Redis publish and subscribe
Version boundary: Added in Bun 1.2.23

Register a channel callback with `subscribe(channel, callback)` and send messages with `publish(channel, message)`. The subscriber callback receives the message first and the channel second.

```js
import { RedisClient } from "bun";

const subscriber = new RedisClient("redis://localhost:6379");
const publisher = new RedisClient("redis://localhost:6379");
await subscriber.connect();
await publisher.connect();
await subscriber.subscribe("updates", (message, channel) => {
  console.log(channel, message);
});
await publisher.publish("updates", "ready");
```

Source: <https://bun.sh/blog/bun-v1.2.23>

### Redis connection URL validation
Version boundary: Changed in Bun 1.3.1

`Bun.RedisClient` throws on invalid connection URL parameters such as an out-of-range port. Previously, it could silently fall back to `localhost:6379`.

Source: <https://bun.sh/blog/bun-v1.3.1>

### Valkey response nesting limit
Version boundary: Changed in Bun 1.3.11

Bun's Valkey RESP parser now limits aggregate responses to 128 levels of nesting.

Source: <https://bun.sh/blog/bun-v1.3.11>

### Reconnect an existing Redis client
Version boundary: Changed in Bun 1.3.14

Call `client.connect()` on the same `Bun.RedisClient` after `close()`, a fatal socket error, or exhausted reconnection attempts. It resets the connection state and performs the handshake again.

Source: <https://bun.sh/blog/bun-v1.3.14>

### Redis certificate hostname verification
Version boundary: Changed in Bun 1.3.14

For `rediss://` connections, `RedisClient` verifies the certificate against the URL host. A hostname mismatch rejects the first command with `ERR_TLS_CERT_ALTNAME_INVALID`.

Source: <https://bun.sh/blog/bun-v1.4>

## S3 objects and transfers

### S3 files as HTTP responses
Version boundary: Added in Bun 1.2

In a `Bun.serve()` handler, returning `new Response(Bun.s3.file("assets/favicon.ico"))` sends a 302 redirect to a presigned URL. The client downloads the object directly from S3.

Source: <https://bun.sh/blog/bun-v1.2#using-bun-serve>

### S3 storage classes
Version boundary: Added in Bun 1.2.1

The built-in S3 client accepts `storageClass` to select an object's storage tier. When passed to an S3 file's `presign()` method, the option appears as `x-amz-storage-class` in the URL.

```js
const url = Bun.s3.file("credentials-test").presign({
  expiresIn: 10,
  storageClass: "GLACIER_IR",
})
```

Source: <https://bun.sh/blog/bun-v1.2.1#s3-storage-class-support>

### Virtual-hosted-style S3 endpoints
Version boundary: Added in Bun 1.2.3

Set `virtualHostedStyle: true` in the `S3Client` options to use the bucket name in the hostname. You can set `bucket: "my-bucket"` or pass an `endpoint` that already includes the bucket, such as `https://my-bucket.s3.us-east-1.amazonaws.com`.

Source: <https://bun.sh/blog/bun-v1.2.3#support-for-virtual-hosted-style-s3-endpoints>

### S3 object listing and pagination
Version boundary: Added in Bun 1.2.9

`S3Client.list()` uses `ListObjectsV2` and accepts filters such as `prefix` and page limits such as `maxKeys`. With a configured `client`, read objects from `contents` and pass `nextContinuationToken` as `continuationToken` to fetch the next page.

```js
const options = { bucket: "my-bucket", prefix: "uploads/", maxKeys: 100 };
const page = await client.list(options);
for (const { key, size } of page.contents ?? []) console.log(key, size);
if (page.nextContinuationToken) {
  const next = await client.list({ ...options, continuationToken: page.nextContinuationToken });
  console.log(next.contents);
}
```

Source: <https://bun.sh/blog/bun-v1.2.9#list-objects-with-bun-s3client>

### Wait for an S3 multipart upload part
Version boundary: Changed in Bun 1.2.18

For an S3 multipart upload, `writer.flush()` returns a promise that resolves after the current part uploads successfully.

Source: <https://bun.sh/blog/bun-v1.2.18>

### HTTP endpoints from S3_ENDPOINT
Version boundary: Changed in Bun 1.2.19

`Bun.s3` accepts HTTP-only endpoints supplied through the `S3_ENDPOINT` environment variable.

Source: <https://bun.sh/blog/bun-v1.2.19>

### Content-Disposition for S3 uploads
Version boundary: Added in Bun 1.3.5

Set `contentDisposition` in the options to `s3.file()` or `s3.write()` to control download filenames and inline or attachment handling. The option applies to simple, multipart, and streaming uploads.

```js
import { s3 } from "bun";

await s3.write("report.txt", new TextEncoder().encode("Report\n"), {
  contentDisposition: 'attachment; filename="report.txt"',
});
```

Source: <https://bun.sh/blog/bun-v1.3.5>

### S3 Requester Pays
Version boundary: Added in Bun 1.3.6

Set `requestPayer: true` to access a Requester Pays bucket and have transfer costs billed to the requester. The option applies to all S3 operations, including reads, writes, stat, and multipart uploads.

```js
import { s3 } from "bun";

const file = s3.file("data.csv", { bucket: "requester-pays-bucket", requestPayer: true });
const text = await file.text();
```

Source: <https://bun.sh/blog/bun-v1.3.6>

### S3 response headers on presigned URLs
Version boundary: Changed in Bun 1.3.7

`S3File.presign()` now includes `contentDisposition` and `type` as `response-content-disposition` and `response-content-type` query parameters. For example, `file.presign({ method: "GET", contentDisposition: "attachment", type: "application/octet-stream" })` generates a URL that serves the object as an attachment.

Source: <https://bun.sh/blog/bun-v1.3.7>

### Content encoding for S3 uploads
Version boundary: Added in Bun 1.3.7

Set `contentEncoding` to record the encoding of pre-compressed bytes in the object's `Content-Encoding` header. The option works with file `.write()`, file `.writer()`, and bucket `.write()`.

```js
await file.write(gzipBytes, { contentEncoding: "gzip" });
```

Source: <https://bun.sh/blog/bun-v1.3.7>

### Checksum metadata in S3 listings
Version boundary: Changed in Bun 1.4.0

`S3Client.list()` entries expose `checksumAlgorithm`. The original spelling, `checksumAlgorithme`, remains accessible as a non-enumerable property and is omitted from `Object.keys()` and JSON output.

Source: <https://bun.sh/blog/bun-v1.4>

## Credential storage

### OS credential storage
Version boundary: Added in Bun 1.2.21

`Bun.secrets` uses Keychain Services on macOS, `libsecret` on Linux, and Windows Credential Manager. Its `set`, `get`, and `delete` methods are asynchronous and identify each credential by `service` and `name`.

```js
const key = { service: "my-cli", name: "api-token" };
await Bun.secrets.set({ ...key, value: "example-token" });
const token = await Bun.secrets.get(key);
await Bun.secrets.delete(key);
```

Source: <https://bun.sh/blog/bun-v1.2.21>
