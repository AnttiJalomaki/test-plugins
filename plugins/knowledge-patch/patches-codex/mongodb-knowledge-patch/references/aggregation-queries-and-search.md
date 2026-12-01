# Aggregation, queries, and search

## Server time in aggregation

From batch `8.2`: `aggregate()` can use `$currentDate` to return the server's current time.

## Trim character limit

From batch `8.2`: starting in 8.2.8, the `chars` argument to `$trim`, `$ltrim`, and `$rtrim` is limited to 4096 characters.

## Cluster catalog aggregation

From batch `8.2`: use the `$listClusterCatalog` aggregation stage, introduced in 8.1, to inspect the cluster catalog.

## Disk spilling with low free space

From batch `8.2`: starting in 8.1 and 8.0.5, queries that spill to disk fail when free disk space is low.

## Concurrent multi-document transactions

From batch `2026-09-mongodb-release-notes`: `maxConcurrentMultiDocumentTransactions` defaults to 10,000 open multi-document transactions for external clients. Once the server reaches the limit, attempts to start another transaction return `TooManyOpenTransactions`.

## Query and expression memory limits

From batch `2026-09-mongodb-release-notes`: a query that exceeds the greater of 1 GB or 20% of the memory available to the server process fails by default with `ExceededMemoryLimit` or `QueryExceededMemoryLimitNoDiskUseAllowed`.

Set `internalQueryMaxMemoryUsageBytesPerOperation` at startup, at runtime, or through query settings to change the query limit. Use `internalQueryMaxSingleExpressionMemoryUsageBytes` at startup or runtime to change the separate 100 MB limit per expression evaluation.

## Query memory diagnostics

From batch `2026-09-mongodb-release-notes`: use `serverStatus` fields `metrics.query.operationsFailedDueToMemoryLimit` and `metrics.query.peakMemoryUsageOperation` to monitor the operation limit. For supported stages such as `$project` and `$lookup`, classic-engine explain output at `executionStats` verbosity or higher includes `expressionEvaluationPeakMemoryBytes`.

## Query statistics coverage

From batch `8.2`: in 8.2, `$queryStats` reports slow execution-ticket acquisitions in `metrics.delinquentAcquisitions`, `metrics.totalAcquisitionDelinquencyMillis`, and `metrics.maxAcquisitionDelinquencyMillis`. The 8.1 changes also extend query statistics collection to `count` and `distinct`.

## Default query statistics sampling

From batch `2026-09-mongodb-release-notes`: `$queryStats` now collects statistics for `insert`, `update`, and `delete` and samples both reads and writes by default. The read parameter `internalQueryStatsSampleRate` and the write parameter `internalQueryStatsWriteCmdSampleRate` both default to `0.01` (1%).

## Query statistics output

From batch `2026-09-mongodb-release-notes`: update consumers of `$queryStats` to read cursor and batch data from `metrics.cursor`, execution data from `metrics.queryExec`, planner data from `metrics.queryPlanner`, and write data from `metrics.writes`.

## Per-command query settings

From batch `2026-09-mongodb-release-notes`: pass `querySettings` to `find`, `distinct`, or `aggregate` to apply settings to one execution. The server merges them with stored settings for the query shape, giving stored values precedence for conflicting fields.

## Per-shape query time limit

From batch `2026-09-mongodb-release-notes`: at FCV 9.0 or later, set `settings.maxTimeMS` in `setQuerySettings` to impose a time limit on a query shape.

```javascript
db.adminCommand({
  setQuerySettings: { find: "orders", filter: { status: "open" }, $db: "shop" },
  settings: { maxTimeMS: 1000 }
})
```

## Per-shape query knobs

From batch `2026-09-mongodb-release-notes`: at FCV 9.0 or later, use the `queryKnobs` query setting to override supported internal server parameters for a query shape.

## Server-side JavaScript

From batch `2026-09-mongodb-release-notes`: `$accumulator`, `$function`, and `$where` come out of deprecation and run on a WebAssembly-based engine. Server-side JavaScript support excludes `ppc64le`.

## Time series namespaces and renames

From batch `2026-09-mongodb-release-notes`: on time series collections, `find`, `aggregate`, and `listIndexes` return the user-facing namespace in `cursor.ns`. The `renameCollection` command now supports time series collections.

## Search execution statistics

From batch `8.2`: starting in 8.1, explain output includes execution statistics for `$search`, `$searchMeta`, and `$vectorSearch`.

## Search indexes on views

From batch `8.2`: starting in 8.1, `createSearchIndexes`, `updateSearchIndex`, `dropSearchIndex`, and `$listSearchIndexes` work on standard views whose pipelines use only `$addFields`, `$set`, or `$match` wrapping `$expr`. A suitably indexed view supports `$search` and `$searchMeta` with a search index or `$vectorSearch` with a vector search index.
