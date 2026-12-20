# Security and upgrade boundaries

## Stable and mainline release security fixes

### December security fixes
Version boundary: Changed in 1.30.9 and 1.31.11

These releases fix vulnerabilities in request-body discard (CVE-2026-137663), TLS 1.3 keepalive (CVE-2026-141128), and `underscores_in_headers` with FastCGI, SCGI, or uWSGI backends (CVE-2026-141132). They also fix vulnerabilities involving `$document_root` (CVE-2026-141133), HTTP/3 with OCSP (CVE-2026-141135), and the MP4 module (CVE-2026-141138).

Source: <https://nginx.org/en/CHANGES>, <https://nginx.org/en/security_advisories.html>

### TLS early data security fix
Version boundary: Changed in 1.30.8 and 1.31.10

Both releases fix an excessive CPU usage vulnerability when using `ssl_early_data` (CVE-2026-132779).

Source: <https://github.com/nginx/nginx/releases/tag/release-1.30.8>, <https://github.com/nginx/nginx/releases/tag/release-1.31.10>

### November 18 security fixes
Version boundary: Changed in 1.30.7 and 1.31.9

Both releases fix vulnerabilities in the resolver (CVE-2026-123634), HTTP/2 flow control (CVE-2026-123007), HTTP/2 (CVE-2026-123633), HTTP/3 (CVE-2026-121810), and the mail proxy module (CVE-2026-113425). They also fix vulnerabilities involving TLS 1.3 request-body reads (CVE-2026-118899), `alias` with `try_files` (CVE-2026-125283), SNI in stream client certificate validation (CVE-2026-120967), and stream `ssl_preread` (CVE-2026-123640).

Source: <https://github.com/nginx/nginx/releases/tag/release-1.30.7>, <https://github.com/nginx/nginx/releases/tag/release-1.31.9>

### PROXY protocol v2 security fix
Version boundary: Changed in 1.31.9

Mainline 1.31.9 fixes a null pointer dereference when using PROXY protocol version 2 (CVE-2026-120993).

Source: <https://github.com/nginx/nginx/releases/tag/release-1.31.9>

### October security fixes
Version boundary: Changed in 1.30.6 and 1.31.7

Stable 1.30.6 and mainline 1.31.7 fix vulnerabilities affecting `alias` with `rewrite` (CVE-2026-15176), string expressions with variables (CVE-2026-93479), HTTP/3 (CVE-2026-95101), TLS session ticket key rotation (CVE-2026-97629), and SSI with AIO (CVE-2026-97205).

Source: <https://github.com/nginx/nginx/releases/tag/release-1.30.6>, <https://github.com/nginx/nginx/releases/tag/release-1.31.7>

### HTTP/3 buffer overflow fix
Version boundary: Changed in 1.30.5 and 1.31.6

Both releases fix CVE-2026-90439, a buffer overflow vulnerability when using `ngx_http_v3_module`.

Source: <https://github.com/nginx/nginx/releases/tag/release-1.30.5>, <https://github.com/nginx/nginx/releases/tag/release-1.31.6>

### Large client header buffers with HTTP/2 or gRPC backends
Version boundary: Changed in 1.30.3

1.30.3 fixes CVE-2026-42055, which could corrupt worker process memory or crash the worker when proxying to an HTTP/2 or gRPC backend with `ignore_invalid_headers off` and large values for `large_client_header_buffers`.

Source: <https://nginx.org/en/CHANGES-1.30>

### UTF-8 conversion with `charset_map` (CVE-2026-48142)
Version boundary: Changed in 1.30.3

1.30.3 fixes a response-handling issue when decoding from UTF-8 with `charset_map` that could cause limited disclosure of worker process memory or crash the worker.

Source: <https://nginx.org/en/CHANGES-1.30>

### Overlapping captures in HTTP rewrite rules
Version boundary: Changed in 1.30.2

1.30.2 fixes CVE-2026-9256 in `ngx_http_rewrite_module`, where a configuration with overlapping captures could lead to arbitrary code execution in a worker process.

Source: <https://nginx.org/en/CHANGES-1.30>

### `proxy_set_body` with HTTP/2 backends
Version boundary: Changed in 1.30.1

1.30.1 fixes CVE-2026-42926, which could allow data injection into a request proxied to an HTTP/2 backend when `proxy_set_body` was used.

Source: <https://nginx.org/en/CHANGES-1.30>

### HTTP rewrite module security fix
Version boundary: Changed in 1.30.1

1.30.1 fixes CVE-2026-42945 in `ngx_http_rewrite_module`, where request processing could lead to arbitrary code execution in a worker process.

