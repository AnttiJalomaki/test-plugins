# Security, Upgrades, and Access Control

## Security fixes

### Redis 8.8 security upgrade

Source batch: 2026-12-redis-open-source-documentation.

Upgrade Redis 8.8 deployments to 8.8.2 for fixes to ACL key permissions, TLS client certificate authentication, and RDB loading, including CVE-2026-62356. The ACL fix covers `SORT`, `GEORADIUS`, `GEORADIUSBYMEMBER`, `XREAD`, and `XREADGROUP`.

### Redis 8.10 security upgrade

Source batch: 8.10.0.

Upgrade 8.10 deployments to 8.10.1 for fixes to a TLS certificate authentication bypass, potential remote code execution during RDB loading, and other memory-safety issues including CVE-2026-62356 in Count-Min Sketch loading.

### Bloom and t-digest security update

Source batch: 8.8.1.

Upgrade 8.8 deployments to 8.8.1 for the Bloom and t-digest `RESTORE` fix, which addresses a remote code execution risk.

### Early security updates

Source batch: 8.0-8.6.

Redis 8.0.2 fixes the `redis-check-aof` RCE risk, 8.0.3 fixes HyperLogLog memory corruption, and 8.0.4 and 8.2.2 fix Lua memory and user-isolation issues. Redis 8.2.3 fixes the `XACKDEL` RCE risk, and 8.0.6, 8.2.5, 8.4.2, and 8.6.1 fix response injection through error replies.

### 2026 remote-code-execution fixes

Source batch: 8.0-8.6.

Redis 8.2.6, 8.4.3, and 8.6.3 fix RCE risks in client unblocking, Lua, and `RESTORE`, including Time Series and probabilistic types. Redis 8.2.8, 8.4.5, and 8.6.5 fix additional `RESTORE` RCE risks involving stream consumer groups, Bloom, and t-digest.

### Log privacy and Sentinel configuration

Source batch: 8.0-8.6.

Redis 8.2.4 and 8.4.1 redact personally identifiable information from JSON and Time Series server logs. Redis 8.6.4 fixes configuration injection through `SENTINEL SET`.

## Access control and certificate authentication

### Expanded ACL categories

Source batch: 8.0-8.6.

Redis 8 includes Search, JSON, time-series, and probabilistic commands in existing ACL categories, so `+@read` now grants `FT.SEARCH` and `+@all -@write` excludes `JSON.SET`. Custom rules can target `@search`, `@json`, `@timeseries`, `@bloom`, `@cuckoo`, `@cms`, `@topk`, and `@tdigest`.

### Search index and time-series key permissions

Source batch: 8.0-8.6.

A user's ACL key patterns must cover every key that matches the index prefixes to create, modify, or read a Search index. `TS.MGET`, `TS.MRANGE`, and `TS.MREVRANGE` fail if any matching key is unreadable, while `TS.QUERYINDEX` can read matching metadata without sample read permission.

### TLS client certificate authentication

Source batch: 8.0-8.6.

Redis 8.6 adds `tls-auth-clients-user` for automatic client authentication from TLS certificates. Monitor the `acl_access_denied_tls_cert` counter for failed certificate-based authentication attempts.

### Server-to-server TLS authentication

Source batch: 8.10.0.

Redis servers can authenticate one another using TLS peer certificates.

## Startup and upgrades

### Full-component startup and upgrades

Source batch: 8.0-8.6.

Start Redis 8 with `redis-server redis-full.conf` to load all integrated components and use their configuration settings. Upgrades by replication or persistence are supported from earlier Redis with or without the standalone Search, JSON, Time Series, and Bloom modules, and from Redis Stack 7.2 or 7.4.
