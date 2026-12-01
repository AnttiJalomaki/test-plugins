# Transports and TLS

Parenthetical batch identifiers attribute guidance to its source; explicit versions in the text retain their stated scope.

## TLS configuration and authentication

### TLS 1.2 availability (batch 1.24.0)

Unbound 1.24.0 disables TLS 1.2. Support returns in 1.24.1.

### TLS protocol selection (batch 1.25.0)

Use `tls-protocols` to select which supported TLS versions Unbound can negotiate. TLS 1.2 is enabled by default and can be disabled through this option.

### TLS certificate reloads (batch 1.25.0)

Reloading Unbound now rebuilds TLS contexts when certificate files change, covering inbound DoT, DoH and DoQ and outbound DoT. `unbound-control fast_reload` applies changes to `tls-service-key`, `tls-service-pem`, and `tls-cert-bundle` and checks the modification times of the service key and PEM files.

### Upstream TLS connection reuse (batch 1.25.0)

Reusing an upstream TLS connection now requires a matching TLS authentication name, even when upstreams share an IP address.

### Required upstream TLS

In 1.18.0, when a forward zone requests TLS, Unbound returns an error if it cannot set up a TLS connection. This also applies when the TLS certificate bundle is missing.

### System trust certificates

With `tls-system-cert: yes`, Unbound can load TLS trust certificates from the system store on platforms beyond Windows (1.16.0).

### Per-forward-zone transport overrides (batch 1.22.0)

`forward-tcp-upstream` and `forward-tls-upstream` can now override the corresponding server-wide settings. For example, disable forced TLS for a particular forward zone with `forward-tls-upstream: no`.

```conf
server:
    tls-upstream: yes

forward-zone:
    name: "example.net."
    forward-addr: 192.0.2.53
    forward-tls-upstream: no
```

### TLS forwarding address authentication

In a TLS-enabled forward zone, `forward-addr: 192.0.2.53#resolver.example.net` uses port 853 and verifies the peer name against the certificate using `tls-cert-bundle` (1.7.1). Starting in 1.8.1, Unbound sends the same name in TLS SNI.

### Ports and TLS names on upstream hostnames

In 1.15.0, `stub-host` and `forward-host` accept a port and TLS authentication name. In a TLS-enabled forward zone, for example, use `forward-host: resolver.example.net@853#resolver.example.net`.

### Keys for TLS session tickets

In 1.9.0, `tls-session-ticket-keys` enables TLS session resumption. A lone `tls-session-ticket-keys: ""` disables the session-ticket key setup calls in 1.9.2.

## Encrypted listeners and HTTP

### Automatic DNS-over-TLS listeners

In 1.16.0, `interface-automatic-ports` lets an automatic listener include the DoT port. With the TLS service key and certificate configured, use `interface-automatic: yes` and `interface-automatic-ports: "53 853"` to listen on both DNS and DoT ports.

### Automatic HTTPS and QUIC listeners (batch 1.24.0)

In 1.24.1, listing the HTTPS or QUIC port in `interface-automatic-ports` enables the corresponding listener.

### Additional DNS-over-TLS listener ports

With TLS credentials configured, use `tls-additional-port` once for each extra TLS port starting in 1.7.3. Version 1.7.2 used `tls-additional-ports`, and 1.7.1 introduced the setting as `additional-tls-port`.

```conf
server:
    interface: 192.0.2.53@8853
    tls-additional-port: 8853
```

### Encrypted listener separation (batch 1.23.0)

DoT and DoH can now negotiate different ALPN protocols. On a port configured for encrypted service, Unbound no longer opens an unencrypted channel alongside it.

### Cleartext downstream HTTP/2

With `http-notls-downstream: yes`, Unbound can accept cleartext HTTP/2 on its DoH listener behind a proxy that terminates TLS (1.13.0).

### Encrypted DNS transports (batch 1.26.0)

Outbound DoH POST requests include `Content-Length`, and `pad-responses` applies to DoQ replies. After a referral, `tls-upstream` uses the configured `tls-port`.

## DNS over QUIC

