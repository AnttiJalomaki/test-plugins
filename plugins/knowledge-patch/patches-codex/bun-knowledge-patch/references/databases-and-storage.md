# Databases and storage

Read version-attributed behavior in its stated release context.

## Topics

- [SQL connections and authentication](#sql-connections-and-authentication)
- [SQL queries and parameters](#sql-queries-and-parameters)
- [SQL results and errors](#sql-results-and-errors)
- [SQLite databases and statements](#sqlite-databases-and-statements)
- [Redis and Valkey](#redis-and-valkey)
- [S3 objects and uploads](#s3-objects-and-uploads)

## SQL connections and authentication

### Database password environment variables (2026-10-bun-release-notes-2)

`Bun.SQL` stops reading the generic `PASSWORD` variable. Use `PGPASSWORD`, `MYSQL_PASSWORD`, the connection URL, or the `password` option.

### Disabling prepared statements (1.2.3)

Set `prepare: false` in PostgreSQL connection options, as in `new Bun.SQL({ url: databaseUrl, prepare: false })`. This is useful with PgBouncer in transaction mode.

### MySQL connections on Windows (1.2.23)

The MySQL adapter in `Bun.SQL` now works on Windows.

### MySQL native password authentication (1.2.22)

The MySQL adapter supports `mysql_native_password`, including when the server switches authentication methods during the handshake.

### MySQL TLS connections (1.2.22)

Set `tls: true` in the `Bun.SQL` constructor options to connect to MySQL over TLS.

### PostgreSQL connection retries and infinite dates (1.4-2)

`Bun.sql` bounds the whole handshake with `connectionTimeout` and retries pooled connections that close before the handshake completes until that timeout elapses. PostgreSQL `date`, `timestamp`, and `timestamptz` can now decode to numeric `Infinity` or `-Infinity`, so check the type before calling `Date` methods.

### PostgreSQL connections over Unix sockets (1.2.6)

Set `path` in `Bun.SQL` options to a PostgreSQL socket file or its directory. For a directory, Bun appends `/.s.PGSQL.{port}`.

```ts
import { SQL } from "bun";

await using sql = new SQL({
  path: "/tmp/.s.PGSQL.5432",
  user: "postgres",
  database: "mydb",
});
await sql`SELECT 1`;
```

### PostgreSQL date style (1.4-4)

`Bun.sql` sets `DateStyle=ISO` on PostgreSQL connections so date decoding is consistent across servers with different defaults.

### PostgreSQL session settings (1.2.6)

Set PostgreSQL runtime parameters such as `search_path` in the connection URL's query string or in the `connection` options object.

```ts
import { SQL } from "bun";

const url = "postgres://user:pass@localhost:5432/mydb";
await using fromUrl = new SQL(`${url}?search_path=information_schema`);
await using fromOptions = new SQL(url, {
  connection: { search_path: "information_schema" },
});
```

### PostgreSQL TLS and authentication

**2026-10-bun-release-notes-2 — SQL authentication options.**

PostgreSQL accepts `channelBinding: "disable" | "prefer" | "require"` for SCRAM-SHA-256-PLUS, with `"disable"` as the default and `?channel_binding=` and `PGCHANNELBINDING` as alternatives to the constructor option. PostgreSQL, MySQL, and MariaDB accept `tls.checkServerIdentity(hostname, cert)` to replace the hostname check, upgrading modes weaker than `verify-ca` to `verify-full`.

**1.4-2 — PostgreSQL TLS configuration.**

`Bun.sql` honors `PGSSLMODE`, with the URL's `sslmode` overriding the environment. `PGSSLMODE=require` refuses a plaintext-only server. The URL aliases `ssl` and `ssl-mode` are accepted, and `tls: { caFile }` enables certificate verification as `ca` does.

### Preconnect to PostgreSQL at startup (1.2.19)

Run `bun --sql-preconnect app.js` with `DATABASE_URL` set to start connecting before application code runs. If the startup attempt fails, Bun retries on the first query.

### SQL connection reuse on hot reload (2026-10-bun-release-notes-2)

With `bun --hot`, creating a PostgreSQL or MySQL `SQL` client with the same settings after a reload reuses the existing connections.

### SQL connection URL parameters (2026-10-bun-release-notes-2)

PostgreSQL and MySQL accept `connect_timeout`, `idle_timeout`, `max_lifetime`, and `max` in the connection URL. PostgreSQL also reads libpq URL parameters `host`, `port`, `user`, `password`, `dbname`, `sslrootcert`, `sslcert`, `sslkey`, and `sslpassword` and the environment variables `PGAPPNAME`, `PGOPTIONS`, and `PGCONNECT_TIMEOUT`.

## SQL queries and parameters

### Composable SQL fragments (1.2.3)

Interpolate a tagged query fragment into another tagged query to compose clauses and preserve parameter bindings. Use `sql(column)` inside a fragment to quote a dynamic identifier.

```ts
import { sql } from "bun";

const orderBy = (column: string) => sql`ORDER BY ${sql(column)} DESC`;
const posts = await sql`SELECT * FROM posts WHERE author_id = ${42} ${orderBy("created_at")}`;
```

### Explicit PostgreSQL flush (1.2.11)

Bun's PostgreSQL client now exposes `sql.flush()` to explicitly flush the connection.

### Multi-statement PostgreSQL queries (1.2.3)

Call `.simple()` on a tagged query to execute multiple parameter-free statements in one round trip, as in ``await sql`SELECT 1; SELECT 2;`.simple()``.

### MySQL, MariaDB, and SQLite in `Bun.SQL` (1.2.21)

Use a `mysql://` URL or an options object with `adapter: "mysql"`, `hostname`, `username`, `password`, and `database` for MySQL or MariaDB. For SQLite, pass `":memory:"` or a file URL such as `sqlite://path/to/db.sqlite` to the same constructor.

```js
import { SQL } from "bun";

const mysql = new SQL("mysql://user:password@127.0.0.1:3306/app");
const sqlite = new SQL(":memory:");
console.log(await sqlite`SELECT 1 AS ok`);
```

### PostgreSQL array bindings and results

**2026-10-bun-release-notes-2 — Direct PostgreSQL array bindings.**

Interpolate a JavaScript array or `Int32Array` directly when a PostgreSQL parameter expects a built-in array type. Plain arrays may contain `null` elements or be multidimensional, as in `` await Bun.sql`SELECT ${[[1, null], [2, 3]]}::int[][]` ``.

**1.2.23 — Bind typed PostgreSQL arrays.**

Bind `sql.array(values, elementType)` in a tagged query or use it as a field value in a `sql({...})` update. Pass the PostgreSQL element type, such as `TEXT` or `JSONB`.

```js
import { sql } from "bun";

await sql`SELECT ${sql.array(["admin", "user"], "TEXT")} AS roles`;
```

**1.2.3 — PostgreSQL array results.**

PostgreSQL arrays of integers, text, dates, and timestamps are returned as JavaScript arrays that preserve SQL `NULL` elements as `null`. For example, `SELECT ARRAY[1, NULL]::integer[]` yields `[1, null]` as the column value.

### PostgreSQL COPY streams (2026-10-bun-release-notes-2)

Use `query.writable()` with `COPY ... FROM STDIN` and `query.readable()` with `COPY ... TO STDOUT` to transfer data as Web Streams with backpressure. Executing these statements as plain queries rejects with `ERR_POSTGRES_COPY_NOT_SUPPORTED`.

```js
const stream = await Bun.sql`COPY (SELECT 1) TO STDOUT`.readable();
await Bun.write(Bun.stdout, stream);
```

### PostgreSQL parameter limit (1.3.11)

Queries with more than 65,535 bound parameters now throw `PostgresError` with code `ERR_POSTGRES_TOO_MANY_PARAMETERS`. Split bulk writes into batches that fit the limit.

### PostgreSQL query cancellation (2026-10-bun-release-notes-2)

On PostgreSQL, `query.cancel()` asks the server to cancel an in-flight query, and the query promise rejects with the server error. In-flight MySQL and MariaDB queries still run to completion, and cancelling an unsent query rejects with `ERR_POSTGRES_QUERY_CANCELLED`, `ERR_MYSQL_QUERY_CANCELLED`, or `ERR_SQLITE_QUERY_CANCELLED`.

### SQL column name transforms (2026-10-bun-release-notes-2)

Pass `{ column: Bun.SQL.camel }` as a connection option to map result names and names supplied to `sql()` helpers in both directions. Use `SQL.toCamel` for results alone, `SQL.fromCamel` for helper inputs alone, the equivalent Pascal or kebab variants, or custom functions in `{ column: { from, to } }`.

### SQL JSON values and decoding

**2026-10-bun-release-notes-2 — Explicit JSON SQL parameters.**

Use `sql.json(value)` to bind a JSON value, including scalar values. For example, `sql.json(null)` binds JSON `null`.

**1.4-2 — SQL timestamp and JSON decoding.**

`Bun.sql` interprets MySQL `DATETIME` and `TIMESTAMP` and PostgreSQL `timestamp` read via `.simple()` as UTC. Remove manual time-zone corrections. On MariaDB 10.5 and newer, `JSON` columns and JSON function results are decoded, so remove manual `JSON.parse()` calls on them.

**1.3.6 — Invalid JSON in SQL results.**

A JSON parsing failure in a SQL column such as PostgreSQL `JSON` or `JSONB` raises `SyntaxError`.

### SQL row helpers and bulk inserts

**1.3.6 — Columns in bulk SQL inserts.**

The bulk `INSERT` helper takes columns from all input rows. In `sql([{ name: "a" }, { name: "b", note: "second" }])`, the insert includes `note` even though the first row omits it.

**1.3-guide — Undefined fields in SQL object helpers.**

`sql({...})` omits fields whose value is `undefined` and throws a `SyntaxError` if every field is omitted. Pass `null` to write SQL `NULL`.

```js
await sql`UPDATE users SET ${sql({ nickname: null, display_name: undefined })} WHERE id = ${userId}`;
```

**1.2.13 — TypeScript overloads for SQL column selection.**

The `sql()` helper's TypeScript declarations now accept explicit column names for both a single row object and an array of row objects.

**1.2.5 — Dynamic SQL columns and `IN` lists.**

Pass column names as rest arguments to `sql(row, ...columns)` to build an `INSERT` or `UPDATE` fragment from selected fields. In an update, `sql(row)` uses every key in the object. For `IN`, pass an array of values or select a key from an array of objects.

```ts
import { sql } from "bun";

const user = { id: 1, name: "Alice", email: "alice@example.com" };
await sql`INSERT INTO users ${sql(user, "name", "email")}`;
await sql`UPDATE users SET ${sql(user, "name", "email")} WHERE id = ${user.id}`;
await sql`SELECT * FROM users WHERE id IN ${sql([1, 2, 3])}`;
await sql`SELECT * FROM users WHERE id IN ${sql([user], "id")}`;
```

**1.2-guide — Bulk inserts with the built-in PostgreSQL client.**

The `sql` export from `bun` accepts an array of row objects as a helper inside a tagged query. For example, ``await sql`INSERT INTO users (name, age) VALUES ${sql([{ name: "Alice", age: 25 }])}` `` inserts a row with bound values.

### SQL template literal transpilation (2026-10-bun-release-notes-2)

Babel and SWC loose-mode output for `sql` tagged templates now throws `TypeError`. Disable loose mode for template literals when compiling those queries.

### SQLite named parameters (1.4-2)

On a SQLite connection, pass an object to `sql.unsafe()` or `sql.file()` for `:name`, `$name`, or `@name` placeholders. In the default mode, keep the prefix as in `await sql.unsafe("SELECT :id AS id", { ":id": 1 })`. With `strict: true`, use `{ id: 1 }`.

### Tagged SQL and raw queries (1.2.3)

Calling `sql(query)` with a plain query string throws `ERR_POSTGRES_NOT_TAGGED_CALL`. Use a tagged template for bound values or call `sql.unsafe(query)` explicitly for raw SQL.

## SQL results and errors

### Binary MySQL column values (1.3.6)

The `Bun.SQL` MySQL driver returns `Buffer` values for `BINARY`, `VARBINARY`, and `BLOB` columns.

### MySQL column types (1.2.22)

`INT`, `TINYINT`, and `MEDIUMINT` decode to JavaScript numbers, while `BIT(1)` decodes to a boolean. With the binary protocol, wider `BIT` columns decode to numbers.

### PostgreSQL binary results

**1.2.22 — PostgreSQL binary time columns.**

The PostgreSQL adapter now decodes `TIME` and `TIMETZ` columns when using the binary protocol.

**1.2.4 — Binary PostgreSQL results.**

Bun's PostgreSQL client now handles `bytea` columns and recognizes custom type OIDs when decoding binary query results.

**1.2.3 — PostgreSQL binary numeric results.**

Binary PostgreSQL `numeric` values are decoded as strings. For example, `SELECT 1.23::numeric` yields `"1.23"` as the column value.

### PostgreSQL parameter and decoding errors (2026-10-bun-release-notes-1)

In `Bun.SQL`, PostgreSQL `bytea` bindings now reject arrays of numbers, plain objects, and dates with a `TypeError`. A parameter encoding or result decoding error rejects only the affected query.

### PostgreSQL transaction rollback (2026-10-bun-release-notes-1)

If a `sql.begin()` callback catches a failed query and PostgreSQL rolls back the transaction when Bun tries to commit, `sql.begin()` now rejects with `ERR_POSTGRES_COMMIT_ROLLED_BACK`.

### SQL error types (1.2.21)

Use `instanceof Bun.SQL.SQLError` to catch errors across adapters, or check `Bun.SQL.PostgresError`, `Bun.SQL.SQLiteError`, or `Bun.SQL.MySQLError` for a specific adapter.

### SQL result metadata and MySQL row counts

**2026-10-bun-release-notes-2 — MySQL matched row counts.**

Set `foundRows: true` or add `?foundRows=true` to a MySQL or MariaDB URL to make `affectedRows` count rows matched by an `UPDATE`, including rows whose values stayed the same.

**2026-10-bun-release-notes-2 — SQL result metadata.**

On PostgreSQL, MySQL, and MariaDB, results expose `result.columns` and `result.statement`, and the server-reported column type can distinguish values that decode to the same JavaScript shape. On PostgreSQL and SQLite, `affectedRows` now counts written rows and is zero for a `SELECT`.

**1.2.22 — MySQL write result metadata.**

MySQL write results expose `affectedRows`. An `INSERT` result also exposes the generated ID as `lastInsertRowid`.

## SQLite databases and statements

### Closing SQLite statements (1.4-2)

`bun:sqlite` `db.close()` finalizes all statements created by `db.query()`, including uncached statements. Statements from `db.prepare()` remain usable until finalized. Pass `db.close(true)` to finalize those too.

### Lossless SQLite integers (1.2-guide)

Use `new Database(":memory:", { safeIntegers: true })` or `db.query("SELECT id FROM users").safeIntegers(true)` to return SQLite integers as `bigint` and preserve 64-bit values.

### SQLite authorizer callbacks for defaults (2026-11-bun-release-notes)

With SQLite 3.54, `setAuthorizer()` also receives authorization requests for function calls in column `DEFAULT` expressions.

### SQLite class mapping (1.2-guide)

`db.query("SELECT * FROM users").as(User)` assigns each row to an object with `User.prototype`. Getters and methods are available, while constructors, field initializers, and private fields are bypassed. Iterate over the statement directly to consume rows one at a time.

### SQLite column names in schema migrations (2026-11-bun-release-notes)

Bun 1.4.5 upgrades its bundled SQLite to 3.54.1. With SQLite 3.54, `ALTER TABLE` rejects attempts to add, rename, or drop columns named `rowid`, `oid`, or `_rowid_`.

### SQLite compatibility APIs (1.4-3)

`node:sqlite` supports sessions and changesets, user-defined scalar, aggregate, and window functions, and an authorizer callback. Read `process.versions.sqlite` for the runtime version. On macOS, feature availability depends on the system SQLite library.

### SQLite deserialization options (1.2.6)

`Database.deserialize(bytes, { readonly: true, strict: true, safeIntegers: true })` applies database options when opening serialized bytes in `bun:sqlite`.

### SQLite statement metadata

**2026-10-bun-release-notes-2 — SQLite update hooks and statement metadata.**

`bun:sqlite` adds update hooks, `stmt.reader` for statements that return rows, and `stmt.readonly` for statements that make no direct changes. Libraries can check `db[Symbol.for("sqlite-type")] === "bun:sqlite"` to identify a Bun database.

**1.2.17 — SQLite statement column types.**

After `stmt.get()` populates a `bun:sqlite` statement, `stmt.declaredTypes` reports schema types and uses `null` for computed columns. `stmt.columnTypes` reports the types of the values in the first result row.

```js
import { Database } from "bun:sqlite";

const db = new Database(":memory:");
db.run("CREATE TABLE users (id INTEGER)");
db.run("INSERT INTO users VALUES (1)");
const stmt = db.query("SELECT id, id + 1 AS next_id FROM users");
stmt.get();
console.log(stmt.declaredTypes); // ["INTEGER", null]
console.log(stmt.columnTypes); // ["INTEGER", "INTEGER"]
```

### SQLite transaction type inference (1.2.20)

In `bun:sqlite`, `db.transaction()` infers the returned function's parameter and return types from the transaction callback.

### SQLite user-defined functions (2026-10-bun-release-notes-2)

`bun:sqlite` supports scalar and aggregate functions with `varargs`, `deterministic`, `directOnly`, and `safeIntegers` options, and supplying `inverse` makes an aggregate usable as a window function. Errors thrown by a function reach the `get()`, `all()`, or `run()` that invoked it.

### SQLite versions and platform libraries

**1.3.14 — Bundled SQLite version.**

`bun:sqlite` now bundles SQLite 3.53.0.

**1.3.6 — Bundled SQLite version.**

`bun:sqlite` now bundles SQLite 3.51.2.

**1.3.4 — Bundled SQLite version.**

`bun:sqlite` now bundles SQLite 3.51.1.

**1.3.3 — Bundled SQLite version.**

`bun:sqlite` now bundles SQLite 3.51.0.

**1.2.4 — SQLite version by platform.**

Bun bundles SQLite 3.49.1 and uses the system-provided SQLite by default on macOS. Run `SELECT sqlite_version()` through `bun:sqlite` to check the version your application uses.

### Strict SQLite bindings (1.2-guide)

With `new Database(":memory:", { strict: true })` from `bun:sqlite`, bind `$message` with `db.query("SELECT $message").get({ message: "hello" })`. Missing named parameters throw.

## Redis and Valkey

### Built-in Redis and Valkey client (1.2.9)

The experimental `redis` export from `bun` reads `REDIS_URL`. Construct a `RedisClient` to specify another connection URL, and use `send(command, args)` for commands without a dedicated method.

```js
import { redis, RedisClient } from "bun";

await redis.set("greeting", "hello", "EX", 10);
console.log(await redis.send("TTL", ["greeting"]));

const cache = new RedisClient("redis://localhost:6379");
console.log(await cache.get("greeting"));
```

### Redis database selection and URL validation

**1.4-update-2 — Redis database URL validation.**

`new Bun.RedisClient(url)` throws when the path is present and contains an invalid database number. Check configuration that previously relied on a malformed path falling back to database `0`.

**1.2.22 — Redis database selection.**

Put the database number in the connection URL path, as in `new Bun.RedisClient("redis://localhost:6379/2")`, to select that database automatically.

### Redis idle timeout (1.2.10)

The Redis client now defaults to an idle timeout of `0`, which disables automatic closure due to inactivity.

### Redis Pub/Sub (1.2.23)

Subscribe to a channel with `subscribe(channel, (message, channel) => ...)` and send messages with `publish(channel, message)` from a separate client.

```js
import { RedisClient } from "bun";

const subscriber = new RedisClient("redis://localhost:6379");
const publisher = new RedisClient("redis://localhost:6379");
await subscriber.connect();
await publisher.connect();
await subscriber.subscribe("events", (message, channel) => console.log(channel, message));
await publisher.publish("events", "ready");
```

### Redis reconnection (1.3.14)

Call `client.connect()` on an existing `Bun.RedisClient` to reconnect after `close()`, a fatal socket error, or exhausted retries.

### Redis TLS hostname verification (1.3.14)

With `rejectUnauthorized: true`, `Bun.RedisClient` rejects untrusted certificates and reports hostname mismatches as `ERR_TLS_CERT_ALTNAME_INVALID`.

### Redis values and command types

**1.2.16 — Redis deletion types for multiple keys.**

The TypeScript declaration for `RedisClient#del()` accepts one or more keys, as in `await client.del("key1", "key2")`.

**1.2.13 — Binary Redis values.**

Use `RedisClient#getBuffer()` to read a Redis value as a `Uint8Array`. A missing key returns `null`.

```js
import { redis } from "bun";
const bytes = await redis.getBuffer("avatar");
```

## S3 objects and uploads

### Multipart S3 uploads (1.2-guide)

Use `const writer = s3.file("logs/archive.txt").writer()` to start a multipart upload. Write chunks with `writer.write(chunk)` and await `writer.end()` to complete the upload.

### S3 listings and checksum fields

**1.4-update-2 — S3 listing checksum field.**

Read `checksumAlgorithm` on `S3Client.list()` entries. The old `checksumAlgorithme` spelling remains readable, but it no longer appears in `Object.keys()` or serialized JSON.

**1.2.9 — Listing S3 objects.**

With S3 credentials configured, use `S3Client.list()` for `ListObjectsV2`. Filter keys with `prefix`, set the page size with `maxKeys`, and pass `nextContinuationToken` as `continuationToken` to fetch the next page.

```js
const client = new Bun.S3Client({ region: "us-west-2" });
const options = { bucket: "my-bucket", prefix: "uploads/", maxKeys: 100 };
let continuationToken;

do {
  const page = await client.list({ ...options, continuationToken });
  for (const { key, size } of page.contents ?? []) {
    console.log(key, size);
  }
  continuationToken = page.nextContinuationToken;
} while (continuationToken);
```

### S3 presigning and response headers

**1.3.7 — Presigned S3 download headers.**

`S3File.presign()` includes `contentDisposition` and `type` as `response-content-disposition` and `response-content-type` query parameters for the download response.

```js
const url = Bun.s3.file("report.pdf").presign({
  method: "GET",
  contentDisposition: 'attachment; filename="report.pdf"',
  type: "application/pdf",
});
```

**1.2.6 — Trailing slashes in S3 presigned URLs.**

`Bun.s3` presigning now removes trailing slashes from paths when generating signed URLs.

**1.2.1 — S3 storage classes.**

Pass `storageClass` when presigning an object URL to include its class as the `x-amz-storage-class` query parameter.

```ts
const url = Bun.s3.file("archive.tar").presign({
  expiresIn: 10,
  storageClass: "GLACIER_IR",
});
```

### S3 Requester Pays (1.3.6)

Set `requestPayer: true` for a Requester Pays bucket to accept the requester charges. The option applies to reads, writes, stat calls, and multipart uploads.

```ts
import { s3 } from "bun";
const file = s3.file("data.csv", { bucket: "requester-pays-bucket", requestPayer: true });
const text = await file.text();
```

### S3 response redirects (1.2-guide)

Returning `new Response(s3.file("assets/logo.png"))` from `Bun.serve()` sends a 302 redirect to a presigned object URL. For direct object operations, `Bun.file("s3://folder/logo.png")` returns a file handle and `fetch()` accepts `s3://` URLs with `GET`, `PUT`, and `DELETE`.

### S3 upload metadata

**1.3.7 — S3 upload content encoding.**

Pass `contentEncoding` to an S3 file's `write()` or `writer()` when uploading bytes that are already compressed, as in `await file.write(compressedBytes, { contentEncoding: "gzip" })`. The option sets the object's `Content-Encoding` metadata.

**1.3.5 — S3 upload content disposition.**

Set `contentDisposition` in `s3.file()` or `s3.write()` options to store the `Content-Disposition` header with an S3 upload. This also applies to multipart and streaming uploads.

```ts
import { s3 } from "bun";

await s3.write("report.txt", "Quarterly report", {
  contentDisposition: 'attachment; filename="quarterly-report.txt"',
});
```

### Virtual-hosted S3 endpoints (1.2.3)

Set `virtualHostedStyle: true` on `S3Client` to address a bucket by hostname. Supply `bucket: "my-bucket"` or an explicit bucket hostname such as `endpoint: "https://my-bucket.s3.us-east-1.amazonaws.com"` together with the flag.
