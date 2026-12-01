# Server operations

Source-batch footnotes preserve attribution; versions in the guidance identify specific behavior changes.

## Setting timeouts and accepting requests

### Default request-header timeout[^source-1]

HTTP servers default to one minute for reading request headers. An explicit `read_header` value in the server's `timeouts` block sets a different deadline.

### Idle request-body and response-write timeouts[^source-2]

2.11.6 defaults `read_body_idle` and `write_idle` to one minute without progress and supports optional minimum transfer rates. Tune the settings in a server's `timeouts` block or with the per-route `timeouts` handler. Upgrade from 2.11.6 to 2.11.7 for fixes to HTTP/2 proxy crashes and HTTP/1.1 streams cut short after a request body, and to let HTTP/2 streams pause between writes without hitting `write_idle`.

```caddyfile
{
    servers {
        timeouts {
            read_body_idle 2m
            write_idle 2m
        }
    }
}
```

### Idle timeout precedence in 2.11.8[^source-3]

A route's `timeouts` overrides server-wide `read_body_idle` and `write_idle`. Within nested routes the innermost `timeouts` wins, and a negative idle timeout disables that timer. Handler-set deadlines cap the effective timeout, and the HTTP/2 read timer runs only while a body read is in progress.

### Request header size[^source-2]

2.11.6 limits request headers to 16 KiB by default and returns 431 for oversized headers. Raise the limit where needed with `max_header_size 32KB` inside the applicable `servers` block.

### Header names with underscores in 2.11.4[^source-4]

Caddy ignores HTTP header fields whose names contain underscores. Use hyphenated field names for headers that applications expect Caddy to process.

### Exceptions for request header names with dots or underscores[^source-2]

2.11.6 also drops incoming header fields with dots in their names. To keep specific legacy fields, list their names with `expected_dot_headers` or `expected_underscore_headers` under `servers`.

```caddyfile
{
    servers {
        expected_dot_headers X.Legacy.Region
        expected_underscore_headers X_Legacy_Tenant
    }
}
```

### Request host validation[^source-3]

Caddy rejects invalid or dots-only hostnames with HTTP 400 before routing, across HTTP versions.

### Empty Host handling[^source-5]

Caddy applies its empty `Host` check only to HTTP/1.1 requests.

## Binding listeners and selecting protocols

### Inherited sockets[^source-1]

Socket activation can use an inherited listener address such as `fd/3` for a stream socket passed as descriptor 3. In 2.9.1, HTTP/3 is disabled for Unix-domain listeners.

### Named socket activation[^source-6]

A listener can select an inherited socket by its descriptor name, such as the name set by `FileDescriptorName=` in a systemd socket unit.

### IPv6-only startup in 2.11.4[^source-4]

`caddy start` can launch the server on hosts with IPv6 only.

### Linux privileged port binding[^source-3]

If Linux grants Caddy `CAP_NET_BIND_SERVICE` in its permitted set, 2.11.8 raises it temporarily for a bind that needs it. Packagers can set `setcap cap_net_bind_service=+p /usr/bin/caddy`. The bind follows the kernel's `ip_unprivileged_port_start` setting.

### Scope of server options[^source-7]

Caddy applies `servers :80` during Caddyfile adaptation, so add an explicit `http://` site block to apply those options to the automatic HTTP redirect listener. A `servers` block without an address applies to adapted servers left unmatched by address-specific blocks.

### IP matching and early data[^source-1]

IP matchers reject 0-RTT requests with HTTP 425 Too Early. When proxying early data, Caddy sets `Early-Data: 1` for the upstream.

### Disabling early data[^source-6]

HTTP server configuration can now disable 0-RTT early data for a server.

### HTTP/3 on low-MTU links[^source-2]

HTTP/3 uses a smaller initial QUIC packet, enabling connections over low-MTU links such as Tailscale.

## Trusting proxies and configuring TCP keepalive

### Forwarded headers over Unix sockets[^source-6]

