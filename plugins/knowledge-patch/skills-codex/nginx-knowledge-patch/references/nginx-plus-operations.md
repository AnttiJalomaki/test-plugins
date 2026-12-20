# NGINX Plus operations and modules

This reference covers NGINX Plus and explicitly commercial-edition features.

## Upgrade migrations and support

### Release support windows

Routine fixes and feature development end when the next Plus release ships, and critical fixes and security patches go to the two most recent releases. Technical support lasts 24 months from the initial release date of the series, including when patch releases are installed.

### JWT subscription licenses

Starting in R33, each Plus instance requires a JWT license from the subscription portal, located in `/etc/nginx/` on Linux or `/usr/local/etc/nginx/` on FreeBSD by default. Set `mgmt { license_token /run/secrets/nginx-plus.jwt; }` for a custom path, and use automatic license renewal starting in R35.

### Usage reporting after installation or upgrade

R33 requires an initial usage report after starting a newly installed or upgraded instance and sends subsequent reports hourly over TLS, with traffic processing blocked if the initial report fails and the 180-day grace period (`mgmt { enforce_initial_report off; }`) is disabled. Restricted networks can relay reports through NGINX Instance Manager, and R34 adds a reporting `proxy` directive in `mgmt`.

### Tracing module migration

The `nginx-plus-module-otel` dynamic package is available from R29. Use it when upgrading a tracing deployment to R34 or later, where the OpenTracing dynamic module is unavailable.

### MQTT stream modules and buffer migration

