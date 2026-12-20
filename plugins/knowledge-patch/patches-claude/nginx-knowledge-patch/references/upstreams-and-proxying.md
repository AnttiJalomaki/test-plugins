# Upstreams and proxying

## Connection reuse and proxy defaults

### Upstream keepalive and HTTP proxy defaults
Version boundary: Changed in 1.29.7

Upstream keepalive is enabled by default, and the upstream `keepalive` directive accepts the `local` parameter. The HTTP proxy now defaults to `proxy_http_version 1.1` and no longer sends the `Connection` proxy header by default.

Source: <https://nginx.org/en/CHANGES>

### Upstream keepalive cache sharing
Version boundary: Changed in 1.29.7

The default `keepalive 32 local;` caches up to 32 idle connections per worker and keeps reuse within each location. An explicit `keepalive 32;` allows reuse across locations for matching upstream addresses, `keepalive 0;` disables caching, and a non-default balancer can now be declared after `keepalive`.

Source: <https://nginx.org/en/docs/http/ngx_http_upstream_module.html#keepalive>

### HTTP/2 backend connection reuse with proxy body directives
Version boundary: Changed in 1.30.1

1.30.1 fixes a case where HTTP/2 backend connections could fail to be cached when using `proxy_set_body` or `proxy_pass_request_body`.

Source: <https://nginx.org/en/CHANGES-1.30>

## Discovery, balancing, and affinity

### DNS SRV discovery for upstreams
Version boundary: Changed in 1.27.3

`service=` became available outside the commercial subscription and requires `resolve`, a hostname without a port, a shared upstream `zone`, and a `resolver` in the upstream or enclosing `http` block. The example queries `_http._tcp.backend.example.com` and uses records with the lowest priority number for primary peers and the rest for backups, while adding `backup` to the server line uses only the lowest-numbered tier and treats it as backup peers.

```nginx
upstream backend {
    zone backend 64k;
    resolver 10.0.0.1;
    server backend.example.com service=http resolve;
}
```

Source: <https://nginx.org/en/docs/http/ngx_http_upstream_module.html#server>

### Response-time upstream balancing
Version boundary: Added in 1.31.0

Use `least_time` in an `upstream` block to select backends based on response time.

Source: <https://nginx.org/en/CHANGES>

### HTTP upstream session affinity
Version boundary: Added in 1.29.6

The HTTP `upstream` block supports session affinity through `sticky`. The upstream `server` directive also accepts the `route` and `drain` parameters.

Source: <https://nginx.org/en/CHANGES>

### Upstream affinity from application sessions
Version boundary: Changed in 1.29.6

`sticky route $cookie_route;` matches the first nonempty route variable to the upstream server's `route=` value. To learn affinities from an application cookie, use `sticky learn create=$upstream_cookie_session lookup=$cookie_session zone=client_sessions:1m;` in the upstream, where `create` reads the response cookie and `lookup` reads it from later requests, with a commercial subscription required to synchronize the session zone using `sync`.

Source: <https://nginx.org/en/docs/http/ngx_http_upstream_module.html#sticky>

### State files for dynamically managed upstreams
Version boundary: Added in 1.9.7

On the commercial subscription, `state /var/lib/nginx/state/servers.conf;` stores the server list and parameters for an API-managed upstream and cannot appear alongside `server` directives in that group. You should avoid editing the file directly, and changes made during a reload or binary upgrade can be lost.

Source: <https://nginx.org/en/docs/http/ngx_http_upstream_module.html#state>

### Upstream queue limits and failures
Version boundary: Added in 1.5.12

On the commercial subscription, `queue 100 timeout=5s;` holds up to 100 requests waiting for an upstream server and returns 502 if the queue is full or the request times out. The timeout defaults to 60 seconds, and a non-default balancing directive must appear before `queue`.

Source: <https://nginx.org/en/docs/http/ngx_http_upstream_module.html#queue>

### Empty upstream hash keys
Version boundary: Changed in 1.17.1

An empty key in an upstream `hash` directive triggers round-robin balancing. With `hash $http_x_route;`, this applies when the `X-Route` request header is absent.

Source: <https://nginx.org/en/CHANGES>

## Peer access, retries, and failure handling

### Upstream access rule evaluation
Version boundary: Added in 1.29.3

