# TLS, QUIC, and Networking

## Certificates, TLS policies and SNI

### Frontend certificate policies (3.2.0)

Use one `ssl-f-use` line per certificate to set its TLS policy inline, including TLS version limits, ALPN, ciphers, and signature algorithms. Frontend listeners, including separate TCP and QUIC binds, can share these definitions.

```haproxy
crt-store site_certs
    crt-base /etc/haproxy/certs/
    key-base /etc/haproxy/keys/
    load crt example.com.crt key example.com.key alias example

frontend https
    bind :443 ssl
    ssl-f-use crt @site_certs/example ssl-min-ver TLSv1.3
```

### Per-certificate TLS settings with AWS-LC (2026-10-haproxy-release-notes)

On AWS-LC builds, `ciphers` and `curves` settings on `crt-list` entries now take effect.

### Listener defaults for strict SNI (3.2.0-update-2)

Set `ssl-default-bind-options strict-sni` in `global` to require matching SNI across TLS listeners.

### Strict SNI with a default certificate (3.3.0)

Combining `strict-sni` and `default-crt` on a frontend `bind` now emits a warning. Choose the policy the listener needs for unmatched names.

### Negative-only certificate filters (3.2.0-update-2)

Certificate-list entries that contain only negative SNI filters now trigger a warning. Include a positive filter for the names the entry should match.

### Automatic upstream SNI (3.3.0)

HAProxy now derives upstream TLS SNI from the HTTP `Host` header by default. Use `no-sni-auto` on the `server` line to disable it or `sni-auto` to enable it explicitly. Set `check-sni-auto` or `no-check-sni-auto` separately to control automatic SNI for health checks.

### Encrypted private keys (3.3.0)

Set the global `ssl-passphrase-cmd` directive to the script that returns the passphrase for an encrypted TLS private key. HAProxy tries previously retrieved passphrases before invoking the script again.

### System CA directory override (3.3.3)

When loading trusted CAs via `@system-ca`, HAProxy now honors `SSL_CERT_DIR` in its startup environment as the directory override.

### Embedded NULs in certificate names (2026-08-haproxy-release-notes)

HAProxy rejects server certificate names containing an embedded NUL. The `ssl_*_dn` fetches also reject embedded NULs in full distinguished names and individual entries.

### Experimental Encrypted Client Hello and key validation (3.3.0; 2026-08-haproxy-release-notes)

**3.3.0:** Use the `ech` bind argument with `expose-experimental-directives` in `global`, and publish the ECH public key in DNS so clients can encrypt fields such as SNI in the ClientHello.

**2026-08-haproxy-release-notes:** An ECH key store must contain at least one usable private key. HAProxy now reports errors encountered while loading ECH keys.

### TLS 1.3 KeyUpdate rate limiting (3.4.3)

Use the global `tune.ssl.keyupdate-rate-limit` directive to limit the rate of TLS 1.3 KeyUpdate messages.

### TLS 1.3 session lifetime (2026-08-haproxy-release-notes)

`tune.ssl.lifetime` now limits the lifetime across TLS 1.3 session renewals, including on BoringSSL and AWS-LC builds. The TLS 1.3 timeout clamp is disabled on wolfSSL builds.

### TLS session resumption scope (2026-08-haproxy-release-notes)

TLS session resumption is now scoped to the X.509 server certificate, the `crt-list` filter, and the authentication policy.

### TLS certificate compression (3.4)

The global setting `tune.ssl.certificate-compression auto` follows the TLS library's RFC 8879 compression configuration and is the default. Set it to `off` to disable certificate compression.

### OCSP update timeout (2026-11-haproxy-release-notes)

In 3.4.8, set `ocsp-update.timeout` in `global` to bound the time spent fetching a stapled OCSP response.

```haproxy
global
    ocsp-update.timeout 5s
```

### Signed certificate timestamps (2026-11-haproxy-release-notes)

3.4.8 adds support for `.sctl` files on AWS-LC builds and for sending their signed certificate timestamps in TLS 1.3 Certificate messages. Custom TLS extension support is disabled on wolfSSL builds.

## ACME issuance, renewal and authorization

### Experimental ACME with HTTP-01 (3.2.0)

Enable experimental directives for a single-instance deployment. Connect an `acme` section to a `crt-store` entry with its requested domains, and serve the token and map value over HTTP before any HTTPS redirect.

```haproxy
global
    expose-experimental-directives
    stats socket /var/run/haproxy.sock mode 660 level admin

acme staging
    directory https://acme-staging-v02.api.letsencrypt.org/directory
    account-key /etc/haproxy/account.key
    contact admin@example.com
    challenge HTTP-01
    keytype RSA
    bits 2048
    map virt@acme

crt-store site_certs
    crt-base /etc/haproxy/
    load crt example.com.pem acme staging domains example.com alias example

frontend site
    mode http
    bind :80
    bind :443 ssl
    ssl-f-use crt @site_certs/example
    http-request return status 200 content-type text/plain lf-string "%[path,field(-1,/)].%[path,field(-1,/),map(virt@acme)]\n" if { path_beg /.well-known/acme-challenge/ }
```

