# Apollo Router Caching, Traffic, Subscriptions, and Reloads

## Response and entity cache setup and upgrades

### Redis-backed response caching — 2.8.0

Configure `preview_response_cache` with Redis on any plan to cache subgraph root-field fetches and individual entity representations using subgraph `Cache-Control` TTLs. Cache tags support targeted invalidation, and the cache debugger displays cache status, TTLs, and tags. [Setup guide](https://www.apollographql.com/docs/graphos/routing/performance/caching/response-caching/overview) · [Configuration renames for entity-cache migration](https://www.apollographql.com/docs/graphos/routing/performance/caching/response-caching/faq)

### Stable response-cache configuration — 2.10.0

Response caching is generally available. Use the top-level `response_cache` key in place of `preview_response_cache`.

### Preview entity-cache deprecation — 2.16.0

The Router warns at startup when `apollo.preview_entity_cache` is enabled and will remove it in 3.0. Switch to `apollo.response_cache` with only one cache plugin enabled at a time.

### Redis requirements for response caching — 2.10.0

The Router checks Redis configuration and connects to Redis only when response caching is enabled. Each enabled subgraph cache needs Redis settings at startup, either inherited from `response_cache.subgraph.all` or supplied for that subgraph.

### Response-cache TTL configuration — 2.9.0

The unused `ttl` setting under `redis` was removed. Set cache-entry expiration on the subgraph cache configuration.

```yaml
preview_response_cache:
  enabled: true
  subgraph:
    all:
      enabled: true
      ttl: 10m
      redis:
        urls: ["redis://localhost:6379"]
```

### Response cache keys and TTL — 2.12.0

Schema updates generate new cache keys. A subgraph response with multiple root fields is cached as one unit, and the configured TTL applies when the response lacks `Cache-Control: max-age`.

### Entity cache keys and upgrade — 2.1.0

The entity cache now distinguishes entity keys from representation variable values, including values supplied for `@requires`. Plan for cache regeneration during the upgrade if you use distributed query-plan caching, because the cache key hashing changed. Version 2.1.3 fixes entity caching for types with multiple `@key` directives that use different fields.

### Entity cache freshness and upgrade — 2.8.0

The Router skips entity cache writes when the subgraph response's `Age` exceeds its `Cache-Control: max-age`. The upgrade changes entity cache keys, so expect a period of cache repopulation.

## Cache keys and subgraph customization

### Per-subgraph response cache keys — 2.9.0

The `apollo::response_cache::key` context entry accepts a `subgraphs` map. A matching entry takes precedence over the entire `all` value, so include any shared key data in each override that needs it.

```json
{
  "all": 1,
  "subgraphs": {
    "my_subgraph": { "locale": "be" }
  }
}
```

### Subgraph-stage response-cache customization — 2.10.0

Rhai and coprocessors can customize response caching at the subgraph stage. For example, a Rhai subgraph request hook can set the cache's `private_id` from a subgraph request header.

```rhai
fn subgraph_service(service, subgraph) {
    service.map_request(|request| {
        if "private_id" in request.headers {
            request.context["private_id"] = request.headers["private_id"];
        }
    });
}
```

### Interface-object cache keys — 2.10.0

Response caching now treats interface objects as entities and accepts them as cache keys.

### Nullable response-cache keys — 2.11.0

Response caching now supports entities whose `@key` includes nullable fields.

### Missing and nullable values in cache keys — 2.13.0

Response and entity cache keys now support omitted nullable fields and null list items, extending the earlier support for explicitly null fields.

## Cache directives and client response headers

### Entity-cache response headers — 2.6.0

With subgraph entity caching enabled, the Router now normalizes the client-facing `Cache-Control` header even when a query makes a single uncached subgraph fetch. The normalized header uses `max-age` for freshness and strips `s-maxage`.

### Client-facing Cache-Control header — 2.15.0

Set `response_cache.include_cache_control_header_on_router_response` to `false` to omit `Cache-Control` from client-facing supergraph responses while using Redis-backed response caching. The option defaults to `true`.

```yaml
response_cache:
  enabled: true
  include_cache_control_header_on_router_response: false
  subgraph:
    all:
      enabled: true
      redis:
        urls: ["redis://localhost:6379"]
```

### GraphQL errors make cached responses `no-store` — 2.13.0

When the response cache plugin would set a merged `Cache-Control` header and the response contains any GraphQL errors, the plugin sets `Cache-Control: no-store`. This prevents intermediaries from caching partial responses with errors.

### Cache directives control reads and writes independently — 2.13.0

For the response and entity cache plugins, `no-store` permits cache hits and prevents writes. `no-cache` bypasses lookups and permits writes.

### Cache bypass for entity fields — 2.15.0

With response or entity caching enabled, requests carrying `Cache-Control: no-cache` now resolve entity fields through the subgraph's `_entities` query and omit cache hit and miss telemetry.

### Response-cache Cache-Control handling — 2.16.0

The response cache accepts numeric `stale-if-error=N`, reads legacy boolean `stale-if-error` and `stale-while-revalidate` values from Redis, and expires entries with future creation times. It accepts `=` inside extension values, treats extension-only headers as `no-store`, permits caching with field-specific directives such as `no-cache="Authorization"`, keeps `s-maxage` separate from `max-age`, and emits `private` when both `public` and `private` are present.

## Invalidation endpoints and indexes

### Per-subgraph response-cache invalidation — 2.10.0

The invalidation endpoint starts when `response_cache.subgraph.all.invalidation.enabled` is true or any individual subgraph enables invalidation. Add these settings to an enabled response cache to turn on invalidation for `products` alone.

```yaml
response_cache:
  invalidation:
    listen: 127.0.0.1:4000
    path: /invalidation
  subgraph:
    subgraphs:
      products:
        invalidation:
          enabled: true
          shared_key: "replace-with-a-secret"
```

### Response-cache invalidation failures — 2.11.0

A failed response-cache invalidation now returns an error. The `apollo.router.operations.response_cache.invalidation.error` metric can increase after upgrading as more failures are surfaced.

### Strict invalidation payloads — 2.11.0

The response-cache invalidation endpoint returns HTTP 400 if the request payload contains an unknown field.

### Response-cache invalidation indexes — 2.16.0

The `indexes` map under `response_cache.subgraph.all.invalidation` or `response_cache.subgraph.subgraphs.<name>.invalidation` controls the `subgraph`, `type`, and `cache_tag` indexes, each enabled by default. Disabling an index skips its Redis writes and makes invalidation requests of that kind return HTTP 400 for the affected subgraph.

```yaml
response_cache:
  subgraph:
    subgraphs:
      products:
        invalidation:
          indexes:
            subgraph: false
            type: false
```

Enabling an index covers entries written from then on. Clear the affected Redis namespace before enabling the index if it needs to cover the entire cache immediately.

## Redis connections, replicas, and timeouts

### Redis connection heartbeats — 2.3.0

The Router's Redis clients send `PING` every 10 seconds.

### Clustered Redis read replicas — 2.10.0

The Router sends read-only commands to replica nodes in clustered Redis. This applies to every Redis-backed cache, including query-plan and response caches.

### Redis replica connections — 2.16.0

For clustered Redis, the Router now establishes connections to routable replicas upfront, restoring replica reads for clusters with even replica counts.

### Redis timeouts — 2.12.0

The Redis timeout and the threshold for reporting a connection as unresponsive both increase from 5 seconds to 10 seconds.

### Redis cluster inserts and health metrics — 2.8.0

Multi-item cache inserts now handle keys in different cluster hash slots and report insert failures. Monitor unresponsive servers with `apollo.router.cache.redis.unresponsive` and reconnects with `apollo.router.cache.redis.reconnection`, both labeled by cache purpose (`kind`) and Redis server (`server`).

## Traffic shaping, connection pools, and timeouts

### Backpressure, concurrency control, and overload responses — 2.0.0, router-v2-migration-update-2

(2.0.0) Router 2.0 applies backpressure under load, improving enforcement of configured timeouts and traffic-shaping limits. [Traffic shaping migration guide](https://www.apollographql.com/docs/graphos/reference/upgrade/from-router-v1#traffic-shaping)

(router-v2-migration-update-2) Under load, Router 2.x can reject requests that v1 would have queued in memory. Router 2.x adds concurrency control, and clients can see more HTTP 503 and 504 responses as traffic-shaping limits take effect.

### Rate-limit and buffer rejection status — 2.11.0, 2.13.0

(2.11.0) A Router rate-limit rejection now returns HTTP 429 (`TOO_MANY_REQUESTS`). Earlier Router 2.x releases returned HTTP 503 for these rejections.

(2.13.0) Router-level and subgraph-level traffic shaping now return HTTP 503 (`Service Unavailable`) when a rate limit or buffer capacity is exceeded. This replaces the HTTP 429 behavior introduced in 2.11.

### HTTP header read timeout — 2.2.0

Set `server.http.header_read_timeout` to control how long the Router waits for request headers. The default is `10s`.

```yaml
server:
  http:
    header_read_timeout: 30s
```

### TLS handshake timeout — 2.11.0

Use `server.http.tls_handshake_timeout` to control how long the Router waits for an incoming TLS handshake before closing the connection. The default is `10s`.

```yaml
server:
  http:
    tls_handshake_timeout: 15s
```

### HTTP connection pool idle timeout — 2.13.0

Idle keep-alive connections now expire after 15 seconds by default, up from 5 seconds. Set `pool_idle_timeout` on subgraph, connector, or coprocessor HTTP clients to override it, or use `null` to disable idle eviction.

```yaml
traffic_shaping:
  all:
    pool_idle_timeout: 30s
  subgraphs:
    products:
      pool_idle_timeout: 60s
  connector:
    all:
      pool_idle_timeout: 30s
    sources:
      catalog.products:
        pool_idle_timeout: 60s
coprocessor:
  url: http://localhost:8081
  client:
    pool_idle_timeout: null
```

### Cleartext HTTP/2 for outbound traffic — 2.13.0

Set `experimental_http2: http2only` to use HTTP/2 with prior knowledge (h2c) for cleartext subgraph, connector, and coprocessor connections. Cleartext connections with `experimental_http2: enable` use HTTP/1.1.

### Subgraph compression headers in the debugger — 2.11.0

The Router automatically sends `accept-encoding` for `gzip`, `br`, and `deflate` on subgraph requests and sets `content-encoding` when request compression is configured under `traffic_shaping`. It adds both headers after the Connectors Debugger captures the request.

## Request, response, and batching limits

### Router request limits move under `limits.router` — 2.15.0

The configuration migration moves existing Router limits under `limits.router`, so the HTTP/2 header setting is now `limits.router.http2_max_headers_list_bytes`.

### HTTP/2 header-list size limit — 2.9.0, 2.10.0

(2.9.0) Set `limits.http2_max_headers_list_bytes` to cap the total size of an HTTP/2 request's headers. The default is 16 KiB, and requests that exceed the limit receive HTTP 431.

```yaml
limits:
  http2_max_headers_list_bytes: "48KiB"
```

(2.10.0) The `limits.http2_max_headers_list_bytes` setting also applies to HTTP/2 requests on cleartext TCP and Unix domain socket listeners.

### GET query size limit (2.16.1) — 2.16.0

`http_max_request_bytes` also limits the byte length of a GET request's percent-encoded URI query string. A GET request that exceeds the limit receives HTTP 414.

### Downstream HTTP response size limits — 2.15.0

Set `http_max_response_size` for all subgraphs or Connector sources, with overrides by subgraph name or `subgraph.source` name. By default sizes are unlimited, and exceeding a configured limit aborts the streamed body read with GraphQL error code `SUBREQUEST_HTTP_ERROR`.

```yaml
limits:
  subgraph:
    all:
      http_max_response_size: 10MB
    subgraphs:
      products:
        http_max_response_size: 20MB
  connector:
    all:
      http_max_response_size: 5MB
    sources:
      products.rest:
        http_max_response_size: 10MB
```

Monitor limit violations with `apollo.router.limits.subgraph_response_size.exceeded` or `apollo.router.limits.connector_response_size.exceeded`. The corresponding span records `response_size_limit` on `apollo.subgraph.response.aborted` or `apollo.connector.response.aborted`.

### Multipart operation-body timeout — 2.15.0

Set `operation_body_timeout` to cap the time spent reading the `operations` field of a multipart upload, returning HTTP 504 with code `GATEWAY_TIMEOUT` on expiry. Leave it unset to use the overall Router timeout for this read.

```yaml
preview_file_uploads:
  enabled: true
  protocols:
    multipart:
      enabled: true
      limits:
        operation_body_timeout: 5s
```

### Client batch-size limit — 2.1.0

Set `batching.maximum_size` to cap the number of operations in a client batch. The Router rejects an oversized batch in full with HTTP 422 and GraphQL error code `BATCH_LIMIT_EXCEEDED`. Omitting the option leaves the operation count unchecked.

### Batching configuration defaults and validation — 2.15.0

The Router defaults `batching.mode` to `batch_http_link`, so YAML can omit `mode`. It rejects unknown fields under `batching.subgraph`.

## Subscription sharing and lifetime

### Self-hosted subscription requirements — 2.11.0

Self-hosted subscriptions are available on every GraphOS plan when the Router connects to GraphOS with an API key and a graph ref.

### Header exclusions for subscription deduplication — 2.3.0

Use `subscription.deduplication.ignored_headers` to exclude headers that can vary without changing the subscription's event data. Subscription deduplication defaults to enabled.

```yaml
subscription:
  enabled: true
  deduplication:
    ignored_headers:
      - x-transaction-id
```

### Subscription deduplication can ignore JWT claims — 2.15.0

Set `ignore_auth_context: true` only for subgraphs whose subscription events are independent of JWT claims, so clients with different claims can share an upstream subscription. The option defaults to `false` and can be set globally under `all` and overridden under `subgraphs`.

```yaml
subscription:
  deduplication:
    all:
      enabled: true
    subgraphs:
      stocks:
        ignore_auth_context: true
```

### Shared WebSocket subscription lifetime — 2.5.0

In WebSocket passthrough mode, a deduplicated subgraph subscription stays open until the last client using it disconnects.

### Maximum subscription lifetime — 2.15.0

Set `subscription.max_lifetime` to close subscriptions after a fixed duration with terminal error code `SUBSCRIPTION_MAX_LIFETIME_EXCEEDED`. Omit it for an unlimited lifetime.

```yaml
subscription:
  enabled: true
  max_lifetime: 10m
  mode:
    callback:
      public_url: "https://router.example.com/subscription/callback"
```

### Subscription reconnects after hot reload — 2.5.0

Once a reloaded schema or configuration is active, the Router closes existing subscriptions with `SUBSCRIPTION_SCHEMA_RELOAD` or `SUBSCRIPTION_CONFIG_RELOAD`, respectively. Clients can reconnect after either error to use the active schema and configuration.

## Subscription transport and error behavior

### WebSocket subscription handshake payloads — 2.4.0

The Router now returns valid GraphQL payloads during WebSocket subscription handshakes, including `data` where required.

### Multipart subscription errors — 2.6.0

Multipart HTTP subscriptions now preserve the distinction between GraphQL errors and fatal transport errors. A GraphQL error followed immediately by the end of the subgraph subscription is serialized as a GraphQL error.

### WebSocket connection errors without an ID — 2.7.0

A subgraph WebSocket `connection_error` message with a `payload` can omit `id`. The Router now forwards the underlying connection error to the subscribing client.

### Subscription event counting — 2.9.0

`apollo.router.operations.subscriptions.events` now counts each subscription event and excludes ping, pong, and close messages. A WebSocket ping before connection acknowledgment now receives a single pong.

### WebSocket trace propagation — 2.11.0

The Router injects trace propagation headers into the initial HTTP upgrade request for subgraph WebSocket connections. Propagation is limited to the handshake.

### UTF-8 WebSocket header values — 2.14.0

WebSocket connections now accept UTF-8 header values containing non-ASCII characters.

### Multipart subscriptions through API Gateway — 2.13.0

Set the REST API integration's response transfer mode to streaming to serve HTTP multipart subscriptions through API Gateway.

## Schema, manifest, and configuration reloads

### Remote supergraph reloads — router-v2-migration

Remove `--apollo-uplink-poll-interval` and `APOLLO_UPLINK_POLL_INTERVAL`. For periodic updates to a schema previously loaded with `--supergraph-urls` or `APOLLO_ROUTER_SUPERGRAPH_URLS`, periodically download it to a local file and configure the Router to hot-reload that file.

### Local persisted-query manifest reload — 2.1.0

Enable `persisted_queries.hot_reload` to watch local manifests and load changes while the Router runs. This setting works independently of `--hot-reload`.

```yaml
persisted_queries:
  enabled: true
  local_manifests:
    - ./persisted-query-manifest.json
  hot_reload: true
```

### OCI tag polling — 2.11.0

The Router polls tag-based OCI references such as `artifacts.apollographql.com/my-org/my-graph:prod` and reloads the artifact when the tag points to a new version. This works for generated variant tags and custom tags.

### HTTP registries for graph artifacts — 2.13.0

Allowlist registry hostnames to let the Router pull graph artifacts from those hosts over HTTP.

### Automatic reload retries — 2.15.0

After a failed reload, the Router continues serving the previous configuration and retries up to five times at 10-second intervals by default. Each new reload trigger resets the budget, and `max_retries` accepts `0` to disable retries or `null` for unlimited retries.

```yaml
reload:
  max_retries: 5
  retry_delay: 10s
```

## Persisted queries and safelisting

### Safelist enforcement logs — 2.3.0

Logs for unknown operations include `enforcement_skipped`. A value of `true` identifies an operation allowed through with enforcement skipped. A value of `false` means enforcement applied.

### Operation name on persisted-query misses — 2.4.0

For manifest-based persisted-query safelisting with automatic persisted queries disabled, a request with an unknown operation ID returns `PERSISTED_QUERY_NOT_IN_LIST`. If the request explicitly supplies `operationName`, the error includes it in `extensions.operation_name`.

### Client-scoped safelisting by operation body (2.16.1) — 2.16.0

Body-based safelist matching tries entries scoped to the request's reported client name before entries with no `clientName` scope. The reported client name is unauthenticated.
