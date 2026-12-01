# Security and Policy

Parenthetical batch identifiers attribute guidance to its source; explicit versions in the text retain their stated scope.

## Security patch bundles

### Combined security patches

For source builds that cannot upgrade, the 1.25.1 security fixes are available in `patch_combined-1.25.1_v3.diff` and the 1.25.2 fixes in `patch_combined_autoconf-1.25.2.diff`. Each bundle covers the advisories for its release, including the 1.25.1 DNSSEC validator fix for possible code execution (CVE-2026-33278).

## Trust anchors and root-key maintenance

### 2024 DNSSEC root key (batch 1.21.0)

`unbound-anchor` now ships with the 2024 root key, key tag 38696. Run `unbound-anchor -l` to see the built-in keys.

### Root anchor certificate bundle (batch 1.26.0)

The `icannbundle.pem` certificates built into `unbound-anchor` cover 2009–2029 and 2025–2045. Use `-c` to supply a separately maintained certificate bundle in place of the built-in certificates.

```sh
unbound-anchor -c /etc/unbound/icannbundle.pem
```

### Direct fallback for trust-anchor refresh

Run `unbound-anchor -f /etc/resolv.conf -R` to permit direct queries if the resolv.conf path fails, for example when its resolver cannot provide DNSSEC data (1.8.0).

### Trust-anchor signaling default

`trust-anchor-signaling` sends key-tag queries and defaults to `yes` in 1.6.7.

### Inspecting loaded DNSSEC trust anchors

Query `trustanchor.unbound` in class CHAOS for TXT records listing loaded trust anchors and their key tags (1.6.2).

```sh
dig @127.0.0.1 trustanchor.unbound CH TXT
```

### Trust-anchor file permissions

Starting in 1.5.4, a configured `auto-trust-anchor-file` that cannot be written is fatal, and automatic rollover requires Unbound to be able to write to both the file and its directory. Use `trust-anchor-file` for a read-only anchor.

### DNSSEC date checks during time bootstrap

In 1.4.11, `val-override-date: -1` skips DNSSEC signature date checks during tasks such as bootstrapping NTP. Starting in 1.6.0, `unbound-control set_option -- val-override-date: -1` applies it immediately, and setting the value back to `0` restores date checks.

### Unsupported algorithms in trust anchors

Unbound and `unbound-checkconf` warn about unsupported algorithms in configured trust anchors in 1.3.0. Unbound ignores an anchor with no supported algorithm and can still validate via a parent DS or DLV entry. In the absence of another trust path, it treats the domain as insecure.

### Trust-anchor file globs

Unbound 1.2.0 accepts wildcard paths in `trusted-keys-file` to load a set of key files.

```conf
server:
    trusted-keys-file: "/etc/keys/*.key"
```

### Restarting after a trust-anchor update

The 1.1.0 contribution `update-anchor.sh` exits zero when keys change and the resolver needs a restart. Use `-b` for BIND mode. The 1.3.0 contribution `update-itar.sh` fetches anchors from ITAR using `wget` and `gpg` and accepts a custom repository and PGP key.

```sh
update-anchor.sh -d mydir && /etc/rc.d/unbound restart
```

## DNSSEC validation and algorithms

### DNSSEC validation with repeated DNAME use (batch 1.21.0)

DNSSEC validation now handles alias chains that use the same DNAME record more than once.

### DNSSEC signature and alias validation (batch 1.25.0)

Unbound rejects signatures made with revoked DNSKEYs and checks that an unsigned synthesized CNAME matches its DNAME. It also corrects validation status and upstream retry selection for wildcard CNAMEs in the chain of trust.

### DNSSEC denial proofs (batch 1.26.0)

Unbound requires the zone suffix of an NSEC3 proof owner to match the signer name and the NSEC next-owner name to stay within the signing zone. The aggressive negative cache handles unsalted NSEC3 records and confines synthesized denial answers to the trust anchor's bailiwick.

### RSA DNSKEY encoding (batch 1.26.0)

Unbound calculates RSA DNSKEY sizes correctly when the modulus is encoded with leading zeroes. Builds using Nettle also validate these keys correctly.

### Aggressive NSEC under a negative trust anchor

Since 1.7.1, Unbound skips synthesizing negative answers from cached NSEC records for domains under a negative trust anchor.

### Legacy DNSSEC algorithms

Version 1.4.19 treats RSAMD5 as insecure, and 1.10.0 disables validation of DSA algorithms. Since 1.6.2, `--disable-sha1` removes SHA-1 support for RRSIG, DNSKEY, and DS records and retains NSEC3 hashing.

