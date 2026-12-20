# Server operations

## Listeners and forwarded IPs

### HTTP/3 on Unix sockets
Version boundary: Changed in 2.9.1

Caddy disables HTTP/3 on Unix-domain listeners.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.9.1>

### HTTP/3 on low-MTU links
Version boundary: Changed in 2.11.6

HTTP/3 can now run over Tailscale and other low-MTU links because Caddy uses a smaller initial QUIC packet.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.6>

### Named socket activation
Version boundary: Added in 2.11.1

Caddy listeners can bind to socket-activated descriptors by name.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.1>

### Binding privileged ports on Linux
Version boundary: Changed in 2.11.8

When `CAP_NET_BIND_SERVICE` is permitted but inactive, Caddy raises it just for the bind. Packagers can use `setcap cap_net_bind_service=+p ./caddy`. Caddy honors the kernel's `ip_unprivileged_port_start` threshold.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.8>

### Redirecting plaintext on a TLS port
Version boundary: unversioned, documented as of 2026-12-20

Use the `http_redirect` listener wrapper to redirect plaintext HTTP requests that arrive on a TLS port. It must precede the `tls` wrapper.

```caddyfile
{
    servers {
        listener_wrappers {
            http_redirect
            tls
        }
    }
}
```

Source: <https://caddyserver.com/docs/caddyfile/options#http-redirect>

### Built-in PROXY protocol listener wrapper
Version boundary: Added in 2.7.0

Place `proxy_protocol` before the `tls` wrapper. PROXY metadata can replace the immediate peer address before matchers or `trusted_proxies` evaluate the connection.

```caddyfile
{
    servers {
        listener_wrappers {
            proxy_protocol {
                allow 192.0.2.0/24
                fallback_policy reject
            }
            tls
        }
    }
}
```

Source: <https://caddyserver.com/docs/caddyfile/options#proxy-protocol>

### Right-to-left forwarded IP parsing
Version boundary: Added in 2.8

With `trusted_proxies` enabled, Caddy uses the first untrusted IP in the forwarded header, scanning left to right by default. Enable `trusted_proxies_strict` to scan from the right, as recommended for proxies that append addresses to `X-Forwarded-For`.

```caddyfile
{
    servers {
        trusted_proxies static 192.0.2.0/24
        trusted_proxies_strict
    }
}
```

Source: <https://caddyserver.com/docs/caddyfile/options#trusted-proxies-strict>

### Forwarded headers from Unix socket peers
Version boundary: Added in 2.11.1

Enable `trusted_proxies_unix` to trust `X-Forwarded-*` headers on connections accepted through Unix sockets.

```caddyfile
{
    servers {
        trusted_proxies_unix
    }
}
```

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.1>

## Timeouts and TCP keepalive

### Default request header timeout
Version boundary: Changed in 2.9.0

The HTTP server now gives clients one minute by default to finish sending request headers.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.9.0>

### Idle request-body reads and response writes
Version boundary: Changed in 2.11.6

Request-body reads and response writes now have one-minute idle deadlines by default. Each successful read or write resets its deadline, and Caddy aborts the connection when an operation stalls past it. You can also set minimum transfer rates. Configure `read_body_idle` and `write_idle` in the server's `timeouts` block or with the per-route `timeouts` directive.

```caddyfile
{
    servers {
        timeouts {
            read_body_idle 2m
            write_idle 30s
        }
    }
}
```

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.6>

### Idle deadlines on streaming requests
Version boundary: Changed in 2.11.7

The request-body idle deadline ends when the handler that set it returns, fixing HTTP/2 proxy panics and HTTP/1.1 streams cut off after the body was read. On HTTP/2, `write_idle` counts time spent on a stalled write, so quiet periods between writes can exceed the deadline.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.7>

### Idle timeout precedence
Version boundary: Changed in 2.11.8

A per-route `timeouts` directive overrides server-wide `read_body_idle` and `write_idle`, and the innermost directive wins when nested. Handler-set deadlines cap the idle deadlines, negative idle values disable them, and on HTTP/2 the request-body idle timer runs only while a read is in flight.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.8>

### TCP keepalive probes
Version boundary: Changed in 2.10.1

Caddy applies the configured keepalive interval to accepted HTTP connections and uses the configured probe interval for upstream proxy connections. A negative HTTP server keepalive interval disables TCP keepalive.

Source: <https://github.com/caddyserver/caddy/releases>

### HTTP server TCP keepalive settings
Version boundary: Added in 2.11.1