On the commercial subscription, `proxy_allow_upstream` evaluates its arguments before each upstream connection attempt and allows access only if every argument is nonempty and differs from `0`. A denial always counts as an unsuccessful attempt, even if `denied` is omitted from `proxy_next_upstream`.

```nginx
geo $upstream_last_addr $allow_peer {
    volatile;
    10.10.0.0/24 1;
}

server {
    location / {
        proxy_pass http://10.10.0.10:8000;
        proxy_allow_upstream $allow_peer;
    }
}
```

Source: <https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_allow_upstream> <https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_next_upstream>

### Upstream failure accounting when a retry is unavailable
Version boundary: Changed in freenginx 1.29.5

An upstream response with status `500`, `502`, `503`, `504`, or `429` now counts as a server failure if that status is listed in `proxy_next_upstream`, even when switching to another server is impossible.

Source: nginx-freenginx-1.29.5-freenginx-changelog.md

### Retries to the next gRPC upstream
Version boundary: Changed in freenginx 1.29.6

This release fixes cases where retrying a request on the next gRPC upstream server could fail to work correctly.

Source: nginx-freenginx-1.29.6-freenginx-changelog.md

### gRPC retries with buffered request bodies
Version boundary: Changed in 1.29.7

This release fixes a case where `ngx_http_grpc_module` could send an invalid HTTP/2 request when switching to the next upstream with a buffered request body.

Source: <https://nginx.org/en/CHANGES-1.30>

### Recovery when all upstream servers are unavailable
Version boundary: Changed in 1.11.5

When an upstream has no available servers, NGINX keeps their failure counts and waits for `fail_timeout` to expire.

Source: <https://nginx.org/en/CHANGES-1.30>

### Per-server upstream failure settings
Version boundary: Changed in 0.5.0

NGINX removed the module-level `max_fails` and `fail_timeout` directives with the `proxy_upstream_`, `fastcgi_upstream_`, and `memcached_upstream_` prefixes. Set these parameters on each upstream `server`, for example `server 127.0.0.1:8080 max_fails=3 fail_timeout=10s;` inside an `upstream` block.

Source: <https://nginx.org/en/CHANGES-1.30>

## Upstream protocols, requests, and headers

### HTTP/2 to proxied upstreams
Version boundary: Added in 1.29.4

`ngx_http_proxy_module` can use HTTP/2 when communicating with upstream servers.

Source: <https://nginx.org/en/CHANGES>

### Streaming chunked uploads to HTTP/2 backends
Version boundary: Added in 1.29.4

An HTTP/1.1 chunked upload is buffered even with `proxy_request_buffering off` unless the upstream protocol is HTTP/1.1 or HTTP/2. For an HTTP/2 backend, set `proxy_http_version 2;` and include `ngx_http_v2_module` in the build.

Source: <https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_request_buffering> <https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_http_version>

### HTTP tunneling and proxy authentication
Version boundary: Added in 1.31.0

NGINX adds `ngx_http_tunnel_module` for HTTP tunneling. The `auth_basic`, `satisfy`, and `auth_delay` directives now support authentication to proxies.

Source: <https://nginx.org/en/CHANGES>

### Authority headers on backend requests
Version boundary: Changed in 1.31.4

NGINX always sends the `:authority` pseudo-header on HTTP/2 and gRPC requests to backends. It always sends the `Host` header on HTTP/1.1 requests to backends.

Source: <https://nginx.org/en/CHANGES>

### Per-peer Host headers
Version boundary: Added in 1.29.3

Set `Host` from the selected peer's name with the commercial subscription.

```nginx
proxy_request_dynamic on;
proxy_set_header Host $upstream_last_server_name;
```

Source: <https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_request_dynamic>

### Last selected upstream endpoint variables
Version boundary: Added in 1.25.3 and 1.29.3

On the commercial subscription, `$upstream_last_server_name` (1.25.3) can supply the selected peer's name for TLS SNI, and `$upstream_last_addr` (1.29.3) gives its IP address or Unix-domain socket path.

```nginx
proxy_ssl_server_name on;
proxy_ssl_name $upstream_last_server_name;
```

Source: <https://nginx.org/en/docs/http/ngx_http_upstream_module.html#variables>

### Proxy content length while discarding a request body
Version boundary: Changed in 1.31.9

NGINX uses `Content-Length: 0` for the upstream request while discarding the client request body.

