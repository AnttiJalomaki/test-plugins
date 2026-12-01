# Storage, SSTables, and Recovery

## Compaction validation and SSTable selection

### Unified Compaction size validation (5.0.5)

Unified Compaction now correctly validates the minimum and target SSTable sizes configured for a table.

### Suspect SSTables during compaction (5.0.5)

Compaction marks an SSTable as suspect when it encounters a corrupt read from that SSTable.

### Free-space checks for compaction (5.0.9)

Cassandra uses the estimated compressed table size when checking whether enough disk space is available for a compaction.

### First-token matches in leveled scans (4.0.21)

When selecting SSTables for a leveled scan over a token range, Cassandra accounts for matches at an SSTable’s first token.

## SSTable reads and deletion

### Large memory-mapped trie indexes (5.0.5)

Cassandra can read memory-mapped trie indexes larger than 2 GiB.

### Range queries on early-open BTI SSTables (5.0.6)

Range queries can read BTI SSTables that Cassandra opens before the writer finishes.

### Optional key-cache preservation (5.0.3)

SSTable deletion supports a flag that skips key-cache invalidation.

## Generating SSTables

### SSTable production notifications (5.0.3)

`CQLSSTableWriter` can notify its caller when it produces an SSTable.

### SSTable format selection in `CQLSSTableWriter` (5.0.5)

When writing SSTables with `CQLSSTableWriter`, you can explicitly select BTI or Big as the output format.

### Date and time vectors in `CQLSSTableWriter` (5.0.7)

When generating SSTables with `CQLSSTableWriter`, you can write vectors of CQL `date` or `time` values.

## Snapshots and schema restoration

### Snapshot names in SSTable paths (5.0.5)

SSTable file path validation applies less restrictive checks to the snapshot name in the path.

### Snapshot name validation (4.0.21)

Cassandra validates snapshot names at creation, including tags supplied with `nodetool snapshot -t`. An invalid tag causes snapshot creation to fail.

### Snapshot schemas for descending UDT keys (5.0.3)

Snapshot schema CQL includes the definitions of UDTs used as descending clustering columns, so those types can be recreated when restoring the schema.

### Legacy snapshot schema loading (5.0.8)

`SnapshotLoader` can load schemas for tables created before Cassandra 2.1 whose snapshot directory paths omit the table ID.

## Replay, startup, and schema disagreement

### Commit log replay after CRC errors (5.0.5)

When commit log replay skips a sync block because of a CRC error, it can continue with the following blocks.

### Heartbeat writes for the data resurrection check (4.1.12)

The data resurrection startup check writes its heartbeat file atomically when possible and has a fallback write path.

### SSTable headers during schema disagreement (4.0.21)

Cassandra fixes a failure during schema disagreement that could throw `ClassCastException` and corrupt SSTable headers.
