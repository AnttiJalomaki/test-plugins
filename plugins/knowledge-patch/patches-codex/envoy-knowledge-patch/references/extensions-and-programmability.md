# Extensions and programmability

Batch attributions qualify the guidance below. Later changes to defaults, APIs, and runtime controls are recorded alongside the related topics. Retired controls are also collected in [Upgrade and compatibility](upgrade-and-compatibility.md).

## Wasm lifecycle, identity, and routing

### Wasm route cache (1.33.0)

With a Wasm ABI newer than `0.2.1`, modifying request headers leaves the cached route in use. Call the `clear_route_cache` foreign function when those changes require a fresh route lookup.

### Wasm xDS properties (1.33.0)

Migrate `get_property` calls for the removed deprecated xDS attributes to their replacements under `xds`.

### Wasm VM recovery (1.33.0)

The default Wasm `failure_policy` is now `FAIL_RELOAD`, which reloads VMs after runtime errors.

### Go Wasm plugins (1.33.0)

Plugins built with `github.com/proxy-wasm/proxy-wasm-go-sdk` are supported when compiled with Go 1.24 or newer.

### Stopping iteration in Wasm header callbacks (1.35.0)

Enable `allow_on_headers_stop_iteration` to let Wasm plugins return `StopIteration` from `onRequestHeader` or `onResponseHeader`.

### Wasm plugin identity (1.39.0)

Downstream HTTP and network filters with identical Wasm plugin configuration can now share a plugin instance across listeners with different metadata. Use distinct plugin names, root IDs, or VM IDs to retain separate instances.

### Upstream Wasm metric scope (1.39.0)

Upstream HTTP Wasm metrics now use the server root scope, so `cluster.<cluster_name>.wasmcustom.foo` becomes `wasmcustom.foo` in `/stats` and exports as `foo` without the cluster label in Prometheus. Set `envoy.reloadable_features.upstream_wasm_filter_uses_root_scope` to `false` to retain cluster scoping.

### Wasm stats sink middleware (1.39.0)

Use the contrib extension `envoy.stat_sinks.wasm_filter` with `WasmFilterStatsSinkConfig` to run a Wasm plugin before an inner stats sink. The plugin can filter metrics and histograms, set global tags, rename metrics, and inject counters or gauges.

## Lua metadata, routing, state, and draining

### Upstream Lua and credential injection (1.34.0)

The Lua and credential injector filters can run in upstream HTTP filter chains.

### Lua route-cache controls (1.34.0)

Use the Lua filter’s `clear_route_cache` setting to control automatic route-cache clearing. After changing a routing header, a script can explicitly request a new route lookup by calling `clearRouteCache()` on its request handle.

```lua
function envoy_on_request(handle)
  handle:headers():replace(":authority", "backend.example")
  handle:clearRouteCache()
end
```

### Lua route metadata lookup (1.35.0)

`handle:metadata()` now tries the filter’s configured name first, then falls back to `envoy.filters.http.lua`. This lets named Lua filter instances use distinct route metadata.

### Lua filter context (1.35.0)

Use `handle:filterContext()` in a Lua callback to read the context configured for that filter.

### Lua typed dynamic metadata (1.35.0)

Call `handle:streamInfo():dynamicTypedMetadata("example.http")` for typed metadata in an HTTP filter namespace, or `handle:connectionStreamInfo():dynamicTypedMetadata("example.connection")` for a network filter namespace.

### Lua filter-state access (1.36.0)

Call `handle:streamInfo():filterState()` to access filter-state objects from Lua. Scripts can retrieve string, boolean, and numeric values through this API.

### Lua virtual-host and route metadata (1.36.0)

`handle:virtualHost():metadata()` and `handle:route():metadata()` read metadata scoped to the Lua filter’s configured name from the selected virtual host and route, respectively.

### Lua connection draining and Wasm context (1.37.0)

