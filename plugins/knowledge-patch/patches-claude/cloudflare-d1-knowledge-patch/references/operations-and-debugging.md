# Operations and Debugging

## Write permissions

### Write permissions in the dashboard and HTTP API (2025)

Writes through the dashboard's Tables tab require a role with write access. HTTP API writes, including those submitted to `/query`, require `D1:Edit` even for tokens that previously worked with `D1:Read` and another product's `Edit` permission.

## Read diagnostics

### Detailed binding errors by Wrangler version

D1 database and prepared-statement methods throw an `Error` on failure. Log `error.message` for the detailed diagnostic. With Wrangler versions before 3.1.1, read `error?.cause?.message` for the detail.

### Binding error codes

`D1_ERROR` is a generic prefix. Read the rest of the message to identify the failure. `D1_EXEC_ERROR` includes the failing line number, `D1_TYPE_ERROR` can indicate a bound `undefined` (use `null` for SQL NULL), and `D1_COLUMN_NOTFOUND` identifies a missing selected column.

### HTTP query error statuses

The D1 HTTP query API returns `400 Bad Request` for invalid SQL and `429 Too Many Requests` when the database is overloaded.

## Retries and resource failures

### Automatic read-only query retries (2025)

D1 makes up to two retries on retryable errors for queries it classifies as read-only, covering `SELECT`, `EXPLAIN`, and read-only `WITH` queries. Read `D1Result.meta.total_attempts` for the total execution attempts, including the initial attempt.

### Transient errors and safe retries

D1 documents retrying the following failures. Retry at the application level only when the operation is idempotent.

- `D1 DB reset because its code was updated.`
- `Internal error while starting up D1 DB storage caused object to be reset.`
- `Internal error in D1 DB storage caused object to be reset.`
- `Network connection lost.`
- `Cannot resolve D1 DB due to transient issue on remote node.`
- `Can't read from request stream because client disconnected.` Keep the connection open through execution when retrying.

If an automatic retry makes a database write, D1 rolls back that attempt.

### Read replica disconnection

`Replica disconnected from primary.` indicates a network error between a read replica and its primary. Apply the transient-error retry policy to this failure.

### Storage timeouts, overload, and resource resets

For `D1 DB storage operation exceeded timeout which caused object to be reset.`, `D1 DB is overloaded. Requests queued for too long.`, `D1 DB is overloaded. Too many requests queued.`, or `D1 DB's isolate exceeded its memory limit and was reset.`, optimize queries, spread requests over time, or shard the workload. For `D1 DB exceeded its CPU time limit and was reset.`, split the query into smaller shards.

## Timing, analytics, and index recommendations

### SQL execution timing

Read `meta.timings.sql_duration_ms` for the query's execution time in milliseconds on the database instance, excluding network time.

### Per-database metrics through GraphQL

The GraphQL Analytics API exposes per-database read and write rates, query response sizes, and query latency percentiles.

### D1 Insights index recommendations (2026-11-cloudflare-d1-release-notes)

D1 Insights recommendations include a `CREATE INDEX` statement, the queries it is expected to speed up, and their usage metrics. You can enable or disable recommendations through the dashboard, the `cf` CLI, or the API.

```sh
npx cf@latest d1 insights recommendations
```
