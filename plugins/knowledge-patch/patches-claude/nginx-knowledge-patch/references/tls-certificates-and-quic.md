# TLS, certificates, and QUIC

## Certificates, keys, and certificate caches

### TLS certificate, key, and CRL caching
Version boundary: Added in 1.27.2

NGINX caches TLS certificates, secret keys, and certificate revocation lists at startup or during reconfiguration.

Source: <https://nginx.org/en/CHANGES>

### TLS object and certificate cache directives
Version boundary: Added in 1.27.4

`ssl_object_cache_inheritable` controls TLS object cache inheritance. `ssl_certificate_cache` configures the server-side certificate cache, and `proxy_ssl_certificate_cache`, `grpc_ssl_certificate_cache`, and `uwsgi_ssl_certificate_cache` configure upstream certificate caches.

Source: <https://nginx.org/en/CHANGES>

### Opt-in caching for variable-selected server credentials
Version boundary: Added in 1.27.4

`ssl_certificate_cache max=1000;` enables caching for server certificates and keys specified with variables in HTTP or stream. The cache defaults to off and evicts the least recently used entries on overflow.

Source: <https://nginx.org/en/docs/http/ngx_http_ssl_module.html#ssl_certificate_cache> <https://nginx.org/en/docs/stream/ngx_stream_ssl_module.html#ssl_certificate_cache>

### Private keys on hardware tokens
Version boundary: Added in 1.29.0

NGINX can load private keys from hardware tokens using an OpenSSL provider.

Source: <https://nginx.org/en/CHANGES>

### Hardware-token certificates and keys through OpenSSL STORE
Version boundary: Added in freenginx 1.29.3

This release can load both certificates and secret keys from hardware tokens through the OpenSSL STORE API.

Source: nginx-freenginx-1.29.3-freenginx-changelog.md

### TLS certificate compression
Version boundary: Changed in 1.29.1

TLS 1.3 certificate compression is disabled by default and is controlled by the new `ssl_certificate_compression` directive. In 1.29.3, certificate compression became available with BoringSSL and is disabled when OCSP stapling is used.

Source: <https://nginx.org/en/CHANGES>

### TLS certificate compression library requirements
Version boundary: Added in 1.29.1

`ssl_certificate_compression` is supported with OpenSSL 3.2 or higher, and OpenSSL supplies the list of algorithms. BoringSSL's supported algorithms include `zlib` as of 1.29.3.

Source: <https://nginx.org/en/docs/http/ngx_http_ssl_module.html#ssl_certificate_compression> <https://nginx.org/en/docs/stream/ngx_stream_ssl_module.html#ssl_certificate_compression>

## Client certificates, OCSP, and certificate name checks

### OCSP validation for stream client certificates
Version boundary: Added in 1.27.2

The stream module can use OCSP to validate client certificates.

Source: <https://nginx.org/en/CHANGES>

### Client OCSP validation options
Version boundary: Added in 1.19.0 (HTTP) and 1.27.2 (stream)

`ssl_ocsp leaf;` checks only the client certificate, and client OCSP validation should use `ssl_verify_client on` or `optional` with a `resolver` for responder hostnames. The optional `ssl_ocsp_cache` shares status across workers and can be reused by name across virtual servers, while `ssl_ocsp_responder` overrides the certificate's responder URL and supports only `http://`.

```nginx
ssl_client_certificate client-ca.pem;
ssl_verify_client on;
ssl_ocsp leaf;
resolver 192.0.2.1;
ssl_ocsp_cache shared:client_ocsp:1m;
ssl_ocsp_responder http://ocsp.example.com/;
```

Source: <https://nginx.org/en/docs/http/ngx_http_ssl_module.html#directives> <https://nginx.org/en/docs/stream/ngx_stream_ssl_module.html#directives>

### OCSP stapling for stream TLS
Version boundary: Added in 1.27.2

Stream TLS servers can staple OCSP responses for their server certificates.

Source: <https://nginx.org/en/CHANGES>

### Auxiliary information in client CA certificates
Version boundary: Changed in 1.27.2