Call `handle:streamInfo():drainConnectionUponCompletion()` to mark a connection for draining. It sets `Connection: close` for HTTP/1.1 and sends `GOAWAY` for HTTP/2 or HTTP/3. Wasm foreign functions now run on the effective context when an SDK sets it. Set `envoy.reloadable_features.wasm_use_effective_ctx_for_foreign_functions: false` for the previous context selection.

### Lua metrics and writable filter state (1.38.0)

Use `handle:streamInfo():stats()` to record counters, gauges, and histograms. Use `handle:streamInfo():filterState():set(...)` to create and store a typed object using a registered factory.

## Go HTTP filter cleanup

### Go HTTP filter config cleanup (1.34.0)

Implement the `Destroy()` method of `github.com/envoyproxy/envoy/contrib/golang/common/go/api.Config` to run plugin cleanup when a configuration instance is deleted.

## Dynamic-module loading and compatibility

### Dynamic modules (1.34.0)

The proxy can load shared-library extensions at runtime.

### Dynamic-module extension types and loading (1.37.0)

Dynamic modules can implement network filters, TCP and UDP listener filters, access loggers, and bootstrap extensions. Bootstrap modules can run initialization at server startup and on each worker. Set `load_globally: true` for global symbol visibility. Name-based loading checks `ENVOY_DYNAMIC_MODULES_SEARCH_PATH`, or the current working directory when the variable is unset, before standard library search paths.

### Dynamic-module sources (1.38.0)

Set `DynamicModuleConfig.module.local.filename` to load a binary by absolute path.

```yaml
module:
  local:
    filename: /opt/envoy/modules/example.so
```

`module.remote` fetches an HTTP binary with SHA-256 verification and reuses cached files by digest. A failed fetch during listener initialization leaves the filter uninstalled, allowing traffic through. Use `nack_on_cache_miss` for ECDS or per-route configurations to reject an uncached update and start the fetch in the background.

### Dynamic-module SDK compatibility (1.38.0)

Extended ABI forward compatibility lets a binary from the next release load modules built with the 1.38 SDK. `google.protobuf.Struct` configuration is now passed as a JSON string by all dynamic-module factories. The `cluster_lb_async_host_selection_complete` ABI takes `details` as `envoy_dynamic_module_type_module_buffer`.

### Dynamic-module Rust registration and panic handling (1.38.0)

`declare_all_init_functions!` can register a combination of HTTP, network, TCP and UDP listener, and bootstrap extensions. Its `access_logger:` arm can dispatch by `logger_name` to multiple `AccessLoggerConfig` implementations. Wrap Rust callbacks in `CatchUnwind` to convert panics into fail-closed request, stream, or connection errors.

### Dynamic-module Rust buffer ownership (1.39.0)

Load balancer, listener, and network filter Rust getters now return borrowed `EnvoyBuffer` values. Copy the data before storing it beyond the lifetime of the borrowed buffer.

### Rust dynamic-module HTTP hooks (2026-10-envoyproxy-envoy-release-notes)

The Rust SDK's `HttpFilter` hooks switch from `&mut self` to `&self` in 1.40.0. Update hook signatures and give mutable per-stream state interior mutability.

### Dynamic-module loading diagnostics (1.39.0)

Watch the server-wide `dynamic_modules.module_load_error` and `dynamic_modules.config_init_error` counters, grouped by `config_name`, for load and configuration failures. The HTTP filter additionally emits `dynamic_modules.remote_fetch_error` and `dynamic_modules.per_route_config_error`.

## Dynamic-module extension points

### Dynamic-module extension types (1.38.0)

Dynamic modules can implement tracers, custom clusters, load-balancing policies, input matchers, TLS certificate validators, and the HTTP-to-TCP upstream bridge `envoy.upstreams.http.dynamic_modules`. Certificate validators can read and write connection filter-state strings during verification.

### Dynamic-module extension points (2026-10-envoyproxy-envoy-release-notes)

Dynamic modules can implement cluster and route specifiers, header formatters, early header mutation, TLS handshakers, transport-socket relays, config validators, and downstream STARTTLS.

### Dynamic-module formatters (1.39.0)

