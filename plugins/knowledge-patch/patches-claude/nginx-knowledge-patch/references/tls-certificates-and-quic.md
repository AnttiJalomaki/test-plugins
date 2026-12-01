# TLS, certificates, and QUIC

## Client verification, OCSP, and certificate variables

### OCSP validation for stream client certificates (since 1.27.2)

Set `ssl_ocsp on` in a stream TLS server to check client certificate revocation with OCSP. Enable client certificate verification and configure a resolver for OCSP responder hostnames.

```nginx
ssl_verify_client on;
ssl_client_certificate /etc/nginx/tls/client-ca.pem;
ssl_ocsp on;
resolver 127.0.0.1;
```

### Client OCSP scope, caching, and responder selection

In HTTP and stream, `ssl_ocsp leaf;` restricts validation to the leaf certificate. `ssl_ocsp_cache` defaults to `off` and accepts a shared cache that several virtual servers can use, and `ssl_ocsp_responder` overrides the certificate's responder URL and accepts only `http://` URLs.

```nginx
ssl_ocsp leaf;
ssl_ocsp_cache shared:client_ocsp:1m;
ssl_ocsp_responder http://ocsp.example.com/;
```

### OCSP stapling for stream servers (since 1.27.2)

Set `ssl_stapling on` in a stream TLS server to send an OCSP response for its server certificate during the TLS handshake. Configure a resolver for the responder hostname.

```nginx
ssl_stapling on;
resolver 127.0.0.1;
```

### Auxiliary trust information in client CA certificates (since 1.27.2)

`ssl_client_certificate` now accepts PEM certificates containing auxiliary trust information, such as OpenSSL's `BEGIN TRUSTED CERTIFICATE` format.

### Client verification with a private CA list (since 1.27.2)

To verify client certificates while keeping the trusted CA names out of the handshake, configure `ssl_trusted_certificate` and omit `ssl_client_certificate`.

```nginx
ssl_verify_client on;
ssl_trusted_certificate /etc/nginx/tls/client-ca.pem;
```

### Client certificate distinguished names

Starting in 1.11.6, `$ssl_client_s_dn` and `$ssl_client_i_dn` use RFC 2253 formatting. Use `$ssl_client_s_dn_legacy` and `$ssl_client_i_dn_legacy` for existing maps or applications that depend on the older format.

### PEM formatting in client certificate variables

Starting in 0.7.7, `$ssl_client_cert` inserts a tab before every PEM line after the first. Read `$ssl_client_raw_cert` when an application needs the original PEM text.

## Credential loading, caching, and reload inheritance

### Hardware-token keys through an OpenSSL provider (since 1.29.0)

NGINX can load secret keys from hardware tokens through an OpenSSL provider, so a TLS deployment can use a key stored on a token.

### TLS object inheritance across reloads

Since 1.27.2, NGINX caches certificates, private keys, and CRLs during startup or reconfiguration. From 1.27.4, `ssl_object_cache_inheritable off;` disables inheritance of cached TLS objects across reloads.

### Caching variable-selected TLS credentials

Since 1.27.4, `ssl_certificate_cache max=1000;` caches server certificates and keys loaded through variables. For upstream client credentials, the corresponding directives are `proxy_ssl_certificate_cache`, `grpc_ssl_certificate_cache`, and `uwsgi_ssl_certificate_cache`.

With `proxy_ssl_certificate_cache`, an entry is evicted after `inactive` without access, and credentials are eligible for reuse for `valid` before they are reloaded or revalidated. The defaults are `inactive=10s` and `valid=60s`.

```nginx
proxy_ssl_certificate_cache max=1000 inactive=20s valid=30s;
```

### Explicit server certificate paths

0.7.14 removes the default paths for `ssl_certificate` and `ssl_certificate_key`. Set both paths explicitly when upgrading a TLS server that relied on those defaults.

### Password files for variable-selected upstream TLS credentials

1.27.5 fixes the use of `grpc_ssl_password_file`, `proxy_ssl_password_file`, and `uwsgi_ssl_password_file` when loading certificates and encrypted keys through variables. The regression began in 1.23.1.