Source: <https://github.com/nginx/nginx/releases/tag/release-1.31.9>

### Combining `try_files` with `proxy_pass` that includes a URI
Version boundary: Changed in 1.28.1

1.28.1 fixes a worker crash that could occur when `try_files` and `proxy_pass` with a URI were used together.

Source: nginx-1.28.1-changelog-stable-1.28.md

### FastCGI and uWSGI parameter name lengths
Version boundary: Added in 1.31.5

NGINX can send FastCGI and uWSGI parameters whose name length requires a multibyte encoding.

Source: <https://github.com/nginx/nginx/releases/tag/release-1.31.5>

### Empty FastCGI parameter values
Version boundary: Changed in 0.1.43

NGINX forwards FastCGI parameters whose values are empty. For example, `fastcgi_param HTTPS "";` sends `HTTPS` with an empty value.

Source: <https://nginx.org/en/CHANGES-1.30>

### Chunked uploads to SCGI
Version boundary: Changed in 1.29.6

This release fixes a case where proxying a request with chunked transfer encoding to an SCGI backend could fail when `scgi_request_buffering` was used.

Source: <https://nginx.org/en/CHANGES-1.30>

## Upstream sockets and addresses

### Upstream socket buffer sizes
Version boundary: Added in 1.31.3

The `proxy`, `fastcgi`, `grpc`, `scgi`, `uwsgi`, and `tunnel` directive families each add `_socket_sndbuf` and `_socket_rcvbuf` settings for the upstream socket. For example, `proxy_socket_rcvbuf 65536;` sets the proxy socket receive buffer.

Source: <https://nginx.org/en/CHANGES>

### Bracketed IPv6 addresses without ports
Version boundary: Changed in 1.27.3

`proxy_bind`, `fastcgi_bind`, `grpc_bind`, `memcached_bind`, `scgi_bind`, and `uwsgi_bind` accept a bracketed IPv6 address without a port, as in `proxy_bind [2001:db8::10];`. The HTTP real-IP module accepts the same form for the client address.

Source: <https://nginx.org/en/CHANGES>

### Variable paths for upstream Unix sockets
Version boundary: Changed in 0.7.29

Both `fastcgi_pass` and `proxy_pass` support variables in Unix socket targets. For example, use `set $fastcgi_socket /run/php/php-fpm.sock;` and `fastcgi_pass unix:$fastcgi_socket;` in the same location.

Source: <https://nginx.org/en/CHANGES-1.30>

## Upstream responses, trailers, and read limits

### Early Hints from proxy and gRPC backends
Version boundary: Added in 1.29.0

The `early_hints` directive controls whether NGINX forwards HTTP 103 Early Hints responses from proxy and gRPC backends to clients. Version 1.29.1 fixes a case where the 103 response could be buffered when using HTTP/2 and `early_hints`.

Source: <https://nginx.org/en/CHANGES>

### Variable conditions for Early Hints
Version boundary: Added in 1.29.0

`early_hints` forwards a 103 response if at least one argument evaluates to a nonempty string other than `0`. For example, `early_hints $http2 $http3;` checks either protocol variable.

Source: <https://nginx.org/en/docs/http/ngx_http_core_module.html#early_hints>

### Forwarding upstream response trailers
Version boundary: Added in 1.27.2

`proxy_pass_trailers` defaults to `off`. With an HTTP/1.1 upstream, trailer support should be advertised explicitly.

```nginx
proxy_http_version 1.1;
proxy_set_header Connection "te";
proxy_set_header TE "trailers";
proxy_pass_trailers on;
```

Source: <https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_pass_trailers>

### Variable upstream read limits
Version boundary: Added in 1.27.0

`proxy_limit_rate $backend_rate;` accepts a variable giving the upstream response read limit in bytes per second per request. The limit requires response buffering, and a value of `0` disables it.

Source: <https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_limit_rate>

### Variable read limits for FastCGI, SCGI, and uWSGI
Version boundary: Added in 1.27.0

`fastcgi_limit_rate`, `scgi_limit_rate`, and `uwsgi_limit_rate` accept variables. For example, `fastcgi_limit_rate $backend_rate;` takes the FastCGI response read limit from `$backend_rate`.

Source: <https://nginx.org/en/CHANGES-1.30>

### HTTP/2 backend response header and trailer limits
Version boundary: Changed in 1.31.3

