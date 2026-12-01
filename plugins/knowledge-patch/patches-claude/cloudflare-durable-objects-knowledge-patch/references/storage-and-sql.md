# Storage and SQL

## SQLite availability and schema migrations

### SQLite storage reaches general availability

Attribution: `2025`.

SQLite-backed Durable Objects reached general availability with a 10 GB database limit per object. The release deferred migration of existing KV-backed classes to SQLite.

### Track SQLite schema versions in a table

Durable Object SQLite leaves `PRAGMA user_version` unsupported. Record applied migrations in a table and check it when each object instance initializes.

### Per-object SQLite migrations with the Actors SDK

Wrap `ctx.storage` in `Storage` to manage SQLite schema migrations in a Durable Object. Assign increasing `idMonotonicInc` values and await `runMigrations()` before querying with the `sql` tagged template.

```js
import { DurableObject } from "cloudflare:workers";
import { Storage } from "@cloudflare/actors/storage";

export class Room extends DurableObject {
  constructor(ctx, env) {
    super(ctx, env);
    this.storage = new Storage(ctx.storage);
    this.storage.migrations = [{
      idMonotonicInc: 1,
      description: "Create users table",
      sql: "CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY)"
    }];
  }

  async fetch(request) {
    await this.storage.runMigrations();
    const id = new URL(request.url).searchParams.get("id") ?? "1";
    return Response.json(this.storage.sql`SELECT id FROM users WHERE id = ${id}`);
  }
}
```

## SQL queries and cursor consumption

### Bind parameters in the final SQL statement

When `ctx.storage.sql.exec()` runs several semicolon-separated statements, it binds arguments to the final statement and returns that statement's cursor. Use separate calls for earlier statements that need bindings.

```js
const row = ctx.storage.sql.exec(
  "CREATE TABLE IF NOT EXISTS events (name TEXT); INSERT INTO events (name) VALUES (?) RETURNING name",
  "ready",
).one();
```

### Raw and object rows share a cursor

`cursor.raw()` yields arrays of column values and advances the same cursor as iteration over row objects. `toArray()` consumes the remaining rows, and `one()` on a fresh cursor throws if the query returns zero or multiple rows.

```js
const cursor = ctx.storage.sql.exec("SELECT 1 AS n UNION ALL SELECT 2 AS n ORDER BY n");
cursor.raw().next().value; // [1]
cursor.toArray(); // [{ n: 2 }]
```

### Consume SQL cursors before awaiting

A cursor resumed after an `await` can see changes made after the query started, including writes from a later implicit transaction that may still roll back. Materialize the rows synchronously with `cursor.toArray()` or `Array.from(cursor)` before yielding.

```js
const rows = ctx.storage.sql.exec("SELECT name FROM events").toArray();
```

### Large SQL integers can lose precision

SQL numeric columns come back as JavaScript numbers, which can round 64-bit integers outside the safe integer range. Select `CAST(id AS TEXT)` when the application needs the exact value.

### SQLite extension support

Durable Object SQL includes SQLite's math functions and supports the FTS5 `fts5vocab` module for querying indexed terms.

```sql
CREATE VIRTUAL TABLE notes USING fts5(body);
INSERT INTO notes VALUES ('hello');
CREATE VIRTUAL TABLE note_terms USING fts5vocab(notes, 'row');
SELECT term, doc, cnt FROM note_terms;
```

### SQLite access in Python Durable Objects

Subclass `DurableObject` from `workers` and use the constructor's `ctx.storage.sql` to query the object's SQLite database. A row returned by `one()` exposes its columns as attributes.

```python
from workers import DurableObject, Response

class Greeting(DurableObject):
    def __init__(self, ctx, env):
        self.ctx = ctx
        self.env = env

    def fetch(self, request):
        row = self.ctx.storage.sql.exec("SELECT 'Hello' AS greeting").one()
        return Response(row.greeting)
```

## Transactions and durable writes

### Keep atomic storage writes in one transaction