## TLS libraries, server settings, and handshake diagnostics

### TLS library build support

Mainline can build with AWS-LC starting in 1.29.2 and with OpenSSL 4.0 starting in 1.29.8.

### OpenSSL configuration loading

Since 1.25.2, NGINX reads OpenSSL configuration under the application name `nginx`. For builds that use `--with-openssl`, set `OPENSSL_CONF` to load an OpenSSL configuration file.

### OpenSSL command inheritance

A server inherits its enclosing `ssl_conf_command` settings only if it declares none of its own. If the server sets `ssl_conf_command Ciphersuites TLS_AES_128_GCM_SHA256;`, repeat any enclosing commands that the server still needs.

### OpenSSL security levels and server certificates

Starting in 1.21.2, an `@SECLEVEL=N` setting in `ssl_ciphers` also applies when loading server certificates with OpenSSL 1.1.0 or newer.

### TLS protocol settings on non-default virtual servers

Starting in 1.29.2, a virtual server other than the default can apply its own `ssl_protocols` setting with OpenSSL 1.1.1 or later.

### TLS handshakes with no common ALPN protocol

Starting in 1.21.4, a TLS client that sends an ALPN extension must offer a protocol the server supports or the handshake fails.

### Rejecting unmatched SNI on a stream listener

Since 1.25.5, `ssl_reject_handshake on;` in a default stream TLS server rejects handshakes that fall through to that server. Place this block alongside the named TLS servers on the same address and port.

```nginx
server {
    listen 443 ssl default_server;
    ssl_reject_handshake on;
}
```

### TLS handshakes after a change of server name

With OpenSSL and client certificates, 1.29.2 fixes TLS 1.3 handshakes that failed when the client offered to resume a session with a different SNI name. The regression began in 1.27.4.

### SSL error log levels (since 1.31.0)

The `invalid alert` and `record layer failure` SSL errors and `SSL alert number N` messages for all alert numbers now log at `info`, down from `crit`.

### ECH handshake logging

Starting in 1.29.5, the `ech_required` TLS error logs at `info`, down from `crit`.

### TLS signature algorithm variables

1.29.3 adds `$ssl_sigalg` and `$ssl_client_sigalg` for the server and client TLS signatures. 1.31.2 adds `$ssl_sigalgs` for the signature algorithms advertised by the client.

In HTTP and stream, `$ssl_sigalg` and `$ssl_client_sigalg` are available only for new TLS sessions. Both variables are empty on builds using OpenSSL older than 3.5.

## Encrypted ClientHello and certificate compression

### Encrypted ClientHello in mainline

1.29.4 adds `ssl_ech_file` for configuring Encrypted ClientHello when built with the OpenSSL ECH feature branch.

In HTTP and stream, `ssl_ech_file /etc/nginx/tls/ech.pem;` loads a PEM `ECHConfig` for shared-mode ECH. On builds with the OpenSSL ECH branch, `$ssl_ech_status` can be `FAILED`, `BACKEND`, `GREASE`, `SUCCESS`, or `NOT_TRIED` and is empty on other builds. `$ssl_ech_outer_server_name` gives the public SNI when ECH was accepted and is empty otherwise.

### TLS 1.3 certificate compression

1.29.1 makes TLS 1.3 certificate compression opt-in with `ssl_certificate_compression on;`. 1.29.3 adds BoringSSL support and disables compression when OCSP stapling is active.

Certificate compression requires OpenSSL 3.2 or newer on OpenSSL builds, and the library determines which compression algorithms are available. BoringSSL supports `zlib` for this directive.

## Session caches, timeouts, and ticket rotation

### Larger shared-memory TLS sessions

1.27.5 raises the maximum size of an individual TLS session stored in the shared session cache to 8192 bytes.

### TLS 1.3 session timeouts and shared cache space