### DNS over QUIC (batch 1.22.0)

Build Unbound with `--with-libngtcp2=path` and pass the OpenSSL build with QUIC support used by libngtcp2 through `--with-ssl=path`. The statistics output reports QUIC query counts in `num.query.quic` and memory use in `mem.quic`. Builds without QUIC support warn when `quic-port` is configured.

```conf
server:
    quic-port: 853
    quic-size: 8m
```

### DNS over QUIC library support

Unbound 1.24.0 supports building DoQ with ngtcp2 1.13.0 and OpenSSL 3.5.0.

### QUIC TLS initialization (batch 1.23.0)

When a QUIC listener is needed, Unbound creates its TLS context before entering the `chroot` and dropping privileges.

### Downstream QUIC memory budget

With downstream DNS over QUIC enabled, 1.25.2 enforces `quic-size` across connection and stream buffers. The budget limits aggregate QUIC memory, and Unbound can refuse new connections or reset streams when their allocations would exceed it (CVE-2026-32665).

### Cancelled QUIC queries

In 1.25.2, client-cancelled DNS-over-QUIC queries release their waiting-reply slots, so subsequent clients can join the same in-flight lookup (CVE-2026-41637).

### DNS over QUIC path migration (batch 2026-10-nlnetlabs-unbound-release-notes)

Unbound 1.26.2 fixes a memory-safety issue on multithreaded DNS-over-QUIC servers when a client connection changes network paths (CVE-2026-97206).

## TCP connections and reply buffering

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

### TCP client EOF (batch 1.25.0)

When a DNS-over-TCP client sends EOF, Unbound cancels pending replies and closes the connection.

## UDP sockets and query queues

### UDP response size limit

Version 1.18.0 lowers the default `max-udp-size` from 4096 to 1232 bytes. The cap applies even when the client advertises a larger EDNS receive buffer. The separate `edns-buffer-size` default has been 1232 since 1.12.0.

### UDP send buffer default

In 1.24.0, `so-sndbuf` defaults to `4m` for outgoing responses. Systems that limit socket buffer sizes can deny this request.

### Send-buffer warning (batch 1.24.0)

Unbound now logs a warning when the operating system denies its `so-sndbuf` socket buffer request.

### Socket queue timeouts

Set `sock-queue-timeout` to drop queries that have waited too long in the socket receive queue (1.18.0, with FreeBSD support added in 1.24.0). Track the effects with `num.queries_timed_out` and `query.queue_time_us.max`.

### Reuseport on FreeBSD

In 1.8.2, `so-reuseport: yes` can use `SO_REUSEPORT_LB` on FreeBSD 12. The FreeBSD default is `no` in that release, while Linux and DragonFlyBSD default to `yes`.

### UDP source ports with reuseport

For deployments using `so-reuseport: yes`, 1.25.2 fixes a cache-poisoning risk by letting all workers select outbound UDP source ports from the full available pool for each interface (CVE-2026-50252).

## Proxy protocol, DNSCrypt, and EDNS client strings

### Downstream PROXYv2

Use a dedicated listener port and list it in `proxy-protocol-port` to accept connections carrying a PROXY protocol v2 header (1.17.0). Restrict access to that port to trusted proxies because the header supplies the client address.

```conf
server:
    interface: 192.0.2.53@5353
    proxy-protocol-port: 5353
```

### DNSCrypt certificate rotation

Build with libsodium and `--enable-dnscrypt` to make DNSCrypt available in configuration (1.6.2). Starting in 1.7.0, list the old certificate under `dnscrypt-provider-cert-rotated` and keep its matching secret key to continue serving existing clients while publishing only active certificates in the provider's TXT answer.

### DNSCrypt certificate and key matching

Starting in 1.25.2, Unbound fails early if `dnscrypt-provider-cert` entries outnumber their matching `dnscrypt-secret-key` entries. Check the matching key files when upgrading a DNSCrypt listener (CVE-2026-55990).

### EDNS client string migration

Version 1.13.0 replaces the `edns-client-tag` option introduced in 1.12.0 with `edns-client-string`.
