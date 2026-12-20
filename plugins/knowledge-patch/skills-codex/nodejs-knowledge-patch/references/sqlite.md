# SQLite

Use the version-specific guidance below. Source batch labels identify attribution; titles and prose retain any more specific release scope.

## Contents

- [Connection defaults, permissions, limits, and state](#connection-defaults-permissions-limits-and-state)
- [Statement preparation, binding, results, and lifetime](#statement-preparation-binding-results-and-lifetime)
- [Cached SQL tagged templates](#cached-sql-tagged-templates)
- [SQL functions, aggregates, and extensions](#sql-functions-aggregates-and-extensions)
- [Session changesets and conflict handling](#session-changesets-and-conflict-handling)
- [Backups, database images, and instrumentation](#backups-database-images-and-instrumentation)

## Connection defaults, permissions, limits, and state

### SQLite availability and connection defaults

**Source batch: 23.0.0.** SQLite connection defaults.

`DatabaseSync` now enables foreign-key enforcement and disables double-quoted string literals by default. Use single quotes for SQL string literals. If migrating a database that relies on the old behavior, the constructor options are `enableForeignKeyConstraints: false` and `enableDoubleQuotedStringLiterals: true`.

**Source batch: 23.4.0.** SQLite available by default.

Import `node:sqlite` directly. The module remains experimental and no longer requires `--experimental-sqlite`.

**Source batch: nodejs-24.20.0-changelog-part-002.** SQLite runtime limits in 24.15.0.

A `DatabaseSync` connection exposes its SQLite runtime limits through `db.limits`. The `node:sqlite` module is now a release candidate. [Connection limits](https://github.com/nodejs/node/pull/61298) · [SQLite stability](https://github.com/nodejs/node/pull/61262)

### Read-only SQLite connections

**Source batch: 23.2.0.**

Set `readOnly: true` on `DatabaseSync` to open an existing database for queries while rejecting writes. In 23.2.0, enable `node:sqlite` with `--experimental-sqlite`.

```js
import { DatabaseSync } from 'node:sqlite';

const db = new DatabaseSync('app.db', { readOnly: true });
db.close();
```

### SQLite busy timeout

**Source batch: 24.0.0.**

Set a lock wait in milliseconds when opening a connection, as in `new DatabaseSync('app.db', { timeout: 5000 })`. SQLite can wait for a lock to clear before reporting that the database is busy.

### SQLite database paths as buffers and URLs

**Source batch: 23.10.0.**

`DatabaseSync` accepts a path as a `Buffer` or a file `URL`. Use `new DatabaseSync(new URL('./app.db', import.meta.url))` to open a database relative to an ES module.

### SQLite defensive mode

**Source batch: 25.1.0.**

Set `defensive: true` when opening a `DatabaseSync` connection to disable SQL features that can deliberately corrupt the database file. [SQLite defensive flag](https://github.com/nodejs/node/pull/60217)

```js
import { DatabaseSync } from 'node:sqlite';

const db = new DatabaseSync(':memory:', { defensive: true });
db.close();
```

**Source batch: 25.5.0.** SQLite defensive mode by default.

`DatabaseSync` now enables defensive mode by default. If a connection needs SQL features that defensive mode blocks, open it with `{ defensive: false }`. [Default change](https://github.com/nodejs/node/pull/61266)

### SQLite authorization and callbacks

**Source batch: 24.10.0.** SQLite connection authorization.

The `node:sqlite` authorization API lets a database connection allow or deny SQL operations before they execute. Use it to restrict what SQL can do on that connection. [SQLite change](https://github.com/nodejs/node/pull/59928)

**Source batch: 26.8.0.** SQLite connection access from callbacks.

The SQLite connection rejects reentrant access from an authorizer callback. Defer operations such as closing the database or deserializing into it until the SQLite callback returns. [Authorizer callbacks](https://github.com/nodejs/node/pull/65156) · [Database close](https://github.com/nodejs/node/pull/64743) · [Deserialization](https://github.com/nodejs/node/pull/64796)

### SQLite connection state in 24.0.0

**Source batch: nodejs-24.20.0-changelog-part-004.**

On a `DatabaseSync` connection, use `db.location()` to find the backing database file and read `db.isTransaction` to check whether a transaction is active. [Database location](https://github.com/nodejs/node/pull/57860) · [Transaction state](https://github.com/nodejs/node/pull/57925)

## Statement preparation, binding, results, and lifetime

### SQLite statement metadata and schema changes

**Source batch: 23.0.0.** SQLite statement SQL properties.

Read `statement.sourceSQL` and `statement.expandedSQL` as string properties. The latter shows the SQL with bound parameter values substituted.

**Source batch: 23.11.0.** SQLite result-column metadata.

`StatementSync.columns()` returns metadata for each result column in query order. You can inspect the column names before reading any rows.

```js
import { DatabaseSync } from 'node:sqlite';

const db = new DatabaseSync(':memory:');
const statement = db.prepare('SELECT 42 AS answer');
console.log(statement.columns().map((column) => column.name)); // ['answer']
db.close();
```

**Source batch: nodejs-24.20.0-changelog-part-001.** SQLite result columns after schema changes.

`StatementSync.all()` uses the column count after execution begins, so it picks up the new result shape when SQLite automatically recompiles a statement such as `SELECT *` after a schema change. [Result column count](https://github.com/nodejs/node/pull/64219)

### SQLite statement preparation options

**Source batch: 25.5.0.**

Pass an options object as the second argument to `db.prepare(sql, options)` to configure the individual statement when it is created. [Statement options](https://github.com/nodejs/node/pull/61311)

### Empty SQL in prepared statements in 26.8.0

**Source batch: nodejs-26.6.0-changelog-part-001.**

`DatabaseSync.prepare()` and `SQLTagStore` now reject SQL with no statement, including empty and comment-only input. Check generated SQL before preparing it if all clauses can be omitted. [Statement validation](https://github.com/nodejs/node/pull/65157)

### SQLite statement bindings

**Source batch: 23.7.0.** SQLite binary parameter binding.

`StatementSync` accepts typed arrays and `DataView` instances as BLOB parameters. A view binds the bytes in its own range.

```js
import { DatabaseSync } from 'node:sqlite';
const db = new DatabaseSync(':memory:');
const bytes = Uint8Array.of(0, 0xca, 0xfe, 0);
const view = new DataView(bytes.buffer, 1, 2);
console.log(db.prepare('SELECT hex(?) AS value').get(view).value); // CAFE
```

**Source batch: 26.8.0.** Boolean and ArrayBuffer SQLite parameters.

Bind JavaScript booleans and `ArrayBuffer` objects directly as SQL parameters. SQLite stores booleans as integers and buffer data as BLOBs. [Boolean binding](https://github.com/nodejs/node/pull/62001) · [ArrayBuffer binding](https://github.com/nodejs/node/pull/62061)

**Source batch: 24.7.0.** Numbered SQLite parameters.

Bind `?NNN` placeholders with positional arguments in `node:sqlite`. With a `DatabaseSync` connection, `db.prepare('SELECT ?2 AS second, ?1 AS first').get('a', 'b')` returns `second: 'b'` and `first: 'a'`.

**Source batch: 23.11.0.** Unknown SQLite named parameters.

Statements reject unknown named bindings by default. Call `statement.setAllowUnknownNamedParameters(true)` to reuse a parameter object that contains keys the statement does not reference.

### Iterating SQLite statement rows

**Source batch: 23.4.0.**

Use `StatementSync.iterate()` with `for...of` to consume query results one row at a time. Pass bound parameters directly to `iterate()`.

```js
import { DatabaseSync } from 'node:sqlite';

const db = new DatabaseSync(':memory:');
for (const row of db.prepare('SELECT ? AS value').iterate('ready')) {
  console.log(row.value);
}
```

### SQLite array rows

**Source batch: 24.0.0.**

Call `statement.setReturnArrays(true)` before `get()`, `all()`, or `iterate()` to receive values in column order. This preserves both values when two result columns have the same name.

### Connection-wide SQLite bigint reads

**Source batch: 24.4.0.**

Pass `readBigInts: true` to `DatabaseSync` to make its statements return SQLite `INTEGER` values as JavaScript `bigint` values by default. This preserves integers outside JavaScript's safe `number` range.

```js
import { DatabaseSync } from 'node:sqlite';

const db = new DatabaseSync(':memory:', { readBigInts: true });
console.log(db.prepare('SELECT 9007199254740993 AS id').get().id); // 9007199254740993n
```

### SQLite statement reset after execution

**Source batch: 23.10.0.**

`StatementSync.run()` now resets the prepared statement before returning, leaving the statement idle between calls.

### Finalizing SQLite prepared statements

**Source batch: 26.8.0.**

Call `StatementSync.close()` to finalize a prepared statement explicitly, or declare the statement with `using` to finalize it at scope exit. [Statement finalization](https://github.com/nodejs/node/pull/64232)

```js
import { DatabaseSync } from 'node:sqlite';

const db = new DatabaseSync(':memory:');
{
  using stmt = db.prepare('SELECT 1 AS value');
  console.log(stmt.get().value);
}
db.close();
```

### SQLite prepared statement statistics

**Source batch: 26.8.0.**

Prepared statements now expose SQLite execution statistics for inspecting individual statements. [Prepared statement statistics](https://github.com/nodejs/node/pull/64541)

## Cached SQL tagged templates

### SQLite tagged template cache

**Source batch: 24.9.0.** Cached SQLite tagged templates.

Use `db.createTagStore()` to reuse prepared statements. The tag store binds substitutions as SQL parameters and can reuse the same statement with different values.

```js
import { DatabaseSync } from 'node:sqlite';

const db = new DatabaseSync(':memory:');
const sql = db.createTagStore();
const rowFor = name => sql.get`SELECT ${name} AS name`;
console.log(rowFor('Ada'), rowFor('Grace'));
db.close();
```

**Source batch: 24.13.0.** SQLite tag store size in 24.13.1.

Read `size` as a property to get the number of cached statements in a `SQLTagStore`.

```js
import { DatabaseSync } from 'node:sqlite';

const db = new DatabaseSync(':memory:');
const sql = db.createTagStore();
sql.get`SELECT 1`;
console.log(sql.size); // 1
db.close();
```

[Size getter](https://github.com/nodejs/node/pull/60246)

**Source batch: 24.19.0.** SQLite tag store iterators in 24.18.1.

Resetting a cached statement now invalidates outstanding iterators from the SQLite tag store. Finish consuming a query's iterator before reusing its cached statement. [Tag store iterator fix](https://github.com/nodejs/node/commit/af9ff0490c)

## SQL functions, aggregates, and extensions

### JavaScript functions in SQLite

**Source batch: 23.5.0.** JavaScript functions in SQLite queries.

Register a JavaScript function with `DatabaseSync.function()` to call it from SQL on that connection.

```js
import { DatabaseSync } from 'node:sqlite';

const db = new DatabaseSync(':memory:');
db.function('twice', (value) => value * 2);
console.log(db.prepare('SELECT twice(21) AS result').get().result); // 42
```

**Source batch: 23.8.0.** SQLite BLOB results from JavaScript functions.

Functions registered with `DatabaseSync.function()` can return typed arrays or `DataView` instances. SQLite receives the bytes in the view as a BLOB.

```js
import { DatabaseSync } from 'node:sqlite';

const db = new DatabaseSync(':memory:');
const bytes = Uint8Array.of(0, 0xca, 0xfe, 0);
db.function('payload', () => new DataView(bytes.buffer, 1, 2));
console.log(db.prepare('SELECT hex(payload()) AS value').get().value); // CAFE
```

### SQLite math functions

**Source batch: 23.7.0.**

Bundled SQLite builds enable SQL math functions. For example, `SELECT sqrt(81)` returns `9`.

### SQLite user-defined aggregates

**Source batch: 24.0.0.**

Register an aggregate on a connection with `db.aggregate(name, options)`. Set `start` to the initial state and return the updated state from `step` for each input row.

```js
import { DatabaseSync } from 'node:sqlite';

const db = new DatabaseSync(':memory:');
db.aggregate('sum_js', { start: 0, step: (sum, value) => sum + value });
console.log(db.prepare('SELECT sum_js(column1) AS total FROM (VALUES (2), (3))').get().total);
db.close();
```

### SQLite percentile aggregates

**Source batch: 26.0.0.**

The bundled SQLite enables the Percentile extension, so `node:sqlite` queries can use `median()`, `percentile()`, `percentile_cont()`, and `percentile_disc()` directly. `percentile_cont()` and `percentile_disc()` take a fraction from 0 to 1. [Percentile extension](https://github.com/nodejs/node/pull/61295)

```sql
WITH samples(value) AS (VALUES (10), (20), (30))
SELECT median(value), percentile_cont(value, 0.95) FROM samples;
```

### SQLite extensions

**Source batch: 23.5.0.** Loading SQLite extensions.

Open `DatabaseSync` with `{ allowExtension: true }` to opt in to extension loading, then pass the extension's shared-library path to `db.loadExtension(path)`.

**Source batch: 24.18.0.** SQLite extension entry points.

`DatabaseSync.loadExtension()` takes an optional second argument naming the initialization symbol. For example, `db.loadExtension('./extension.so', 'sqlite3_custom_init')` selects that symbol in the library. [Extension entry point](https://github.com/nodejs/node/pull/63152)

## Session changesets and conflict handling

### SQLite sessions and changesets

**Source batch: 23.3.0.** SQLite session changesets.

Use `db.createSession()` in `node:sqlite` to track changes. Export them with `session.changeset()` and apply them to a database with matching tables using `applyChangeset()`.

```js
import { DatabaseSync } from 'node:sqlite';

const source = new DatabaseSync(':memory:');
const target = new DatabaseSync(':memory:');
const schema = 'CREATE TABLE data (id INTEGER PRIMARY KEY, value TEXT)';
source.exec(schema);
target.exec(schema);

const session = source.createSession();
source.prepare('INSERT INTO data VALUES (?, ?)').run(1, 'hello');
target.applyChangeset(session.changeset());
```

**Source batch: 23.5.0.** SQLite constants.

Import `constants` from `node:sqlite` and access constants as properties such as `constants.SQLITE_CHANGESET_OMIT`.

**Source batch: 23.6.0.** SQLite changeset conflict codes.

The `onConflict` handler passed to `db.applyChangeset()` receives a numeric SQLite conflict code. A handler can skip a conflicting insert and abort for other conflicts.

```js
import { constants } from 'node:sqlite';

db.applyChangeset(changeset, {
  onConflict(type) {
    return type === constants.SQLITE_CHANGESET_CONFLICT
      ? constants.SQLITE_CHANGESET_OMIT
      : constants.SQLITE_CHANGESET_ABORT;
  },
});
```

**Source batch: 24.9.0.** Disposable SQLite sessions.

`node:sqlite` now exports `Session`. A session returned by `db.createSession()` implements `Symbol.dispose`, so `using` releases it when the scope exits.

```js
import { DatabaseSync, Session } from 'node:sqlite';

const db = new DatabaseSync(':memory:');
{
  using session = db.createSession();
  console.log(session instanceof Session); // true
}
db.close();
```

**Source batch: 26.7.0.** SQLite session lifetime.

Closing a `node:sqlite` database now invalidates its sessions. Export any needed changesets before closing the database. [SQLite session invalidation](https://github.com/nodejs/node/pull/64783)

## Backups, database images, and instrumentation

### SQLite backups

**Source batch: 23.8.0.** SQLite online backups.

Import `backup()` from `node:sqlite` to copy an open `DatabaseSync` database to a file asynchronously.

```js
import { backup, DatabaseSync } from 'node:sqlite';

const db = new DatabaseSync('app.db');
await backup(db, 'app-backup.db');
db.close();
```

**Source batch: nodejs-26.6.0-changelog-part-001.** SQLite backup rate in 26.8.0.

In `node:sqlite`, `backup()` now requires a positive `rate` when you supply that option. For example, `{ rate: 100 }` copies up to 100 pages per batch. [Backup rate validation](https://github.com/nodejs/node/pull/64893)

### SQLite database images in 24.16.0

**Source batch: nodejs-24.20.0-changelog-part-002.**

`DatabaseSync` can round-trip a database through an in-memory image. Use `target.deserialize(source.serialize())` to load a serialized snapshot into another connection. [Database serialization](https://github.com/nodejs/node/pull/62579)

### SQLite diagnostics channel

**Source batch: 26.8.0.**

SQLite now exposes a diagnostics channel that applications can use for instrumentation. [SQLite diagnostics](https://github.com/nodejs/node/pull/62241)