`envoy.formatter.dynamic_modules` adds custom `%COMMAND%` operators for access logs and header formatting. Use the Rust SDK's `formatter:` arm of `declare_all_init_functions!` to register operators with access to headers, trailers, stream attributes, dynamic metadata, local reply bodies, and access log type.

### Dynamic-module transport sockets (1.39.0)

Use `envoy.transport_sockets.dynamic_modules` on a listener or upstream cluster for module-owned connection I/O, including STARTTLS negotiation. The Rust SDK exposes `TransportSocket`, with raw socket I/O available through `io_read` and `io_write`.

### Dynamic-module active health checking (1.39.0)

Use `envoy.health_checkers.dynamic_modules` with `DynamicModuleHealthCheck` to run custom checks on standard per-host timers and health thresholds. The Rust SDK's `HealthCheckerConfig` and `HealthCheckerSession` report results through a thread-safe reporter.

### Dynamic-module stats sinks (1.39.0)

`envoy.stat_sinks.dynamic_modules` exposes counter, gauge, and text readout snapshots at flush and callbacks for histogram observations through the Rust and Go `StatSink` interface. Modules can aggregate off the main thread and publish the result as gauges.

## Dynamic-module callbacks and shared state

### Dynamic-module ABI additions (1.37.0)

The HTTP ABI now supports manipulating streamed request and response bodies, adding headers, and obtaining body sizes. Use `start_http_stream` for an upstream callout that sends data and trailers incrementally and receives headers, data, and trailers via callbacks. The HTTP filter configuration scheduler can dispatch asynchronous work to the main thread.

### Dynamic-module bootstrap lifecycle (1.38.0)

A bootstrap dynamic module blocks readiness until it calls `signal_init_complete`. Bootstrap extensions can register admin handlers and timers, publish metrics, and handle drain and shutdown. Set `enable_listener_lifecycle` to receive `on_listener_add_or_update` and `on_listener_removal` events.

### Dynamic-module custom cluster and load balancer callbacks (1.38.0)

Custom clusters can implement `on_server_initialized`, `on_drain_started`, and `on_shutdown`. Dynamic load balancers can track cluster membership with `on_host_membership_update` and `get_member_update_host_address`, query health with `get_host_health_by_address`, and define and update their own counters, gauges, and histograms.

### Dynamic-module network and listener callbacks (1.38.0)

Network filter buffers remain available after `on_read` and `on_write`, including from `on_scheduled`. Network filters can query cluster host counts with `envoy_dynamic_module_callback_network_filter_get_cluster_host_count`, control reads with `read_disable`, and configure half-close with `enable_half_close`. They can use `get_buffer_limit` and `set_buffer_limits` for buffer limits and `above_high_watermark` to inspect watermark state. HTTP and network modules can use registered object factories for typed filter state.

Listener modules can use `write_to_socket` and `close_socket` for protocol negotiation, inspect socket and TLS properties such as SNI, JA4, and certificate SANs, and call `send_http_callout` to make an upstream HTTP request. The result arrives at `on_listener_filter_http_callout_done`.

### Dynamic-module load balancer request state (1.39.0)

During host selection, the Rust SDK's `ClusterLbContext` can read per-host counters and gauges with `get_host_stat` and read or set byte and typed filter state. Writes through `set_filter_state_bytes` or `set_filter_state_typed` live for the filter chain, and `set_dynamic_metadata_number` and `set_dynamic_metadata_string` annotate the current request.

### Dynamic-module worker state (1.39.0)

Use `EnvoyCluster::run_on_all_workers` and `Cluster::on_worker_event` to publish state to workers. The Rust `EnvoyClusterWorkerSlotExt` trait provides `worker_slot_set<T>(Arc<T>)` and `worker_slot_get<T>() -> Option<Arc<T>>` for worker-local payloads.

### Built-in host selection for dynamic-module clusters (2026-10-envoyproxy-envoy-release-notes)

A dynamic-module cluster can delegate host selection to `ROUND_ROBIN`, `LEAST_REQUEST`, `RANDOM`, `RING_HASH`, or `MAGLEV`.

