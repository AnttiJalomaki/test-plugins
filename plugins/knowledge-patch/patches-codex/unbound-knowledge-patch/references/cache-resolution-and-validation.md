# Cache, resolution, and validation

## Cache sizing, lifetimes, and failed lookups

### Automatic cache slab counts

In 1.24.0, Unbound automatically selects values for unset `-slabs` settings.

### Minimum negative cache TTL

Set `cache-min-negative-ttl: 30` in the `server:` block to give NXDOMAIN and NODATA cache entries a TTL floor of 30 seconds (1.20.0).

### Lifetime of bogus DNSSEC answers

Unbound 1.1.0 reduces the default `bogus-ttl` from 900 to 60 seconds. A repaired zone can be retried sooner as cached validation failures expire.

### Caching failures

Since 1.2.1, Unbound caches lookup failures caused by an unreachable domain for a few seconds. Local failures such as running out of memory are excluded.

**1.21.0.** When a resolver limit is exceeded, Unbound can now cache the resulting `SERVFAIL` briefly. A retry can receive the cached failure.

### Zero and high-order-bit TTLs

In 1.24.1, cached records expire at TTL zero, and `cachedb` skips upstream answers with a TTL of zero.

Version 1.24.1 decodes a TTL with the high-order bit set as a positive value, following RFC 8767 section 4.

### Cached delegation TTLs

Unbound 1.25.1 prevents cached parent-side NS lifetimes from being extended during record replacement. Version 1.25.2 extends that protection to parent-side A and AAAA glue, regardless of record trust (CVE-2026-40622 and CVE-2026-42955).

## Serving expired answers

### Serve-expired defaults

**1.23.0.** `serve-expired-ttl` now defaults to `86400`, allowing expired data to be served for up to one day after expiration. `serve-expired-client-timeout` now defaults to `1800` milliseconds, giving a fresh lookup 1.8 seconds before falling back to expired data.

### Serve-expired cache updates

**1.23.0.** With `serve-expired` enabled, newly fetched data can refresh the cache before validation finishes again. Updates to delegation and validation data can replace expired records that would otherwise be available for a later DNSSEC-validated stale answer.

### Expired-reply TTL cap

In 1.24.1, `serve-expired-reply-ttl` is capped at the record’s original TTL.

### Serve-stale accounting

Version 1.10.0 renames the `num.zero_ttl` statistic to `num.expired` as `serve-expired-reply-ttl` makes the reply TTL configurable. It also applies `serve-expired-ttl` to answers from `cachedb`.

### External cache check before stale answers

When serve-expired and `cachedb` are both active, Unbound checks the external cache before serving an expired answer. This is the default in 1.20.0 and can be disabled with `cachedb-check-when-serve-expired: no` in the `cachedb:` block.

### Expired external-cache responses

**1.26.0.** Serve-expired handling for `cachedb` skips storing bogus responses.

### Stale answers with policy CNAME redirects

On 1.10.0 through 1.25.1, the stale-answer timeout can crash the resolver when `serve-expired: yes` is combined with a `response-ip` CNAME redirect or an `rpz-cname-override`. Use 1.25.2 for this configuration (CVE-2026-55717).

### Stale-answer and discard timeout ordering

On 1.20.0 through 1.25.1 with `serve-expired: yes`, keep a positive `discard-timeout` at least as large as `serve-expired-client-timeout`. Version 1.25.2 fixes reply accounting for the reverse ordering (CVE-2026-56444).

## Redis and external cache behavior

### Redis sockets, authentication, and database selection

The Redis backend supports Unix sockets and password authentication since 1.18.0. In 1.19.0, `redis-logical-db: 2` in the `cachedb:` block selects Redis database 2.

### Redis connection and command timeouts

Since 1.22.0, the `cachedb:` settings `redis-connect-timeout: 200` and `redis-command-timeout: 20` can set separate timeouts. Each setting falls back to `redis-timeout` when omitted.

