# Indexing and Query Correctness

## Index selection and values

### Legacy secondary index precedence (5.0.4)

When a column has both a legacy secondary index (2i) and a Storage-Attached Indexing (SAI) index, Cassandra gives the legacy index priority.

### Empty values in indexes (5.0.4)

Indexing skips empty values for non-literal types and for types that disallow empty values.

## SAI availability, status, and component validation

### SAI availability after restart (5.0.5)

Already-built SAI indexes are queryable by the time a restarted node is marked `UP`.

### Forcing the optimized index status format (5.0.7)

Cassandra can be configured to make `IndexStatusManager` always use the optimized index status format.

### SAI component checksum validation (5.0.9)

Checksum validation accounts for segment boundaries when checking Storage-Attached Indexing (SAI) components.

## Query filtering and reconciliation

### Fetch limits for unresolved static rows (5.0.4)

Replica filtering protection can fetch beyond the query's row limit when resolving a static row.

### SAI intersection queries over repaired data (5.0.4)

SAI fixes a consistency issue in intersection queries that combine repaired index matches with matches on multiple non-indexed columns.

### SAI queries with non-indexed composite columns containing maps (5.0.5)

SAI queries now handle tables with multiple columns where a non-indexed composite column contains a map.

### Range tombstones in SAI queries on static columns (5.0.9)

Replicas send range tombstones to the coordinator for SAI queries on static columns, so the coordinator can account for range deletions when reconciling results.

## Indexes during compaction

### Secondary-index notifications for fully expired SSTables (5.0.6)

During compaction, Cassandra notifies secondary index implementations about rows in fully expired SSTables so that they can clean up stale index entries.

### Level-zero sharding with SAI vector indexes (5.0.7)

Cassandra automatically skips level-zero (L0) sharding when an SAI vector index is present on the table.
