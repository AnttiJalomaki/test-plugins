# Security and upgrade boundaries

## TLS early data, HTTP/3, and protocol security upgrades

### TLS early data security upgrade

For deployments using `ssl_early_data`, upgrade to at least 1.30.8 on stable or 1.31.10 on mainline to fix the excessive CPU usage vulnerability CVE-2026-132779.

### HTTP/3 security upgrade

For deployments using `ngx_http_v3_module`, upgrade to 1.30.5 on stable or 1.31.6 on mainline for the fix for CVE-2026-90439.

### HTTP/3 in 1.31.x

Upgrade HTTP/3 deployments running 1.31.0 or 1.31.1 to at least 1.31.2 for the use-after-free fix in CVE-2026-42530.

### Early HTTP/3 security fixes

1.25.4 fixes CVE-2024-24989 and CVE-2024-24990. For the later group of HTTP/3 flaws (CVE-2024-32760, CVE-2024-31079, CVE-2024-35200, and CVE-2024-34161), move deployments on 1.25.x or 1.26.0 to at least 1.27.0 or 1.26.1.

### HTTP/3 client addresses after QUIC migration

As of 1.30.1, new QUIC streams receive the migrated client address only after validation. This prevents address spoofing during HTTP/3 connection migration (CVE-2026-40460).

### HTTP/2 resource exhaustion

The 2019 HTTP/2 resource-exhaustion fixes (CVE-2019-9511, CVE-2019-9513, and CVE-2019-9516) start at 1.17.3 and 1.16.1. The earlier fixes for CVE-2018-16843 and CVE-2018-16844 start at 1.15.6 and 1.14.1.

### SPDY upgrade floors

1.5.11 fixes CVE-2014-0088, which affects 1.5.10. For CVE-2014-0133, the first fixed releases are 1.5.12 and 1.4.7.

## Cross-module security upgrade requirements

### Resolver, protocol, request-body, mail, and stream security fixes

Stable 1.30.7 and mainline 1.31.9 fix vulnerabilities in the resolver (CVE-2026-123634), HTTP/2 (CVE-2026-123007 and CVE-2026-123633), HTTP/3 (CVE-2026-121810), request body reads over TLS 1.3 (CVE-2026-118899), the mail proxy (CVE-2026-113425), `alias` with `try_files` (CVE-2026-125283), stream client-certificate validation (CVE-2026-120967), and stream `ssl_preread` (CVE-2026-123640). Mainline 1.31.9 also fixes a PROXY protocol v2 vulnerability (CVE-2026-120993).

### Alias, string-expression, HTTP/3, ticket-rotation, and SSI security fixes

Upgrade to 1.30.6 on stable or 1.31.7 on mainline for fixes affecting `alias` with `rewrite` (CVE-2026-15176), string expressions with variables (CVE-2026-93479), HTTP/3 request bodies (CVE-2026-95101), TLS session ticket key rotation (CVE-2026-97629), and SSI with AIO (CVE-2026-97205).

## TLS trust, backend integrity, resolver, and mail fixes

### TLS backend response integrity

Use 1.28.2 or newer in the 1.28.x series for the fix that prevents plaintext injection into responses from TLS backends (CVE-2026-1642).

### Stream OCSP rejection enforcement

1.28.3 fixes a case where a stream TLS handshake could succeed after OCSP rejected the client certificate (CVE-2026-28755).

### OCSP resolver safety

1.30.1 fixes a use-after-free during DNS response processing with `ssl_ocsp` that could corrupt worker memory or crash a worker (CVE-2026-40701).

### TLS session reuse

The TLS session-reuse vulnerability CVE-2025-23419 affects releases starting at 1.11.4. The first fixed releases are 1.27.4 and 1.26.3 on their respective branches.

### Legacy resolver fixes

CVE-2016-0742, CVE-2016-0746, and CVE-2016-0747 are fixed in 1.9.10 and 1.8.1. The older resolver overflow CVE-2011-4315 is fixed in 1.1.8 and 1.0.10.

### SMTP `none` authentication

1.28.1 fixes a worker memory disclosure to the authentication server when `ngx_mail_smtp_module` uses the `none` authentication method (CVE-2025-53859).

### CRAM-MD5 and APOP authentication retries

1.28.3 fixes a worker crash when authentication retries are enabled and the mail proxy uses CRAM-MD5 or APOP (CVE-2026-27651).

### Reverse DNS in mail authentication

1.28.3 fixes injection from DNS PTR records into `auth_http` requests and backend SMTP `XCLIENT` commands (CVE-2026-28753).

### Legacy TLS and mail

The historical TLS session-reuse fix for CVE-2014-3616 starts at 1.7.5 and 1.6.2. The mail STARTTLS fix for CVE-2014-3556 starts at 1.7.4 and 1.6.1.

## Request rewriting, maps, WebDAV, and header forwarding

### Request integrity with HTTP/2 backends

1.30.1 fixes data injection into proxied requests when `proxy_set_body` is used with an HTTP/2 backend (CVE-2026-42926).

### Rewrite request processing

1.30.1 fixes a heap buffer overflow in `ngx_http_rewrite_module` that could allow arbitrary code execution during request processing (CVE-2026-42945).

### Overlapping rewrite captures

