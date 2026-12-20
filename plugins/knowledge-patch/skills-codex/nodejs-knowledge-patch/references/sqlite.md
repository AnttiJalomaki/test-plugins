# SQLite

## Database connections and configuration

### SQLite connection defaults
Version boundary: Changed in 23.0.0

`node:sqlite` enables foreign key constraints and disables double-quoted string literals by default. Statements that relied on double-quoted text literals now need single quotes under the default configuration.

Source: <https://nodejs.org/en/blog/release/v23.0.0#semver-patch-commits>

### Read-only SQLite connections
Version boundary: Added in 23.2.0

Open an existing SQLite database in read-only mode with `new DatabaseSync('app.db', { readOnly: true })`.

Source: nodejs-23.2.0-changelog-v23.md

### SQLite available without an opt-in flag
Version boundary: Changed in 23.4.0

The experimental `node:sqlite` module can now be imported without an opt-in flag.

Source: nodejs-23.4.0-changelog-v23.md

### SQLite constants
Version boundary: Changed in 23.5.0

The experimental `node:sqlite` module groups its constants under a single property.

Source: nodejs-23.5.0-changelog-v23.md

### SQLite math functions
Version boundary: Added in 23.7.0

The SQLite bundled with the experimental `node:sqlite` module enables SQL math functions such as `sqrt()`.

Source: <https://nodejs.org/en/blog/release/v23.7.0#commits>

### Buffer and URL database locations
Version boundary: Added in 23.10.0

`DatabaseSync` in the experimental `node:sqlite` module accepts a `Buffer` or a file `URL` as its database location.

```js
import { DatabaseSync } from 'node:sqlite';

const db = new DatabaseSync(new URL('./app.db', import.meta.url));
```

Source: <https://nodejs.org/en/blog/release/v23.10.0#commits>

### Connection-wide SQLite integer results as `BigInt`
Version boundary: Added in 24.4.0

In experimental `node:sqlite`, `new DatabaseSync(':memory:', { readBigInts: true })` sets the default for statements on that connection to return SQL integers as JavaScript `bigint` values.

Source: <https://nodejs.org/en/blog/release/v24.4.0#notable-changes>

### SQLite authorization API
Version boundary: Added in 24.10.0

The authorization API in `node:sqlite` lets applications control which SQLite operations are allowed.

Source: <https://nodejs.org/en/blog/release/v24.10.0#notable-changes>

### Configurable SQLite defensive mode
Version boundary: Added in 25.1.0

Applications using `node:sqlite` can now set the defensive flag on a database connection.

Source: <https://nodejs.org/en/blog/release/v25.1.0#notable-changes>

### SQLite defensive mode defaults to on
Version boundary: Changed in 25.5.0

New `node:sqlite` connections enable defensive mode by default.

Source: <https://nodejs.org/en/blog/release/v25.5.0#other-notable-changes>

### SQLite Percentile extension
Version boundary: Added in 26.0.0

The bundled SQLite enables the Percentile extension, making its aggregate functions available in `node:sqlite`.

Source: <https://nodejs.org/en/blog/release/v26.0.0#semver-patch-commits>

### SQLite extension entry point
Version boundary: unversioned, documented as of 2026-06-23

`DatabaseSync.loadExtension()` accepts an `entryPoint` argument to name the extension's initialization function.

Source: <https://nodejs.org/en/blog/release/v24.18.0>

### Bundled SQLite version
Version boundary: Changed in 24.19.0

Node.js now bundles SQLite 3.53.3.

Source: <https://raw.githubusercontent.com/nodejs/node/v24.19.0/doc/changelogs/CHANGELOG_V24.md>

### Bundled SQLite version
Version boundary: Changed in 26.7.0

Node.js bundles SQLite 3.53.4.

Source: <https://raw.githubusercontent.com/nodejs/node/v26.7.0/doc/changelogs/CHANGELOG_V26.md>

### SQLite database images
Version boundary: Added in 24.16.0

