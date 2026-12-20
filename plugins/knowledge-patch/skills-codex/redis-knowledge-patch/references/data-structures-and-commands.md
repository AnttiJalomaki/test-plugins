# Data Structures and Commands

## Strings, counters, arrays, and hashes

### Atomic string comparisons

Source batch: 8.0-8.6.

Redis 8.4 adds `DIGEST` to retrieve a string value's digest, conditional `SET` variants for atomic compare-and-set, and `DELEX` for atomic compare-and-delete.

### Atomic multi-key writes with expiration

Source batch: 8.0-8.6.

Redis 8.4 adds `MSETEX` to set multiple string keys with expiration in one atomic operation. Redis 8.4.4 fixes a key-pattern ACL bypass in the command.

### Bounded window counters

Source batch: 8.8.1.

`INCREX` combines integer or floating-point increments, bounds, and expiration in one command for rate-limit counters.

### Array data type

Source batch: 8.8.1.

Redis 8.8 adds an array data type for storing and accessing values by index.

### Compact hashes and `HIMPORT`

Source batch: 8.10.0.

Compact hashes share field names across keys with the same schema. Use `HIMPORT` to bulk-insert compact hashes.

## Lists, sets, sorted sets, and bitmaps

### Moving multiple list elements

Source batch: 8.10.0.

Use `LMOVEM` to move multiple elements between lists with one command. `BLMOVEM` is the blocking variant.

### Counting set unions and differences

Source batch: 8.10.0.

Use `SUNIONCARD` to count members in a set union and `SDIFFCARD` to count members in a set difference. Both return the count directly.

### Sorted-set input counts

Source batch: 8.8.1.

`ZUNION`, `ZINTER`, `ZUNIONSTORE`, and `ZINTERSTORE` accept `AGGREGATE COUNT` to score each result by how many input sets contain it. For example, `ZUNION 2 first second AGGREGATE COUNT` scores shared members 2 and members found in one input 1.

### Bitmap operators

Source batch: 8.0-8.6.

Redis 8.2 adds `DIFF`, `DIFF1`, `ANDOR`, and `ONE` to `BITOP`. For example, `BITOP DIFF out first second` stores bits set in `first` and clear in `second`.

## Streams

### Stream deletion and group references

Source batch: 8.0-8.6.

Redis 8.2 adds `XDELEX` and `XACKDEL` and extends trimming in `XADD` and `XTRIM` with reference strategies such as `DELREF` and `ACKED`. Redis 8.2.7 and 8.4.4 fix approximate trimming (`~`) with either strategy and fix `XDELEX` with `ACKED` after `XGROUP DESTROY`.

### Claiming idle entries during group reads

Source batch: 8.0-8.6.

Redis 8.4 lets `XREADGROUP` return both idle pending entries and new entries in one read. For example, `XREADGROUP GROUP workers reader CLAIM 60000 STREAMS jobs >` can reclaim entries idle for at least 60 seconds.

### Releasing pending stream messages

Source batch: 8.8.1.

A stream consumer can use `XNACK` to explicitly release a pending message for redelivery.

### Idempotent stream production

Source batch: 8.0-8.6.

Redis 8.6 adds `IDMP` and `IDMPAUTO` to `XADD` for at-most-once production, with defaults set by `stream-idmp-duration` and `stream-idmp-maxsize`. Avoid these options in 8.6.0 with `appendonly yes` and `aof-use-rdb-preamble no`, since 8.6.2 fixes restoration of idempotency state after AOF rewrite and expiration of that state after RDB load.

### Cumulative stream reply limits

Source batch: 8.10.0.

`XREAD` and `XREADGROUP` accept `MAXCOUNT` to cap the total number of entries in a reply and `MAXSIZE` to cap its total size across the requested streams.

## Vector sets

### Vector-set result and distance options

Source batch: 8.0-8.6.

`VSIM` gains `WITHATTRIBS` in 8.0.3 to return each element's JSON attribute, and `EPSILON` in 8.0.4 and 8.2.2 to cap distance. For an existing element, use `VSIM vectors ELE item WITHATTRIBS EPSILON 0.2`.