### Redis read-only replicas

**1.23.0.** The Redis `cachedb` backend can read from a read-only replica configured through the `redis-replica-*` settings.

### Read-only external cache

In 1.19.0, `cachedb-no-store: yes` in the `cachedb:` block keeps backend lookups active and stops writes. The default is `no`.

### Redis outages and reconnects

**1.23.0.** Unbound can complete a reload when Redis is unreachable or unresponsive. It logs the connection or response error and checks expiration support when Redis is available.

**1.24.0.** The Redis `cachedb` backend throttles reconnection attempts while Redis is down.

### Case-insensitive cachedb lookups

**1.23.0.** Queries whose names differ only in letter case can now use the same `cachedb` entry.

### NSEC TTL limits for cachedb

**1.22.0.** Unbound now applies NSEC TTL limits to messages retrieved from `cachedb`.

### Responses from the external cache

**1.25.0.** Expired bogus data from `cachedb` retains its DNSSEC status. Aggressive negative responses from `cachedb` now set the recursion-available (`RA`) flag.

### External cache bypass for forward and stub zones

**1.25.0.** `forward-no-cache` and `stub-no-cache` now suppress both reads and writes in external `cachedb` for their respective zones.

## EDNS Client Subnet and cached errors

### Explicit subnet cache activation

**1.23.0.** `module-config` now defaults to `"validator iterator"` for every build. If you relied on `--enable-subnet` to activate EDNS Client Subnet handling, add `subnetcache` explicitly to the module chain.

```conf
server:
    module-config: "subnetcache validator iterator"
```

### EDNS Client Subnet cache and prefix settings

Version 1.6.2 deprecates `client-subnet-opcode` and changes the default `max-client-subnet-ipv6` to 56. Version 1.8.2 adds `min-client-subnet-ipv4` and `min-client-subnet-ipv6` for minimum prefixes and `max-ecs-tree-size-ipv4` and `max-ecs-tree-size-ipv6` for cache tree limits.

### Global cache use during ECS forwarding

In 1.6.7, queries eligible for ECS forwarding can use the global cache. Set `client-subnet-always-forward: yes` to bypass that lookup.

### EDNS Client Subnet caching and errors

**1.24.0.** When a client sends `0.0.0.0/0`, Unbound stores the result of the subnetless subquery in the global cache unless the name and address are configured for subnet treatment, in which case it uses the subnet cache. Failure to create an ECS subquery now returns `SERVFAIL`.

### EDNS Client Subnet failure caching

**1.25.0.** After an ECS lookup failure such as a timeout, Unbound stores `SERVFAIL` for the query name in the subnet cache for a couple of seconds, leaving the global cache free of that failure. For scope-zero queries that issue a subnetless subquery, `forward-no-cache` and `stub-no-cache` suppress caching the result.

### Subnet cache prefetch

Since 1.18.0, prefetch can refresh EDNS Client Subnet entries in the subnet cache.

### Missing ECS in an upstream reply

With upstream EDNS Client Subnet enabled, 1.23.1 discards replies missing an expected ECS option and issues a separate subnetless subquery. Unbound can coalesce those subnetless lookups (CVE-2025-5994).

### Extended DNS Errors in caches

In 1.18.0, the message cache, `cachedb` and `subnetcache` retain Extended DNS Errors. Clients that set the Checking Disabled (CD) bit can still receive a cached validation error. Version 1.24.0 fixes EDE 6 being attached to insecure cached answers for these clients.

### Extended DNS Errors on affected releases

On 1.18.0 through 1.19.1, use `ede: no` to avoid a hang when trimming Extended DNS Error text on positive replies. Version 1.19.2 fixes the hang (CVE-2024-1931).

## Upstream selection, glue, and response scrubbing

### Address caching for named forwarders

**1.21.0.** With a nonzero `target-fetch-policy`, Unbound now fetches addresses for `forward-host` entries and uses the cached addresses for forwarding.

