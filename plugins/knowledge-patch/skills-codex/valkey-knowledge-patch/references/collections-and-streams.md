# Sets, lists, geospatial queries, and streams

## Set and sorted-set results

### Distinguishing missing keys in 9.2

Source: `2026-11-valkey-io-valkey-release-notes`.

`SISMEMBER members alice XX` returns `-1` for a missing set and `0` for a missing member of an existing set. The `ZRANGE` family also accepts `XX`, as in `ZRANGE leaderboard 0 -1 XX`, to return null for a missing key and an empty result for a range with no matches.

### Sorted-set score bounds in 9.2

Source: `2026-11-valkey-io-valkey-release-notes`.

`ZRANGEBYSCORE`, `ZREVRANGEBYSCORE`, `ZCOUNT`, and `ZRANGESTORE` reject an empty score bound or a bare `(`. Send `0` for an inclusive zero bound or `(0` for an exclusive zero bound.

### Sorted-set encoding in 9.2

Source: `2026-11-valkey-io-valkey-release-notes`.

For large sorted sets, `OBJECT ENCODING` reports `btree` in place of `skiplist`. Update monitoring or tests that inspect the encoding name.

### Weighted sorted-set intersections

Source: `2026-10-valkey-io-valkey-release-notes`.

In 7.2.15, 8.0.12, 8.1.11, 9.0.7, and 9.1.3, `ZINTER` and `ZINTERSTORE` treat a NaN weighted score, such as a zero weight multiplied by an infinite score, as zero. This matches `ZUNION` and makes scores independent of input order in this case.

### Negative sorted-set range offsets

Source: `2026-10-valkey-io-valkey-release-notes`.

In 8.0.12, 8.1.11, 9.0.7, and 9.1.3, a negative `LIMIT` offset returns an empty result from a sorted-set range command, including for B-tree-encoded keys.

### Hexadecimal sorted-set scores

Source: `2026-10-valkey-io-valkey-release-notes`.

Version 9.1.3 again accepts hexadecimal scores such as `ZADD leaderboard 0x10 alice`. This restores replication and AOF replay compatibility with 9.0 for those scores.

## Lists and geospatial queries

### No-op LTRIM in 7.2.12

Source: `7.2.9`.

`LTRIM` now preserves watches on the list key when it removes no elements.

### Out-of-range LSET indexes

Source: `2026-10-valkey-io-valkey-release-notes`.

On 64-bit builds, 7.2.15, 8.0.12, 8.1.11, 9.0.7, and 9.1.3 return an index-out-of-range error for oversized `LSET` indexes.

### Polygon geospatial queries

Source: `9.0.0`.

`GEOSEARCH` supports `BYPOLYGON` to find members inside a polygon.

## Stream groups, deletion, and lag

### Stream deletion with consumer-group references in 9.2

Source: `2026-11-valkey-io-valkey-release-notes`.

Valkey 9.2 adds `XACKDEL` to acknowledge and delete stream entries and `XDELEX` to delete them, with `KEEPREF`, `DELREF`, and `ACKED` modes. Use `ACKED` to require acknowledgment by all groups before deletion. With `KEEPREF`, `XACKDEL` returns `1` for acknowledging an entry even when its stream message has already been deleted.

### Stream consumer-group invalidation

Source: `2026-10-valkey-io-valkey-release-notes`.

In 7.2.15, 8.0.12, 8.1.11, 9.0.7, and 9.1.3, changes to consumer-group or pending-entry state trigger `WATCH` and client-side tracking invalidation for the stream key. This applies to mutations by `XGROUP`, `XSETID`, `XREADGROUP`, `XACK`, `XCLAIM`, and `XAUTOCLAIM`.

### Consumer-group lag after trimming

Source: `2026-11-valkey-io-valkey-release-notes`.

In the November maintenance releases and 9.2.0, `XINFO GROUPS` and `XINFO STREAM ... FULL` correct their lag reports when `XTRIM` or a trimming `XADD` removes unread entries.