### Experimental RSA/SHA-2 builds

Unbound 1.3.0 requires `./configure --enable-sha2` to enable experimental RSASHA256 and RSASHA512 support. Earlier builds could enable it automatically with SHA-256-capable OpenSSL and use draft code points 8 and 9 for RSASHA256 and 10 and 11 for RSASHA512.

### NSEC3 iteration defaults

In 1.13.2, the default NSEC3 iteration limit becomes 150 for all key sizes.

### DNSSEC signature validation work limits

In 1.19.1, DNSSEC validation suspends after more than eight attempts per answer and errors after reaching the 16-suspension limit. Without successful validation, exceeding four key collisions makes the delegation bogus and exceeding eight signature checks per RRset makes that RRset bogus (CVE-2023-50387).

### NSEC3 hashing work limits

Unbound 1.19.1 suspends validation after eight NSEC3 hash calculations and errors when it reaches the 16-suspension limit. Version 1.25.1 also applies the hash limit when checking the negative cache for DS records (CVE-2023-50868 and CVE-2026-42923).

### Cached DNSSEC wildcard answers

Unbound 1.25.2 checks that wildcard cache updates stay within the signing zone and only marks a wildcard answer secure after its denial-of-existence proof validates. This applies when serving expired data too (CVE-2026-44690 and CVE-2026-46582).

### NXDOMAIN under an island trust anchor (batch 2026-10-nlnetlabs-unbound-release-notes)

Unbound 1.26.2 fixes cases where NXDOMAIN responses under a configured DNSSEC island trust anchor could be classified as insecure when the parent zone is insecure (CVE-2026-50106).

### NSEC validation under an island trust anchor (batch 2026-10-nlnetlabs-unbound-release-notes)

Unbound 1.26.2 fixes an NSEC validation issue that could bypass a configured DNSSEC island trust anchor beneath an insecure parent zone (CVE-2026-35501).

## Upstream response filtering and DNS message limits

### RRSIG limit in upstream replies (batch 1.25.0)

`iter-scrub-rrsig` caps the number of RRSIGs retained when Unbound scrubs upstream replies. The default is `8`.

```conf
server:
    iter-scrub-rrsig: 8
```

### Iterator response limits

Unbound 1.22.0 adds `iter-scrub-ns` and `iter-scrub-cname` to limit the NS and CNAME records retained when scrubbing upstream responses. Version 1.26.0 fixes request failures when `iter-scrub-ns: 0` is configured.

### Unknown records in upstream replies

`harden-unknown-additional: yes` strips unknown records from the authority and additional sections of upstream replies. It defaults to `no` (1.18.0).

### Unsolicited nameserver records

Version 1.24.1 removes unsolicited NS RRsets and their address records from positive replies. Version 1.24.2 applies the same cleanup to `YXDOMAIN` and non-referral `NODATA` replies (CVE-2025-11411).

### Address records in additional sections

Starting in 1.25.1, Unbound keeps additional-section address records only when they are relevant to NS records in the authority section (CVE-2026-42960).

### EDNS response option deduplication

Starting in 1.25.1, repeated NSID, DNS Cookie, and EDNS Padding requests produce deduplicated reply options. Deployments using `nsid`, `answer-cookie`, or `pad-responses` get the fix for oversized option encoding (CVE-2026-42944).

### Incoming EDNS option limit

Unbound 1.25.1 caps incoming EDNS options at 100 per message (CVE-2026-41292).

### DNS name compression limit

Starting in 1.21.1, a per-packet compression limit can leave replies partly compressed or truncate very large replies even over TCP. Version 1.25.1 makes the limit apply to all name compression attempts (CVE-2024-8508 and CVE-2026-44390).

### DNS name decompression (batch 2026-10-nlnetlabs-unbound-release-notes)

Unbound 1.26.2 fixes a service degradation issue caused by excessive aggregate work decompressing DNS names (CVE-2026-96405).

### Unspecified upstream addresses

In 1.25.2, `do-not-query-address` implicitly excludes `0.0.0.0` and `::`. This prevents spurious `unwanted-reply-threshold` cache flushes on hosts that can route traffic to those addresses (CVE-2026-50251).

### Cache integrity with `unwanted-reply-threshold` (batch 2026-10-nlnetlabs-unbound-release-notes)

Unbound 1.26.2 fixes a cache poisoning risk for deployments that enable `unwanted-reply-threshold` (CVE-2026-109125).

