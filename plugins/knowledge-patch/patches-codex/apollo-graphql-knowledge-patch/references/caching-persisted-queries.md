# Caching and Persisted Queries

## Response-cache setup and migration

### Redis-backed response caching

*Apollo Router; source batch: 2.8.0.*

Configure `preview_response_cache` with Redis on any plan to cache subgraph root-field fetches and individual entity representations using subgraph `Cache-Control` TTLs. Cache tags support targeted invalidation, and the cache debugger displays cache status, TTLs, and tags. [Setup guide](https://www.apollographql.com/docs/graphos/routing/performance/caching/response-caching/overview) · [Configuration renames for entity-cache migration](https://www.apollographql.com/docs/graphos/routing/performance/caching/response-caching/faq)

### Response-cache TTL configuration

*Apollo Router; source batch: 2.9.0.*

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

### Stable response-cache configuration

*Apollo Router; source batch: 2.10.0.*

Response caching is generally available. Use the top-level `response_cache` key in place of `preview_response_cache`.

### Redis requirements for response caching

*Apollo Router; source batch: 2.10.0.*

The Router checks Redis configuration and connects to Redis only when response caching is enabled. Each enabled subgraph cache needs Redis settings at startup, either inherited from `response_cache.subgraph.all` or supplied for that subgraph.

### Preview entity-cache deprecation

*Apollo Router; source batch: 2.16.0.*

The Router warns at startup when `apollo.preview_entity_cache` is enabled and will remove it in 3.0. Switch to `apollo.response_cache` with only one cache plugin enabled at a time.

## Cache keys and subgraph customization

### Entity cache keys and upgrade

*Apollo Router; source batch: 2.1.0.*

The entity cache now distinguishes entity keys from representation variable values, including values supplied for `@requires`. Plan for cache regeneration during the upgrade if you use distributed query-plan caching, because the cache key hashing changed. Version 2.1.3 fixes entity caching for types with multiple `@key` directives that use different fields.

### Entity cache freshness and upgrade

*Apollo Router; source batch: 2.8.0.*

The Router skips entity cache writes when the subgraph response's `Age` exceeds its `Cache-Control: max-age`. The upgrade changes entity cache keys, so expect a period of cache repopulation.

### Per-subgraph response cache keys

*Apollo Router; source batch: 2.9.0.*

The `apollo::response_cache::key` context entry accepts a `subgraphs` map. A matching entry takes precedence over the entire `all` value, so include any shared key data in each override that needs it.

```json
{
  "all": 1,
  "subgraphs": {
    "my_subgraph": { "locale": "be" }
  }
}
```

### Subgraph-stage response-cache customization

*Apollo Router; source batch: 2.10.0.*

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

### Interface-object cache keys

*Apollo Router; source batch: 2.10.0.*

Response caching now treats interface objects as entities and accepts them as cache keys.

### Nullable response-cache keys

*Apollo Router; source batch: 2.11.0.*

Response caching now supports entities whose `@key` includes nullable fields.

### Missing and nullable values in cache keys

*Apollo Router; source batch: 2.13.0.*

Response and entity cache keys now support omitted nullable fields and null list items, extending the earlier support for explicitly null fields.

### Response cache keys and TTL

*Apollo Router; source batch: 2.12.0.*

Schema updates generate new cache keys. A subgraph response with multiple root fields is cached as one unit, and the configured TTL applies when the response lacks `Cache-Control: max-age`.

## Cache-Control, TTLs, and bypass behavior

### Entity-cache response headers

*Apollo Router; source batch: 2.6.0.*

With subgraph entity caching enabled, the Router now normalizes the client-facing `Cache-Control` header even when a query makes a single uncached subgraph fetch. The normalized header uses `max-age` for freshness and strips `s-maxage`.

### GraphQL errors make cached responses `no-store`

*Apollo Router; source batch: 2.13.0.*

When the response cache plugin would set a merged `Cache-Control` header and the response contains any GraphQL errors, the plugin sets `Cache-Control: no-store`. This prevents intermediaries from caching partial responses with errors.

### Cache directives control reads and writes independently

*Apollo Router; source batch: 2.13.0.*

For the response and entity cache plugins, `no-store` permits cache hits and prevents writes. `no-cache` bypasses lookups and permits writes.

### Client-facing Cache-Control header

*Apollo Router; source batch: 2.15.0.*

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

### Cache bypass for entity fields

*Apollo Router; source batch: 2.15.0.*

With response or entity caching enabled, requests carrying `Cache-Control: no-cache` now resolve entity fields through the subgraph's `_entities` query and omit cache hit and miss telemetry.

### Response-cache Cache-Control handling

*Apollo Router; source batch: 2.16.0.*

The response cache accepts numeric `stale-if-error=N`, reads legacy boolean `stale-if-error` and `stale-while-revalidate` values from Redis, and expires entries with future creation times. It accepts `=` inside extension values, treats extension-only headers as `no-store`, permits caching with field-specific directives such as `no-cache="Authorization"`, keeps `s-maxage` separate from `max-age`, and emits `private` when both `public` and `private` are present.

## Response-cache invalidation

### Per-subgraph response-cache invalidation

*Apollo Router; source batch: 2.10.0.*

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

### Response-cache invalidation failures

*Apollo Router; source batch: 2.11.0.*

A failed response-cache invalidation now returns an error. The `apollo.router.operations.response_cache.invalidation.error` metric can increase after upgrading as more failures are surfaced.

### Strict invalidation payloads

*Apollo Router; source batch: 2.11.0.*

The response-cache invalidation endpoint returns HTTP 400 if the request payload contains an unknown field.

### Response-cache invalidation indexes

*Apollo Router; source batch: 2.16.0.*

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

## Redis connections and cluster behavior

### Redis connection heartbeats

*Apollo Router; source batch: 2.3.0.*

The Router's Redis clients send `PING` every 10 seconds.

### Clustered Redis read replicas

*Apollo Router; source batch: 2.10.0.*

The Router sends read-only commands to replica nodes in clustered Redis. This applies to every Redis-backed cache, including query-plan and response caches.

### Redis timeouts

*Apollo Router; source batch: 2.12.0.*

The Redis timeout and the threshold for reporting a connection as unresponsive both increase from 5 seconds to 10 seconds.

### Redis replica connections

*Apollo Router; source batch: 2.16.0.*

For clustered Redis, the Router now establishes connections to routable replicas upfront, restoring replica reads for clusters with even replica counts.

## Persisted queries and safelisting

### Local persisted-query manifest reload

*Apollo Router; source batch: 2.1.0.*

Enable `persisted_queries.hot_reload` to watch local manifests and load changes while the Router runs. This setting works independently of `--hot-reload`.

```yaml
persisted_queries:
  enabled: true
  local_manifests:
    - ./persisted-query-manifest.json
  hot_reload: true
```

### Local manifest key deprecation

*Apollo Router; source batch: 2.16.0.*

Rename `persisted_queries.experimental_local_manifests` to `persisted_queries.local_manifests`. Router 2.x still migrates the old key and warns at startup, and 3.x removes it.

### Safelist enforcement logs

*Apollo Router; source batch: 2.3.0.*

Logs for unknown operations include `enforcement_skipped`. A value of `true` identifies an operation allowed through with enforcement skipped. A value of `false` means enforcement applied.

### Operation name on persisted-query misses

*Apollo Router; source batch: 2.4.0.*

For manifest-based persisted-query safelisting with automatic persisted queries disabled, a request with an unknown operation ID returns `PERSISTED_QUERY_NOT_IN_LIST`. If the request explicitly supplies `operationName`, the error includes it in `extensions.operation_name`.

### Client-scoped safelisting by operation body (2.16.1)

*Apollo Router; source batch: 2.16.0.*

Body-based safelist matching tries entries scoped to the request's reported client name before entries with no `clientName` scope. The reported client name is unauthenticated.