Source: <https://nginx.org/en/CHANGES-1.30>

### SCGI and uWSGI response handling security fix
Version boundary: Changed in 1.30.1

1.30.1 fixes CVE-2026-42946, where processing a response in `ngx_http_scgi_module` or `ngx_http_uwsgi_module` could disclose worker process memory or crash the worker.

Source: <https://nginx.org/en/CHANGES-1.30>

### UTF-8 conversion with `charset_map` (CVE-2026-42934)
Version boundary: Changed in 1.30.1

1.30.1 fixes a response-handling issue when decoding from UTF-8 with `charset_map` that could cause limited disclosure of worker process memory or crash the worker.

Source: <https://nginx.org/en/CHANGES-1.30>

### Client address validation during HTTP/3 migration
Version boundary: Changed in 1.30.1

1.30.1 fixes CVE-2026-40460, where new QUIC streams could receive the client's new address before it was validated during connection migration, allowing address spoofing.

Source: <https://nginx.org/en/CHANGES-1.30>

### DNS response handling with `ssl_ocsp`
Version boundary: Changed in 1.30.1

1.30.1 fixes CVE-2026-40701, where processing a DNS server response with `ssl_ocsp` in use could corrupt worker process memory or crash the worker.

Source: <https://nginx.org/en/CHANGES-1.30>

### WebDAV `COPY` and `MOVE` in `alias` locations
Version boundary: Changed in 1.28.3

1.28.3 fixes CVE-2026-27654, which could allow modification of the source or destination path outside the document root when handling `COPY` or `MOVE` in an `alias` location.

Source: nginx-1.28.3-changelog-stable-1.28.md

### MP4 module security fixes
Version boundary: Changed in 1.28.3

1.28.3 fixes CVE-2026-27784 on 32-bit platforms and CVE-2026-32647, both in `ngx_http_mp4_module`. Either issue could crash a worker or have other effects.

Source: nginx-1.28.3-changelog-stable-1.28.md

### Mail authentication retries with CRAM-MD5 or APOP
Version boundary: Changed in 1.28.3

1.28.3 fixes CVE-2026-27651, a possible worker crash when using CRAM-MD5 or APOP with authentication retry enabled.

Source: nginx-1.28.3-changelog-stable-1.28.md

### SMTP and mail authentication data from DNS
Version boundary: Changed in 1.28.3

1.28.3 fixes CVE-2026-28753, where DNS PTR records could lead to data injection in `auth_http` requests and in `XCLIENT` commands sent to the SMTP backend.

Source: nginx-1.28.3-changelog-stable-1.28.md

### Stream TLS enforcement of client certificate OCSP results
Version boundary: Changed in 1.28.3

1.28.3 fixes CVE-2026-28755 in the stream module, where a TLS handshake could succeed despite OCSP rejecting the client certificate.

Source: nginx-1.28.3-changelog-stable-1.28.md

### TLS backend response integrity
Version boundary: Changed in 1.28.2

1.28.2 fixes CVE-2026-1642, which could allow plaintext injection into a response from an SSL backend.

Source: nginx-1.28.2-changelog-stable-1.28.md

### SMTP authentication with the `none` method
Version boundary: Changed in 1.28.1

1.28.1 fixes CVE-2025-53859 in `ngx_mail_smtp_module`, where the `none` authentication method could disclose worker process memory to the authentication server.

Source: nginx-1.28.1-changelog-stable-1.28.md

## Security advisory versions and affected ranges

### Regular expressions in `map`
Version boundary: Changed in 1.30.4 and 1.31.3

CVE-2026-42533 is a buffer overflow when using `map` with regular expressions. The advisory lists 0.9.6 through 1.31.2 as affected and gives a stable fix starting at 1.30.4.

Source: <https://nginx.org/en/security_advisories.html>

### HTTP slice module memory disclosure
Version boundary: Changed in 1.30.4 and 1.31.3

CVE-2026-60005 affects `ngx_http_slice_module`. The advisory lists 1.15.8 through 1.31.2 as affected and gives a stable fix starting at 1.30.4.

Source: <https://nginx.org/en/security_advisories.html>

### HTTP SSI module use-after-free
Version boundary: Changed in 1.30.4 and 1.31.3

CVE-2026-56434 affects `ngx_http_ssi_module`. The advisory lists 0.8.11 through 1.31.2 as affected and gives a stable fix starting at 1.30.4.

Source: <https://nginx.org/en/security_advisories.html>

### HTTP/3 use-after-free
Version boundary: Changed in 1.31.2

