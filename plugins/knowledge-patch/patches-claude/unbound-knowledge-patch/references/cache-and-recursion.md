# Cache and Recursion

Parenthetical batch identifiers attribute guidance to its source; explicit versions in the text retain their stated scope.

## Subnet module activation and ECS caching

### Explicit subnet cache activation (batch 1.23.0)

`module-config` now defaults to `"validator iterator"` for every build. If you relied on `--enable-subnet` to activate EDNS Client Subnet handling, add `subnetcache` explicitly to the module chain.

```conf
server:
    module-config: "subnetcache validator iterator"
```

### EDNS Client Subnet cache and prefix settings

Version 1.6.2 deprecates `client-subnet-opcode` and changes the default `max-client-subnet-ipv6` to 56. Version 1.8.2 adds `min-client-subnet-ipv4` and `min-client-subnet-ipv6` for minimum prefixes and `max-ecs-tree-size-ipv4` and `max-ecs-tree-size-ipv6` for cache tree limits.

### Global cache use during ECS forwarding

In 1.6.7, queries eligible for ECS forwarding can use the global cache. Set `client-subnet-always-forward: yes` to bypass that lookup.

### Subnet cache prefetch

Since 1.18.0, prefetch can refresh EDNS Client Subnet entries in the subnet cache.

### EDNS Client Subnet caching and errors (batch 1.24.0)

When a client sends `0.0.0.0/0`, Unbound stores the result of the subnetless subquery in the global cache unless the name and address are configured for subnet treatment, in which case it uses the subnet cache. Failure to create an ECS subquery now returns `SERVFAIL`.

### EDNS Client Subnet failure caching (batch 1.25.0)

After an ECS lookup failure such as a timeout, Unbound stores `SERVFAIL` for the query name in the subnet cache for a couple of seconds, leaving the global cache free of that failure. For scope-zero queries that issue a subnetless subquery, `forward-no-cache` and `stub-no-cache` suppress caching the result.

### Missing ECS in an upstream reply

With upstream EDNS Client Subnet enabled, 1.23.1 discards replies missing an expected ECS option and issues a separate subnetless subquery. Unbound can coalesce those subnetless lookups (CVE-2025-5994).

## Serving expired answers

### Serve-expired defaults (batch 1.23.0)

`serve-expired-ttl` now defaults to `86400`, allowing expired data to be served for up to one day after expiration. `serve-expired-client-timeout` now defaults to `1800` milliseconds, giving a fresh lookup 1.8 seconds before falling back to expired data.

### Serve-expired cache updates (batch 1.23.0)

With `serve-expired` enabled, newly fetched data can refresh the cache before validation finishes again. Updates to delegation and validation data can replace expired records that would otherwise be available for a later DNSSEC-validated stale answer.

### Serve-stale accounting

Version 1.10.0 renames the `num.zero_ttl` statistic to `num.expired` as `serve-expired-reply-ttl` makes the reply TTL configurable. It also applies `serve-expired-ttl` to answers from `cachedb`.

### External cache check before stale answers

When serve-expired and `cachedb` are both active, Unbound checks the external cache before serving an expired answer. This is the default in 1.20.0 and can be disabled with `cachedb-check-when-serve-expired: no` in the `cachedb:` block.

### Expired-reply TTL cap (batch 1.24.0)

In 1.24.1, `serve-expired-reply-ttl` is capped at the record’s original TTL.

### Expired external-cache responses (batch 1.26.0)

Serve-expired handling for `cachedb` skips storing bogus responses.

### Stale answers with policy CNAME redirects

On 1.10.0 through 1.25.1, the stale-answer timeout can crash the resolver when `serve-expired: yes` is combined with a `response-ip` CNAME redirect or an `rpz-cname-override`. Use 1.25.2 for this configuration (CVE-2026-55717).

## TTL rules and cached failures

### Minimum negative cache TTL