### Infrastructure probing with low RTT limits

**1.23.0.** `infra-keep-probing` now works with low `infra-cache-max-rtt` values.

### Fast upstream selection

Version 1.8.2 deprecates `low-rtt` and `low-rtt-permil` in favor of `fast-server-permil` and `fast-server-num`. `fast-server-permil` sets how often to pick from the fast servers in parts per thousand, and `fast-server-num` defaults to three servers.

### Unverified glue lookups

In 1.22.0, `harden-unverified-glue: yes` makes Unbound resolve nameserver addresses in unverified out-of-zone glue. It can still use the original addresses as a last resort if no other glue works.

**1.22.0.** Unbound now applies `harden-unverified-glue` to the lookups it uses to fill in missing AAAA glue.

### Iterator response limits

Unbound 1.22.0 adds `iter-scrub-ns` and `iter-scrub-cname` to limit the NS and CNAME records retained when scrubbing upstream responses. Version 1.26.0 fixes request failures when `iter-scrub-ns: 0` is configured.

### RRSIG limit in upstream replies

**1.25.0.** `iter-scrub-rrsig` caps the number of RRSIGs retained when Unbound scrubs upstream replies. The default is `8`.

```conf
server:
    iter-scrub-rrsig: 8
```

### Unknown records in upstream replies

`harden-unknown-additional: yes` strips unknown records from the authority and additional sections of upstream replies. It defaults to `no` (1.18.0).

### Unsolicited nameserver records

Version 1.24.1 removes unsolicited NS RRsets and their address records from positive replies. Version 1.24.2 applies the same cleanup to `YXDOMAIN` and non-referral `NODATA` replies (CVE-2025-11411).

### Address records in additional sections

Starting in 1.25.1, Unbound keeps additional-section address records only when they are relevant to NS records in the authority section (CVE-2026-42960).

### NXDOMAIN above configured zones

With `harden-below-nxdomain` enabled, 1.25.2 preserves lookups through a configured stub or forward zone when a public ancestor has a cached DNSSEC-secure NXDOMAIN. This matters for private zones nested under signed public names (CVE-2026-44687).

## DNAME and CNAME processing

### DNAME response acceptance

**1.25.0.** Only in-zone DNAME records are eligible for CNAME synthesis. Unbound accepts an upstream `YXDOMAIN` response only when it contains a DNAME record.

### Prefetch TTL after a CNAME

**1.22.0.** A short-lived CNAME now limits the prefetch TTL of responses that follow it in the alias chain.

### DNAME and synthesized CNAME lifetimes

Since 1.19.3, a synthesized CNAME inherits the TTL of the DNAME that produced it, including when synthesis uses a cached DNAME.

**1.25.0.** Cache TTL policy now applies to DNAME records and their synthesized CNAMEs in replies sent to clients. When an authoritative DNAME has TTL zero, Unbound can answer from cache for one second and still send TTL zero.

**1.26.0.** Synthesizing a CNAME from a cached zero-TTL DNAME no longer extends the DNAME's cache lifetime.

### DNSSEC validation with repeated DNAME use

**1.21.0.** DNSSEC validation now handles alias chains that use the same DNAME record more than once.

### DNSSEC signature and alias validation

**1.25.0.** Unbound rejects signatures made with revoked DNSKEYs and checks that an unsigned synthesized CNAME matches its DNAME. It also corrects validation status and upstream retry selection for wildcard CNAMEs in the chain of trust.

## DNSSEC validation and denial proofs

### Upstream queries without the DNSSEC OK bit

Use `disable-edns-do: yes` only for upstream devices that cannot handle DNSSEC information (1.19.0). It prevents DNSSEC validation by Unbound and downstream clients and defaults to `no`.

### Legacy DNSSEC algorithms

Version 1.4.19 treats RSAMD5 as insecure, and 1.10.0 disables validation of DSA algorithms. Since 1.6.2, `--disable-sha1` removes SHA-1 support for RRSIG, DNSKEY, and DS records and retains NSEC3 hashing.

