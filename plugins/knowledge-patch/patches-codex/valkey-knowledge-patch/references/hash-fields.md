# Hash fields and expiration

## Field TTLs and expiration timing

### Set and inspect TTLs for individual hash fields

Source: `9.0-hash-field-expiration`.

Valkey 9.0 supports the Redis 8.0 hash field expiration API, including through GLIDE 2.1.0. Use `hexpire` to set a TTL in seconds on one or more fields, then use `httl` for the remaining seconds or `hexpiretime` for the Unix expiration timestamp in seconds, with one result per field.

```python
from glide_sync import GlideClient, GlideClientConfiguration, NodeAddress

client = GlideClient.create(
    GlideClientConfiguration([NodeAddress("localhost", 6379)], request_timeout=500)
)
client.hset("session:42", {"recent_page": "/settings", "profile": "active"})
client.hexpire("session:42", 60, ["recent_page"])
remaining_seconds = client.httl("session:42", ["recent_page"])
expires_at = client.hexpiretime("session:42", ["recent_page"])
```

### Refresh a field TTL on reads and writes

Source: `9.0-hash-field-expiration`.

Use `HSETEX` to write a field and set its TTL in one call, and `HGETEX` to read a field and refresh its TTL in one call. In GLIDE, both methods take an `expiry` argument, such as `ExpirySet(ExpiryType.MILLSEC, 60_000)` for a 60-second lifetime.

### Hash field removal timing

Source: `9.0-hash-field-expiration`.

The background expiration job removes expired hash fields. A field can still be readable after its TTL elapses until the job removes it.

### HGETEX expiration options

Source: `9.0.0`.

Place at most one expiration option before `FIELDS <count> <field> ...`. Use `EX` or `PX` for a relative TTL in seconds or milliseconds, `EXAT` or `PXAT` for Unix time in the same units, and `PERSIST` to clear the field TTLs. With no option, the command behaves like `HMGET`. The reply follows field order, and the command belongs to the `@write` ACL category.

A zero relative TTL or a past absolute timestamp returns the field values and immediately removes those fields.

```text
HSET session:42 token abc
HGETEX session:42 PX 0 FIELDS 1 token
```

### Required FIELDS keyword for hash expiration commands

Source: `2026-09-valkey-io-valkey-release-notes`.

In 9.0.6 and 9.1.2, `HPERSIST`, `HTTL`, `HPTTL`, `HEXPIRETIME`, and `HPEXPIRETIME` return a syntax error when `FIELDS` is omitted.

```text
HTTL session:42 FIELDS 1 token
```

## Field writes, deletion, and reads

### Conditional hash-field updates

Source: `9.0.0`.

In 9.0.0, `HSETEX` with `FXX` leaves a missing hash absent. Version 9.0.2 accepts `FNX` and `FXX` case-insensitively, also avoids empty hashes when a conditional write adds no fields, and emits `HSETEX` keyspace notifications only after validation. In 9.0.2, `HEXPIRE` applies its conditions even when the requested expiration is in the past.

### Atomic hash-field retrieval and deletion

Source: `9.1.0`.

`HGETDEL key FIELDS count field [field ...]` returns the requested hash field values and deletes those fields atomically. Version 9.1.1 rejects a missing or misplaced `FIELDS` keyword with a syntax error.

```text
HSET job:42 status pending payload send-email
HGETDEL job:42 FIELDS 2 status payload
```

### Hash keys named fields

Source: `2026-10-valkey-io-valkey-release-notes`.

Versions 9.0.7 and 9.1.3 accept `fields` as a key name in `HSETEX` and `HGETEX`, as in `HGETEX fields EX 60 FIELDS 1 token`.

### Reads from empty streams and hashes

Source: `9.0.0`.

Version 9.0.2 makes `XREAD` with the `+` ID handle an empty stream without an error and makes `HRANDFIELD` return null when no field can be found. Version 9.0.5 fixes `HRANDFIELD` hangs when the requested count exceeds the number of unexpired fields and returns a valid error from `HPERSIST` on a key of the wrong type.

## Propagation and copying

### Expired hash fields in replication and AOF

Source: `2026-10-valkey-io-valkey-release-notes`.

In 9.0.7 and 9.1.3, `HDEL`, `HGETDEL`, `HPERSIST`, and `HEXPIRE` omit fields they treat as expired when propagating changes to replicas or AOF.

### Expiration cleanup after copying hashes

Source: `2026-10-valkey-io-valkey-release-notes`.

In 9.0.7 and 9.1.3, `COPY` carries over expired fields that are still awaiting cleanup so their eventual deletion reaches replicas.

## Path Hash

### Path Hash in 9.2

Source: `2026-11-valkey-io-valkey-release-notes`.

Path Hash stores fields at binary-safe paths. Use `PHPATHEXISTS` to test for a path, `PHSCAN` to scan fields at one exact path, `PHPATHSCAN` for ordered incremental traversal of paths, and `PHPATHCOUNT` to count paths, optionally under a prefix. `PHPREFIXES` returns matching prefixes longest first with pagination and supports `EXCLUDESELF`.

`PHPATHDEL routes /eu WITHSUBPATHS` deletes the path and its subtree and returns the number of paths deleted. Omit `WITHSUBPATHS` for an exact-path deletion. Deleting the last path removes the key and emits a generic `del` event.