CVE-2026-42530 affects HTTP/3 in 1.31.0 and 1.31.1. The fix is available from 1.31.2 onward.

Source: <https://nginx.org/en/security_advisories.html>

### Additional mainline fixes in 1.31.2
Version boundary: Changed in 1.31.2

The mainline fixes for CVE-2026-42055 and CVE-2026-48142 are available from this release onward.

Source: <https://nginx.org/en/security_advisories.html>

### Mainline fix in 1.31.1
Version boundary: Changed in 1.31.1

The mainline fix for CVE-2026-9256 is available from this release onward.

Source: <https://nginx.org/en/security_advisories.html>

### Mainline fixes in 1.31.0
Version boundary: Changed in 1.31.0

The mainline fixes for CVE-2026-42926, CVE-2026-42945, CVE-2026-42946, CVE-2026-42934, CVE-2026-40460, and CVE-2026-40701 are available from this release onward.

Source: <https://nginx.org/en/security_advisories.html>

### Mainline fixes in 1.29.7
Version boundary: Changed in 1.29.7

The mainline fixes for CVE-2026-27654, CVE-2026-27784, CVE-2026-32647, CVE-2026-27651, CVE-2026-28753, and CVE-2026-28755 are available from this release onward.

Source: <https://nginx.org/en/security_advisories.html>

### Mainline fix in 1.29.5
Version boundary: Changed in 1.29.5

The mainline fix for CVE-2026-1642 is available from this release onward.

Source: <https://nginx.org/en/security_advisories.html>

### Mainline fix in 1.29.1
Version boundary: Changed in 1.29.1

The mainline fix for CVE-2025-53859 is available from this release onward.

Source: <https://nginx.org/en/security_advisories.html>

### MP4 module buffer overread
Version boundary: Changed in 1.26.2 and 1.27.1

CVE-2024-7347 affects `ngx_http_mp4_module`. The advisory lists 1.5.13 through 1.27.0 as affected, with a stable fix from 1.26.2, and also provides a signed patch.

Source: <https://nginx.org/en/security_advisories.html>

### HTTP/3 fixes for 1.26.0
Version boundary: Changed in 1.26.1 and 1.27.0

CVE-2024-32760, CVE-2024-31079, CVE-2024-35200, and CVE-2024-34161 affect HTTP/3 in 1.25.0 through 1.25.5 and in 1.26.0. The stable fix starts at 1.26.1 and the mainline fix at 1.27.0.

Source: <https://nginx.org/en/security_advisories.html>

## Build flags, platform support, and binary compatibility

### Sticky upstream module build flag
Version boundary: Changed in 1.31.0

Use `--without-http_upstream_sticky_module` to disable the sticky upstream module at build time. The previous flag, `--without-http_upstream_sticky`, is deprecated.

Source: <https://nginx.org/en/CHANGES>

### Windows IOCP event module
Version boundary: Removed in 1.31.8

The Windows build no longer includes the `iocp` event module.

Source: <https://github.com/nginx/nginx/releases/tag/release-1.31.8>

### Binary compatibility for third-party modules
Version boundary: Changed in 1.31.4

NGINX restores binary compatibility for third-party modules that use script codes, fixing a regression introduced in 1.31.3.

Source: <https://nginx.org/en/CHANGES>

### Stable branch compatibility with third-party modules
Version boundary: Changed in 1.30.6

The stable branch restores binary compatibility for third-party modules that use script codes, fixing a regression introduced in 1.30.4.

Source: <https://nginx.org/en/CHANGES-1.30>

### GCC builds with HTTP/2 or HTTP/3
Version boundary: Changed in 1.28.0

The release fixes GCC 15 builds with `ngx_http_v2_module` or `ngx_http_v3_module`. It also fixes a build failure that could occur with `ngx_http_v3_module` on GCC 14 or newer when using `-O3 -flto`.

Source: nginx-1.28.0-changelog-stable-1.28.md

### GCC 15.1 builds
Version boundary: Changed in freenginx 1.29.0

This release includes a compatibility workaround for GCC 15.1.

Source: nginx-freenginx-1.29.0-freenginx-changelog.md

### Windows SDK for native release binaries
Version boundary: Changed in 1.28.1

The native nginx/Windows release binaries are now built using Windows SDK 10.

Source: nginx-1.28.1-changelog-stable-1.28.md

### NetBSD 10.0 builds
Version boundary: Changed in 1.28.1

1.28.1 fixes a build failure on NetBSD 10.0.

Source: nginx-1.28.1-changelog-stable-1.28.md