The `ssl_client_certificate` directive accepts CA certificates that carry auxiliary information.

Source: <https://nginx.org/en/CHANGES>

### Client certificate verification with an optional CA directive
Version boundary: Changed in 1.27.2

NGINX can verify client TLS certificates when `ssl_client_certificate` is omitted.

Source: <https://nginx.org/en/CHANGES>

### SHA-256 client certificate fingerprint
Version boundary: Added in freenginx 1.27.4

The `$ssl_client_fingerprint_sha256` variable exposes the SHA-256 fingerprint of the client TLS certificate.

Source: nginx-freenginx-1.27.4-freenginx-changelog.md

### IP addresses in TLS certificate verification
Version boundary: Added in 1.31.7

TLS certificate name verification can match an IP address against an `iPAddress` subject alternative name.

Source: <https://github.com/nginx/nginx/releases/tag/release-1.31.7>

### TLS certificate verification for backend IP addresses
Version boundary: Added in freenginx 1.29.1

Backend TLS certificate verification now supports certificates issued for IP addresses.

Source: nginx-freenginx-1.29.1-freenginx-changelog.md

## Upstream TLS credentials

### Upstream TLS credential cache lifetimes
Version boundary: Added in 1.27.4

`proxy_ssl_certificate_cache max=1000 inactive=20s valid=1m;` enables caching for upstream client certificates and keys selected by variables, with `max` capping entries. Entries are evicted after `inactive` without use (default `10s`) and reloaded or revalidated after the `valid` reuse window (default `60s`).

Source: <https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_ssl_certificate_cache>

### Provider-backed upstream TLS private keys
Version boundary: Added in 1.29.0

`proxy_ssl_certificate_key` can take a `store:scheme:id` value to load the key through a URI scheme registered by an OpenSSL provider, as in `proxy_ssl_certificate_key store:pkcs11:object=backend-client;`.

Source: <https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_ssl_certificate_key>

### Password files for variable-selected upstream TLS keys
Version boundary: Changed in 1.27.5

`grpc_ssl_password_file`, `proxy_ssl_password_file`, and `uwsgi_ssl_password_file` work when upstream client certificates and encrypted keys are loaded from paths specified using variables. The regression began in 1.23.1.

Source: <https://nginx.org/en/CHANGES-1.30>

### Password files with variable-based upstream TLS credentials
Version boundary: Changed in freenginx 1.27.6

The release fixes a worker crash that could occur when `proxy_ssl_password_file` was used with variables in `proxy_ssl_certificate` or `proxy_ssl_certificate_key`. The regression began in 1.23.1.

Source: nginx-freenginx-1.27.6-freenginx-changelog.md

## Handshakes, protocol selection, and session reuse

### Rejecting TLS handshakes in stream
Version boundary: Added in 1.25.5

A stream default server with `ssl_reject_handshake on;` can reject unrecognized or missing SNI without loading a certificate for that default server.

```nginx
server {
    listen 443 ssl default_server;
    ssl_reject_handshake on;
}

server {
    listen 443 ssl;
    server_name example.com;
    ssl_certificate example.com.crt;
    ssl_certificate_key example.com.key;
}
```

Source: <https://nginx.org/en/docs/stream/ngx_stream_ssl_module.html#ssl_reject_handshake>

### Client-facing ALPN in stream
Version boundary: Added in 1.21.4

With `ssl_alpn h2 http/1.1;` in a TLS-enabled stream server, a client that uses ALPN must negotiate one of those protocols. `$ssl_alpn_protocol` exposes the selected protocol for routing and is empty if no protocol was selected.

Source: <https://nginx.org/en/docs/stream/ngx_stream_ssl_module.html#ssl_alpn>

### ALPN for stream upstream TLS
Version boundary: Added in 1.31.0

The stream module's `proxy_ssl_alpn` directive configures the ALPN protocols that NGINX advertises on TLS connections to upstream servers.

Source: <https://nginx.org/en/CHANGES>

### TLS protocol selection in non-default virtual servers
Version boundary: Changed in 1.29.2

When using OpenSSL 1.1.1 or newer, `ssl_protocols` is honored in virtual servers other than the default server.