In `node:sqlite`, `DatabaseSync.serialize()` produces a database image, and `DatabaseSync.deserialize()` loads an image into a connection.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### SQLite connection limits
Version boundary: Added in 24.15.0

The `limits` property on `DatabaseSync` exposes SQLite's runtime limits for that connection.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### SQLite release candidate
Version boundary: Changed in 24.15.0

`node:sqlite` is now a release candidate.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### SQLite database location
Version boundary: Added in 24.0.0

Call `db.location()` on a `DatabaseSync` connection to read the database file location.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### SQLite transaction state
Version boundary: Added in 24.0.0

Read `db.isTransaction` on a `DatabaseSync` connection to check whether a transaction is active.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

## Statements, bindings, and query results

### SQLite statement SQL properties
Version boundary: Changed in 23.0.0

`StatementSync.sourceSQL` and `StatementSync.expandedSQL` are string-valued properties. Read them as `statement.sourceSQL` and `statement.expandedSQL`.

Source: <https://nodejs.org/en/blog/release/v23.0.0#semver-patch-commits>

### SQLite bindings for typed arrays and data views
Version boundary: Added in 23.7.0

In the experimental `node:sqlite` module, `StatementSync` can bind a `TypedArray` or `DataView` as a BLOB parameter.

```js
import { DatabaseSync } from 'node:sqlite';

const db = new DatabaseSync(':memory:');
const bytes = new DataView(new Uint8Array([1, 2]).buffer);
console.log(db.prepare('SELECT hex(?) AS value').get(bytes).value); // 0102
```

Source: <https://nodejs.org/en/blog/release/v23.7.0#notable-changes>

### Binary results from SQLite functions
Version boundary: Added in 23.8.0

User-defined functions in the experimental `node:sqlite` module can return an `ArrayBufferView`, such as a `Uint8Array` or `DataView`, as a SQL BLOB.

Source: <https://nodejs.org/en/blog/release/v23.8.0#other-notable-changes>

### SQLite result column metadata
Version boundary: Added in 23.11.0

In the experimental `node:sqlite` module, call `StatementSync.columns()` to inspect the result columns of a prepared statement.

```js
import { DatabaseSync } from 'node:sqlite';

const db = new DatabaseSync(':memory:');
console.log(db.prepare('SELECT 1 AS answer').columns());
```

Source: <https://nodejs.org/en/blog/release/v23.11.0#notable-changes>

### Unknown named SQLite bindings
Version boundary: Added in 23.11.0

With the experimental `node:sqlite` module, call `statement.setAllowUnknownNamedParameters(true)` to let a prepared statement ignore named bindings that are absent from its SQL.

Source: <https://nodejs.org/en/blog/release/v23.11.0#commits>

### SQLite aggregate functions
Version boundary: Added in 24.0.0

Use `DatabaseSync.aggregate()` in the experimental `node:sqlite` module to register an SQL aggregate. Supply an initial state and a callback that returns the updated state for each row.

```js
import { DatabaseSync } from 'node:sqlite'

const db = new DatabaseSync(':memory:')
db.aggregate('row_count', { start: 0, step: count => count + 1 })
console.log(db.prepare('SELECT row_count() AS count FROM (SELECT 1 UNION ALL SELECT 2)').get().count)
```

Source: <https://nodejs.org/en/blog/release/v24.0.0#semver-patch-commits>

### Numbered SQLite parameters
Version boundary: Changed in 24.7.0

Bind `?NNN` placeholders through the statement's positional arguments, as in `db.prepare('SELECT ?1').get(42)`.

Source: <https://nodejs.org/en/blog/release/v24.7.0#commits>

### Tagged SQL templates
Version boundary: Added in 24.9.0

`node:sqlite` supports tagged template literals for SQL statements.

Source: <https://nodejs.org/en/blog/release/v24.9.0#notable-changes>

### SQLite tag store size
Version boundary: Changed in 25.4.0

`SQLTagStore.prototype.size` is now a getter. Read `store.size` to get the number of cached statements.

