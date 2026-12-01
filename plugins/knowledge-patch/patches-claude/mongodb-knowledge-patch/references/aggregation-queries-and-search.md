# Aggregation, queries, and search

## Query limits and execution settings

### Query and expression memory limits [^2026-09-mongodb-release-notes]

A query that exceeds the greater of 1 GB or 20% of the memory available to the server process fails by default with `ExceededMemoryLimit` or `QueryExceededMemoryLimitNoDiskUseAllowed`. Set `internalQueryMaxMemoryUsageBytesPerOperation` at startup, at runtime, or through query settings to change the query limit, and use `internalQueryMaxSingleExpressionMemoryUsageBytes` at startup or runtime to change the separate 100 MB limit per expression evaluation.

### Disk spilling with low free space [^8.2]

Starting in 8.1 and 8.0.5, queries that spill to disk fail when free disk space is low.

### Per-command query settings [^2026-09-mongodb-release-notes]

Pass `querySettings` to `find`, `distinct`, or `aggregate` to apply settings to one execution. The server merges them with stored settings for the query shape, giving stored values precedence for conflicting fields.

### Per-shape query time limit [^2026-09-mongodb-release-notes]

At FCV 9.0 or later, set `settings.maxTimeMS` in `setQuerySettings` to impose a time limit on a query shape.

```javascript
db.adminCommand({
  setQuerySettings: { find: "orders", filter: { status: "open" }, $db: "shop" },
  settings: { maxTimeMS: 1000 }
})
```

### Per-shape query knobs [^2026-09-mongodb-release-notes]

At FCV 9.0 or later, use the `queryKnobs` query setting to override supported internal server parameters for a query shape.

## Aggregation and server-side scripting

### Server-side JavaScript [^2026-09-mongodb-release-notes]

`$accumulator`, `$function`, and `$where` come out of deprecation and run on a WebAssembly-based engine. Server-side JavaScript support excludes `ppc64le`.

### Server time in aggregation [^8.2]

`aggregate()` can use `$currentDate` to return the server's current time.

### Trim character limit [^8.2]

Starting in 8.2.8, the `chars` argument to `$trim`, `$ltrim`, and `$rtrim` is limited to 4096 characters.

### Cluster catalog aggregation [^8.2]

Use the `$listClusterCatalog` aggregation stage, introduced in 8.1, to inspect the cluster catalog.

## Search indexes and execution

### Search indexes on views [^8.2]

Starting in 8.1, `createSearchIndexes`, `updateSearchIndex`, `dropSearchIndex`, and `$listSearchIndexes` work on standard views whose pipelines use only `$addFields`, `$set`, or `$match` wrapping `$expr`. A suitably indexed view supports `$search` and `$searchMeta` with a search index or `$vectorSearch` with a vector search index.

### Search execution statistics [^8.2]

Starting in 8.1, explain output includes execution statistics for `$search`, `$searchMeta`, and `$vectorSearch`.

## Time series commands

### Time series namespaces and renames [^2026-09-mongodb-release-notes]

On time series collections, `find`, `aggregate`, and `listIndexes` return the user-facing namespace in `cursor.ns`. The `renameCollection` command now supports time series collections.

[^2026-09-mongodb-release-notes]: Source batch: `2026-09-mongodb-release-notes`.
[^8.2]: Source batch: `8.2`.
