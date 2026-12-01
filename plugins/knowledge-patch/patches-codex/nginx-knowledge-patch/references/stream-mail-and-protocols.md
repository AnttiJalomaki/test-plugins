# Stream, mail, and protocol modules

## Stream listeners, routing, and upstream protocols

### PROXY protocol v2 for stream and mail upstreams

**NGINX 1.31.4:** The `proxy_protocol` directive in the stream and mail modules now supports PROXY protocol v2 when connecting to an upstream.

### PROXY protocol TLV selectors

On a `listen ... proxy_protocol` listener, `$proxy_protocol_tlv_alpn` and `$proxy_protocol_tlv_0x01` both read the ALPN field, and `$proxy_protocol_tlv_ssl_version` and `$proxy_protocol_tlv_ssl_0x21` both read the nested TLS version. `$proxy_protocol_tlv_ssl_verify` is `0` when the client presented a certificate and it was verified successfully.

### ALPN for stream TLS upstreams

**NGINX 1.31.0:** In a `stream` server, use `proxy_ssl_alpn` to advertise an application protocol to a TLS upstream.

```nginx
server {
    listen 8080;
    proxy_pass 127.0.0.1:8443;
    proxy_ssl on;
    proxy_ssl_alpn http/1.1;
}
```

### Rejecting unmatched SNI on a stream listener

Since 1.25.5, `ssl_reject_handshake on;` in a default stream TLS server rejects handshakes that fall through to that server. Place this block alongside the named TLS servers on the same address and port.

```nginx
server {
    listen 443 ssl default_server;
    ssl_reject_handshake on;
}
```

### Stream listener socket options

Starting in 1.25.5, `listen` in a `stream` server accepts `deferred`, `accept_filter`, and `setfib` on platforms that support those socket options. For example, use `listen 9000 deferred;` on Linux to defer acceptance until data arrives.

### Stream listener handoff

1.25.5 adds stream virtual servers and `ngx_stream_pass_module`. Use `pass 127.0.0.1:8080;` in a stream server to hand the connection to another configured listener.

### Optional stream content handler

Starting in 1.27.1, a stream server can omit its content handler, such as `proxy_pass`.

### Portless bracketed IPv6 addresses

Starting in 1.27.3, a bracketed IPv6 address without a port, such as `proxy_bind [2001:db8::1];`, works with the HTTP upstream bind directives and as a client address in the real-IP module.

## HTTP tunneling and proxy authentication

### HTTP tunneling and proxy authentication

**NGINX 1.31.0:** `ngx_http_tunnel_module` adds HTTP tunneling. The `auth_basic`, `satisfy`, and `auth_delay` directives now support authenticating clients to a proxy.

## Mail authentication and SMTP interoperability

### SMTP XCLIENT encoding

As of 1.28.1, the SMTP proxy uses xtext encoding in `XCLIENT` commands sent to the backend.

### SHA-256 fingerprints in mail authentication

**freenginx:** Starting in 1.27.4, the mail proxy passes the client certificate's SHA-256 fingerprint to the authentication server in the `Auth-SSL-Fingerprint-SHA256` header.

### TLS protocol and cipher in mail authentication

Starting in 1.21.2, the mail proxy sends `Auth-SSL-Protocol` and `Auth-SSL-Cipher` to its authentication server.

### SMTP authentication to the backend

Starting in 1.19.4, `proxy_smtp_auth on;` enables SMTP authentication to the backend from the mail proxy.

### IMAP LOGIN capabilities

1.27.3 adds support for SmarterMail's untagged `CAPABILITY` response during IMAP `LOGIN` when using the mail proxy.

### SMTP greeting after XCLIENT

Starting in 0.7.34, the mail proxy sends `HELO` or `EHLO` to the SMTP backend after sending `XCLIENT`.

### SMTP AUTH LOGIN with an initial username

Starting in 0.7.34, the mail proxy accepts a username as an initial response in the SMTP `AUTH LOGIN` command, for example `AUTH LOGIN dXNlcg==`.

### Waiting on mail authentication

Starting in 0.5.0, an IMAP or POP3 authentication service can respond with `Auth-Status: WAIT` to have the proxy retry the authentication lookup.

### Mail authentication request escaping

Starting in 0.6.8, the mail proxy escapes spaces and percent signs in values sent to its authentication server. Account for that encoding when reading credentials on the authentication endpoint.

### Legacy mail configuration names

0.5.15 renames the `imap` configuration block to `mail` and the POP3 `auth` directive to `pop3_auth`. For example, use `pop3_auth plain;` for the POP3 authentication setting.

## freenginx mail traffic controls

### Mail proxy rate limiting

**freenginx:** The mail proxy accepts `limit_rate` and `limit_rate_after` starting in 1.29.0.

```nginx
limit_rate 32k;
limit_rate_after 64k;
```

### Mail proxy lingering close

**freenginx:** Starting in 1.29.0, use `lingering_close`, `lingering_time`, and `lingering_timeout` to control how the mail proxy reads pending client data when closing a connection.

```nginx
lingering_close on;
lingering_time 30s;
lingering_timeout 5s;
```

### Mail proxy connection limits

**freenginx:** The mail proxy supports concurrent connection limits starting in 1.29.0.

## FastCGI, SCGI, and uWSGI requests and responses

### FastCGI and uWSGI parameter name lengths

Starting in 1.31.5, FastCGI and uWSGI requests support parameter names whose encoded length requires more than one byte.

### Chunked uploads to SCGI backends

1.29.6 fixes forwarding chunked client uploads to SCGI backends when `scgi_request_buffering` is used.

### Short FastCGI responses

Starting in 1.19.1, the FastCGI module attempts to send the available portion of a short response before closing the client connection.

### Retrying FastCGI responses matched on stderr

Starting in 0.6.22, a `fastcgi_catch_stderr` match produces a 502 and qualifies for upstream retry under `invalid_header`.

```nginx
fastcgi_catch_stderr "PHP Fatal error";
fastcgi_next_upstream error timeout invalid_header;
```

### Empty FastCGI parameters

Starting in 0.1.43, a FastCGI parameter with an empty value is sent to the backend. For example, `fastcgi_param SITE_LABEL "";` sends `SITE_LABEL` as an empty string.

### Legacy FastCGI parameter directives

0.1.29 retires the `fastcgi_root`, `fastcgi_set_var`, and `fastcgi_params` directives. Declare individual assignments with `fastcgi_param`, for example `fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;`.

## Memcached handlers and protocol behavior

### Memcached response length limit

Starting in 1.31.5, the maximum supported Memcached response length includes the protocol end marker.

### Memcached byte ranges

1.9.0 adds byte-range support for responses served by `ngx_http_memcached_module`.

### Conditional memcached handler

Starting in 0.6.23, `memcached_pass` can select a content handler inside an `if` in a location.

```nginx
location /cache/ {
    set $memcached_key $uri;
    if ($request_method = GET) {
        memcached_pass 127.0.0.1:11211;
    }
}
```

### Memcached key encoding

Starting in 0.5.9, the Memcached handler takes its key from `$memcached_key`. NGINX escapes spaces from 0.6.5 and percent signs from 0.6.8 when sending the key, so populate Memcached with keys that use the same encoding.

## Source attribution

Release-note batches: 1.28.0, 1.31.0, 1.31.4, 2026-09-nginx-nginx-release-notes. Individual fix versions are stated in the guidance above.
