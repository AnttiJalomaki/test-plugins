# Configuration and transports

## Configuration loading and option migration

### Startup without a configuration file

Since 0.10, the daemon can start with built-in defaults when its configuration file is absent. It logs a warning at startup.

### Config include ordering

Globbed `include:` paths are read in ascending order by 1.9.6. A pattern with no matches is accepted since 1.4.21.

```conf
include: "/etc/unbound/conf.d/*.conf"
```

### Config includes under chroot

For a chrooted daemon on 1.2.0, give `include:` directives absolute paths. Relative paths work when the process starts in the configured working directory.

### EDNS client string migration

Version 1.13.0 replaces the `edns-client-tag` option introduced in 1.12.0 with `edns-client-string`.

## TLS listeners and upstream authentication

### TLS protocol availability and selection

**1.24.0.** Unbound 1.24.0 disables TLS 1.2. Support returns in 1.24.1.

**1.25.0.** Use `tls-protocols` to select which supported TLS versions Unbound can negotiate. TLS 1.2 is enabled by default and can be disabled through this option.

### Encrypted listener separation

**1.23.0.** DoT and DoH can now negotiate different ALPN protocols. On a port configured for encrypted service, Unbound no longer opens an unencrypted channel alongside it.

### Additional DNS-over-TLS listener ports

With TLS credentials configured, use `tls-additional-port` once for each extra TLS port starting in 1.7.3. Version 1.7.2 used `tls-additional-ports`, and 1.7.1 introduced the setting as `additional-tls-port`.

```conf
server:
    interface: 192.0.2.53@8853
    tls-additional-port: 8853
```

### Automatic encrypted listeners

In 1.16.0, `interface-automatic-ports` lets an automatic listener include the DoT port. With the TLS service key and certificate configured, use `interface-automatic: yes` and `interface-automatic-ports: "53 853"` to listen on both DNS and DoT ports.

In 1.24.1, listing the HTTPS or QUIC port in `interface-automatic-ports` enables the corresponding listener.

### Per-forward-zone transport overrides

**1.22.0.** `forward-tcp-upstream` and `forward-tls-upstream` can now override the corresponding server-wide settings. For example, disable forced TLS for a particular forward zone with `forward-tls-upstream: no`.

```conf
server:
    tls-upstream: yes

forward-zone:
    name: "example.net."
    forward-addr: 192.0.2.53
    forward-tls-upstream: no
```

### Ports and TLS names on upstream hostnames

In 1.15.0, `stub-host` and `forward-host` accept a port and TLS authentication name. In a TLS-enabled forward zone, for example, use `forward-host: resolver.example.net@853#resolver.example.net`.

### TLS forwarding address authentication

In a TLS-enabled forward zone, `forward-addr: 192.0.2.53#resolver.example.net` uses port 853 and verifies the peer name against the certificate using `tls-cert-bundle` (1.7.1). Starting in 1.8.1, Unbound sends the same name in TLS SNI.

### Required upstream TLS

In 1.18.0, when a forward zone requests TLS, Unbound returns an error if it cannot set up a TLS connection. This also applies when the TLS certificate bundle is missing.

### Upstream TLS connection reuse

**1.25.0.** Reusing an upstream TLS connection now requires a matching TLS authentication name, even when upstreams share an IP address.

### System trust certificates

With `tls-system-cert: yes`, Unbound can load TLS trust certificates from the system store on platforms beyond Windows (1.16.0).

### Keys for TLS session tickets

In 1.9.0, `tls-session-ticket-keys` enables TLS session resumption. A lone `tls-session-ticket-keys: ""` disables the session-ticket key setup calls in 1.9.2.

### TLS certificate reloads

**1.25.0.** Reloading Unbound now rebuilds TLS contexts when certificate files change, covering inbound DoT, DoH and DoQ and outbound DoT. `unbound-control fast_reload` applies changes to `tls-service-key`, `tls-service-pem`, and `tls-cert-bundle` and checks the modification times of the service key and PEM files.

### Encrypted DNS transports

**1.26.0.** Outbound DoH POST requests include `Content-Length`, and `pad-responses` applies to DoQ replies. After a referral, `tls-upstream` uses the configured `tls-port`.

## DNS over QUIC

### Building and configuring QUIC

**1.22.0.** Build Unbound with `--with-libngtcp2=path` and pass the OpenSSL build with QUIC support used by libngtcp2 through `--with-ssl=path`. The statistics output reports QUIC query counts in `num.query.quic` and memory use in `mem.quic`. Builds without QUIC support warn when `quic-port` is configured.

```conf
server:
    quic-port: 853
    quic-size: 8m
```

Unbound 1.24.0 supports building DoQ with ngtcp2 1.13.0 and OpenSSL 3.5.0.