On the admin socket, run `acme renew @site_certs/example` and inspect active tasks with `acme status`. Certificates are kept in memory by default. Write the output of `dump ssl cert @site_certs/example` to `/etc/haproxy/example.com.pem` to persist it.

### ACME certificate bootstrap and inline configuration (3.2)

For first issuance in 3.2, seed the configured certificate path with a self-signed certificate and its private key in a PEM file. HAProxy generates an ACME account key if `account-key` is omitted.

For a frontend that manages its certificate directly, put the certificate arguments on `ssl-f-use`.

```haproxy
    ssl-f-use crt /etc/haproxy/example.com.pem acme staging domains example.com
```

### ACME renewal scheduler (3.2)

The scheduler starts with HAProxy and automatically renews managed certificates seven days before expiration. Disable the scheduler in `global` with `acme.scheduler off`.

### ACME startup certificate generation (3.3.0-update-2)

When an ACME-managed certificate is missing on disk, HAProxy generates an initial certificate at startup. A fresh deployment can start before the CA issues its first certificate.

### Generated ACME account key permissions (2026-08-haproxy-release-notes)

HAProxy applies stricter file permissions when it generates an ACME account key.

### ACME DNS-01 and certificate storage (3.3.0)

DNS-01 validation uses Data Plane API 3.3 to publish the challenge TXT record through the DNS provider. The API can also save issued certificates to disk for single-instance deployments. Synchronize certificates across instances separately in a cluster.

### Persistent ACME DNS authorization (3.4)

Use `challenge DNS-PERSIST-01` with a CA that supports it to authorize issuance and renewals using a persistent DNS TXT record identifying the CA and ACME account.

### DNS-01 readiness and matching (3.4; 2026-11-haproxy-release-notes)

**3.4:** In an `acme` section, set `challenge-ready dns` for local TXT resolution, `cli` for an external check, `delay` for a fixed wait, or `none` for immediate validation. Set the wait with `dns-delay` or bound TXT resolution with `dns-timeout`.

**2026-11-haproxy-release-notes:** 3.4.9 checks all returned TXT records for a DNS challenge match. Readiness acknowledgements match the exact domain and distinguish wildcard challenges from ordinary ones in the Runtime API and Lua.

### ACME certificate profiles (3.4)

Set `profile <ca-profile>` in an `acme` section to request a specific certificate profile offered by the CA.

### ACME IP address certificates (3.4)

Add an argument such as `ips 192.0.2.10` to the ACME-managed `load` entry in `crt-store` to request an IP address in the certificate's Subject Alternative Name field.

### ACME External Account Binding (3.4)

Set `eab-key-id` and `eab-mac-key` in the `acme` section to the paths of the CA-provided credential files used during account creation. `eab-mac-alg` defaults to HS256 and can select another algorithm supported by the CA and the supplied MAC key.

### Explicit dummy certificate generation (3.4)

Add `generate-dummy` to a `crt-store` load entry to generate a self-signed certificate and key at startup, for example `load crt dummy.pem generate-dummy keytype RSA bits 2048`. For an ECDSA key, select the curve with `curves`.

## TLS libraries and kernel TLS

### Default TLS library (enterprise-3.2)

AWS-LC replaces OpenSSL as the default TLS library in Enterprise 3.2 and supports QUIC.

### OpenSSL 4.0 compatibility (release-status)

HAProxy 3.4.0 supports OpenSSL 4.0 as its TLS library.

### TLS-library preprocessor conditions (3.3.0-update-2)

Use `awslc_api_atleast(<ver>)` for an AWS-LC API version at or above the threshold, `awslc_api_before(<ver>)` for one strictly below it, and `ssllib_name_startswith(<name>)` to match a prefix of the linked TLS library’s name.

```haproxy
global
.if ssllib_name_startswith("OpenSSL")
    ssl-default-bind-options ssl-min-ver TLSv1.3
.endif
```

### Experimental kernel TLS and library compatibility (3.3.0-update-2; 2026-11-haproxy-release-notes)

**3.3.0-update-2:** Enable `expose-experimental-directives` in `global` and add `ktls on` to each TLS listener or server that should use kernel TLS after the handshake. With kTLS active on both sides, `option splice-auto` enables TCP splicing. The `linux-glibc` target builds with kTLS and splicing support, and kTLS requires OpenSSL 3.x or a recent AWS-LC build.

