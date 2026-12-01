# Routing, middleware, and services

## Rule migration and host matching

### Rule-syntax deprecations (batch 3.4.0)

The static `core.defaultRuleSyntax` option and per-router `ruleSyntax` option are deprecated. Migrate router rules to v3 syntax before removing these settings. [3.3 to 3.4 migration guide](https://doc.traefik.io/traefik/master/migration/v3/#v33-to-v34)

### Wildcard host rules (batch 3.7.0)

The v3 `Host` and `HostSNI` matchers accept wildcard hosts, for example `` Host(`*.example.com`) `` for HTTP and `` HostSNI(`*.example.com`) `` for TLS TCP routing. [Wildcard matchers](https://github.com/traefik/traefik/pull/12884)

### Double wildcard host matching (November release notes[^november])

Use `**` in `Host` and `HostSNI` patterns to match across subdomain labels, such as `` Host(`**.example.com`) `` for `a.b.example.com`. [Double wildcard matchers](https://github.com/traefik/traefik/pull/13882)

### HTTP Host rule validation (November release notes[^november])

From 3.7.18, Traefik validates hostname values in the HTTP `Host` matcher when building router rules. [Host matcher validation](https://github.com/traefik/traefik/pull/13571)

### Provider routing precedence (batch 3.7.0)

Configure provider precedence to resolve priority ties between routers from different providers. [Precedence configuration](https://github.com/traefik/traefik/pull/12895)

## Router layers and service middleware chains

### Multi-layer HTTP routing (batch 3.6.0)

Attach the root router to an entry point and use `parentRefs` on child routers. Requests reach a child through its parent, so the child's rule can match a header added by the parent's middleware before forwarding to its service. [Multi-layer routing](https://github.com/traefik/traefik/pull/12130)

```yaml
http:
  routers:
    api:
      entryPoints: [websecure]
      rule: 'Host(`api.example.com`)'
      tls: {}
      middlewares: [identify-tier]
    premium-api:
      parentRefs: [api]
      rule: 'Header(`X-Customer-Tier`, `premium`)'
      service: premium
  middlewares:
    identify-tier:
      forwardAuth:
        address: http://auth-service:8080/validate
        authResponseHeaders: [X-Customer-Tier]
  services:
    premium:
      loadBalancer:
        servers:
          - url: http://premium-api:8080
```

### Service-level middlewares (batch 3.7.0)

Set `middlewares` next to `loadBalancer` on an HTTP service to apply the chain whenever a router uses that service. Gateway API HTTP backends can also carry filters on `backendRefs`. [Service configuration](https://doc.traefik.io/traefik/reference/routing-configuration/http/load-balancing/service/#services-middlewares)

```yaml
http:
  services:
    reports:
      middlewares: [compress-reports]
      loadBalancer:
        servers:
          - url: http://reports.internal:8080
  middlewares:
    compress-reports:
      compress: {}
```

## Request handling and path normalization

### HTTP CONNECT compatibility (batch 3.7.9; batch 2.11.53; batch 3.6.24; October release notes[^october])

Traefik 2.11.59 and 3.7.15 reject `CONNECT` before router matching, regardless of HTTP version. Existing Traefik routes can no longer proxy `CONNECT` tunnels on those release lines.

For 3.7.9 and the v3.6 line starting with 3.6.24, use the standard HTTP proxy for `CONNECT` requests because FastProxy rejects them. The proxy sends the payload only after the backend accepts the tunnel, and ForwardAuth discards `CONNECT` request bodies. Review the v3.6 migration guide if you proxy `CONNECT` traffic.

Starting in 2.11.53, the v2.11 proxy forwards HTTP `CONNECT` payloads only after the backend accepts the tunnel; the rejection in 2.11.59 described above is a later change.

[Migration guide](https://doc.traefik.io/traefik/v3.7/migrate/v3/#v379) · [Tunnel handling](https://github.com/traefik/traefik/pull/13542) · [ForwardAuth and FastProxy](https://github.com/traefik/traefik/pull/13543) · [Migration guide](https://doc.traefik.io/traefik/v2.11/migration/v2/#v21153) · [Migration guide](https://doc.traefik.io/traefik/v3.6/migrate/v3/#v3624) · [Request rejection](https://github.com/traefik/traefik/pull/14031) · [Router handling](https://github.com/traefik/traefik/pull/14050) · [v2.11 migration](https://doc.traefik.io/traefik/v2.11/migration/v2/#v21159) · [v3.7 migration](https://doc.traefik.io/traefik/v3.7/migrate/v3/#v3715)

### Opaque request targets and h2c upgrade headers (batch 2.11.57; release notes)

In 2.11.57 and 3.7.13, the server rejects HTTP requests with opaque request targets. The proxy strips client h2c upgrade headers before forwarding requests to the backend.

[Request target validation](https://github.com/traefik/traefik/pull/13796) · [Header forwarding change](https://github.com/traefik/traefik/pull/13797)

### Request trailers (batch 3.7.13)

The proxy now drops HTTP request trailer values when forwarding requests to backends. [Trailer forwarding change](https://github.com/traefik/traefik/pull/13822)

### Encoded path characters (batch 3.7.0)

Attach the `encodedCharacters` middleware to a router to enforce its own encoded-character policy. Opt in to entry point checks under `entryPoints.<name>.http.encodedCharacters`. [Router middleware](https://github.com/traefik/traefik/pull/12555) · [Entry point behavior](https://github.com/traefik/traefik/pull/12540)

### Rewritten path sanitization (batch 3.7.0)

StripPrefix sanitizes the URL after removing the prefix. In 3.7.7, ReplacePathRegex also sanitizes the resulting path. [StripPrefix](https://github.com/traefik/traefik/pull/12990) · [ReplacePathRegex](https://github.com/traefik/traefik/pull/13466)

### Request path normalization with parameters (November release notes[^november])

In 2.11.62, 3.7.18, and 3.8.0, path normalization resolves dot segments and empty segments even when the path contains parameters. Check the migration guide for routes or backends that depend on the original path. [Path normalization](https://github.com/traefik/traefik/pull/14188) · [v2.11 migration](https://doc.traefik.io/traefik/v2.11/migration/v2/#v21162) · [v3.7 migration](https://doc.traefik.io/traefik/v3.7/migrate/v3/#v3718)

### StripPrefix normalization checks (November release notes[^november])

`StripPrefix` and `StripPrefixRegex` reject requests whose path changes when normalized after prefix removal. [Prefix normalization checks](https://github.com/traefik/traefik/pull/13215)

### Underscore-bearing request headers (batch 3.7.0)

Version 3.7.0 strips untrusted `X` headers with underscores. Version 3.7.6 adds an option to remove request headers with underscores more broadly. [Untrusted headers](https://github.com/traefik/traefik/pull/12961) · [3.7.6 migration guide](https://doc.traefik.io/traefik/v3.7/migrate/v3/#v376)

### X-Forwarded-For appending (batch 3.7.0)

A global option can disable appending to `X-Forwarded-For`, which lets deployments preserve the forwarding chain supplied by an upstream proxy. [Forwarding configuration](https://github.com/traefik/traefik/pull/12374)

### Forwarded scheme headers (November release notes[^november])

The forwarded-headers middleware can optionally set `X-Forwarded-Scheme` and `X-Scheme` for upstreams that use those names. [Forwarded scheme headers](https://github.com/traefik/traefik/pull/12914)

## Backend selection and health checks

### Power of Two Choices server balancing (batch 3.4.0)

Set `http.services.<name>.loadBalancer.strategy: p2c` to use Power of Two Choices for backend server selection.

### Least Time load balancing (batch 3.6.0)

The file and Kubernetes CRD providers can select the Least Time strategy to favor servers with lower response times. [Least Time strategy](https://github.com/traefik/traefik/pull/12167)

### Highest Random Weight load balancing (batch 3.6.0)

Highest Random Weight is available as a load-balancing strategy and can be selected in Kubernetes CRDs. [Highest Random Weight in CRDs](https://github.com/traefik/traefik/pull/12061)

### TCP and UDP weighted services (batch 2.11.56; release notes)

Replace any negative weights in TCP and UDP weighted service definitions before upgrading: 2.11.56 and 3.7.12 reject them.

[Weight validation](https://github.com/traefik/traefik/pull/13749)

### Health-check paths (batch 3.7.0)

Use a path such as `/healthz` for an HTTP health check. An absolute URL in `healthCheck.path` is rejected. [Health-check validation](https://github.com/traefik/traefik/pull/12653)

### Unhealthy backend probe interval (batch 3.5.0)

Set `healthCheck.unhealthyInterval` on an HTTP load balancer to probe unhealthy servers on a separate schedule from healthy servers. [Unhealthy health-check interval](https://github.com/traefik/traefik/pull/10610)

```yaml
http:
  services:
    reports:
      loadBalancer:
        servers:
          - url: http://reports.internal
        healthCheck:
          path: /healthz
          interval: 30s
          unhealthyInterval: 5s
```

### TCP health checks (batch 3.6.0)

Configure active health checks for TCP services to detect unavailable TCP backends. [TCP health checks](https://github.com/traefik/traefik/pull/11238)

### Passive health checks (batch 3.6.0)

Passive health checks determine backend health from live request outcomes. [Passive health checks](https://github.com/traefik/traefik/pull/11351)

## Retry, failover, and circuit breaking

### Status-aware retries (batch 3.7.0)

`retry.retryOn.statusCodes` selects backend responses that trigger a retry, and `retry.timeout` bounds each attempt. Retrying non-idempotent methods requires an explicit opt-in. [Retry configuration](https://doc.traefik.io/traefik/reference/routing-configuration/http/middlewares/retry/)

```yaml
retry:
  attempts: 3
  retryOn:
    statusCodes: [502, 503, 504]
  timeout: 2s
```

### Status-aware failover (batch 3.7.0)

Set `failover.errors.status: ["500-504"]` on an HTTP failover service to send a request to its fallback when the primary returns a matching status. Kubernetes can now declare a failover service under `TraefikService.spec.failover`. [Failover configuration](https://doc.traefik.io/traefik/reference/routing-configuration/http/load-balancing/service/#failover) · [Kubernetes failover](https://github.com/traefik/traefik/pull/12733)

### Circuit breaker minimum requests (November release notes[^november])

Set a minimum request count for the circuit breaker so its expression has enough traffic to evaluate before it can trip. [Minimum request count](https://github.com/traefik/traefik/pull/13459)

## Paths, affinity, mirroring, and buffering

### Backend server path preservation (batch 3.2.0)

Set `preservePath: true` on a load-balancer server to retain the path from its configured backend URL when forwarding requests.

```yaml
http:
  services:
    reports:
      loadBalancer:
        servers:
          - url: http://reports.internal/api
            preservePath: true
```

### Sticky cookie path (batch 3.3.0)

Set `http.services.<name>.loadBalancer.sticky.cookie.path: /reports` to scope the affinity cookie to requests under `/reports`.

### Sticky-cookie domain (batch 3.4.0)

Set `http.services.<name>.loadBalancer.sticky.cookie.domain: example.com` to let the browser send the affinity cookie to subdomains of `example.com`.

### Optional mirrored request bodies (batch 3.2.0)

Set `mirrorBody: false` under `http.services.<name>.mirroring` to send mirror requests without their bodies. The primary service still receives the body.

### Independent request and response buffering (November release notes[^november])

Set `buffering: {disableResponseBuffer: true}` on a middleware to keep buffering requests while streaming responses. Use `disableRequestBuffer: true` to turn off request buffering independently. [Buffering switches](https://github.com/traefik/traefik/pull/13029)

## Error pages

### Errors middleware requires a service (batch 3.7.11-update-2)

Set `errors.service` to the service that serves the error pages. The field is required. [Errors middleware documentation update](https://github.com/traefik/traefik/pull/13684)

### Error-page status rewriting (batch 3.4.0)

Use `errors.statusRewrites` to change the response status while serving a custom error page. This middleware serves an error page for an upstream 502 and returns 503 to the client.

```yaml
errors:
  status: ["502"]
  statusRewrites:
    "502": 503
  service: error-pages
  query: /unavailable.html
```

### Errors middleware request headers (batch 3.7.0)

Set `errors.errorRequestHeaders: [Accept-Language]` to select the original request headers sent to the error-page service. [Error-page request headers](https://github.com/traefik/traefik/pull/13034)

### Errors middleware URL placeholder (batch 3.7.13)

The `{url}` placeholder in the Errors middleware's `query` now expands with the correct URL scheme. [URL scheme handling](https://github.com/traefik/traefik/pull/13320)

## Compression and traffic inspection

### Zstandard response compression (batch 3.1.0)

The Compress middleware can serve eligible responses with `Content-Encoding: zstd` when the client advertises `zstd` in `Accept-Encoding`.

### Compression encoding selection (batch 3.2.0)

Set `compress.encodings` to the encodings the middleware may use, in server preference order. For example, `encodings: [gzip]` limits the middleware to gzip.

### Zstandard in the gzhttp wrapper (batch 3.7.9; batch 3.6.24)

In 3.7.9 and 3.6.24, the `gzhttp` wrapper no longer supports Zstandard (`zstd`).

[Wrapper change](https://github.com/traefik/traefik/pull/13533)

### Tap middleware (November release notes[^november])

Version 3.8 adds a `tap` middleware for inspecting traffic on selected HTTP routes. [Tap middleware](https://github.com/traefik/traefik/pull/13962)

## Rate limits and client address strategies

### Redis-backed rate limiting (batch 3.4.0)

Set `rateLimit.redis.endpoints: ["redis.internal:6379"]` on a RateLimit middleware to share rate-limit state across proxy instances using Redis.

### IPv6 subnet-aware IP strategy (batch 3.2.0)

Set `ipStrategy.ipv6Subnet: 64` to use the first address of the selected client's IPv6 /64 as its identity, so addresses from the same subnet are treated alike.

### IPAllowList rejection status (batch 3.7.11)

Set `ipAllowList.rejectStatusCode` to choose the HTTP status returned when a client's address is rejected. [IPAllowList example](https://github.com/traefik/traefik/pull/13664)

```yaml
http:
  middlewares:
    office-only:
      ipAllowList:
        sourceRange: [192.0.2.0/24]
        rejectStatusCode: 404
```

[^october]: Source batch: 2026-10-traefik-traefik-release-notes.

[^november]: Source batch: 2026-11-traefik-traefik-release-notes.
