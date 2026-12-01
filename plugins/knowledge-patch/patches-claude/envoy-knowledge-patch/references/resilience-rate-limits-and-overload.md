# Resilience, rate limits, and overload

## Rate-limit precedence and descriptor sources

### Descriptor precedence

(1.33.0) When the rate-limit filter specifies `rate_limits`, those rules generate descriptors in place of `VirtualHost.rate_limits` and `RouteAction.rate_limits`.

(1.36.0) `RateLimitPerRoute.rate_limits` takes precedence over the filter-level `rate_limits` when generating descriptors.

### Query-parameter rate-limit actions (1.33.0)

The `query_parameters` action derives rate-limit descriptors from query values in HTTP and Thrift, with configurable handling for absent parameters.

### Rate-limit descriptor formatting (1.37.0)

Rate-limit descriptor values can use substitution formatters to derive a value from the request.

### Rate-limit descriptor sources (1.38.0)

Rate-limit descriptors can use cluster and cluster-locality metadata. Use the `RemoteAddressMatch` action to build a descriptor from the downstream remote address using CIDR ranges. It supports inverted matches and formatter substitution.

### Rate-limit override sources (1.39.0)

Filter-level `rate_limits` and `RateLimitPerRoute` now honor `limit` overrides, including `dynamic_metadata`, alongside `hits_addend` on the same rule. To set a fixed descriptor limit, configure the new `limit.rate_limit` source.

```yaml
limit:
  rate_limit:
    requests_per_unit: 20
    unit: MINUTE
```

## Rate-limit costs and completion accounting

### Local rate-limit descriptor cost (1.33.0)

The local rate-limit filter supports `hits_addend` per descriptor to customize how many hits a request consumes.

### Stream-completion accounting

(1.33.0) Use `apply_on_stream_done` to charge the rate-limit budget based on request or response context when the stream completes.

(1.36.0) Descriptors generated via `apply_on_stream_done` can now use substitution formatters with stream-completion context.

### Rate-limit budget refunds (1.38.0)

Set `HitsAddend.is_negative_hits: true` to add hits back to the budget. `RateLimitDescriptor.is_negative_hits` applies the refund to a single descriptor.

## Rate-limit enforcement, errors, and headers

### Rate-limit runtime controls (1.34.0)

Use `filter_enabled` to control which requests the rate-limit filter checks and `filter_enforced` to control whether it enforces the result.

### Rate-limit service failure percentage (1.35.0)

Set the runtime fractional-percent setting `failure_mode_deny_percent` to control how often rate-limit service errors cause requests to be denied. It overrides `failure_mode_deny`.

### Authorization and rate-limit timeouts (1.38.0)

An explicit `timeout: 0s` now waits indefinitely in the HTTP external-authorization filter and the HTTP rate-limit filter. Set a positive duration to bound the call.

### Local rate-limit reset header (1.35.0)

When the local rate-limit filter rejects a request for exceeding its limit, it can report the reset time in `x-ratelimit-reset`.

### Rate-limit headers and local shadowing (1.38.0)

Use `x_ratelimit_option` to emit `x-ratelimit-*` headers per descriptor. The local rate-limit filter also supports shadow mode.

### Always-reject local rate-limit buckets (1.39.0)

Set `max_tokens: 0` in the default or per-descriptor token bucket to reject every request evaluated against it. This also works for wildcard descriptors and skips the 50 ms minimum fill interval check.

## Retries and bandwidth

### Async HTTP retry buffers (1.37.0)

The async HTTP client skips retries once its configured buffer limit is exceeded. Set `envoy.reloadable_features.http_async_client_retry_respect_buffer_limits: false` to restore retries in this case.

### Retry budget window (1.39.0)

Set the retry budget's `budget_interval` to include newly started requests in the budget for the duration of the interval. The default is `0ms`.

### Weighted HTTP bandwidth sharing (1.39.0)

The HTTP bandwidth share filter distributes local request and response bandwidth among tenants using configurable weights. Limits can be set per filter chain or per route.

### Adaptive concurrency minimum RTT (1.34.0)

Set `fixed_value` in the adaptive concurrency minimum RTT configuration to use a fixed minimum round-trip time.

## Connection shedding, buffering, and deadlines

### Connection-pool load shedding (1.35.0)

Enable `envoy.load_shed_points.connection_pool_new_connection` to prevent opening new upstream connections under overload. When it sheds load, pending downstream requests are canceled.

### HTTP/2 dispatch load shedding (1.36.0)

Configure the load shed point `envoy.load_shed_points.http2_server_go_away_and_close_on_dispatch` to send `GOAWAY` and close HTTP/2 connections while shedding load during server request dispatch. Sending `GOAWAY` at this shed point increments `http2.goaway_sent`.

### HTTP/2 load shedding and graceful GOAWAY (1.39.0)

The HTTP/2 dispatch load shed point now sends GOAWAY in two phases so active requests have a grace period before shutdown.

### Downstream stream-flush timeout (1.36.0)

Set `stream_flush_timeout` to tune downstream response flushing independently of `stream_idle_timeout`. Use the `HttpDownstreamStreamFlush` scaled timer to adjust it under overload.

### Connection buffer watermark timeout (1.38.0)

Set `per_connection_buffer_high_watermark_timeout` on a listener or cluster to close connections that stay above the buffer high watermark for the specified duration. The timeout is disabled by default.

### HTTP/3 idle connection overload action (1.38.0)

Activate `envoy.overload_actions.close_idle_http_connections` to trim idle downstream HTTP/3 connections under overload. In 1.38 this action applies only to HTTP/3.

### Overload and watchdog controls (2026-10-envoyproxy-envoy-release-notes)

New controls include TCP proxy load-shed points and a watchdog action that captures a backtrace.

### Circuit-breaker overflow metrics (1.38.0)

A request rejected on the active `max_requests` breaker increments `upstream_rq_active_overflow`. To also count that rejection in `upstream_rq_pending_overflow`, set `envoy.reloadable_features.skip_pending_overflow_count_on_active_rq` to `false`.

## Resource monitors and heap management

### Cgroup memory pressure (1.35.0)

The cgroup memory resource monitor calculates pressure from cgroup v1 or v2 memory usage and limits. Set `max_memory_bytes` to configure the memory limit used by the monitor.

### Overload pressure calculations (1.37.0)

The downstream-connections resource monitor now emits `pressure` and triggers configured actions. Enable `envoy.reloadable_features.fixed_heap_use_allocated` to compute fixed-heap pressure as currently allocated bytes divided by the configured maximum heap size.

### TCMalloc limits and shrinking (1.38.0)

`MemoryAllocatorManager` accepts `soft_memory_limit_bytes`, `max_per_cpu_cache_size_bytes`, and `max_unfreed_memory_bytes`. TCMalloc now runs its own background memory release, and `tcmalloc.released_by_timer` was removed.

Use `ShrinkHeapConfig` for `envoy.overload_actions.shrink_heap`. `timer_interval` defaults to `10s` with a minimum of `1s`. `max_unfreed_memory_bytes` defaults to 100 MB.

### CPU resource monitor on cgroup v2 (1.38.0)

The CPU utilization resource monitor now detects cgroup v1 and v2 automatically.

### Runtime-adjustable fixed heap limit (1.39.0)

Use `max_heap_size_bytes_runtime` on the overload manager's fixed heap monitor to override its limit through RTDS or `/runtime_modify`.