```haproxy
global
    expose-experimental-directives

frontend incoming_tls
    mode tcp
    bind :443 ssl crt /etc/haproxy/site.pem ktls on
    option splice-auto
    default_backend upstream_tls

backend upstream_tls
    mode tcp
    server app 192.0.2.10:443 ssl verify required ca-file /etc/haproxy/ca.pem ktls on
```

**2026-11-haproxy-release-notes:** 3.4.8 automatically disables kTLS on affected OpenSSL versions, including when the configuration enables it explicitly.

## QUIC and QMux transports

### QUIC listener security patches (3.3.3; release-status)

Upgrade deployments with QUIC listeners to 3.3.3 to fix two remote crash vulnerabilities, CVE-2026-26080 and CVE-2026-26081. If the upgrade must wait, set `tune.quic.listen off` in `global` to mitigate both issues.

The first releases with the fix for CVE-2026-26081 on branches 3.0 and 3.1 are `3.0.12` and `3.1.14`, respectively. On branch 3.2, `3.2.12` fixes both CVE-2026-26080 and CVE-2026-26081.

### QUIC handshake rules (3.1.0)

Use `quic-initial` rules to act during the QUIC handshake. Supported actions are `accept`, `reject`, `dgram-drop` for a silent drop, and `send-retry` to force a Retry.

```haproxy
    quic-initial send-retry
```

### QUIC pacing and BBR (3.1.0; 3.2.0)

In 3.1.0, QUIC packet pacing is experimental, and the experimental `bbr` congestion-control algorithm for QUIC requires it. In 3.2.0, selecting `quic-cc-algo bbr` no longer requires experimental directives. Pacing is enabled with QUIC congestion control and can be disabled globally with `tune.quic.disable-tx-pacing`.

### QUIC memory limits (3.2.0)

An uploading stream can use up to 90% of its connection's allocated memory by default. Set the global `tune.quic.frontend.stream-data-ratio` to adjust the share, or `tune.quic.frontend.max-tx-mem` to cap aggregate transmit-buffer memory, which is unlimited by default.

### OpenSSL QUIC support and platform optimizations (3.2.0; 3.2.0-update-2)

**3.2.0:** QUIC now supports OpenSSL 3.5. Run `haproxy -vv` to see whether the system supports the optional socket-owner and GSO optimizations.

**3.2.0-update-2:** Builds using OpenSSL 3.5 detect its native QUIC API automatically. The native API supports 0-RTT and removes the need to enable the QUIC compatibility layer for this build.

### Experimental upstream HTTP/3 and connection reuse (3.3.0; 3.3.0-update-2)

**3.3.0:** Enable `expose-experimental-directives` in `global` and use a `quic4@` server address with TLS options to connect to an HTTP/3 upstream.

```haproxy
backend webservers
    mode http
    server web1 quic4@172.16.0.11:443 check ssl verify required ca-file /etc/haproxy/ssl/myca.pem
```

Backend QUIC congestion controls are `tune.quic.be.cc.cubic-min-losses`, `tune.quic.be.cc.hystart`, `tune.quic.be.cc.max-frame-loss`, `tune.quic.be.cc.max-win-size`, and `tune.quic.be.cc.reorder-ratio`. Connection and stream controls are `tune.quic.be.max-idle-timeout`, `tune.quic.be.sec.glitches-threshold`, `tune.quic.be.stream.data-ratio`, `tune.quic.be.stream.max-concurrent`, and `tune.quic.be.stream.rxbuf`. Send-side controls include `tune.quic.be.tx.pacing`, `tune.quic.be.tx.udp-gso`, and `tune.quic.mem.tx-max`.

**3.3.0-update-2:** Backend QUIC supports SNI, session resumption, `NEW_TOKEN`, and 0-RTT. Connection reuse stays within the owning thread regardless of `tune.idle-pool.shared`.

### Experimental QMux over TCP (3.4.0)

Set `expose-experimental-directives` in `global` and advertise `h3` in ALPN on a TCP TLS `bind` or `server` line to negotiate QMux. Use `alpn h3,h2` to offer HTTP/2 as a fallback.

```haproxy
global
    expose-experimental-directives

frontend ingress
    mode http
    bind :443 ssl crt /etc/haproxy/site.pem alpn h3,h2
    default_backend app

backend app
    mode http
    server app1 192.0.2.10:443 ssl verify required ca-file /etc/haproxy/ca.pem alpn h3,h2
```

### QUIC congestion and stream limits (3.4.0; 2026-11-haproxy-release-notes)

**3.4.0:** `quic-cc-algo` now works on `server` lines to choose upstream congestion control independently of listeners, a change also backported to 3.3. Set `tune.quic.fe.stream.max-total` in `global` to cap requests over a QUIC connection's lifetime. On reaching the cap, HTTP/3 sends GOAWAY and lets active transfers finish before closing.

