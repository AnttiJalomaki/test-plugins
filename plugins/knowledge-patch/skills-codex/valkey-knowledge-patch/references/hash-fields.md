# Hash fields and expiration

## Field expiration and conditional writes

### Set and inspect individual hash-field TTLs
Version boundary: Added in 9.0.0

Valkey adds per-field TTLs through the Redis 8.0 API, so clients that support that API can use it with Valkey, including GLIDE 2.1.0. `HEXPIRE` sets a TTL in seconds on one or more fields, `HTTL` returns the remaining seconds, and `HEXPIRETIME` returns the Unix expiration timestamp in seconds, with one result per field.

```python
from glide_sync import GlideClient, GlideClientConfiguration, NodeAddress

client = GlideClient.create(GlideClientConfiguration([NodeAddress("localhost", 6379)]))
client.hset("flags:42", {"baseline": "on", "trial": "on"})
client.hexpire("flags:42", 60, ["trial"])
client.httl("flags:42", ["trial"])
client.hexpiretime("flags:42", ["trial"])
```

Source: <https://valkey.io/blog/hash-fields-expiration>

### Set or refresh TTLs while writing or reading fields
Version boundary: Added in 9.0.0

`HSETEX` can set field values and their TTLs in one call, and `HGETEX` can read fields and refresh their TTLs in one call. In GLIDE, pass `expiry=ExpirySet(ExpiryType.MILLSEC, 60_000)` to `hsetex` with a mapping of fields to values or to `hgetex` with the fields to read to give them a 60-second TTL.

Source: <https://valkey.io/blog/hash-fields-expiration>

### HGETEX expiration options
Version boundary: Added in 9.0.0

`HGETEX key [EX seconds | PX milliseconds | EXAT unix-time-seconds | PXAT unix-time-milliseconds | PERSIST] FIELDS numfields field [field ...]` belongs to `@write` and returns values in request order, with a null for each missing field. Choose at most one expiration option, using `PERSIST` to clear field TTLs or passing `EX 0`, `PX 0`, or a past `EXAT` or `PXAT` timestamp to return the values and remove those fields immediately.

```text
HSET notes:42 draft pending
HGETEX notes:42 EX 0 FIELDS 1 draft
HGETEX notes:42 FIELDS 1 draft
```

Source: <https://valkey.io/commands/hgetex/>

### HSETEX conditional writes
Version boundary: Changed in 9.0.2

`HSETEX` accepts `FNX` and `FXX` case-insensitively and avoids creating an empty hash when it adds no fields.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/9.0.5/00-RELEASENOTES>

### Past expiration with HEXPIRE
Version boundary: Changed in 9.0.2

When the requested expiration is in the past, `HEXPIRE` deletes fields only when its validation rules pass.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/9.0.5/00-RELEASENOTES>

### Expired-field removal timing
Version boundary: Added in 9.0.0

Valkey removes expired hash fields through its background expiration job. A read such as `HGET` can still return a field after its TTL elapses, until the job removes it.

Source: <https://valkey.io/blog/hash-fields-expiration>

### Required FIELDS keyword for hash expiration commands
Version boundary: Changed in 9.0.6 and 9.1.2

`HPERSIST`, `HTTL`, `HPTTL`, `HEXPIRETIME`, and `HPEXPIRETIME` return a syntax error if the `FIELDS` keyword is missing.

```text
HTTL profile:42 FIELDS 1 token
```

Source: <https://github.com/valkey-io/valkey/releases/tag/9.0.6>, <https://github.com/valkey-io/valkey/releases/tag/9.1.2>

### Hash keys named fields
Version boundary: Changed in 9.0.7 and 9.1.3

`HSETEX` and `HGETEX` accept `fields` as the hash key name.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.0.7>, <https://github.com/valkey-io/valkey/releases/tag/9.1.3>

## Reading and deleting fields

### HRANDFIELD with no available field
Version boundary: Changed in 9.0.2

`HRANDFIELD` returns a null reply when it finds no field to return.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/9.0.5/00-RELEASENOTES>

### Atomic hash-field retrieval and deletion
Version boundary: Added in 9.1.0

`HGETDEL key FIELDS numfields field [field ...]` returns the values of the specified hash fields and deletes those fields atomically.

```text
HSET job:42 status pending retries 3
HGETDEL job:42 FIELDS 1 status
```

Source: <https://valkey.io/blog/valkey-9-1-delivers-improvements-in-security-performance-and-more/>

### HGETDEL syntax validation
Version boundary: Changed in 9.1.1

`HGETDEL` returns a syntax error when the `FIELDS` keyword is missing or misplaced.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/9.1.1/00-RELEASENOTES>

## Field expiration during loading, replication, and copying

### Hash-field TTLs during import and loading
Version boundary: Changed in 9.0.2

Import mode and data loading accept zero as a hash-field TTL. Import mode rejects negative TTLs.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/9.0.5/00-RELEASENOTES>

### Expired hash fields in replication and AOF
Version boundary: Changed in 9.0.7 and 9.1.3

`HDEL`, `HGETDEL`, `HPERSIST`, and `HEXPIRE` omit fields they treat as expired when propagating the command. This keeps replica and AOF replay behavior in sync.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.0.7>, <https://github.com/valkey-io/valkey/releases/tag/9.1.3>

### Copying hashes with expired fields
Version boundary: Changed in 9.0.7 and 9.1.3

`COPY` includes expired hash fields that still await cleanup so their subsequent deletion propagates to replicas.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.0.7>, <https://github.com/valkey-io/valkey/releases/tag/9.1.3>

## Paths

### Path Hash
Version boundary: Added in 9.2.0

Path Hash stores fields at binary-safe paths. `PHPATHEXISTS` checks whether a path exists, `PHPATHSCAN` iterates paths in order, and `PHSCAN` iterates fields and values at one exact path. `PHPREFIXES` returns matches longest-first with paging and `EXCLUDESELF`, and `PHPATHCOUNT` can count paths under a prefix.

`PHPATHDEL key path [WITHSUBPATHS]` deletes the exact path or its subtree and returns the number of paths deleted. Deleting the last path removes the key and emits the generic `del` event.

```text
PHPATHDEL routes /service WITHSUBPATHS
```

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>