R29 adds MQTT Preread and MQTT Filter for stream listeners. In R30, use `mqtt_buffers` to specify per-connection buffers in place of `mqtt_rewrite_buffer_size`. [MQTT Filter module](https://nginx.org/en/docs/stream/ngx_stream_mqtt_filter_module.html#mqtt_buffers)

### Package repository migration

Before upgrading an older installation to R24, point its package manager at the repository for its distribution and subscription. [Installation instructions](https://docs.nginx.com/nginx/admin-guide/installing-nginx/installing-nginx-plus/)

### Upgrade from the legacy upstream and status APIs

R13 introduces `ngx_http_api_module` as the replacement for `upstream_conf` and Extended Status. R15 is the last release to include the legacy modules, so migrate their monitoring and management clients before upgrading to R16.

### Upgrade from the extras package

R10 is the last release with `nginx-plus-extras`. For R11 and later, migrate to `nginx-plus` and install the required dynamic modules individually.

## Authentication, authorization, and certificates

### Native OpenID Connect authentication

R34 adds the native `ngx_http_oidc_module`, and R35 adds relying-party-initiated logout (`logout_uri`) and access to UserInfo (`userinfo`). R36 adds PKCE (`pkce`), front-channel logout (`frontchannel_logout_uri`), and POST client authentication at the token endpoint. [OIDC module](https://nginx.org/en/docs/http/ngx_http_oidc_module.html)

### Access decisions from variables

R35 adds the `auth_require` module for access checks based on variables available when the check runs. This lets a deployment apply policy to OIDC-authenticated requests using values from a key-value zone or njs. [auth_require module](https://nginx.org/en/docs/http/ngx_http_auth_require_module.html)

### Native ACME certificate automation

R35 adds native ACME as a dynamic HTTP module for managing certificates. R36 adds configurable challenges (`challenge`) and external account binding keys (`external_account_key`). [ACME module](https://nginx.org/en/docs/http/ngx_http_acme_module.html)

### Nested JWT validation

R25 adds `auth_jwt_type nested;` for tokens that are signed and then encrypted, and allows multiple `auth_jwt_key_file` and `auth_jwt_key_request` directives in a single context. For nested tokens `$jwt_payload` exposes the inner JWS, while for JWE it exposes JSON claims.

### Custom status for failed JWT claim checks

R27 adds `error=` to `auth_jwt_require`. With JWT authentication enabled, `auth_jwt_require $jwt_claim_sub error=403;` returns 403 when that additional claim condition fails.

## Upstream policy, requests, and persistent state

### Upstream access conditions, retries, and failure counts

R36 adds `proxy_allow_upstream` for deciding whether a selected peer can be contacted and `denied` in `proxy_next_upstream` for retrying after a refusal. For example, with a policy variable defined in the configuration, set `proxy_allow_upstream $backend_allowed;` and `proxy_next_upstream error timeout denied;`, with equivalent directives available for FastCGI, gRPC, memcached, tunnel, SCGI, and uwsgi.

`proxy_allow_upstream` requires every argument to evaluate to a nonempty string other than `0`. A refusal counts toward the peer’s `max_fails` even when `proxy_next_upstream` omits `denied`.

### Dynamic upstream binds and requests

R36 adds `proxy_bind_dynamic on;` to evaluate the bind operation on each connection attempt and `proxy_request_dynamic on;` to build a separate request for each selected peer. The same suffixes are available with the `fastcgi_`, `grpc_`, `memcached_`, `tunnel_`, `scgi_`, and `uwsgi_` prefixes.

### Upstream request queues

In a commercial `upstream`, place `queue` after any load-balancing directive to hold requests while no peer can be selected. A full queue or an expired wait returns 502, and the default timeout is 60 seconds.

```nginx
queue 100 timeout=5s;
```

### Persisting API-managed upstream membership

In the commercial edition, use `state` in a shared-memory upstream to load and persist its API-managed server list and parameters, and omit static `server` entries. Updates made during a reload or binary upgrade can be lost.

```nginx
upstream app {
    zone app 64k;
    state /var/lib/nginx/state/servers.conf;
}
```

### Last selected upstream endpoint

The commercial edition exposes `$upstream_last_addr` for the last selected peer's IP address or UNIX socket path and `$upstream_last_server_name` for its name. Use the latter to send the selected peer's name in upstream TLS SNI.

```nginx
proxy_ssl_server_name on;
proxy_ssl_name $upstream_last_server_name;
```

### Variable-driven SameSite for affinity cookies

R28 lets `sticky cookie` take a variable for its `SameSite` attribute. For example, `sticky cookie srv_id samesite=$affinity_samesite;` uses the policy value configured in `$affinity_samesite`.

### Response framing checks on upstreams

Starting in R28, most recognized duplicate upstream response headers are ignored with a warning. A response is rejected if its `Content-Length` or `Transfer-Encoding` is invalid or duplicated, or if it contains both fields.

## Health checks and session lifecycle

### Keeping HTTP health-check connections open

In R27, `health_check keepalive_time=60s;` allows HTTP probes to reuse a connection and caps the reuse window at 60 seconds.

### Mandatory health checks across reloads

`health_check mandatory;` holds new peers out of rotation until they pass a check. Use `health_check mandatory persistent;` to retain eligibility for healthy peers across reloads, starting in R24 for HTTP and R25 for stream.

### Closing active sessions to removed stream peers

In R18, `proxy_session_drop on;` closes sessions to a TCP or UDP upstream peer removed after a health-check failure, an API change, or DNS re-resolution.

## Variables, signatures, and cache administration

### Numeric maps in HTTP and stream

R36 adds `num_map` to both `http` and `stream` for assigning variables by numeric value or range. For example, `num_map $remote_port $port_class { 443 tls; default other; }` selects a value by the numeric client port.

### Key-value lookup modes and entry expiry

R19 adds CIDR and address matching with `keyval_zone zone=networks:1m type=ip;` and API overrides of the zone timeout for individual entries, on creation or update. R20 adds string-prefix matching with `keyval_zone zone=paths:1m type=prefix;`.

### Custom server signatures

In the commercial edition, `server_tokens "edge-$hostname";` sets the signature on generated error pages and the `Server` response header. `server_tokens "";` suppresses the header.

### Disk cleanup after wildcard cache purges

In the commercial edition, a `proxy_cache_purge` request whose cache key ends in `*` invalidates all matching entries. Their files remain on disk until inactivity eviction, a subsequent access, or background removal with `purger=on`.

```nginx
proxy_cache_path /var/cache/nginx keys_zone=app:10m purger=on;
```

## Packaging, JavaScript, and observability

### Official containers with bundled modules

Official Plus container images first appear in R32. R36 adds images with bundled modules, including ACME, OpenTelemetry, and the Prometheus exporter.

### QuickJS in the CLI and modules

R32 adds QuickJS engine support to the njs CLI. The njs 0.8.7 shipped with R33 adds QuickJS runtime support to the modules. [njs engine documentation](https://nginx.org/en/docs/njs/engine.html)

### TLS session key logging

R33 adds `ssl_key_log logs/tls-keys.log;` for client-side TLS sessions in HTTP and stream. For backend TLS, use `proxy_ssl_key_log`, `grpc_ssl_key_log`, or `uwsgi_ssl_key_log` to write the same `SSLKEYLOGFILE` format.

### Plus API metrics versions

R25 adds per-status-code HTTP counters to API v7, and R27 introduces API v8 with TLS statistics for HTTP and stream upstreams and server zones. R28 expands those TLS statistics and the SSL endpoint, and R30 adds API v9 with per-worker connection and request counters supported by Prometheus-njs.
