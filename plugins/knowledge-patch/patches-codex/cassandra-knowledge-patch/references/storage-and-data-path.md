# Storage and Data Path

## Mutations and expiry

### Collection deletions in multi-collection mutations

(5.0.4)

Mutation serialization preserves complex collection deletions when a mutation affects multiple collections in the same row.

### TTL updates with the same expiration time

(5.0.5)

Updating a column with a different TTL that yields the same expiration time now resolves deterministically, avoiding repair mismatches.

## SSTable creation and read paths

### SSTable production notifications

(5.0.3)

`CQLSSTableWriter` can notify its caller when it produces an SSTable.

### SSTable format selection in `CQLSSTableWriter`

(5.0.5)

When writing SSTables with `CQLSSTableWriter`, you can explicitly select BTI or Big as the output format.

### Date and time vectors in `CQLSSTableWriter`

(5.0.7)

When generating SSTables with `CQLSSTableWriter`, you can write vectors of CQL `date` or `time` values.

### Large memory-mapped trie indexes

(5.0.5)

Cassandra can read memory-mapped trie indexes larger than 2 GiB.

### Range queries on early-open BTI SSTables

(5.0.6)

Range queries can read BTI SSTables that Cassandra opens before the writer finishes.

### SSTable headers during schema disagreement

(4.0.21)

Cassandra fixes a failure during schema disagreement that could throw `ClassCastException` and corrupt SSTable headers.

## Compaction and index cleanup

### Unified Compaction size validation

(5.0.5)

Unified Compaction now correctly validates the minimum and target SSTable sizes configured for a table.

### Suspect SSTables during compaction

(5.0.5)

Compaction marks an SSTable as suspect when it encounters a corrupt read from that SSTable.

### Secondary-index notifications for fully expired SSTables

(5.0.6)

During compaction, Cassandra notifies secondary index implementations about rows in fully expired SSTables so that they can clean up stale index entries.

### Level-zero sharding with SAI vector indexes

(5.0.7)

Cassandra automatically skips level-zero (L0) sharding when an SAI vector index is present on the table.

### First-token matches in leveled scans

(4.0.21)

When selecting SSTables for a leveled scan over a token range, Cassandra accounts for matches at an SSTable’s first token.

### Free-space checks for compaction

(5.0.9)

Cassandra uses the estimated compressed table size when checking whether enough disk space is available for a compaction.

## Snapshot creation and recovery

### Snapshot names in SSTable paths

(5.0.5)

SSTable file path validation applies less restrictive checks to the snapshot name in the path.

### Snapshot name validation

(4.0.21)

Cassandra validates snapshot names at creation, including tags supplied with `nodetool snapshot -t`. An invalid tag causes snapshot creation to fail.

### Snapshot schemas for descending UDT keys

(5.0.3)

Snapshot schema CQL includes the definitions of UDTs used as descending clustering columns, so those types can be recreated when restoring the schema.

### Legacy snapshot schema loading

(5.0.8)

`SnapshotLoader` can load schemas for tables created before Cassandra 2.1 whose snapshot directory paths omit the table ID.

## Caches, commit logs, and heap dumps

### Optional key-cache preservation

(5.0.3)

SSTable deletion supports a flag that skips key-cache invalidation.

### Commit log replay after CRC errors

(5.0.5)

When commit log replay skips a sync block because of a CRC error, it can continue with the following blocks.

### Heap dumps for handled exceptions

(5.0.7)

Cassandra skips heap dump generation for handled exceptions.