Source: <https://nginx.org/en/CHANGES>

### TLS 1.3 handshakes with a different SNI on resumption
Version boundary: Changed in 1.29.2

This release fixes the handshake failure with OpenSSL and client certificates when a TLS 1.3 session resumption is attempted with a different SNI value. The regression began in 1.27.4.

Source: <https://nginx.org/en/CHANGES>

### TLS session reuse across different trusted certificates
Version boundary: Changed in freenginx 1.27.5

When client TLS certificate verification is enabled, servers configured with different `ssl_trusted_certificate` certificates can no longer reuse each other's TLS sessions.

Source: nginx-freenginx-1.27.5-freenginx-changelog.md

### TLS 1.3 session isolation with OpenSSL
Version boundary: Changed in freenginx 1.27.5

With TLS 1.3 and OpenSSL 1.1.1e or newer, this release works around session reuse across virtual server contexts, including between servers with different `ssl_client_certificate` certificates.

Source: nginx-freenginx-1.27.5-freenginx-changelog.md

### Shared TLS session cache entry size
Version boundary: Changed in 1.27.5

The maximum size of a TLS session stored in a shared `ssl_session_cache` is 8192 bytes.

Source: <https://nginx.org/en/CHANGES-1.30>

### Shared TLS session cache allocation warnings
Version boundary: Changed in 1.23.2

When `ssl_session_cache` uses shared memory, NGINX lowers `could not allocate new session` from `alert` to `warn` and logs it at most once per second.

Source: <https://nginx.org/en/CHANGES-1.30>

## Encrypted ClientHello

### Encrypted ClientHello
Version boundary: Added in 1.29.4

NGINX supports the TLS Encrypted ClientHello extension through `ssl_ech_file` when using the OpenSSL ECH feature branch. In 1.29.5, the `ech_required` SSL error moved from `crit` to `info`.

Source: <https://nginx.org/en/CHANGES>

### ECH file format and negotiation variables
Version boundary: Added in 1.29.4

In HTTP and stream, `$ssl_ech_outer_server_name` is the public SNI name when TLS 1.3 ECH was accepted and is empty otherwise. `$ssl_ech_status` can return `FAILED`, `BACKEND`, `GREASE`, `SUCCESS`, or `NOT_TRIED` on OpenSSL's ECH feature branch, where the variable is subject to change, and is empty on other builds.

For a PEM-format `ECHConfig` in shared mode, use `ssl_ech_file /etc/nginx/ech.pem;`.

Source: <https://nginx.org/en/docs/http/ngx_http_ssl_module.html#ssl_ech_file> <https://nginx.org/en/docs/http/ngx_http_ssl_module.html#variables> <https://nginx.org/en/docs/stream/ngx_stream_ssl_module.html#variables>

### Encrypted ClientHello in freenginx
Version boundary: Added in freenginx 1.29.2

This release adds support for the TLS 1.3 Encrypted ClientHello (ECH) extension.

Source: nginx-freenginx-1.29.2-freenginx-changelog.md

## TLS variables and logging

### TLS signature algorithm variables
Version boundary: Added in 1.29.3

The `$ssl_sigalg` and `$ssl_client_sigalg` variables expose the server and client TLS signature algorithms, respectively.

Source: <https://nginx.org/en/CHANGES>

### Availability of TLS signature algorithm variables
Version boundary: Added in 1.29.3

In HTTP and stream, `$ssl_sigalg` and `$ssl_client_sigalg` are available only for new sessions and only with OpenSSL 3.5 or higher. Both values are empty with older OpenSSL versions.

Source: <https://nginx.org/en/docs/http/ngx_http_ssl_module.html#variables> <https://nginx.org/en/docs/stream/ngx_stream_ssl_module.html#variables>

### `$ssl_sigalgs` variable
Version boundary: Added in 1.31.2

NGINX exposes TLS signature algorithm information through `$ssl_sigalgs` for use in configuration.

Source: <https://nginx.org/en/CHANGES>

### Availability of TLS curve variables
Version boundary: Added in 1.11.7 (`$ssl_curves`) and 1.21.5 (`$ssl_curve`)