## DNS Cookies and access controls

### Persistent EDNS COOKIE secrets (batch 1.21.0)

Set `cookie-secret-file` to store EDNS COOKIE secrets for rollover. Use `unbound-control add_cookie_secret`, `activate_cookie_secret`, and `drop_cookie_secret` to manage the rollover, and `unbound-control print_cookie_secrets` to inspect the secrets in use.

```conf
server:
    cookie-secret-file: "unbound_cookiesecrets.txt"
```

### DNS Cookies for downstream clients

With `answer-cookie: yes`, Unbound 1.18.0 generates a server cookie for requests containing a client cookie. If `cookie-secret` is unset, it generates a random secret. Configure a shared secret for anycast nodes that need to validate each other's cookies. An `allow_cookie` ACL accepts a valid cookie or a stateful transport. Since 1.19.3, an unmatched `allow_cookie` query receives REFUSED with the TC bit set.

```conf
server:
    answer-cookie: yes
    access-control: 192.0.2.0/24 allow_cookie
```

### IP rate limiting for DNS Cookies (batch 1.21.0)

Unbound now applies the configured `ip-ratelimit-cookie` limit to queries with a valid DNS Cookie.

### Source rate-limit bypass factor

Starting in 1.9.0, `ip-ratelimit-factor: 1` passes all queries through the source IP limiter. The same value previously blocked traffic subject to the limit.

### Nonrecursive access to cache data

From 1.1.0, the default policy permits nonrecursive queries for local authoritative data and restricts nonrecursive access to cached data. Use `access-control: 192.0.2.0/24 allow_snoop` to permit both for a trusted network.

### Listener-based access controls

Unbound 1.17.0 adds per-interface access-control settings under the `interface-*` directives, so policy can depend on the receiving interface.

### DNS Cookies behind a proxy

Starting in 1.25.2, server cookies are calculated using the original DNS client IP carried by PROXY protocol (CVE-2026-54478).

## RPZ, response policy, and DNSSEC interactions

### Tagged RPZ matching (batch 1.21.0)

Tagged RPZ zones honor client tags again after the 1.20.0 regression. Queries without client information do not match a tagged policy.

### RPZ CNAME rewrites (batch 1.24.0)

Unbound now follows the CNAME chain when an RPZ rule rewrites a name to a local CNAME.

### Response IP policy and RPZ with DNS64 (batch 1.24.0)

Version 1.24.1 applies response IP policy to DNS64-synthesized answers and allows RPZ to work with DNS64. Use this module order, whose compatibility with an added `cachedb` module is unverified.

```conf
server:
    module-config: "respip dns64 validator iterator"
```

### SVCB and HTTPS address filtering (batch 1.25.0)

The `private-address` filter now removes SVCB and HTTPS records whose IP address hints match the filter.

### ZONEMD in RPZ zone files (batch 1.25.0)

Unbound ignores ZONEMD records when loading RPZ policy, avoiding the root key priming failure seen with some RPZ zones.

### DNSSEC status in response policies

In 1.25.2, a DNSSEC-bogus answer returns SERVFAIL even when a `response-ip` or RPZ rule would otherwise rewrite it.

### Querying RPZ contents

Set `for-downstream: yes` in an `rpz:` block to answer queries directed at the policy zone authoritatively and inspect its contents (1.15.0).

### Signaling an RPZ block

In 1.15.0, `rpz-signal-nxdomain-ra: yes` clears the recursion-available bit on responses blocked with NXDOMAIN by the policy zone.

### RPZ nameserver and client triggers

Unbound 1.14.0 adds RPZ triggers for nameserver names (`rpz-nsdname`), nameserver addresses (`rpz-nsip`) and client addresses (`rpz-client-ip`). The `rpz-tcp-only` action tells a UDP client to retry over TCP.

### ANY query refusal

With `deny-any: yes`, version 1.9.2 returns `NOTIMPL` to ANY queries. Version 1.8.2 returned an empty reply under this option.

### Upstream queries without the DNSSEC OK bit

Use `disable-edns-do: yes` only for upstream devices that cannot handle DNSSEC information (1.19.0). It prevents DNSSEC validation by Unbound and downstream clients and defaults to `no`.

### Extended DNS Errors on affected releases

On 1.18.0 through 1.19.1, use `ede: no` to avoid a hang when trimming Extended DNS Error text on positive replies. Version 1.19.2 fixes the hang (CVE-2024-1931).