`proxy_buffer_size` limits the size of HTTP/2 response headers and trailers in `ngx_http_proxy_v2_module`. `grpc_buffer_size` sets the corresponding limit in `ngx_http_grpc_module`.

Source: <https://nginx.org/en/CHANGES>

### Incomplete gRPC responses with `Content-Length`
Version boundary: Changed in 1.31.4

NGINX treats an incomplete gRPC response as malformed if it has a nonzero `Content-Length` header.

Source: <https://nginx.org/en/CHANGES>

### Partial first lines in proxied responses
Version boundary: Changed in 1.30.1

1.30.1 fixes incorrect transfer of proxied HTTP/0.9, SCGI, or uWSGI responses when the first line was only partially read.

Source: <https://nginx.org/en/CHANGES-1.30>

### HTTP/0.9 responses from upstreams
Version boundary: Changed in freenginx 1.29.1

The proxy rejects HTTP/0.9 upstream responses as invalid by default. `proxy_allow_http09` allows the proxy to process them.

Source: nginx-freenginx-1.29.1-freenginx-changelog.md

### Interim responses from upstreams
Version boundary: Changed in freenginx 1.29.1

The proxy ignores interim `1xx` responses from proxied servers.

Source: nginx-freenginx-1.29.1-freenginx-changelog.md

### Duplicate chunked transfer coding in proxy responses
Version boundary: Added in freenginx 1.29.1

The proxy module adds `proxy_allow_duplicate_chunked` as a compatibility control for duplicate `chunked` transfer codings in backend responses.

Source: nginx-freenginx-1.29.1-freenginx-changelog.md

## Proxy caching

### Legacy proxy cache cleanup parameter
Version boundary: Removed in 0.7.45

The preliminary proxy cache dropped the `clean_time` parameter from `proxy_cache_path`. The same release added the `max_size` parameter.

Source: <https://nginx.org/en/CHANGES-1.30>

### Direct I/O for cached responses
Version boundary: Changed in freenginx 1.29.0

The `directio` directive now also applies when freenginx serves a response from cache.

Source: nginx-freenginx-1.29.0-freenginx-changelog.md

### Disk cache size on XFS with `largeio`
Version boundary: Changed in freenginx 1.29.4

This release fixes incorrect disk cache size calculations on XFS filesystems mounted with `largeio`.

Source: nginx-freenginx-1.29.4-freenginx-changelog.md

### Stale cache fallback for upstream error statuses
Version boundary: Changed in freenginx 1.29.5

The `stale-if-error` cache-control extension can now apply when a backend returns `500`, `502`, `503`, `504`, or `429` and that status is listed in `proxy_next_upstream`.

Source: nginx-freenginx-1.29.5-freenginx-changelog.md

### Stale cache behavior for upstream error statuses
Version boundary: Changed in 1.19.3

NGINX no longer applies the backend's `Cache-Control: stale-if-error` extension when the backend returns 500, 502, 503, 504, 403, 404, or 429.

Source: <https://nginx.org/en/CHANGES-1.30>

### Status codes eligible for cache revalidation
Version boundary: Changed in 1.7.9

NGINX only revalidates cached responses with status `200` or `206`.

Source: <https://nginx.org/en/CHANGES-1.30>

### Disk cleanup after wildcard cache purges
Version boundary: Added in 1.7.12

Wildcard purges on the commercial subscription remove matching entries from the cache, but their files remain until inactivity cleanup, a client access attempt, or removal by the cache purger. Enable the purger with `proxy_cache_path /data/nginx/cache keys_zone=cache_zone:10m purger=on;`.

Source: <https://nginx.org/en/docs/http/ngx_http_proxy_module.html#purger> <https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_cache_purge>

## Memcached

### Conditional Memcached handlers
Version boundary: Added in 0.6.23

`memcached_pass` can be used inside an `if` block in a location.

```nginx
location /cache/ {
    set $memcached_key $uri;
    if ($request_method = GET) {
        memcached_pass 127.0.0.1:11211;
    }
}
```

Source: <https://nginx.org/en/CHANGES>

### Memcached key escaping
Version boundary: Changed in 0.6.8

NGINX escapes percent signs in `$memcached_key` before sending the key to Memcached. Space escaping was added in 0.6.5.

Source: <https://nginx.org/en/CHANGES>