Source: <https://nodejs.org/en/blog/release/v25.4.0#commits>

### Per-statement SQLite options
Version boundary: Added in 25.5.0

`DatabaseSync.prepare()` accepts an options argument after the SQL so callers can configure an individual prepared statement.

Source: <https://nodejs.org/en/blog/release/v25.5.0#other-notable-changes>

### SQLite tag store iterator invalidation
Version boundary: Changed in 24.18.1

Resetting a statement invalidates its SQLite tag store iterators.

Source: <https://raw.githubusercontent.com/nodejs/node/v24.19.0/doc/changelogs/CHANGELOG_V24.md>

### Explicit SQLite statement finalization
Version boundary: Added in 26.8.0

Call `StatementSync.close()` to finalize a prepared statement explicitly. `StatementSync[Symbol.dispose]()` also lets a `using` declaration finalize the statement at scope exit.

```js
import { DatabaseSync } from 'node:sqlite';

const db = new DatabaseSync(':memory:');
{
  using statement = db.prepare('SELECT 1 AS value');
  console.log(statement.get().value);
}
db.close();
```

Source: <https://nodejs.org/en/blog/release/v26.8.0>

### SQLite bindings for booleans and ArrayBuffers
Version boundary: Added in 26.8.0

SQLite statement parameters can bind JavaScript booleans and `ArrayBuffer` values directly.

Source: <https://nodejs.org/en/blog/release/v26.8.0>

### SQLite callback restrictions
Version boundary: Changed in 26.8.0

SQLite rejects attempts to close a database from one of its callbacks. Authorizer callbacks also face restrictions on accessing the connection.

Source: <https://nodejs.org/en/blog/release/v26.8.0>

### SQLite diagnostics channel
Version boundary: Added in 26.8.0

`node:sqlite` exposes a diagnostics channel for instrumentation.

Source: <https://nodejs.org/en/blog/release/v26.8.0>

### SQLite prepared statement statistics
Version boundary: Added in 26.8.0

`node:sqlite` exposes statistics for prepared statements.

Source: <https://nodejs.org/en/blog/release/v26.8.0>

### SQLite rows as arrays
Version boundary: Added in 24.0.0

Call `statement.setReturnArrays(true)` on a `StatementSync` to get rows as arrays in result-column order.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### SQLite input without a statement
Version boundary: Changed in 26.8.0

`DatabaseSync.prepare()` and `SQLTagStore` reject SQL that contains no statement, such as an empty string or a comment by itself.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V26.md>

## Backups, sessions, and changesets

### SQLite sessions and changesets
Version boundary: Added in 23.3.0

The experimental `node:sqlite` module can record changes with `createSession()` and replay the resulting changeset with `applyChangeset()`. Distributors building with `--shared-sqlite` must compile SQLite with both `SQLITE_ENABLE_SESSION` and `SQLITE_ENABLE_PREUPDATE_HOOK`.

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

Source: nodejs-23.3.0-changelog-v23.md

### SQLite changeset conflict types
Version boundary: Changed in 23.6.0

The `node:sqlite` changeset conflict handler receives the conflict type when `applyChangeset()` encounters a conflict.

Source: <https://nodejs.org/en/blog/release/v23.6.0#commits>

### SQLite online backups
Version boundary: Added in 23.8.0

The experimental `node:sqlite` module exposes `backup()` for backing up a live database.

Source: <https://nodejs.org/en/blog/release/v23.8.0#commits>

### SQLite session export and disposal
Version boundary: Changed in 24.9.0

`node:sqlite` exports the `Session` class. A session returned by `DatabaseSync.createSession()` can be closed at the end of a `using` scope.

Source: <https://nodejs.org/en/blog/release/v24.9.0#notable-changes>

### SQLite sessions when a database closes
Version boundary: Changed in 26.7.0

Closing a SQLite database invalidates its sessions.

Source: <https://raw.githubusercontent.com/nodejs/node/v26.7.0/doc/changelogs/CHANGELOG_V26.md>
