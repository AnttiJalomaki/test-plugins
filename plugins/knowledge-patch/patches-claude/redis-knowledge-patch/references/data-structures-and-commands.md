# Data Structures and Commands

## Streams

### Stream deletion and trimming
Version boundary: Added in 8.2

Redis adds `XDELEX` and `XACKDEL` and extends `XADD` and `XTRIM` with control over consumer-group references. The `DELREF` and `ACKED` strategies with approximate trimming (`~`) take effect correctly starting in 8.2.7, 8.4.4, and 8.6.0. The same patches correct `XDELEX` with `ACKED` after `XGROUP DESTROY`.

Source: <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.2-release-notes> <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.4-release-notes> <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.6-release-notes>

### Claiming idle entries during group reads
Version boundary: Added in 8.4.0

`XREADGROUP` can claim idle pending entries as well as read incoming entries in one call. For an existing stream and consumer group, `XREADGROUP GROUP workers worker1 CLAIM 60000 STREAMS jobs >` can also claim entries idle for at least 60 seconds.

Source: <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.4-release-notes>

### Idempotent stream production
Version boundary: Added in 8.6.0

`XADD` supports at-most-once production with `IDMP` or `IDMPAUTO`. The stream defaults are controlled by `stream-idmp-duration` and `stream-idmp-maxsize`. In 8.6.0, avoid these `XADD` options when `appendonly yes` is combined with the nondefault `aof-use-rdb-preamble no`.

Source: <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.6-release-notes>

### Releasing pending stream messages
Version boundary: Added in 8.8.0

Stream consumers can use `XNACK` to explicitly release pending messages.

Source: <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.8-release-notes/>

### Cumulative stream reply limits
Version boundary: Added in 8.10.0

`XREAD` and `XREADGROUP` accept `MAXCOUNT` to cap the total number of entries and `MAXSIZE` to cap the total reply size. Both limits apply across the streams in the reply.

Source: <https://github.com/redis/redis/releases/tag/8.10.0>

## Arrays, hashes, lists, and sets

### Array data type
Version boundary: Added in 8.8.0

Redis supports Array as a data type.

Source: <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.8-release-notes/>

### Compact hashes and bulk insertion
Version boundary: Added in 8.10.0

Compact hashes share one copy of field names across keys with the same schema. Use `HIMPORT` to insert compact hashes in bulk.

Source: <https://github.com/redis/redis/releases/tag/8.10.0>

### Moving multiple list elements
Version boundary: Added in 8.10.0

`LMOVEM` moves multiple elements between lists in one call. `BLMOVEM` is the blocking variant.

Source: <https://github.com/redis/redis/releases/tag/8.10.0>

### Set union and difference counts
Version boundary: Added in 8.10.0

`SUNIONCARD` returns the number of members in the union of multiple sets. `SDIFFCARD` returns the number of members in the difference between sets.

Source: <https://github.com/redis/redis/releases/tag/8.10.0>

### Sorted-set count aggregation
Version boundary: Added in 8.8.0

`ZUNION`, `ZINTER`, `ZUNIONSTORE`, and `ZINTERSTORE` accept the `COUNT` aggregator.

Source: <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.8-release-notes/>

## Counters, vector sets, and filters

### Bounded window counters
Version boundary: Added in 8.8.0

For rate-limit counters, `INCREX` combines the increment operations of `INCR`, `INCRBY`, and `INCRBYFLOAT` with bounds and expiration in one command.

Source: <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.8-release-notes/>

### Vector-set result options
Version boundary: Added in 8.0.3, 8.0.4, and 8.2.2

In 8.0.3, `VSIM WITHATTRIBS` can return each result's associated JSON attribute. The `EPSILON` argument sets a maximum distance starting in 8.0.4 and 8.2.2.

Source: <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.0-release-notes> <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.2-release-notes>

### Cuckoo filter failover durability
Version boundary: Changed in 8.2.8, 8.4.5, and 8.6.5

`CF.LOADCHUNK` now replicates the loaded data chunks, preventing silent loss of restored Cuckoo filter data on failover.

Source: <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.2-release-notes> <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.4-release-notes> <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.6-release-notes>
