# Collections, geospatial queries, and streams

Batch attributions: `7.2.9`, `9.0.0`, `2026-10-valkey-io-valkey-release-notes`, `2026-11-valkey-io-valkey-release-notes`.

## Missing keys and sorted-set ranges

### Distinguishing missing keys in 9.2

`SISMEMBER members alice XX` returns `-1` for a missing set and `0` for a missing member of an existing set. The `ZRANGE` family also accepts `XX`, as in `ZRANGE leaderboard 0 -1 XX`, to return null for a missing key and an empty result for a range with no matches.

### Sorted-set score bounds in 9.2

`ZRANGEBYSCORE`, `ZREVRANGEBYSCORE`, `ZCOUNT`, and `ZRANGESTORE` reject an empty score bound or a bare `(`. Send `0` for an inclusive zero bound or `(0` for an exclusive zero bound.

### Negative sorted-set range offsets

In 8.0.12, 8.1.11, 9.0.7, and 9.1.3, a negative `LIMIT` offset returns an empty result from a sorted-set range command, including for B-tree-encoded keys.

## Sorted-set scores and encoding

### Weighted sorted-set intersections

In 7.2.15, 8.0.12, 8.1.11, 9.0.7, and 9.1.3, `ZINTER` and `ZINTERSTORE` treat a NaN weighted score, such as a zero weight multiplied by an infinite score, as zero. This matches `ZUNION` and makes scores independent of input order in this case.

### Hexadecimal sorted-set scores

Version 9.1.3 again accepts hexadecimal scores such as `ZADD leaderboard 0x10 alice`. This restores replication and AOF replay compatibility with 9.0 for those scores.

### Sorted-set encoding in 9.2

For large sorted sets, `OBJECT ENCODING` reports `btree` in place of `skiplist`. Update monitoring or tests that inspect the encoding name.

## List mutations

### No-op LTRIM in 7.2.12

`LTRIM` now preserves watches on the list key when it removes no elements.

### Out-of-range LSET indexes

On 64-bit builds, versions 7.2.15, 8.0.12, 8.1.11, 9.0.7, and 9.1.3 return an index-out-of-range error for oversized `LSET` indexes.

## Geospatial polygons

### Polygon geospatial queries (9.0.0)

`GEOSEARCH` supports `BYPOLYGON` to find members inside a polygon.

## Stream deletion and consumer-group state

### Stream deletion with consumer-group references in 9.2

Valkey 9.2 adds `XACKDEL` to acknowledge and delete stream entries and `XDELEX` to delete them, with `KEEPREF`, `DELREF`, and `ACKED` modes. Use `ACKED` to require acknowledgment by all groups before deletion. With `KEEPREF`, `XACKDEL` returns `1` for acknowledging an entry even when its stream message has already been deleted.

### Stream consumer-group invalidation

In 7.2.15, 8.0.12, 8.1.11, 9.0.7, and 9.1.3, changes to consumer-group or pending-entry state trigger `WATCH` and client-side tracking invalidation for the stream key. This applies to mutations by `XGROUP`, `XSETID`, `XREADGROUP`, `XACK`, `XCLAIM`, and `XAUTOCLAIM`.

### Consumer-group lag after trimming

In 7.2.16, 8.0.13, 8.1.12, 9.0.8, 9.1.4, and 9.2.0, `XINFO GROUPS` and `XINFO STREAM ... FULL` correct their lag reports when `XTRIM` or a trimming `XADD` removes unread entries.

### Reads from empty streams

Version 9.0.2 makes `XREAD` with the `+` ID handle an empty stream without an error.