Use `keepalive_idle` to set the idle time before TCP keepalive probing starts and `keepalive_count` to set the maximum number of unanswered probes.

```caddyfile
{
    servers {
        keepalive_idle 1m
        keepalive_count 5
    }
}
```

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.1>

## Request header names, size, and Host validation

### Request header size
Version boundary: Changed in 2.11.6

The default request header limit is now 16 KiB, down from Go's 1 MB default. Requests above the limit receive HTTP 431. Use the `max_header_size` server option to raise it.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.6>

### Exceptions for dotted and underscored request headers
Version boundary: Changed in 2.11.6

Caddy now drops request headers with dots in their names by default. Use `expected_dot_headers` and `expected_underscore_headers` to keep specific field names.

```caddyfile
{
    servers {
        expected_dot_headers X.App-Trace
        expected_underscore_headers X_Legacy_ID
    }
}
```

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.6>

### Server-wide allowance for underscored request headers
Version boundary: Changed in 2.11.6

The `allow_underscore_in_headers` server option is available again. Enable it to allow underscores in request header names across the server.

```caddyfile
{
    servers {
        allow_underscore_in_headers
    }
}
```

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.6>

### Empty Host check
Version boundary: Changed in 2.11.2

Caddy applies its empty `Host` check only to HTTP/1.1 requests.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.2>

### Request host validation
Version boundary: Changed in 2.11.8

Requests with invalid or dots-only hostnames receive HTTP 400 before routing on every HTTP protocol.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.8>

## Admin API and configuration reloads

### Admin API over Unix sockets
Version boundary: Changed in 2.10.0

The admin API skips the HTTP `Host` check on Unix-domain sockets.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.10.0>

### Cross-origin admin API requests
Version boundary: Changed in 2.11.1

The admin API now blocks cross-origin requests sent in `no-cors` mode.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.1>

### Remote admin permission entries
Version boundary: Changed in 2.11.8

Remote admin `access_control` allows a request if any matching permission entry permits it.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.8>

### Configuration reload with SIGUSR1
Version boundary: Added in 2.11.1

`SIGUSR1` can reload configuration only if Caddy initially loaded it from a file specified on the command line and the configuration has never changed through the admin API.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.1>

### Unique configuration object IDs
Version boundary: Changed in 2.11.2

Caddy checks that `@id` values are unique within the configuration.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.2>

### Admin API load errors
Version boundary: Changed in 2.11.6

`POST /load` returns HTTP 400 for invalid configuration and includes any warnings in one valid JSON body.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.6>

### Unix socket cleanup after reloads
Version boundary: Changed in 2.11.7

When a reload moves a listener or the admin endpoint off a Unix socket, Caddy immediately closes the old socket and removes its file.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.7>

## Startup, shutdown, and storage

### Automatic Go memory limit
Version boundary: Changed in 2.10.0

Caddy sets `GOMEMLIMIT` automatically on `caddy run`.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.10.0>

### Starting on IPv6-only hosts
Version boundary: Changed in 2.11.4

`caddy start` can launch the server on a host with only IPv6 connectivity.

Source: <https://github.com/caddyserver/caddy/releases>

### Graceful exit after reloads
Version boundary: Changed in 2.11.6

Graceful shutdown now waits for servers still draining from earlier configurations. Long-lived responses that started before a reload can finish during shutdown.

Source: <https://github.com/caddyserver/caddy/releases/tag/v2.11.6>

### Health checks during shutdown delay
Version boundary: unversioned, documented as of 2026-12-20

A server scheduled to stop continues serving during `shutdown_delay`, including when a config change removes it. During that delay, `{http.shutting_down}` is true and `{http.time_until_shutdown}` counts down to the grace period, when the server stops accepting new connections.

```caddyfile
{
    shutdown_delay 30s
}

example.com {
    @draining {
        path /health-check
        vars {http.shutting_down} true
    }
    respond @draining "Draining in {http.time_until_shutdown}" 503
    respond "OK"
}
```

Source: <https://caddyserver.com/docs/caddyfile/options#shutdown-delay>

### Storage cleanup scheduling
Version boundary: unversioned, documented as of 2026-12-20

Caddy cleans storage at process startup and schedules subsequent scans using `storage_clean_interval` (default `24h`), measured from the preceding scan's start. It skips the next scheduled scan if the preceding scan took at least half the interval.

Source: <https://caddyserver.com/docs/caddyfile/options#storage-clean-interval>