Set `cache-min-negative-ttl: 30` in the `server:` block to give NXDOMAIN and NODATA cache entries a TTL floor of 30 seconds (1.20.0).

### Zero-TTL cache handling (batch 1.24.0)

In 1.24.1, cached records expire at TTL zero, and `cachedb` skips upstream answers with a TTL of zero.

### High-order bit in TTLs (batch 1.24.0)

Version 1.24.1 decodes a TTL with the high-order bit set as a positive value, following RFC 8767 section 4.

### Prefetch TTL after a CNAME (batch 1.22.0)

A short-lived CNAME now limits the prefetch TTL of responses that follow it in the alias chain.

### Original DNAME TTL on synthesized CNAMEs

Since 1.19.3, a synthesized CNAME inherits the TTL of the DNAME that produced it, including when synthesis uses a cached DNAME.

### DNAME cache lifetimes (batch 1.25.0)

Cache TTL policy now applies to DNAME records and their synthesized CNAMEs in replies sent to clients. When an authoritative DNAME has TTL zero, Unbound can answer from cache for one second and still send TTL zero.

### Zero-TTL DNAME cache lifetime (batch 1.26.0)

Synthesizing a CNAME from a cached zero-TTL DNAME no longer extends the DNAME's cache lifetime.

### NSEC TTL limits for cachedb (batch 1.22.0)

Unbound now applies NSEC TTL limits to messages retrieved from `cachedb`.

### Cached delegation TTLs

Unbound 1.25.1 prevents cached parent-side NS lifetimes from being extended during record replacement. Version 1.25.2 extends that protection to parent-side A and AAAA glue, regardless of record trust (CVE-2026-40622 and CVE-2026-42955).

### Caching limit-triggered SERVFAIL (batch 1.21.0)

When a resolver limit is exceeded, Unbound can now cache the resulting `SERVFAIL` briefly. A retry can receive the cached failure.

### Caching failed lookups

Since 1.2.1, Unbound caches lookup failures caused by an unreachable domain for a few seconds. Local failures such as running out of memory are excluded.

### Lifetime of bogus DNSSEC answers

Unbound 1.1.0 reduces the default `bogus-ttl` from 900 to 60 seconds. A repaired zone can be retried sooner as cached validation failures expire.

## Redis and external cache behavior

### Redis backend build options

In 1.7.1, the Redis `cachedb` backend requires hiredis and both `--enable-cachedb` and `--with-libhiredis`. Starting in 1.7.2, `--with-libhiredis` also enables `cachedb`.

### Redis sockets, authentication, and database selection

The Redis backend supports Unix sockets and password authentication since 1.18.0. In 1.19.0, `redis-logical-db: 2` in the `cachedb:` block selects Redis database 2.

### Redis connection and command timeouts

Since 1.22.0, the `cachedb:` settings `redis-connect-timeout: 200` and `redis-command-timeout: 20` can set separate timeouts. Each setting falls back to `redis-timeout` when omitted.

### Read-only external cache

In 1.19.0, `cachedb-no-store: yes` in the `cachedb:` block keeps backend lookups active and stops writes. The default is `no`.

### Redis read-only replicas (batch 1.23.0)

The Redis `cachedb` backend can read from a read-only replica configured through the `redis-replica-*` settings.

### Reloads during Redis outages (batch 1.23.0)

Unbound can complete a reload when Redis is unreachable or unresponsive. It logs the connection or response error and checks expiration support when Redis is available.

### Redis reconnect throttling (batch 1.24.0)

The Redis `cachedb` backend throttles reconnection attempts while Redis is down.

### Case-insensitive cachedb lookups (batch 1.23.0)

Queries whose names differ only in letter case can now use the same `cachedb` entry.

### External cache bypass for forward and stub zones (batch 1.25.0)

`forward-no-cache` and `stub-no-cache` now suppress both reads and writes in external `cachedb` for their respective zones.