### QUIC TLS initialization

**1.23.0.** When a QUIC listener is needed, Unbound creates its TLS context before entering the `chroot` and dropping privileges.

### Downstream QUIC memory budget

With downstream DNS over QUIC enabled, 1.25.2 enforces `quic-size` across connection and stream buffers. The budget limits aggregate QUIC memory, and Unbound can refuse new connections or reset streams when their allocations would exceed it (CVE-2026-32665).

### Cancelled QUIC queries

In 1.25.2, client-cancelled DNS-over-QUIC queries release their waiting-reply slots, so subsequent clients can join the same in-flight lookup (CVE-2026-41637).

### DNS over QUIC path migration

Unbound 1.26.2 fixes a memory-safety issue on multithreaded DNS-over-QUIC servers when a client connection changes network paths (CVE-2026-97206).

Source batch: `2026-10-nlnetlabs-unbound-release-notes`.

## TCP, HTTP, and DNSCrypt clients

### Downstream TCP idle timeout and Keepalive

Version 1.8.0 adds `tcp-idle-timeout`, which defaults to 30 seconds for client connections, and `edns-tcp-keepalive` for negotiating Keepalive with TCP clients.

### TCP connection limits by network

In 1.8.0, each `tcp-connection-limit` entry sets a cap on simultaneous client TCP connections from one netblock.

```conf
server:
    tcp-connection-limit: 192.0.2.0/24 10
```

### DNS over TCP and TLS reply ordering

Since 1.9.0, pipelined TCP and TLS replies can arrive out of order. `stream-wait-size: 4m` caps memory for waiting stream replies, and `mem.streamwait` reports the buffers' memory use.

### TCP client EOF

**1.25.0.** When a DNS-over-TCP client sends EOF, Unbound cancels pending replies and closes the connection.

### Cleartext downstream HTTP/2

With `http-notls-downstream: yes`, Unbound can accept cleartext HTTP/2 on its DoH listener behind a proxy that terminates TLS (1.13.0).

### DNSCrypt certificate rotation

Build with libsodium and `--enable-dnscrypt` to make DNSCrypt available in configuration (1.6.2). Starting in 1.7.0, list the old certificate under `dnscrypt-provider-cert-rotated` and keep its matching secret key to continue serving existing clients while publishing only active certificates in the provider's TXT answer.

### DNSCrypt certificate and key matching

Starting in 1.25.2, Unbound fails early if `dnscrypt-provider-cert` entries outnumber their matching `dnscrypt-secret-key` entries. Check the matching key files when upgrading a DNSCrypt listener (CVE-2026-55990).

## DNS Cookies, proxy clients, and EDNS options

### DNS Cookies for downstream clients

With `answer-cookie: yes`, Unbound 1.18.0 generates a server cookie for requests containing a client cookie. If `cookie-secret` is unset, it generates a random secret. Configure a shared secret for anycast nodes that need to validate each other's cookies. An `allow_cookie` ACL accepts a valid cookie or a stateful transport. Since 1.19.3, an unmatched `allow_cookie` query receives REFUSED with the TC bit set.

```conf
server:
    answer-cookie: yes
    access-control: 192.0.2.0/24 allow_cookie
```

### Persistent EDNS COOKIE secrets

**1.21.0.** Set `cookie-secret-file` to store EDNS COOKIE secrets for rollover. Use `unbound-control add_cookie_secret`, `activate_cookie_secret`, and `drop_cookie_secret` to manage the rollover, and `unbound-control print_cookie_secrets` to inspect the secrets in use.

```conf
server:
    cookie-secret-file: "unbound_cookiesecrets.txt"
```

### Downstream PROXYv2

Use a dedicated listener port and list it in `proxy-protocol-port` to accept connections carrying a PROXY protocol v2 header (1.17.0). Restrict access to that port to trusted proxies because the header supplies the client address.

```conf
server:
    interface: 192.0.2.53@5353
    proxy-protocol-port: 5353
```

### DNS Cookies behind a proxy

Starting in 1.25.2, server cookies are calculated using the original DNS client IP carried by PROXY protocol (CVE-2026-54478).

### EDNS response option deduplication

Starting in 1.25.1, repeated NSID, DNS Cookie, and EDNS Padding requests produce deduplicated reply options. Deployments using `nsid`, `answer-cookie`, or `pad-responses` get the fix for oversized option encoding (CVE-2026-42944).

### Incoming EDNS option limit

Unbound 1.25.1 caps incoming EDNS options at 100 per message (CVE-2026-41292).

## Rate limits, waiting clients, and resolution quotas

### IP rate limiting for DNS Cookies

