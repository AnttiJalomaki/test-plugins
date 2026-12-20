# Collections, geospatial queries, and streams

## Lists

### No-op LTRIM
Version boundary: Changed in 7.2.12

`LTRIM` skips the key-modification signal when it removes zero elements.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/7.2.14/00-RELEASENOTES>

### Out-of-range LSET indexes
Version boundary: Changed in 7.2.15, 8.0.12, 8.1.11, 9.0.7, and 9.1.3

On 64-bit builds, `LSET` rejects out-of-range indexes with an index-out-of-range error.

Source: <https://github.com/valkey-io/valkey/releases/tag/7.2.15>, <https://github.com/valkey-io/valkey/releases/tag/8.0.12>, <https://github.com/valkey-io/valkey/releases/tag/8.1.11>, <https://github.com/valkey-io/valkey/releases/tag/9.0.7>, <https://github.com/valkey-io/valkey/releases/tag/9.1.3>

## Sets and sorted sets

### Weighted sorted-set intersections
Version boundary: Changed in 7.2.15, 8.0.12, 8.1.11, 9.0.7, and 9.1.3

`ZINTER` and `ZINTERSTORE` count a weighted score of `NaN` as zero, matching `ZUNION`. A term such as zero times infinity therefore contributes zero regardless of input order.

Source: <https://github.com/valkey-io/valkey/releases/tag/7.2.15>, <https://github.com/valkey-io/valkey/releases/tag/8.0.12>, <https://github.com/valkey-io/valkey/releases/tag/8.1.11>, <https://github.com/valkey-io/valkey/releases/tag/9.0.7>, <https://github.com/valkey-io/valkey/releases/tag/9.1.3>

### Negative sorted-set range offsets
Version boundary: Changed in 8.0.12, 8.1.11, 9.0.7, and 9.1.3

Sorted-set range commands return an empty result for a negative `LIMIT` offset, including on btree-encoded keys.

Source: <https://github.com/valkey-io/valkey/releases/tag/8.0.12>, <https://github.com/valkey-io/valkey/releases/tag/8.1.11>, <https://github.com/valkey-io/valkey/releases/tag/9.0.7>, <https://github.com/valkey-io/valkey/releases/tag/9.1.3>

### Hexadecimal sorted-set scores
Version boundary: Changed in 9.1.3

Valkey again accepts hexadecimal floating-point scores such as `0x10` in sorted-set commands, preserving replication and AOF replay compatibility with Valkey 9.0.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.1.3>

### Distinguishing missing keys in set and sorted-set reads
Version boundary: Added in 9.2.0

`SISMEMBER` with `XX` returns `-1` for a missing key. The `ZRANGE` family with `XX` returns nil for a missing key and an empty result for a range with no matches on an existing key.

```text
SISMEMBER active-users alice XX
ZRANGE leaderboard 0 -1 XX
```

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

### Empty sorted-set score bounds
Version boundary: Changed in 9.2.0

`ZRANGEBYSCORE`, `ZREVRANGEBYSCORE`, `ZCOUNT`, and `ZRANGESTORE` reject a bare `(` or an empty string as a score bound. Earlier releases could interpret those bounds as zero.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

### Sorted-set encoding in OBJECT ENCODING
Version boundary: Changed in 9.2.0

`OBJECT ENCODING` reports `btree` for large sorted sets that previously used the `skiplist` encoding.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

## Geospatial queries

### Polygon geospatial queries
Version boundary: Added in 9.0.0

`GEOSEARCH` supports `BYPOLYGON` to find indexed locations within a specified polygon.

Source: <https://valkey.io/blog/introducing-valkey-9>

## Streams and consumer groups

### XREAD with an empty stream
Version boundary: Changed in 9.0.2

`XREAD` accepts the `+` ID even when the stream is empty.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/9.0.5/00-RELEASENOTES>

### Watch and tracking invalidation for stream groups
Version boundary: Changed in 7.2.15, 8.0.12, 8.1.11, 9.0.7, and 9.1.3

Changes to stream consumer groups or pending entries now invalidate `WATCH` and client-side tracking for the stream key. This applies to mutations through `XGROUP`, `XSETID`, `XREADGROUP`, `XACK`, `XCLAIM`, and `XAUTOCLAIM`.

Source: <https://github.com/valkey-io/valkey/releases/tag/7.2.15>, <https://github.com/valkey-io/valkey/releases/tag/8.0.12>, <https://github.com/valkey-io/valkey/releases/tag/8.1.11>, <https://github.com/valkey-io/valkey/releases/tag/9.0.7>, <https://github.com/valkey-io/valkey/releases/tag/9.1.3>

### Stream deletion with consumer-group references
Version boundary: Added in 9.2.0

`XACKDEL` and `XDELEX` support `KEEPREF`, `DELREF`, and `ACKED` for controlling deletion and consumer-group references. `XACKDEL` with `KEEPREF` returns `1` when it acknowledges an entry whose stream message has already been deleted.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

### Consumer-group lag after trimming
Version boundary: Changed in 7.2.16, 8.0.13, 8.1.12, 9.0.8, 9.1.4, and 9.2.0

`XINFO GROUPS` and `XINFO STREAM ... FULL` account for unread entries removed by `XTRIM` or a trimming `XADD` when reporting consumer-group lag.

Source: <https://github.com/valkey-io/valkey/releases/tag/7.2.16>, <https://github.com/valkey-io/valkey/releases/tag/8.0.13>, <https://github.com/valkey-io/valkey/releases/tag/8.1.12>, <https://github.com/valkey-io/valkey/releases/tag/9.0.8>, <https://github.com/valkey-io/valkey/releases/tag/9.1.4>, <https://github.com/valkey-io/valkey/releases/tag/9.2.0>