### Responses from the external cache (batch 1.25.0)

Expired bogus data from `cachedb` retains its DNSSEC status. Aggressive negative responses from `cachedb` now set the recursion-available (`RA`) flag.

### Extended DNS Errors in caches

In 1.18.0, the message cache, `cachedb` and `subnetcache` retain Extended DNS Errors. Clients that set the Checking Disabled (CD) bit can still receive a cached validation error. Version 1.24.0 fixes EDE 6 being attached to insecure cached answers for these clients.

## Capacity and resolution limits

### Automatic cache slab counts

In 1.24.0, Unbound automatically selects values for unset `-slabs` settings.

### Libevent query capacity

In 1.24.0, the default `num-queries-per-thread` rises to 2048 for builds using libevent.

### Resolution limits

Version 1.17.1 exposes `max-sent-count` to limit outbound queries during resolution and `max-query-restarts` to limit restarts, such as when following aliases. Both defaults preserve the previous limits.

### Global quota default (batch 1.23.0)

`max-global-quota` now defaults to `200`, up from `128`.

### Resolution quota across DNSSEC restarts

Starting in 1.25.2, `max-global-quota` counts validator subqueries and keeps counting across DNSSEC validation restarts (CVE-2026-50045).

### Eviction of slow queries under load

In 1.25.1, when `num-queries-per-thread` is reached, Unbound bases slow query eviction on when resolution started. Duplicate client queries leave that age intact (CVE-2026-42534).

### Fast upstream selection

Version 1.8.2 deprecates `low-rtt` and `low-rtt-permil` in favor of `fast-server-permil` and `fast-server-num`. `fast-server-permil` sets how often to pick from the fast servers in parts per thousand, and `fast-server-num` defaults to three servers.

### Infrastructure probing with low RTT limits (batch 1.23.0)

`infra-keep-probing` now works with low `infra-cache-max-rtt` values.

### Domain recursion rate limits

Version 1.5.4 adds `ratelimit_list` to show domains with high recursion rates. Prefetch is exempt from the recursion limit, and starting in 1.6.4 a domain-specific limit of zero exempts that domain.

## Waiting clients and discard timeouts

### DNSBomb mitigation defaults

Unbound 1.20.0 introduces `discard-timeout: 1900` in milliseconds and per-IP defaults of `wait-limit: 1000` and `wait-limit-cookie: 10000`. The wait limits apply only to requests that need recursion, and resolution can continue after `discard-timeout` suppresses a reply (CVE-2024-33655).

### Wait limits and statistics (batch 1.23.0)

Loopback clients are exempt from `wait-limit`, and Unbound now reports statistics for `wait-limit` and `discard-timeout`. The per-network overrides `wait-limit-netblock` and `wait-limit-cookie-netblock` accept a netblock followed by a limit.

```conf
server:
    wait-limit-netblock: 192.0.2.0/24 100
    wait-limit-cookie-netblock: 192.0.2.0/24 200
```

### Wait-limit behavior (batch 1.24.0)

In 1.24.1, `wait-limit-cookie: 0` disables the wait limit for cookie-validated clients, and exceeding `wait-limit` returns `SERVFAIL`. Setting `wait-limit: 0` disables all wait limits.

### Discard timeout by transport (batch 1.24.0)

In 1.24.1, reaching `discard-timeout` drops queries only on UDP.

### Stale-answer and discard timeout ordering

On 1.20.0 through 1.25.1 with `serve-expired: yes`, keep a positive `discard-timeout` at least as large as `serve-expired-client-timeout`. Version 1.25.2 fixes reply accounting for the reverse ordering (CVE-2026-56444).

### Wait limits with `serve-expired` (batch 2026-09-nlnetlabs-unbound-release-notes)

Unbound 1.26.1 enforces the configured `wait-limit` for queries that need recursion even with `serve-expired: yes` (CVE-2026-77860).
