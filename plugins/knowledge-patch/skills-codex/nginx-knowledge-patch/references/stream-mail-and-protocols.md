# Stream, mail, and protocol modules

## PROXY protocol and stream listeners

### PROXY protocol v2 in stream and mail
Version boundary: Added in 1.31.4

The `proxy_protocol` directive in the stream and mail modules now supports PROXY protocol version 2.

Source: <https://nginx.org/en/CHANGES>

### PROXY protocol TLV selectors
Version boundary: Added in 1.23.2

With `listen 8080 proxy_protocol;`, read TLVs by name or by a hexadecimal type prefixed with `0x`, as in `$proxy_protocol_tlv_alpn` or `$proxy_protocol_tlv_0x01`. Use the `ssl_` prefix for nested SSL TLVs, as in `$proxy_protocol_tlv_ssl_version` or `$proxy_protocol_tlv_ssl_0x21`, and the special `$proxy_protocol_tlv_ssl_verify` is `0` if a client certificate was presented and verified, and nonzero otherwise.

Source: <https://nginx.org/en/docs/http/ngx_http_core_module.html#variables>

### Optional stream content handler
Version boundary: Changed in 1.27.1

A `stream` server can omit its content handler, such as `proxy_pass`.

Source: <https://nginx.org/en/CHANGES>

### Stream listener socket parameters
Version boundary: Added in 1.25.5

The stream module’s `listen` directive accepts `deferred`, `accept_filter`, and `setfib`. For example, `listen 12345 deferred;` configures deferred accept on a stream listener.

Source: <https://nginx.org/en/CHANGES>

## Mail authentication and SMTP

### SMTP `XCLIENT` encoding
Version boundary: Changed in 1.28.1

NGINX now uses xtext encoding in the `XCLIENT` command it sends to the SMTP backend.

Source: nginx-1.28.1-changelog-stable-1.28.md

### Client hostname escaping in the SMTP proxy
Version boundary: Changed in freenginx 1.29.7

When the SMTP proxy uses `resolver`, it now escapes the client hostname in requests to the authentication server and in the `XCLIENT` command.

Source: nginx-freenginx-1.29.7-freenginx-changelog.md

### SmarterMail IMAP login compatibility
Version boundary: Added in 1.27.3

The mail proxy supports SmarterMail’s IMAP `LOGIN` mode with an untagged `CAPABILITY` response.

Source: <https://nginx.org/en/CHANGES>

### TLS details in mail authentication requests
Version boundary: Added in 1.21.2

The mail proxy passes the TLS protocol and cipher to its authentication server in `Auth-SSL-Protocol` and `Auth-SSL-Cipher`.

Source: <https://nginx.org/en/CHANGES>

### SHA-256 fingerprint in mail authentication requests
Version boundary: Added in freenginx 1.27.4

The mail proxy sends the client certificate's SHA-256 fingerprint to its authentication server in the `Auth-SSL-Fingerprint-SHA256` request header.

Source: nginx-freenginx-1.27.4-freenginx-changelog.md

### SMTP greeting after XCLIENT
Version boundary: Changed in 0.7.34

The mail proxy sends an `HELO` or `EHLO` command to the SMTP backend after sending `XCLIENT`.

Source: <https://nginx.org/en/CHANGES>

### Mail AUTH LOGIN with a username
Version boundary: Added in 0.7.34

The mail proxy accepts the `AUTH LOGIN` variant that includes the username as an initial response in the same command.

Source: <https://nginx.org/en/CHANGES>

### WAIT responses from mail authentication servers
Version boundary: Added in 0.5.0

An IMAP or POP3 authentication server can return `Auth-Status: WAIT` to defer its authentication decision.

Source: <https://nginx.org/en/CHANGES>

## Mail connection handling

### Mail proxy shutdown during Auth-Wait
Version boundary: Changed in 1.31.11

The mail proxy now honors `worker_shutdown_timeout` during Auth-Wait.

Source: <https://nginx.org/en/CHANGES>

### Mail proxy rate limiting
Version boundary: Added in freenginx 1.29.0

The mail proxy module now accepts `limit_rate` and `limit_rate_after`.

Source: nginx-freenginx-1.29.0-freenginx-changelog.md

### Lingering close for mail proxy connections
Version boundary: Added in freenginx 1.29.0

The mail proxy module now supports `lingering_close`, `lingering_time`, and `lingering_timeout`.

Source: nginx-freenginx-1.29.0-freenginx-changelog.md

### Mail proxy connection limiting
Version boundary: Added in freenginx 1.29.0

The mail proxy module now supports limiting connections.

Source: nginx-freenginx-1.29.0-freenginx-changelog.md

## HTTP validation and HTTP/2 priorities

### HTTP/2 and HTTP/3 request header validation
Version boundary: Changed in 1.31.0

NGINX rejects HTTP/2 and HTTP/3 requests containing `Connection`, `Proxy-Connection`, `Keep-Alive`, `Transfer-Encoding`, or `Upgrade`. If a request includes `TE`, its value must be `trailers`.

Source: <https://nginx.org/en/CHANGES>

### Host and port validation
Version boundary: Changed in 1.29.4

NGINX validates host and port according to RFC 3986 in the request line, the `Host` header field, and the `:authority` pseudo-header field.

Source: <https://nginx.org/en/CHANGES>

### Host syntax in HTTP requests
Version boundary: Changed in freenginx 1.29.1

The `Host` request header undergoes stricter syntax checks. In the request line, hostnames can contain underscores and IPv6 addresses can include zone identifiers.

Source: nginx-freenginx-1.29.1-freenginx-changelog.md

### Matching `Host` and `:authority` in HTTP/2
Version boundary: Changed in 1.28.1

1.28.1 corrects HTTP/2 request handling when `Host` and `:authority` have equal values. The regression began in 1.17.9.

Source: nginx-1.28.1-changelog-stable-1.28.md

### HTTP/3 `Host` headers with a port
Version boundary: Changed in 1.28.1

1.28.1 corrects how HTTP/3 handles `Host` headers that include a port.

Source: nginx-1.28.1-changelog-stable-1.28.md

### Extensible HTTP/2 priorities
Version boundary: Added in 1.31.7

HTTP/2 supports the extensible prioritization scheme defined in RFC 9218. Version 1.31.8 corrects parsing of large integers in `Priority` on 32-bit platforms.

Source: <https://github.com/nginx/nginx/releases/tag/release-1.31.7>, <https://github.com/nginx/nginx/releases/tag/release-1.31.8>

### Legacy HTTP/2 priority signals
Version boundary: Changed in 1.31.7

The HTTP/2 module now ignores RFC 7540 priority signals.

Source: <https://nginx.org/en/CHANGES>

### Unknown flags in HTTP/2 SETTINGS frames
Version boundary: Changed in 1.31.9

NGINX ignores unknown flags in HTTP/2 SETTINGS frames.

Source: <https://github.com/nginx/nginx/releases/tag/release-1.31.9>