**2026-11-haproxy-release-notes:** 3.4.9 keeps the advertised QUIC stream limit within the configured cap, including `stream.max-total` when stream elasticity is enabled. QMux over TCP also honors the configured frontend bidirectional stream limit.

### Source addresses for QUIC listener replies (2026-11-haproxy-release-notes)

On a wildcard listener, 3.4.8 sends QUIC Retry, Version Negotiation, and stateless reset packets from the local address that received the datagram.

### QUIC availability samples (2026-10-haproxy-release-notes)

The `quic_enabled()` fetch now yields a Boolean sample even when QUIC is disabled.

## HTTP/2 flow control and stream concurrency

### HTTP/2 receive buffers (3.1.0)

HTTP/2 now adjusts stream receive windows automatically. Use `tune.h2.fe.rxbuf` and `tune.h2.be.rxbuf` to tune receive buffering on frontends and backends, respectively.

### Idle HTTP/2 liveness checks (3.2.0-update-2)

Set `idle-ping 15s` on a `bind` or `server` line carrying HTTP/2 to send PING frames at that interval on idle connections. The connection closes if the peer fails to answer before the next ping is due.

### HTTP/2 frame and lifetime stream limits (3.4.0)

Use `tune.h2.fe.max-frames-at-once` and `tune.h2.be.max-frames-at-once` in `global` to cap incoming frames processed at once, and `tune.h2.fe.max-rst-at-once` to cap frontend `RST_STREAM` frames processed at once. Set `tune.h2.fe.max-total-streams` to recycle a frontend connection after a fixed total number of streams.

### Adaptive frontend stream concurrency (3.4.0)

`tune.streams-elasticity` reduces per-connection HTTP/2 and HTTP/3 stream concurrency as frontend connection load approaches `maxconn`, using a percentage target at full load. `tune.h2.fe.max-concurrent-streams` also accepts `rq-load` to adjust concurrency by the executing thread's run-queue load and `min` to set the advertised floor with `rq-load`.

### Frontend HTTP/2 switch (2026-11-haproxy-release-notes)

In 3.4.9, use `tune.h2.fe.enabled off` in `global` to disable HTTP/2 on frontends. The `h2_enabled` fetch reports whether frontends may use HTTP/2.

```haproxy
global
    tune.h2.fe.enabled off
```

## TCP sockets and TLS samples

### TCP congestion control (3.3.0)

Use `cc` on a `bind` or `server` line to select a TCP congestion-control algorithm, for example `bind :80 cc cubic`.

### TCP MD5 authentication (3.3.0)

Use the `tcp-md5sig` argument on `bind` and `server` lines to support TCP MD5 signatures on proxied BGP connections.

### Kernel send buffers (3.2.0)

Use the global directives `tune.notsent-lowat.client` and `tune.notsent-lowat.server` to limit unsent data queued in kernel socket buffers on the client and server sides, respectively.

### Binary TLS ClientHello lists (3.2.0)

Use `req.ssl_cipherlist`, `req.ssl_keyshare_groups`, `req.ssl_sigalgs`, and `req.ssl_supported_groups` to fetch the corresponding ClientHello lists as binary data.

### ClientHello elliptic-curve extension samples (2026-10-haproxy-release-notes)

The `req.ssl_ec_ext` fetch now consistently reports a Boolean value.

## DNS resolution and startup

### Process-wide DNS address families (3.2.0; 3.2.0-update-2; 3.3.0)

Set `dns-accept-family` globally to select `ipv4` or `ipv6`. With `dns-accept-family auto`, IPv6 resolution depends on a connectivity check at startup and every 30 seconds. Start HAProxy with `-4` to force IPv4 DNS resolution process-wide.

The 3.2 default is `dns-accept-family ipv4,ipv6`; in 3.3.0, `dns-accept-family` defaults to `auto`.

### DNS recovery after routing outages (3.3.0-update-2)

DNS queries configured through `resolvers` can resume after a temporary network outage without restarting HAProxy. Queries can return to the primary route once it is available again.

### TCP nameservers on FreeBSD (3.3.3)

HAProxy can now start on FreeBSD with TCP nameservers configured.

### Startup policy for unresolved server names (2026-11-haproxy-release-notes)

3.4.9 adds the global `unresolvable-server-fqdn` setting to control how startup handles server hostnames that cannot be resolved.

### DNS resolver configuration validation (2026-11-haproxy-release-notes)

In 3.4.9, use positive values for `resolve_retries`, `timeout resolve`, and `timeout retry`. Servers sharing an SRV record must use the same `resolvers` section, and extra arguments ignored on datagram nameservers now trigger a warning.
