# Upstreams and proxying

## Connection reuse and backend protocol selection

### Upstream keepalive and HTTP request defaults

Since 1.29.7, upstreams default to `keepalive 32 local`, which caches up to 32 idle connections per worker with reuse scoped to a location, and HTTP proxying defaults to HTTP/1.1. Use `keepalive 32;` to allow reuse across locations for matching upstream addresses or `keepalive 0;` to turn caching off.

Starting in 1.29.7, HTTP proxying omits the `Connection` header on upstream requests by default. Use `proxy_set_header Connection ...;` if the upstream needs an explicit value.

### HTTP/2 backend connection reuse

1.30.1 fixes cases where `proxy_set_body` or `proxy_pass_request_body` prevented eligible HTTP/2 backend connections from being cached for reuse.

### HTTP/2 upstream proxying and authority

Starting in 1.29.4, use `proxy_http_version 2;` with `proxy_pass` to speak HTTP/2 to the backend.

HTTP/2 proxying requires `ngx_http_v2_module` and uses `$proxy_host` as the default `:authority`. Set an explicit `Host` header to override that default.

```nginx
proxy_set_header Host app.example.com;
```

### Authority and Host headers on backend requests

**NGINX 1.31.4:** NGINX now always sends the `:authority` pseudo-header on HTTP/2 and gRPC requests to backends. It always sends the `Host` header on HTTP/1.1 requests to backends.

### Incomplete gRPC responses with Content-Length

**NGINX 1.31.4:** NGINX now treats incomplete gRPC backend responses as malformed when they carry a nonzero `Content-Length` header.

### HTTP/2 upstream response header and trailer limits

Starting in 1.31.3, `proxy_buffer_size` caps headers and trailers from HTTP/2 proxy backends, and `grpc_buffer_size` applies the corresponding limit to gRPC backends. Adjust the applicable buffer size if an upstream sends larger metadata.

### Content length for discarded request bodies

In 1.31.9, the HTTP proxy uses `Content-Length: 0` for the upstream request when discarding the client request body.

### Streaming chunked uploads to HTTP/2 backends

With `proxy_request_buffering off;`, an HTTP/2 backend can receive an HTTP/1.1 chunked client upload as it arrives. Failover to another backend is possible only before the proxy starts sending the body.

### Upstream socket buffers

1.31.3 adds `proxy_socket_sndbuf` and `proxy_socket_rcvbuf` to tune upstream socket send and receive buffers. The same suffixes are available with the `fastcgi_`, `grpc_`, `scgi_`, `uwsgi_`, and `tunnel_` prefixes.

## Discovery, balancing, affinity, and failures

### Runtime DNS in upstream groups

Since 1.27.3, standard builds can refresh upstream addresses with `server ... resolve` in a shared-memory `zone`. Set `resolver` in the `upstream` or enclosing `http` block and use `resolver_timeout` to tune the lookup timeout, which defaults to 30 seconds.

```nginx
upstream app {
    zone app 64k;
    resolver 127.0.0.1;
    resolver_timeout 5s;
    server app.example.com:8080 resolve;
}
```

### SRV records for upstream discovery

With `resolve` and a portless hostname, `service=http` looks up `_http._tcp.<hostname>` and a dotted service value is used verbatim as the prefix. Records with the lowest priority value become primary peers and the rest become backups, while adding `backup` keeps only the lowest-priority-value records as backup peers.

```nginx
server app.example.com service=http resolve backup;
```

### Least-time upstream balancing

**NGINX 1.31.0:** Use `least_time` in an HTTP `upstream` block to balance requests using backend response times. The `header` mode measures the time to receive response headers.

```nginx
upstream app {
    least_time header;
    server 127.0.0.1:8080;
    server 127.0.0.1:8081;
}
```

### Upstream affinity, draining, and learned sessions

Since 1.29.6, standard builds support `sticky cookie`, `sticky route`, and `sticky learn`. A `route` value supplies a stable server identifier, and `drain` limits a server to requests already bound to it.

```nginx
upstream app {
    server 127.0.0.1:8080 route=a;
    server 127.0.0.1:8081 route=b drain;
    sticky cookie srv_id path=/;
}
```

Use `sticky learn` to record the backend's response cookie in a shared-memory zone and look up the same session from the client's request cookie. The optional `sync` parameter for sharing that zone across instances requires the commercial edition.

```nginx
sticky learn create=$upstream_cookie_sid lookup=$cookie_sid zone=sessions:1m;
```

### Empty upstream hash keys

Since 1.17.1, `hash` falls back to round-robin balancing when its key evaluates to an empty string.

### Failure counts for exhausted upstreams

Since 1.11.5, when every upstream peer is unavailable, peer failure counts stay in effect and recovery waits for `fail_timeout`.

### Per-server upstream failure settings

0.5.0 removes the `proxy_upstream_*`, `fastcgi_upstream_*`, and `memcached_upstream_*` directives for failure counts and timeouts. Move the settings to each upstream peer, for example `server 127.0.0.1:8080 max_fails=2 fail_timeout=10s;` inside an `upstream` block.

### gRPC and HTTP/2 backend failover

1.28.2 fixes a use-after-free that could occur when switching to the next gRPC or HTTP/2 backend.