### Unsupported algorithms in trust anchors

Unbound and `unbound-checkconf` warn about unsupported algorithms in configured trust anchors in 1.3.0. Unbound ignores an anchor with no supported algorithm and can still validate via a parent DS or DLV entry. In the absence of another trust path, it treats the domain as insecure.

### RSA DNSKEY encoding

**1.26.0.** Unbound calculates RSA DNSKEY sizes correctly when the modulus is encoded with leading zeroes. Builds using Nettle also validate these keys correctly.

### Aggressive NSEC under a negative trust anchor

Since 1.7.1, Unbound skips synthesizing negative answers from cached NSEC records for domains under a negative trust anchor.

### DNSSEC denial proofs

**1.26.0.** Unbound requires the zone suffix of an NSEC3 proof owner to match the signer name and the NSEC next-owner name to stay within the signing zone. The aggressive negative cache handles unsalted NSEC3 records and confines synthesized denial answers to the trust anchor's bailiwick.

### Cached DNSSEC wildcard answers

Unbound 1.25.2 checks that wildcard cache updates stay within the signing zone and only marks a wildcard answer secure after its denial-of-existence proof validates. This applies when serving expired data too (CVE-2026-44690 and CVE-2026-46582).

### Island trust anchors below insecure parents

Unbound 1.26.2 fixes cases where NXDOMAIN responses under a configured DNSSEC island trust anchor could be classified as insecure when the parent zone is insecure (CVE-2026-50106).

Source batch: `2026-10-nlnetlabs-unbound-release-notes`.

Unbound 1.26.2 fixes an NSEC validation issue that could bypass a configured DNSSEC island trust anchor beneath an insecure parent zone (CVE-2026-35501).

Source batch: `2026-10-nlnetlabs-unbound-release-notes`.

### NSEC3 iteration defaults

In 1.13.2, the default NSEC3 iteration limit becomes 150 for all key sizes.

### DNSSEC signature validation work limits

In 1.19.1, DNSSEC validation suspends after more than eight attempts per answer and errors after reaching the 16-suspension limit. Without successful validation, exceeding four key collisions makes the delegation bogus and exceeding eight signature checks per RRset makes that RRset bogus (CVE-2023-50387).

### NSEC3 hashing work limits

Unbound 1.19.1 suspends validation after eight NSEC3 hash calculations and errors when it reaches the 16-suspension limit. Version 1.25.1 also applies the hash limit when checking the negative cache for DS records (CVE-2023-50868 and CVE-2026-42923).

## DNS64 synthesis and outbound NAT64

### DNS64 override for existing AAAA records

In 1.8.0, `dns64-ignore-aaaa: example.net.` tells DNS64 to synthesize from A records for the configured domain even when AAAA records exist.

### DNS64 fallback to AAAA

In 1.19.0, DNS64 falls back to the original AAAA resolution when it finds no A record for synthesis.

### DNS64 validation and policy

**1.26.0.** With DNSSEC enabled, DNS64 checks validation of the AAAA lookup before synthesizing an answer. Synthesis uses the A records after `respip` rewrites and honors RPZ passthrough rules.

### DNS64 caching

**1.26.0.** DNS64 honors `forward-no-cache` and `stub-no-cache`. With `subnetcache` enabled, DNS64 keeps ECS-scoped answers out of the global cache.

### Outbound NAT64

In 1.18.0, `do-nat64: yes` lets Unbound reach IPv4 nameservers through a NAT64 network by synthesizing IPv6 addresses for its own upstream connections.

### NAT64 infrastructure cache

Version 1.24.2 tracks NAT64-synthesized nameserver addresses correctly in the infrastructure cache.

### NAT64 retry filtering

**1.25.0.** `do-not-query-address` exclusions also apply during retries with `do-nat64` enabled.
