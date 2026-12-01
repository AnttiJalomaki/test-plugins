# Backup, Restore, and Transfer

## Recovery and retention

### Time Travel availability, retention, granularity, and costs

Time Travel is always on for D1 databases that report `version: production` in `wrangler d1 info <database>`. The CLI commands require Wrangler 3.4.0 or later, and the restore window is 7 days on Workers Free and 30 days on Workers Paid.

Time Travel can restore a database to any minute within the plan's retention window.

D1 includes Time Travel history and restore operations at no extra charge.

### Time Travel bookmarks

`wrangler d1 time-travel info` returns the current bookmark by default and accepts `--timestamp` in Unix seconds or RFC 3339 format for a historical bookmark. The same timestamp resolves to the same bookmark, and bookmarks sort lexicographically from oldest to newest.

```sh
wrangler d1 time-travel info example-db --timestamp="$RESTORE_TIMESTAMP"
```

Time Travel bookmarks are restricted to recovery of their source database.

### In-place restore and undo

A Time Travel restore overwrites the database in place, cancels in-flight queries and transactions, and returns a bookmark for the state immediately before the restore. Use that bookmark to undo the restore, or choose another historical bookmark within the retention window.

```sh
wrangler d1 time-travel restore example-db --timestamp="$RESTORE_TIMESTAMP"
wrangler d1 time-travel restore example-db --bookmark="$PRE_RESTORE_BOOKMARK"
```

### Seven-day database undelete window (2026-10-cloudflare-d1-release-notes)

The D1 undelete API accepts requests within seven days of database deletion and returns an error for older deletions. [API reference](https://developers.cloudflare.com/api/resources/d1/subresources/database/methods/undelete/)

### Retention beyond Time Travel

Use Workflows to export D1 through the REST API into R2 when you need to keep a database copy beyond the Time Travel window.

## Import SQL files

### SQLite dump cleanup and import limit

Convert a SQLite file with `sqlite3 database.sqlite3 .dump > database.sql`, then remove `BEGIN TRANSACTION`, `COMMIT`, and any `CREATE TABLE _cf_KV` statement before importing. Split imports larger than 5 GiB into multiple SQL files to stay within the per-file limit.

```sh
wrangler d1 execute example-db --remote --file=database.sql
```

### Oversized import statements

`Statement too long` identifies an individual SQL statement that exceeds D1's statement length limit. Split a large multi-row `INSERT` into several smaller `INSERT` statements within the SQL file.

### Foreign keys during SQL imports

Create referenced tables before loading rows that depend on them. Place `PRAGMA defer_foreign_keys = true` before writes in the import file to defer foreign-key checks until the transaction ends.

```sql
PRAGMA defer_foreign_keys = true;
CREATE TABLE teams (id INTEGER PRIMARY KEY);
CREATE TABLE members (id INTEGER PRIMARY KEY, team_id INTEGER REFERENCES teams(id));
INSERT INTO members (id, team_id) VALUES (1, 10);
INSERT INTO teams (id) VALUES (10);
```

## Export SQL files

### Export restrictions

A running `wrangler d1 export` blocks other database requests.

### Exporting virtual tables (2026-11-cloudflare-d1-release-notes)

Pass `--compatibility=sqlite3_cli_only` to include virtual tables such as FTS5 and R*Tree in a D1 export. For the D1 export API, set `dump_options.compatibility` to `sqlite3_cli_only` in the POST body.

```sh
wrangler d1 export example-db --remote --output=database.sql --compatibility=sqlite3_cli_only
```

### Selective SQL exports

Use `--table` to export one table, `--no-data` to export only schema, or `--no-schema` to export only data. You can combine the table filter with either output option.

```sh
wrangler d1 export example-db --remote --table=users --no-data --output=users-schema.sql
wrangler d1 export example-db --remote --table=users --no-schema --output=users-data.sql
```

## Alpha backups and dumps

### Alpha database backups retired (2025)

As of July 1, 2025, Wrangler v3's `wrangler d1 backup` can no longer create or access D1 alpha backups. Previously saved alpha backups can still be used to migrate to a new generally available D1 database.

### Alpha database dumps

On D1 alpha databases, `await env.DB.dump()` returns an `ArrayBuffer` containing an SQLite-compatible database file. Use `wrangler d1 info <database>` to check the database version.
