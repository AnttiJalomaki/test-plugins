# Queries, Schema, and Indexing

## Schema definitions and type compatibility

### Descending UDT and vector clustering keys

(5.0.3)

User-defined types and vectors can be clustering columns with `DESC` ordering. In an existing keyspace, for example:

```sql
CREATE TYPE location (latitude double, longitude double);

CREATE TABLE observations (
    device_id int,
    position frozen<location>,
    embedding vector<float, 3>,
    PRIMARY KEY (device_id, position, embedding)
) WITH CLUSTERING ORDER BY (position DESC, embedding DESC);
```

### Materialized views in table descriptions

(5.0.4)

`DESCRIBE TABLE` includes the definitions of materialized views based on the table.

### Table-name length validation

(5.0.6)

Cassandra rejects table names that are too long to fit in the corresponding filenames.

### Scalar-only `BytesType` compatibility

(5.0.7)

`BytesType` (CQL `blob`) is considered compatible only with scalar types.

## Query result resolution

### Aggregates on descending clustering columns

(5.0.4)

The `min` and `max` aggregates return the correct extrema for clustering columns declared with `DESC` ordering.

### Fetch limits for unresolved static rows

(5.0.4)

Replica filtering protection can fetch beyond the query's row limit when resolving a static row.

## Index selection and values

### Legacy secondary index precedence

(5.0.4)

When a column has both a legacy secondary index (2i) and a Storage-Attached Indexing (SAI) index, Cassandra gives the legacy index priority.

### Empty values in indexes

(5.0.4)

Indexing skips empty values for non-literal types and for types that disallow empty values.

## SAI query correctness and component validation

### SAI intersection queries over repaired data

(5.0.4)

SAI fixes a consistency issue in intersection queries that combine repaired index matches with matches on multiple non-indexed columns.

### SAI queries with non-indexed composite columns containing maps

(5.0.5)

SAI queries now handle tables with multiple columns where a non-indexed composite column contains a map.

### Range tombstones in SAI queries on static columns

(5.0.9)

Replicas send range tombstones to the coordinator for SAI queries on static columns, so the coordinator can account for range deletions when reconciling results.

### SAI component checksum validation

(5.0.9)

Checksum validation accounts for segment boundaries when checking Storage-Attached Indexing (SAI) components.

## Index availability, state, and metrics

### SAI availability after restart

(5.0.5)

Already-built SAI indexes are queryable by the time a restarted node is marked `UP`.

### Forcing the optimized index status format

(5.0.7)

Cassandra can be configured to make `IndexStatusManager` always use the optimized index status format.

### SAI metrics in `nodetool tablestats`

(5.0.3)

Run `nodetool tablestats` to see selected Storage-Attached Indexing (SAI) state and query-performance metrics alongside table statistics.

## Prepared-statement invalidation

### Prepared-statement invalidation through JMX

(5.0.6)

Invoke `dropPreparedStatements` on the `StorageService` MBean to invalidate prepared statements on the node.
