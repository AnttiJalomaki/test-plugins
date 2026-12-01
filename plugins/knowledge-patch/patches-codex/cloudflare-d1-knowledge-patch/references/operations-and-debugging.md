# Operations and debugging

## Write permissions in the dashboard and HTTP API

Attribution: `2025`.

Writes through the dashboard's Tables tab require a role with write access. HTTP API writes, including those submitted to `/query`, require `D1:Edit` even for tokens that previously worked with `D1:Read` and another product's `Edit` permission.

## Workers Free daily limits and diagnostics

Attribution: `2025`.

Enforcement began on February 10, 2025. When a Workers Free account exceeds its daily D1 limits, queries through the Workers binding and the REST API fail until the next reset at 00:00 UTC.

The error starts with `Your account has exceeded D1's free tier daily row read limit.` or `Your account has exceeded D1's free tier daily row write limit.`, depending on which quota was reached. D1 also sends an email when either daily limit is reached.

## Workers Paid account storage limit

Attribution: `2025`.

The combined D1 storage limit for a Workers Paid account increased from 250 GB to 1 TB.

## Query result size limit

Attribution: `2026-10-cloudflare-d1-release-notes`.

Starting November 4, 2026, D1 rejects query results larger than 50 MB with the error below (REST API imports and exports are exempt). Select only the columns you need and paginate large results with `LIMIT` and `OFFSET`.

```text
D1 query result exceeded the maximum response size limit of 50 MB
```

## HTTP query error statuses

The D1 HTTP query API returns `400 Bad Request` for invalid SQL and `429 Too Many Requests` when the database is overloaded.

## Detailed binding errors by Wrangler version

D1 database and prepared-statement methods throw an `Error` on failure. Log `error.message` for the detailed diagnostic. With Wrangler versions before 3.1.1, read `error?.cause?.message` for the detail.

## Binding error codes

`D1_ERROR` is a generic prefix. Read the rest of the message to identify the failure. `D1_EXEC_ERROR` includes the failing line number, `D1_TYPE_ERROR` can indicate a bound `undefined` (use `null` for SQL NULL), and `D1_COLUMN_NOTFOUND` identifies a missing selected column.

## Automatic read-only query retries

Attribution: `2025`.

D1 makes up to two retries on retryable errors for queries it classifies as read-only, covering `SELECT`, `EXPLAIN`, and read-only `WITH` queries. Read `D1Result.meta.total_attempts` for the total execution attempts, including the initial attempt.

## Transient errors and safe application retries

D1 documents retrying the following failures. Retry at the application level only when the operation is idempotent.

- `D1 DB reset because its code was updated.`
- `Internal error while starting up D1 DB storage caused object to be reset.`
- `Internal error in D1 DB storage caused object to be reset.`
- `Network connection lost.`
- `Cannot resolve D1 DB due to transient issue on remote node.`
- `Can't read from request stream because client disconnected.` Keep the connection open through execution when retrying.

If an automatic retry makes a database write, D1 rolls back that attempt.

`Replica disconnected from primary.` indicates a network error between a read replica and its primary. Apply the transient-error retry policy to this failure.

## Storage timeouts, overload, and resource resets

For `D1 DB storage operation exceeded timeout which caused object to be reset.`, `D1 DB is overloaded. Requests queued for too long.`, `D1 DB is overloaded. Too many requests queued.`, or `D1 DB's isolate exceeded its memory limit and was reset.`, optimize queries, spread requests over time, or shard the workload. For `D1 DB exceeded its CPU time limit and was reset.`, split the query into smaller shards.

## Query execution timing

Read `meta.timings.sql_duration_ms` for the query's execution time in milliseconds on the database instance, excluding network time.

## Regional and per-database metrics

The database dashboard breaks down metrics by the region that processed D1 requests.

The GraphQL Analytics API exposes per-database read and write rates, query response sizes, and query latency percentiles.

## D1 Insights index recommendations

Attribution: `2026-11-cloudflare-d1-release-notes`.

D1 Insights recommendations include a `CREATE INDEX` statement, the queries it is expected to speed up, and their usage metrics. You can enable or disable recommendations through the dashboard, the `cf` CLI, or the API.

```sh
npx cf@latest d1 insights recommendations
```
