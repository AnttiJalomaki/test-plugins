# Security, Upgrades, and Access Control

## Access control and authentication

### ACL categories for integrated commands
Version boundary: Changed in 8.0.0

Existing categories such as `@read` and `@write` now cover Search and the integrated data structures, so existing ACLs can grant or deny more commands. For example, `+@read` grants `FT.SEARCH` and `+@all -@write` denies `JSON.SET`. The new categories are `@search`, `@json`, `@timeseries`, `@bloom`, `@cuckoo`, `@cms`, `@topk`, and `@tdigest`.

Source: <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.0-release-notes>

### Key permissions for Search and time series
Version boundary: Changed in 8.0.0

Creating, modifying, or reading a Search index requires ACL key access that covers all the index prefixes. `TS.MGET`, `TS.MRANGE`, and `TS.MREVRANGE` return an error if any matching key is unreadable, while the metadata-only `TS.QUERYINDEX` can return names without read access to the matching keys.

Source: <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.0-release-notes>

### TLS client certificate authentication
Version boundary: Added in 8.6.0

`tls-auth-clients-user` enables automatic authentication based on the client's TLS certificate. The `acl_access_denied_tls_cert` metric counts failed certificate-based authentication attempts.

Source: <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.6-release-notes>

### Server-to-server TLS authentication
Version boundary: Added in 8.10.0

Redis servers can authenticate one another using TLS peer certificates.

Source: <https://github.com/redis/redis/releases/tag/8.10.0>

## Security updates

### Error reply security updates
Version boundary: Changed in 8.0.6, 8.2.5, 8.4.2, and 8.6.1

These releases fix an error-reply injection issue that can let a user manipulate data read by a connection.

Source: <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.0-release-notes> <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.2-release-notes> <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.4-release-notes> <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.6-release-notes>

### RESTORE security updates
Version boundary: Changed in 8.2.8, 8.4.5, and 8.6.5

These releases fix potential remote code execution when restoring affected stream, Bloom, or t-digest data.

Source: <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.2-release-notes> <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.4-release-notes> <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.6-release-notes>

### `RESTORE` security update
Version boundary: Changed in 8.8.1

This release fixes a `RESTORE` vulnerability in RedisBloom and t-digest that could lead to remote code execution.

Source: <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.8-release-notes/>

### Redis 8.8 security update
Version boundary: Changed in 8.8.2

Redis Open Source 8.8.2 is a `SECURITY` update for the 8.8 series. It fixes a TLS client certificate authentication bypass, an ACL key permission bypass affecting `SORT`, `GEORADIUS`, `GEORADIUSBYMEMBER`, `XREAD`, and `XREADGROUP`, and memory-safety issues including CVE-2026-62356 in `CMSketch` RDB loading and a separate RDB loading issue that may lead to remote code execution.

Source: <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.8-release-notes/>

### Redis 8.10 security update
Version boundary: Changed in 8.10.1

Redis 8.10.1 fixes a TLS client certificate authentication bypass and memory corruption during RDB loading, including an issue that may lead to remote code execution.

Source: <https://github.com/redis/redis/releases/tag/8.10.1>

## Startup, upgrades, and restore

### Full-component startup and upgrade paths
Version boundary: Changed in 8.0.0

Start with `redis-server redis-full.conf` to load all components and use the configuration options for Search and the added data structures. Replication and persistence upgrades are supported from earlier Redis with or without the standalone modules, and from Redis Stack 7.2 or 7.4.

Source: <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.0-release-notes>

### Cuckoo filter failover durability
Version boundary: Changed in 8.2.8, 8.4.5, and 8.6.5

`CF.LOADCHUNK` now replicates the loaded data chunks, preventing silent loss of restored Cuckoo filter data on failover.

Source: <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.2-release-notes> <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.4-release-notes> <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.6-release-notes>

### Multi-part AOF backup and restore
Version boundary: Added in 8.10.0

The `BACKUP` command provides node-side backup and restore using multi-part AOF (MP-AOF).

Source: <https://github.com/redis/redis/releases/tag/8.10.0>