**1.21.0.** Unbound now applies the configured `ip-ratelimit-cookie` limit to queries with a valid DNS Cookie.

### Source rate-limit bypass factor

Starting in 1.9.0, `ip-ratelimit-factor: 1` passes all queries through the source IP limiter. The same value previously blocked traffic subject to the limit.

### Domain recursion rate limits

Version 1.5.4 adds `ratelimit_list` to show domains with high recursion rates. Prefetch is exempt from the recursion limit, and starting in 1.6.4 a domain-specific limit of zero exempts that domain.

### DNSBomb mitigation defaults

Unbound 1.20.0 introduces `discard-timeout: 1900` in milliseconds and per-IP defaults of `wait-limit: 1000` and `wait-limit-cookie: 10000`. The wait limits apply only to requests that need recursion, and resolution can continue after `discard-timeout` suppresses a reply (CVE-2024-33655).

### Wait limits and statistics

**1.23.0.** Loopback clients are exempt from `wait-limit`, and Unbound now reports statistics for `wait-limit` and `discard-timeout`. The per-network overrides `wait-limit-netblock` and `wait-limit-cookie-netblock` accept a netblock followed by a limit.

```conf
server:
    wait-limit-netblock: 192.0.2.0/24 100
    wait-limit-cookie-netblock: 192.0.2.0/24 200
```

### Wait-limit behavior

In 1.24.1, `wait-limit-cookie: 0` disables the wait limit for cookie-validated clients, and exceeding `wait-limit` returns `SERVFAIL`. Setting `wait-limit: 0` disables all wait limits.

### Discard timeout by transport

In 1.24.1, reaching `discard-timeout` drops queries only on UDP.

### Wait limits with `serve-expired`

Unbound 1.26.1 enforces the configured `wait-limit` for queries that need recursion even with `serve-expired: yes` (CVE-2026-77860).

Source batch: `2026-09-nlnetlabs-unbound-release-notes`.

### Global resolution quota

**1.23.0.** `max-global-quota` now defaults to `200`, up from `128`.

Starting in 1.25.2, `max-global-quota` counts validator subqueries and keeps counting across DNSSEC validation restarts (CVE-2026-50045).

### Resolution limits

Version 1.17.1 exposes `max-sent-count` to limit outbound queries during resolution and `max-query-restarts` to limit restarts, such as when following aliases. Both defaults preserve the previous limits.

### Libevent query capacity

In 1.24.0, the default `num-queries-per-thread` rises to 2048 for builds using libevent.

### Socket queue timeouts

Set `sock-queue-timeout` to drop queries that have waited too long in the socket receive queue (1.18.0, with FreeBSD support added in 1.24.0). Track the effects with `num.queries_timed_out` and `query.queue_time_us.max`.

### Eviction of slow queries under load

In 1.25.1, when `num-queries-per-thread` is reached, Unbound bases slow query eviction on when resolution started. Duplicate client queries leave that age intact (CVE-2026-42534).

## Buffers, upstream exclusions, and packet handling

### UDP send buffer request and warning

In 1.24.0, `so-sndbuf` defaults to `4m` for outgoing responses. Systems that limit socket buffer sizes can deny this request.

**1.24.0.** Unbound now logs a warning when the operating system denies its `so-sndbuf` socket buffer request.

### UDP response size limit

Version 1.18.0 lowers the default `max-udp-size` from 4096 to 1232 bytes. The cap applies even when the client advertises a larger EDNS receive buffer. The separate `edns-buffer-size` default has been 1232 since 1.12.0.

### Unspecified upstream addresses

In 1.25.2, `do-not-query-address` implicitly excludes `0.0.0.0` and `::`. This prevents spurious `unwanted-reply-threshold` cache flushes on hosts that can route traffic to those addresses (CVE-2026-50251).

### DNS error replies

**1.25.0.** Some query errors that previously caused a silent drop now receive DNS error replies with reflected query data omitted. Unbound also clears reflected EDNS extended RCODE values after CHAOS-class queries.

### DNS name compression limit

Starting in 1.21.1, a per-packet compression limit can leave replies partly compressed or truncate very large replies even over TCP. Version 1.25.1 makes the limit apply to all name compression attempts (CVE-2024-8508 and CVE-2026-44390).

### DNS name decompression

Unbound 1.26.2 fixes a service degradation issue caused by excessive aggregate work decompressing DNS names (CVE-2026-96405).

Source batch: `2026-10-nlnetlabs-unbound-release-notes`.

### Cache integrity with `unwanted-reply-threshold`

Unbound 1.26.2 fixes a cache poisoning risk for deployments that enable `unwanted-reply-threshold` (CVE-2026-109125).

Source batch: `2026-10-nlnetlabs-unbound-release-notes`.