In HTTP and stream, the negotiated `$ssl_curve` requires OpenSSL 3.0 or higher, and the client's `$ssl_curves` list requires OpenSSL 1.0.2 or higher. With older OpenSSL versions the corresponding value is empty, and `$ssl_curves` is available only for new sessions.

Source: <https://nginx.org/en/docs/http/ngx_http_ssl_module.html#variables> <https://nginx.org/en/docs/stream/ngx_stream_ssl_module.html#variables>

### `$ssl_curve` before session establishment
Version boundary: Changed in 1.31.11

Using `$ssl_curve` before a TLS session is established could crash a worker with OpenSSL older than 3.5.0. This release fixes that case.

Source: <https://nginx.org/en/CHANGES>

### X25519MLKEM768 group name in TLS variables
Version boundary: Changed in freenginx 1.27.6

With OpenSSL 3.5, `$ssl_curve` and `$ssl_curves` now display the `X25519MLKEM768` group name.

Source: nginx-freenginx-1.27.6-freenginx-changelog.md

### SSL alert and record-layer logging
Version boundary: Changed in 1.31.0

The log level for `invalid alert`, `record layer failure`, and `SSL alert number N` for any alert number drops from `crit` to `info`.

Source: <https://nginx.org/en/CHANGES>

### TLS shutdown without `close_notify`
Version boundary: Changed in 1.31.7

NGINX now logs `SSL_read() failed` when a TLS connection closes without `close_notify`, including when the connection is reset.

Source: <https://nginx.org/en/CHANGES>

## TLS library builds and configuration

### OpenSSL 4.0 compatibility
Version boundary: Added in 1.29.8

NGINX supports OpenSSL 4.0.

Source: <https://nginx.org/en/CHANGES>

### OpenSSL 4.0 compatibility in freenginx
Version boundary: Added in freenginx 1.29.7

This release adds compatibility with OpenSSL 4.0.

Source: nginx-freenginx-1.29.7-freenginx-changelog.md

### Building with AWS-LC
Version boundary: Added in 1.29.2

NGINX can be built with AWS-LC.

Source: <https://nginx.org/en/CHANGES>

### OpenSSL configuration loading
Version boundary: Changed in 1.25.2

NGINX uses the application name `nginx` when loading OpenSSL configuration. Builds that compile OpenSSL with `--with-openssl` skip loading that configuration if `OPENSSL_CONF` is unset.

Source: <https://nginx.org/en/CHANGES>

## QUIC transport, logging, and upgrades

### Reloads and binary upgrades with QUIC BPF
Version boundary: Added in 1.31.7

QUIC BPF supports configuration reloads and live binary upgrades. This release also fixes QUIC binary upgrades from older versions.

Source: <https://github.com/nginx/nginx/releases/tag/release-1.31.7>

### QUIC 0-RTT with OpenSSL
Version boundary: Added in 1.29.1

QUIC supports 0-RTT when using OpenSSL 3.5.1 or newer.

Source: <https://nginx.org/en/CHANGES>

### QUIC stateless reset limits
Version boundary: Changed in 1.28.3

NGINX now limits both the size and the send rate of QUIC stateless reset packets.

Source: nginx-1.28.3-changelog-stable-1.28.md

### QUIC logging levels
Version boundary: Changed in 1.29.0

During QUIC handshakes, critical SSL errors move from `error` to `crit` and other SSL errors move from `error` to `info`. Unsupported QUIC transport parameters move from `info` to `debug`.

Source: <https://nginx.org/en/CHANGES>

### Small HTTP/3 stream buffers
Version boundary: Changed in 1.31.7

Small `http3_stream_buffer_size` settings could cause QUIC connections to close with `quic flood detected`. This release fixes the regression introduced in 1.27.5.

Source: <https://nginx.org/en/CHANGES>

### QUIC transport parameters on SSL connections
Version boundary: Changed in 1.31.6

NGINX now always ignores the QUIC transport parameters extension when it is received on an SSL connection.

Source: <https://nginx.org/en/CHANGES>