Consecutive SQLite writes issued without an intervening `await` are coalesced into one implicit transaction. Use `this.ctx.storage.transaction()` when multiple awaited storage writes must commit together.

### SQLite transactions include direct storage calls

On SQLite, SQL and KV operations on `ctx.storage` participate in the enclosing `transaction()` callback without using its `txn` argument. For synchronous storage operations, `transactionSync()` takes a synchronous callback and rolls back if it throws.

```js
const storage = ctx.storage;
await storage.transaction(async () => {
  storage.sql.exec("CREATE TABLE IF NOT EXISTS events (name TEXT)");
  await storage.put("eventsSchemaReady", true);
});
```

### Open SQL transactions through the storage API

`ctx.storage.sql.exec()` rejects transaction-control statements such as `BEGIN TRANSACTION` and `SAVEPOINT`. Open the transaction with `ctx.storage.transactionSync()` or `ctx.storage.transaction()`.

### Pending writes also delay outbound requests

The output gate holds outbound `fetch()` requests as well as replies until pending Durable Object storage writes commit.

### Wait for unconfirmed writes to persist

The `allowUnconfirmed` option lets outbound messages proceed while an asynchronous KV write is pending. The `put()` promise can resolve while the write is still buffered, so await `storage.sync()` before sending a message that depends on prior writes being durable.

```js
ctx.storage.put("checkpoint", 42, { allowUnconfirmed: true });
await ctx.storage.sync();
```

## Key-value access and scans

### Synchronous KV access

On SQLite-backed objects, `ctx.storage.kv` provides synchronous single-key `get()`, `put()`, and `delete()`, plus `list(options)`, which yields key-value pairs. The synchronous and asynchronous KV APIs share the same data, which is inaccessible through SQL even when `__cf_kv` appears in the table list.

```js
const { kv } = ctx.storage;
kv.put("job:ready", true);
const jobs = Array.from(kv.list({ prefix: "job:", limit: 10 }));
```

### Asynchronous KV batch limits

Multi-key `get()` and `delete()` and object-form `put()` accept up to 128 entries per call. A multi-key `get()` omits missing keys and sorts the returned `Map` by the keys' UTF-8 encodings.

### Reverse KV scans keep the same bounds

Both KV `list()` methods use UTF-8 key order, and `reverse: true` changes the traversal order while preserving the bounds. For descending pagination, use the last key from the previous page as the exclusive upper bound `end`.

```js
const page = await ctx.storage.list({ prefix: "job:", end: "job:050", reverse: true, limit: 25 });
```

## Recovery and deletion

### Restore SQL and KV from a bookmark

In a deployed SQLite-backed object, `getCurrentBookmark()` captures the current point and `getBookmarkForTime()` accepts a date or epoch milliseconds within the past 30 days. Await `onNextSessionRestoreBookmark()` and restart the object to restore its SQL and KV data. The call returns another bookmark that can undo the restore.

```js
const oneDayAgo = Date.now() - 24 * 60 * 60 * 1000;
const bookmark = await ctx.storage.getBookmarkForTime(oneDayAgo);
await ctx.storage.onNextSessionRestoreBookmark(bookmark);
ctx.abort("Restore storage bookmark");
```

### Recovery bookmarks sort chronologically

Compare bookmarks from an object's storage history as strings to determine their order. The earlier bookmark sorts first.

### SQLite storage resets atomically

On SQLite-backed objects, `deleteAll()` clears the entire SQL database and KV data atomically. A failed call on a legacy KV-backed object can leave some keys undeleted.

### `deleteAll()` and the scheduled alarm

Attribution: `2026`.

With a Worker compatibility date of `2026-02-24` or later, `await this.ctx.storage.deleteAll()` clears stored data and the scheduled alarm on both SQLite-backed and KV-backed Durable Objects. For earlier compatibility dates, add `delete_all_deletes_alarm` to the Worker's `compatibility_flags` to have `deleteAll()` clear the scheduled alarm; otherwise, a separate `deleteAlarm()` call is required to clear it.