### Dynamic-module callbacks and loading (2026-10-envoyproxy-envoy-release-notes)

Module APIs now include typed metadata reads and writes, runtime lookups, tracing spans across hooks, stream timing, and accessors for upstream attempts and peer addresses. The Go SDK exposes stats and the log level, and the loader resolves symbols eagerly with `RTLD_NOW` and logs load failures.

## Dynamic-module metrics and logging

### Dynamic-module logging (1.36.0)

Dynamic modules can log under `dynamic_modules` through the logging ABI, using functions such as `envoy_log_info` in the Rust SDK.

### Dynamic-module metrics and shared registries (1.38.0)

Set `DynamicModuleConfig.metrics_namespace` to determine the Prometheus prefix, such as `envoy_myapp_requests_total`. `envoy.reloadable_features.dynamic_modules_strip_custom_stat_prefix: true` restores the old prefix stripping.

Modules can share data process-wide or register and resolve named functions via `envoy_dynamic_module_callback_register_function` and `envoy_dynamic_module_callback_get_function`.

### Dynamic-module background metrics (1.39.0)

Dynamic modules can record counters, gauges, and histograms from the config context outside request and connection callbacks. This is available for HTTP filters in the C++, Go, and Rust SDKs, network and listener filters in Go and Rust, and UDP listener filters and access loggers in Rust.

## Filter state, CEL, and HTTP extension APIs

### IP ranges in filter-state matches (1.33.0)

Use `FilterStateMatcher.ip_range` to interpret a filter-state object as an IP address and match it against a list of CIDR ranges. The underlying matcher is `AddressMatcher`.

### CEL request and virtual-host attributes (1.33.0)

`upstream.request_attempt_count` reports upstream attempts, and `upstream.cx_pool_ready_duration` measures from upstream request creation to connection pool readiness. `xds.virtual_host_name` and `xds.virtual_host_metadata` expose the selected virtual host.

### CEL extensions and upstream locality (1.34.0)

CEL expressions can use the regex functions `re.extract`, `re.capture`, and `re.captureN`. The `upstream.locality` attribute exposes the selected upstream locality.

### CEL evaluation options (1.37.0)

Use `cel_config` on RBAC policies and CEL access-log filters to configure string conversion, concatenation, and extensions such as `replace()` and `split()` per expression. Request and response header byte counts are also available as attributes.

### Filter state timing and field matching (1.38.0)

Listener filters can populate filter state. In the network `set_filter_state` filter, use `on_downstream_data` to set state on receipt of the initial downstream data. In the HTTP `set_filter_state` filter, set `clear_route_cache: true` if route selection depends on the state it writes.

Set `FilterStateInput.field` to match a named field on a typed object, such as a PROXY protocol TLV stored in filter state. This invokes the object's `getField()` method.

### HTTP extension ownership and rate limiter (1.38.0)

HTTP filter callbacks and stream info now return `OptRef<const T>` from `route()`, `clusterInfo()`, and `virtualHost()`. Use `routeSharedPtr()`, `clusterInfoSharedPtr()`, and `virtualHostSharedPtr()` when the caller must retain ownership.

`StreamRateLimiter` now takes an initialized `TokenBucket` and drops the `max_buffered_data` and `TimeSource&` constructor arguments. Use `StreamRateLimiter::simpleTokenBucket(limit_kbps, time_source)` to migrate constructor calls that passed `max_buffered_data`. When supplying an existing bucket, call `maybeReset` if needed to reproduce its previous initialization. `write_stats_cb` now receives a `uint64_t` buffered byte count.

## Istio contrib extensions

### Istio contrib extensions (1.37.0)

The extensions formerly maintained in `istio/proxy` are now in Envoy's contrib directory.

### Istio peer metadata label precedence (2026-10-envoyproxy-envoy-release-notes)

Versions 1.39.5 and 1.40.1 again prefer a peer's `app` and `version` labels for source and destination telemetry. Fall back to `app.kubernetes.io/name` and `app.kubernetes.io/version`, respectively, when the corresponding short label is absent or empty.