Starting in 1.23.2, `ssl_session_timeout` applies to TLS 1.3 with OpenSSL or BoringSSL. With OpenSSL, TLS 1.3 sessions using tickets also stop consuming shared `ssl_session_cache` space.

### TLS ticket key rotation with a shared cache

Since 1.23.2, setting a shared `ssl_session_cache`, for example `ssl_session_cache shared:TLS:10m;`, enables automatic rotation of TLS session ticket keys when no keys are configured explicitly.

## TLS upstream identity and ALPN

### TLS certificate verification for IP addresses

Starting in mainline 1.31.7, TLS certificate verification can match an IP literal against an `iPAddress` subject alternative name, allowing verified TLS upstreams to use certificates issued for their IP addresses.

### ALPN for stream TLS upstreams (since 1.31.0)

In a `stream` server, use `proxy_ssl_alpn` to advertise an application protocol to a TLS upstream.

```nginx
server {
    listen 8080;
    proxy_pass 127.0.0.1:8443;
    proxy_ssl on;
    proxy_ssl_alpn http/1.1;
}
```

## QUIC transport, early data, and binary upgrades

### QUIC early data with OpenSSL

Starting in 1.29.1, OpenSSL 3.5.1 or newer supports QUIC 0-RTT. Enable early data with `ssl_early_data on;`.

### QUIC stateless reset limits

As of 1.28.3, the server limits both the size and the send rate of QUIC stateless reset packets.

### QUIC handshake log levels (since 1.29.0)

Critical SSL errors during QUIC handshakes now log at `crit` and other SSL handshake errors log at `info`. Unsupported QUIC transport parameters now log at `debug`.

### QUIC CRYPTO frames in 1-RTT packets

Starting in 1.31.5, the server rejects incoming QUIC `CRYPTO` frames carried in 1-RTT packets.

### Reloads and live upgrades with QUIC BPF

1.31.7 supports configuration reloads and live binary upgrades when QUIC BPF is in use. It also fixes QUIC binary upgrades from older versions.

## freenginx: certificates, sessions, and TLS libraries

### SHA-256 client certificate fingerprints

In freenginx:

1.27.4 adds `$ssl_client_fingerprint_sha256`, which exposes the TLS client certificate's SHA-256 fingerprint for uses such as access logging.

```nginx
log_format client_cert '$remote_addr $ssl_client_fingerprint_sha256';
access_log logs/client-cert.log client_cert;
```

### TLS session isolation by client CA configuration

In freenginx:

With client certificate verification enabled, 1.27.5 blocks session reuse between servers with different certificates configured by `ssl_trusted_certificate`. It also prevents cross-virtual-server TLS 1.3 session reuse with OpenSSL 1.1.1e or newer, including between servers with different `ssl_client_certificate` settings.

### Hybrid TLS group reporting with OpenSSL 3.5

In freenginx:

With OpenSSL 3.5, 1.27.6 reports the `X25519MLKEM768` group by name in `$ssl_curve` and `$ssl_curves`, so log formats and maps can match it by name.

### Password files for variable-selected upstream TLS credentials

In freenginx:

1.27.6 fixes a worker crash that could occur when using `proxy_ssl_password_file` with variables in `proxy_ssl_certificate` or `proxy_ssl_certificate_key`. The regression began in 1.23.1.

### TLS verification for upstream IP addresses

In freenginx:

Starting in 1.29.1, backend TLS certificate verification supports certificates issued for IP addresses.

### TLS Encrypted Client Hello

In freenginx:

1.29.2 adds support for TLS 1.3 Encrypted Client Hello (ECH), which can conceal the requested server name from observers.

### Hardware-token certificates

In freenginx:

1.29.3 can load certificates from hardware tokens through the OpenSSL STORE API, so both a certificate and its private key can reside on the token.

### OpenSSL 4.0 compatibility

In freenginx:

1.29.7 adds support for building with OpenSSL 4.0.

Batch attributions: `1.27.2`, `1.28.0`, `1.29.0`, `1.31.0`, `2026-09-nginx-nginx-release-notes`, `2026-10-nginx-nginx-release-notes`.
