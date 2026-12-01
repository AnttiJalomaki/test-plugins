# Server operations

Release-note attributions: October release notes: `2026-10-caddyserver-caddy-release-notes`; November release notes: `2026-11-caddyserver-caddy-release-notes`.

## Request deadlines and limits

### Default request-header timeout (2.9.0)

HTTP servers default to one minute for reading request headers. An explicit `read_header` value in the server's `timeouts` block sets a different deadline.

### Idle request-body and response-write timeouts (October release notes)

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

### Idle timeout precedence in 2.11.8 (November release notes)

A route's `timeouts` overrides server-wide `read_body_idle` and `write_idle`. Within nested routes the innermost `timeouts` wins, and a negative idle timeout disables that timer. Handler-set deadlines cap the effective timeout, and the HTTP/2 read timer runs only while a body read is in progress.

### Request header size (October release notes)

2.11.6 limits request headers to 16 KiB by default and returns 431 for oversized headers. Raise the limit where needed with `max_header_size 32KB` inside the applicable `servers` block.

## Request headers and host validation

### Header names with underscores in 2.11.4

Caddy ignores HTTP header fields whose names contain underscores. Use hyphenated field names for headers that applications expect Caddy to process.

### Exceptions for request header names with dots or underscores (October release notes)

2.11.6 also drops incoming header fields with dots in their names. To keep specific legacy fields, list their names with `expected_dot_headers` or `expected_underscore_headers` under `servers`.

```caddyfile
{
    servers {
        expected_dot_headers X.Legacy.Region
        expected_underscore_headers X_Legacy_Tenant
    }
}
```

### Empty Host handling (2.11.2)

Caddy applies its empty `Host` check only to HTTP/1.1 requests.

### Request host validation (November release notes)

Caddy rejects invalid or dots-only hostnames with HTTP 400 before routing, across HTTP versions.

## Listener settings and inherited sockets

### Scope of server options

Caddy applies `servers :80` during Caddyfile adaptation, so add an explicit `http://` site block to apply those options to the automatic HTTP redirect listener. A `servers` block without an address applies to adapted servers left unmatched by address-specific blocks.

### Inherited sockets (2.9.0)

Socket activation can use an inherited listener address such as `fd/3` for a stream socket passed as descriptor 3. In 2.9.1, HTTP/3 is disabled for Unix-domain listeners.

### Named socket activation (2.11.1)

A listener can select an inherited socket by its descriptor name, such as the name set by `FileDescriptorName=` in a systemd socket unit.

### Unix socket cleanup after reloads (October release notes)

In 2.11.7, moving an HTTP listener or the admin endpoint off a Unix socket on reload immediately closes the old listener and removes its socket file.

### IPv6-only startup in 2.11.4

`caddy start` can launch the server on hosts with IPv6 only.

### Linux privileged port binding (November release notes)

If Linux grants Caddy `CAP_NET_BIND_SERVICE` in its permitted set, 2.11.8 raises it temporarily for a bind that needs it. Packagers can set `setcap cap_net_bind_service=+p /usr/bin/caddy`. The bind follows the kernel's `ip_unprivileged_port_start` setting.

## Client addresses and trusted proxies

### PROXY protocol peer filtering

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

### Forwarded client IP selection

With trusted proxies configured, `trusted_proxies_strict` in a `servers` block scans forwarded IPs right to left and picks the first untrusted address, which suits proxies that append to `X-Forwarded-For`. The default scans left to right, and `client_ip_headers X-Forwarded-For X-Real-IP` uses the first nonempty header in the configured order.

### Forwarded headers over Unix sockets (2.11.1)

Set `trusted_proxies_unix` in a `servers` block to trust `X-Forwarded-*` headers from the proxies that connect over Unix-domain sockets.

## TCP keepalive, early data, and QUIC

### TCP keepalive in 2.10.1

The HTTP server applies `keepalive_interval` to accepted TCP sockets. A negative interval disables server-side TCP keepalive. The reverse proxy's HTTP transport applies its configured probe interval to upstream connections.

### Downstream TCP keepalive probes (2.11.1)

In a `servers` block, `keepalive_idle 30s` sets the idle time before the first TCP probe and `keepalive_count 5` sets how many unanswered probes are allowed.

### IP matching and early data (2.9.0)

IP matchers reject 0-RTT requests with HTTP 425 Too Early. When proxying early data, Caddy sets `Early-Data: 1` for the upstream.

### Disabling early data (2.11.1)

HTTP server configuration can now disable 0-RTT early data for a server.

### HTTP/3 on low-MTU links (October release notes)

HTTP/3 uses a smaller initial QUIC packet, enabling connections over low-MTU links such as Tailscale.

## Reloads, shutdown, and runtime memory

### Reloading configuration with SIGUSR1 (2.11.1)

Send `SIGUSR1` to reread the configuration file specified on the command line at startup. Changing the running configuration through the admin API disables signal-based reloads.

### Staged HTTP shutdown

The global `shutdown_delay 30s` keeps a retiring HTTP server serving before its `grace_period` begins, including when a reload removes a server. During the delay, a health route can match `@draining vars {http.shutting_down} true` and return 503 with `{http.time_until_shutdown}` for the time until the grace period.

### Graceful exit after reloads (October release notes)

Graceful shutdown waits for HTTP servers from previous configurations, allowing long-lived responses that began before a reload to drain at exit.

### Runtime memory limit (2.10.0)

`caddy run` sets Go's `GOMEMLIMIT` automatically.

## Admin API validation and permissions

### Admin Host and Origin checks

A non-wildcard TCP admin listener checks `Host` against its `origins` list, while a wildcard bind such as `admin :2019` skips the Host check. Set `enforce_origin` in the `admin` block to validate the HTTP `Origin` header against that list.

### Admin requests over Unix sockets (2.10.0)

The admin endpoint skips HTTP Host validation on Unix-domain socket listeners.

### Admin API request checks

Version 2.11.1 blocks cross-origin `no-cors` requests to the admin API. Version 2.11.3 requires canonical array indices in configuration API paths and matches remote admin access rules on path-segment boundaries.

### Admin access-control matching (October release notes)

Remote admin access checks normalize request paths. Admin Host and Origin allow-lists compare hostnames case-insensitively.

### Remote admin permission entries (November release notes)

A remote admin request is allowed when any matching `access_control` permission entry permits it.

### Admin API load errors (October release notes)

When a configuration is invalid, `POST /load` returns HTTP 400 and a single valid JSON body that includes any warnings. Reload clients can use the HTTP status to detect failure.