1.30.2 fixes a separate heap buffer overflow that could allow arbitrary code execution when a rewrite configuration uses overlapping captures (CVE-2026-9256).

### Large request headers sent to HTTP/2 or gRPC backends

1.30.3 fixes a heap buffer overflow when forwarding to an HTTP/2 or gRPC backend with `ignore_invalid_headers off` and large `large_client_header_buffers` settings (CVE-2026-42055).

### Regular expressions in maps and non-cacheable string expressions

For configurations using regular expressions in `map`, upgrade to 1.31.3 on mainline or 1.30.4 on stable to fix the buffer overflow in CVE-2026-42533.

The 1.30.4 fix for CVE-2026-42533 also covers an overflow in string expressions that use a non-cacheable variable.

### WebDAV path containment with `alias`

1.28.3 fixes a path containment flaw in WebDAV `COPY` and `MOVE` requests handled in an `alias` location, where a source or destination could escape the document root (CVE-2026-27654).

### Legacy client-request handling

CVE-2016-4450 is fixed in 1.11.1 and 1.10.1. The request-line parsing fix for CVE-2013-4547 starts at 1.5.7 and 1.4.4.

## Response processing, cache, SSI, and media fixes

### SCGI and uWSGI response handling

1.30.1 fixes a response-handling flaw in the SCGI and uWSGI modules that could disclose worker memory or crash a worker (CVE-2026-42946).

### Separate UTF-8 response decoding fixes

1.30.1 fixes a buffer overread when decoding upstream responses from UTF-8 via `charset_map`. The flaw could disclose a limited amount of worker memory or crash a worker (CVE-2026-42934).

1.30.3 fixes a separate buffer overread when decoding upstream responses from UTF-8 via `charset_map`, with the same risk of limited worker memory disclosure or a worker crash (CVE-2026-48142).

### HTTP slice filter and background cache updates

The memory disclosure in `ngx_http_slice_module` (CVE-2026-60005) is fixed in 1.31.3 and 1.30.4. The advisory dates the affected code to 1.15.8.

The 1.30.4 fix for CVE-2026-60005 also applies to deployments using background cache updates.

### Server-side includes

The use-after-free in `ngx_http_ssi_module` (CVE-2026-56434) is fixed in 1.31.3 and 1.30.4.

### MP4 processing

1.28.3 fixes two MP4 module flaws that could crash a worker during file processing. CVE-2026-27784 affects 32-bit platforms, and CVE-2026-32647 is a separate parsing flaw.

### Historical MP4 module upgrade floors

For CVE-2024-7347, use 1.27.1 or 1.26.2 as the first fixed releases on their respective branches. Earlier upgrade floors for `ngx_http_mp4_module` are 1.23.2 and 1.22.1 for CVE-2022-41741 and CVE-2022-41742, 1.15.6 and 1.14.1 for CVE-2018-16845, and 1.1.19 and 1.0.15 for CVE-2012-2089.

### Legacy backend-response handling

The first fixed releases for CVE-2013-2070 are 1.5.0, 1.4.1, and 1.2.9. The source patch differs between 1.3.9 through 1.4.0 and 1.1.4 through 1.2.8. The earlier disclosure CVE-2012-1180 is fixed in 1.1.17 and 1.0.14.

## Corresponding mainline security fixes

### Mainline equivalents of the 1.30.x security fixes

On 1.31.x, the first releases with the corresponding security fixes are:

- 1.31.2 for CVE-2026-42055 and CVE-2026-48142.
- 1.31.1 for CVE-2026-9256.
- 1.31.0 for CVE-2026-42926, CVE-2026-42945, CVE-2026-42946, CVE-2026-42934, CVE-2026-40460, and CVE-2026-40701.

### Mainline equivalents of the 1.28.x security fixes

On 1.29.x, use at least 1.29.7 for CVE-2026-27654, CVE-2026-27784, CVE-2026-32647, CVE-2026-27651, CVE-2026-28753, and CVE-2026-28755. The fixes for CVE-2026-1642 and CVE-2025-53859 landed in 1.29.5 and 1.29.1, respectively.

## Windows paths, logs, reporting, and patch verification

### Windows path handling

On Windows, the directory-alias fix (CVE-2011-4963) starts at 1.3.1 and 1.2.1, the invalid UTF-8 fix (CVE-2010-2266) at 0.8.41 and 0.7.67, the default-file-stream fix (CVE-2010-2263) at 0.8.40 and 0.7.66, and the 8.3 filename alias fix (CORE-2010-0121) at 0.8.33 and 0.7.65.

### Unsanitized error-log data

Treat error-log fields as untrusted when displaying or parsing logs. The advisory index lists all versions for unsanitized error-log data (CVE-2009-4487).

### Security reporting and patch verification

Use the project's published security reporting channels and verify source-patch signatures against its published PGP public keys. [Reporting policy](https://github.com/nginx/nginx/blob/master/SECURITY.md) · [PGP public keys](https://nginx.org/en/pgp_keys.html)

## Source attribution

Release-note batches: 1.28.0, 1.30.0, 2026-09-nginx-nginx-release-notes, 2026-10-nginx-nginx-release-notes, 2026-11-nginx-nginx-release-notes. Individual fix versions are stated in the guidance above.