Set `trusted_proxies_unix` in a `servers` block to trust `X-Forwarded-*` headers from the proxies that connect over Unix-domain sockets.

### PROXY protocol peer filtering[^source-7]

The `proxy_protocol` wrapper can replace the peer address before IP matchers and `trusted_proxies` see it. Use the wrapper's `allow` and `fallback_policy` to control which peers may supply PROXY headers, and place the wrapper before `tls` on a TLS listener.

```caddyfile
listener_wrappers {
    proxy_protocol {
        allow 192.0.2.0/24
        fallback_policy reject
    }
    tls
}
```

### Forwarded client IP selection[^source-7]

With trusted proxies configured, `trusted_proxies_strict` in a `servers` block scans forwarded IPs right to left and picks the first untrusted address, which suits proxies that append to `X-Forwarded-For`. The default scans left to right, and `client_ip_headers X-Forwarded-For X-Real-IP` uses the first nonempty header in the configured order.

### TCP keepalive in 2.10.1[^source-8]

The HTTP server applies `keepalive_interval` to accepted TCP sockets. A negative interval disables server-side TCP keepalive. The reverse proxy's HTTP transport applies its configured probe interval to upstream connections.

### Downstream TCP keepalive probes[^source-6]

In a `servers` block, `keepalive_idle 30s` sets the idle time before the first TCP probe and `keepalive_count 5` sets how many unanswered probes are allowed.

## Reloading and shutting down

### Reloading configuration with SIGUSR1[^source-6]

Send `SIGUSR1` to reread the configuration file specified on the command line at startup. Changing the running configuration through the admin API disables signal-based reloads.

### Staged HTTP shutdown[^source-7]

The global `shutdown_delay 30s` keeps a retiring HTTP server serving before its `grace_period` begins, including when a reload removes a server. During the delay, a health route can match `@draining vars {http.shutting_down} true` and return 503 with `{http.time_until_shutdown}` for the time until the grace period.

### Graceful exit after reloads[^source-2]

Graceful shutdown waits for HTTP servers from previous configurations, allowing long-lived responses that began before a reload to drain at exit.

### Unix socket cleanup after reloads[^source-2]

In 2.11.7, moving an HTTP listener or the admin endpoint off a Unix socket on reload immediately closes the old listener and removes its socket file.

## Validating and authorizing admin requests

### Admin requests over Unix sockets[^source-8]

The admin endpoint skips HTTP Host validation on Unix-domain socket listeners.

### Admin Host and Origin checks[^source-7]

A non-wildcard TCP admin listener checks `Host` against its `origins` list, while a wildcard bind such as `admin :2019` skips the Host check. Set `enforce_origin` in the `admin` block to validate the HTTP `Origin` header against that list.

### Admin API request checks[^source-4]

Version 2.11.1 blocks cross-origin `no-cors` requests to the admin API. Version 2.11.3 requires canonical array indices in configuration API paths and matches remote admin access rules on path-segment boundaries.

### Admin API load errors[^source-2]

When a configuration is invalid, `POST /load` returns HTTP 400 and a single valid JSON body that includes any warnings. Reload clients can use the HTTP status to detect failure.

### Admin access-control matching[^source-2]

Remote admin access checks normalize request paths. Admin Host and Origin allow-lists compare hostnames case-insensitively.

### Remote admin permission entries[^source-3]

A remote admin request is allowed when any matching `access_control` permission entry permits it.

---

[^source-1]: Source batch: `2.9.0`.
[^source-2]: Source batch: `2026-10-caddyserver-caddy-release-notes`.
[^source-3]: Source batch: `2026-11-caddyserver-caddy-release-notes`.
[^source-4]: Source batch: `releases`.
[^source-5]: Source batch: `2.11.2`.
[^source-6]: Source batch: `2.11.1`.
[^source-7]: Source batch: `global-and-tls-options`.
[^source-8]: Source batch: `2.10.0`.