## Response forwarding, trailers, and caching

### Early Hints forwarding and HTTP/2 flushing

**NGINX 1.29.0:** Use `early_hints` to forward HTTP 103 responses from proxy or gRPC backends to the client before the final response.

```nginx
location / {
    proxy_pass http://127.0.0.1:8080;
    early_hints 1;
}
```

1.29.1 fixes cases where a 103 response could remain buffered on a client HTTP/2 connection with `early_hints` enabled.

### Forwarding upstream response trailers

Starting in 1.27.2, `proxy_pass_trailers on;` forwards trailers from a proxied response. For an HTTP/1.1 backend, advertise trailer support on the upstream request.

```nginx
proxy_http_version 1.1;
proxy_set_header Connection te;
proxy_set_header TE trailers;
proxy_pass_trailers on;
```

### Variables in upstream read-rate limits

Starting in 1.27.0, `proxy_limit_rate`, `fastcgi_limit_rate`, `scgi_limit_rate`, and `uwsgi_limit_rate` can use variables, for example `proxy_limit_rate $backend_read_rate;` with a rate set by a map.

### `try_files` with a URI in `proxy_pass`

1.28.1 fixes a worker crash when `try_files` is used together with a `proxy_pass` that includes a URI.

### Partial upstream response lines

1.30.1 fixes incorrect forwarding of HTTP/0.9, SCGI, and uWSGI responses when the first response line arrives across multiple reads.

### Stale cache fallback for HTTP error statuses

Starting in 1.19.3, the upstream `stale-if-error` extension alone no longer triggers stale responses for HTTP 403, 404, 429, 500, 502, 503, or 504. Set the applicable statuses in `proxy_cache_use_stale` for status-based fallback.

### Cacheable Vary header length

1.11.10 raises the maximum length of a `Vary` header value on a cacheable response from 42 to 128 characters.

### Preliminary proxy cache configuration

Starting in 0.7.45, `proxy_cache` and `proxy_cache_valid` can be set at different configuration levels. Remove the obsolete `clean_time` parameter from `proxy_cache_path` when upgrading to this release.

### Intercepting upstream error responses

0.3.50 renames `proxy_redirect_errors` and `fastcgi_redirect_errors` to `proxy_intercept_errors` and `fastcgi_intercept_errors`. For example, use `proxy_intercept_errors on;` to let a location's `error_page` handle an intercepted proxy response.

### Passing or hiding upstream response headers

0.3.46 retires `proxy_pass_server`, `proxy_pass_x_powered_by`, and `fastcgi_x_powered_by` in favor of per-header rules. Use `proxy_pass_header Server;` to forward the proxied server's identity or `fastcgi_hide_header X-Powered-By;` to suppress that FastCGI response header.

### Proxy targets without a URI

0.2.6 removes `proxy_pass_unparsed_uri`. A target without a URI, such as `proxy_pass http://app;`, can pass the original URI through. 0.7.11 fixes cases where that form could still forward the original URI after an `X-Accel-Redirect`.

### Legacy upstream request header switches

0.1.29 replaces the dedicated proxy header switches with `proxy_set_header`. Migrate `proxy_set_x_real_ip` to `proxy_set_header X-Real-IP $remote_addr;` and `proxy_add_x_forwarded_for` to `proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;`. To reproduce the `proxy_preserve_host` setup that disables upstream redirect rewriting, set `proxy_set_header Host $host;` and `proxy_redirect off;`.

### Upstream logging across internal redirects

Starting in 0.5.18, `$upstream_status` and `$upstream_response_time` retain the values from upstreams contacted before an `X-Accel-Redirect`. An access log using these variables can show both stages of the request.

## freenginx backend and cache behavior

### Direct I/O for cached responses

**freenginx:** Starting in 1.29.0, the threshold configured by `directio` also applies when serving responses from disk cache.

### XFS cache accounting

**freenginx:** 1.29.4 fixes disk cache size accounting on XFS filesystems mounted with `largeio`.

### HTTP/0.9 upstream responses

**freenginx:** 1.29.1 rejects HTTP/0.9 responses from proxied servers by default. Enable this directive for an upstream that still sends them.

```nginx
proxy_allow_http09 on;
```

### Interim upstream responses

**freenginx:** Starting in 1.29.1, the HTTP proxy skips interim 1xx responses from backends and continues to the final response.

### Duplicate chunked transfer coding

**freenginx:** In 1.29.1, enable `proxy_allow_duplicate_chunked` to accept proxied responses that declare the `chunked` transfer coding more than once.

```nginx
proxy_allow_duplicate_chunked on;
```

### Upstream failure accounting without a retry

**freenginx:** Starting in 1.29.5, responses with status 500, 502, 503, 504, or 429 count as upstream failures when the status is configured in `proxy_next_upstream`, even if switching to another server is impossible.

### Stale cache fallback for upstream error statuses

**freenginx:** 1.29.5 honors `stale-if-error` when a backend returns 500, 502, 503, 504, or 429 and the corresponding status is configured in `proxy_next_upstream`.

## Source attribution

Release-note batches: 1.28.0, 1.29.0, 1.30.0, 1.31.0, 1.31.4, 2026-11-nginx-nginx-release-notes. Individual fix versions are stated in the guidance above.
