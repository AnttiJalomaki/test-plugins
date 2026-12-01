# HTTP, routing, and filters

Batch attributions qualify the guidance below. Later changes to defaults, APIs, and runtime controls are recorded alongside the related topics. Retired controls are also collected in [Upgrade and compatibility](upgrade-and-compatibility.md).

## Internal addresses and HTTP protocol behavior

### Internal address classification (1.33.0)

RFC1918 source addresses now require explicit `internal_address_config` to be treated as internal. The temporary compatibility setting is `envoy.reloadable_features.explicit_internal_address_config: false`.

### HTTP/1 request separators (1.34.0)

The Balsa HTTP/1 parser accepts an empty line ahead of a request line. Set `envoy.reloadable_features.http1_balsa_allow_cr_or_lf_at_request_start: false` to restore the previous behavior temporarily.

### HTTP/1.1 Upgrade exclusions (1.34.0)

Use `ignore_http_11_upgrade` to ignore Upgrade values that match any configured string matcher.

```yaml
ignore_http_11_upgrade:
  - exact: h2c
```

### Strict HTTP/1 chunk parsing (1.38.0)

Set `envoy.reloadable_features.strict_chunk_parsing` to `true` to enable strict parsing of chunked encoding. The guard defaults to `false`.

### Configured HTTP Keep-Alive response headers (1.38.0)

`Keep-Alive` added through `response_headers_to_add` now survives HTTP connection manager sanitization. The router strips the upstream value before applying the configured headers. The runtime guard is `envoy.reloadable_features.preserve_downstream_keepalive`.

### HTTP QUERY method (2026-10-envoyproxy-envoy-release-notes)

Envoy 1.40.0 accepts the RFC 10008 `QUERY` method over HTTP/1. A `QUERY` request must include `Content-Type` on every HTTP version.

### Local replies after informational responses (1.33.0)

Local replies traverse the HTTP filter chain after a `1xx` response has gone to the client. The temporary fallback is `envoy.reloadable_features.local_reply_traverses_filter_chain_after_1xx: false`.

### HTTP/2 reset callbacks (1.33.0)

Sending an HTTP/2 `RST_STREAM` now propagates codec reset events. The temporary fallback is `envoy.reloadable_features.http2_propagate_reset_events: false`.

### HTTP reset defaults (1.37.0)

The default reset code is `INTERNAL_ERROR`. Envoy also stops propagating the upstream protocol error reason in downstream resets. Set `envoy.reloadable_features.reset_with_error: false` to restore `NO_ERROR` or `envoy.reloadable_features.reset_ignore_upstream_reason: false` to restore propagation of the upstream reason.

### HTTP/2 codec default (1.34.0)

`envoy.reloadable_features.http2_use_oghttp2` defaults to `true`.

### HTTP/2 defaults (1.36.0)

The defaults are now `max_concurrent_streams: 1024`, `initial_stream_window_size: 16777216` (16 MiB), and `initial_connection_window_size: 25165824` (24 MiB). Set `envoy.reloadable_features.safe_http2_options: false` to temporarily restore the previous defaults.

### HTTP/2 metadata limit (1.34.0)

Set `max_metadata_size` in HTTP/2 protocol options to configure the metadata size limit.

### HTTP/2 encoded header field limit (1.38.0)

Set `max_header_field_size_kb` in the HTTP/2 protocol options to change the 64 KiB default limit on a single HPACK-encoded header field on the wire.

### HTTP/2 header and cookie limits (1.39.0)

HTTP/2 now counts cookies toward `max_headers_count` and includes their uncompressed size in `mutable_max_request_headers_kb`, resetting streams that exceed the header-list limit. Use `envoy.reloadable_features.http2_max_cookies_size_in_kb` to set a separate cap on the reassembled cookie header, which is unlimited by default.

### HTTP/2 reset rate limit (1.39.0)

For downstream connections handled by nghttp2, set `Http2ProtocolOptions.stream_reset_burst` and `stream_reset_rate` to tune the RST_STREAM token bucket. The defaults are a burst of 1,000 resets and a sustained rate of 33 per second.

### HTTP/3 QPACK control (1.34.0)

Set `Http3ProtocolOptions.disable_qpack: true` to try the experimental mode with QPACK compression disabled.

### HTTP/3 pseudo-header validation (1.35.0)

HTTP/3 pseudo-headers are now validated. Set `envoy.restart_features.validate_http3_pseudo_headers: false` to disable the new check.

### HTTP/3 connection-level flow control (1.35.0)

Set `disable_connection_flow_control_for_streams: true` in HTTP/3 protocol options to try the experimental mode that lets individual streams make progress without a shared connection-level flow-control limit.

### WebSocket handshake responses (1.36.0)

WebSocket upgrade responses in the `4xx` and `5xx` ranges now traverse the HTTP filter chain, and the upgrade handshake honors route and per-try timeouts. Disable the changes individually with `envoy.reloadable_features.websocket_allow_4xx_5xx_through_filter_chain: false` and `envoy.reloadable_features.websocket_enable_timeout_on_upgrade_response: false`.

### WebSocket failure response headers (1.39.0)

Set `envoy.reloadable_features.strip_upgrade_header_on_failed_websocket_upgrades` to `true` to remove `Upgrade` and `Connection: upgrade` from failed WebSocket handshakes.

### Upstream transport failure details (1.39.0)

Downstream HTTP response bodies now omit upstream transport failure reasons by default. Use `%UPSTREAM_TRANSPORT_FAILURE_REASON%` in access logs to diagnose them.

### Early CONNECT data (1.37.0)

Set `reject_connect_request_early_data: true` in the router HTTP filter configuration to reject CONNECT requests that send data before the `200` response. Rejection is opt-in. Migrate overrides of the removed `envoy.reloadable_features.reject_early_connect_data` runtime guard to this field.

### Router-enforced gRPC deadlines (1.38.0)

Set `envoy.reloadable_features.grpc_timeout_returns_deadline_exceeded` to `true` to get `DEADLINE_EXCEEDED` (status `4`) when the router enforces a gRPC request timeout. With the default guard setting these timeouts still return `UNAVAILABLE` (status `14`).

## Route matching and cluster selection

### Prefix-map fallback after a subtree miss (1.35.0)

A `prefix_match_map` tries shorter matching prefixes when a longer match leads to a subtree that produces no action. Set `envoy.reloadable_features.prefix_map_matcher_resume_after_subtree_miss: false` for temporary compatibility, or give each subtree a 404 `on_no_match` action to make the miss terminal in configuration.

### Query parameter absence matching (1.34.0)

A route query-parameter matcher with `present_match: false` now matches when the parameter is absent.

### Router filter-state matching (1.34.0)

The router’s matcher can use filter state as a match input.

### Repeated values in HeaderMatcher (1.39.0)

`HeaderMatcher` now checks each separate entry for a repeated header, so an exact matcher for `b` matches separate `x-label: a` and `x-label: b` entries. A single `x-label: a,b` entry is one value, and CEL and generic header match inputs continue to read comma-concatenated values.

### URL-template wildcard matching (1.35.0)

The URL-template `*` and `**` operators now match a literal asterisk in the path. Set `envoy.reloadable_features.uri_template_match_on_asterisk: false` to restore the previous matching behavior temporarily.

### URI templates with mixed segments (1.39.0)

URI templates can capture part of a path segment alongside literal prefixes or suffixes. For example, `/api/v{version}/users/{id}.json` captures `2` and `42` in `/api/v2/users/42.json`. `envoy.reloadable_features.uri_template_mixed_variable_literals` defaults to enabled.

### Virtual host and cookie routing (1.37.0)

Set `RouteConfiguration.vhost_header` to select the virtual host using a different request header. Use `cookies` in the route match to match individual cookies directly.

### Matcher-based cluster selection (1.35.0)

Use the matcher-based cluster specifier plugin to choose the router’s upstream cluster through a matcher tree.

### Route specifiers after matching (2026-10-envoyproxy-envoy-release-notes)

Configure `route_specifiers` at the route configuration, virtual-host, or route level to refine, drop, or synthesize the matched route. New extensions include a dynamic-module route specifier and a priority-group cluster specifier.

### Refreshing the route cluster (1.35.0)

HTTP stream filters can call `refreshRouteCluster()` on their callbacks to refresh the upstream cluster while keeping the cached route.

### Refreshing clusters on retry (1.39.0)

Set `refresh_cluster_on_retry` on a retry policy to rerun route cluster selection before a retry. On weighted routes, `refreshRouteCluster()` avoids clusters already tried by the request until the pool is exhausted, then resets the selection pool.

### Hashing across weighted clusters (1.36.0)

Set `weighted_clusters.use_hash_policy: true` in a route action to use its `hash_policy` for weighted-cluster selection. Requests with the same hash then select the same cluster for a given weight configuration.

```yaml
route:
  hash_policy:
    - header:
        header_name: x-session-id
  weighted_clusters:
    use_hash_policy: true
    clusters:
      - name: stable
        weight: 90
      - name: canary
        weight: 10
```

## Rewriting, mutation, and local responses

### Original Host header recording (1.35.0)

The `x-envoy-original-host` header records the Host value before the router rewrites it.

### Router local-response headers (1.35.0)

The router now applies `response_headers_to_add` and `response_headers_to_remove` to local responses it generates.

### Route rewrite formatters (1.37.0)

Use `RouteAction.host_rewrite` and `RouteAction.path_rewrite` for substitution-formatted host and path rewrites. Router-generated headers are also available in `request_headers_to_add` on the first attempt, for example through `%REQ(x-envoy-attempt-count)%`.

### HTTP trailer mutations (1.35.0)

The Header Mutation filter can add or remove request and response trailers through `request_trailers_mutations` and `response_trailers_mutations`.

### Header removal by name matcher (1.36.0)

Use `remove_on_match` in a header mutation to remove all headers whose keys match the supplied pattern.

### Query mutation encoding and repeated RBAC headers (1.38.0)

Query values inserted by `query_parameter_mutations` are now URL-encoded, including formatter output. The runtime guard is `envoy.reloadable_features.header_mutation_url_encode_query_params`. With `envoy.reloadable_features.rbac_match_headers_individually` enabled, RBAC header matching evaluates repeated values individually.

### Direct response body formatting (1.37.0)

Set `DirectResponseAction.body_format` to generate a direct response body using substitution formatting.

### Redirect path formatting (1.39.0)

Set `RedirectAction.path_rewrite` to construct a redirect path with substitution format specifiers or CEL. It also works in a custom response redirect policy.

### Request properties in custom response matching (1.39.0)

The custom response filter can match request properties alongside response status and headers. For example, match the request `Accept` header when selecting a custom error body.

### Response-path matching (1.38.0)

A local reply matcher input returns `true` for proxy-generated replies and `false` for upstream responses, so `custom_response` can target local errors. CEL matches that read response data during request evaluation now run again once that data is available. Set `envoy.reloadable_features.enable_cel_response_path_matching` to `false` to disable reevaluation.

## Mirroring and cluster-level policies

### Streaming request shadows (1.33.0)

Shadow requests now stream alongside the primary request, so bodies larger than the buffer limit can be shadowed and shadows can start before a later client cancellation. Set `envoy.reloadable_features.streaming_shadow: false` to restore buffered shadowing temporarily.

### Mirror request header mutations (1.36.0)

Use `request_headers_mutations` to modify headers on mirrored requests and `host_rewrite_literal` in `request_mirror_policies` to set the mirror request’s Host header.

### Cluster-level HTTP routing policies (1.37.0)

Set `request_mirror_policies`, `retry_policy`, or `hash_policy` in a cluster's upstream `HttpProtocolOptions` to configure the corresponding policy at cluster scope. Cluster-level mirroring takes precedence over route-level mirroring.

## Request buffering, deadlines, and stream limits

### Request buffer limits (1.37.0)

The route body buffer limit now takes effect as soon as the route matches, so it applies to buffering by filters before the router. A configured per-route request buffer limit takes precedence over the virtual host limit.

### Router request buffering (1.36.0)

Set `request_body_buffer_limit` to allow router request-body buffering beyond the connection buffer limit.

### Async HTTP retry buffers (1.37.0)

The async HTTP client skips retries once its configured buffer limit is exceeded. Set `envoy.reloadable_features.http_async_client_retry_respect_buffer_limits: false` to restore retries in this case.

### Downstream stream-flush timeout (1.36.0)

Set `stream_flush_timeout` to tune downstream response flushing independently of `stream_idle_timeout`. Use the `HttpDownstreamStreamFlush` scaled timer to adjust it under overload.

### HTTP body size limits (2026-10-envoyproxy-envoy-release-notes)

A dedicated HTTP filter can enforce a body size limit.

## On-demand routing

### On-demand routing with request bodies (1.37.0)

Enable `envoy.reloadable_features.on_demand_track_end_stream` to let the on-demand filter recreate a stream when its request body is fully read.

### On-demand CDS stream reuse (1.38.0)

After on-demand CDS succeeds, the HTTP on-demand filter resumes the existing stream so earlier filters execute once. Set `envoy.reloadable_features.on_demand_cluster_no_recreate_stream` to `false` to restore the internal redirect.

## Stateful sessions

### Stateful-session header envelopes (1.35.0)

Use envelope `mode` in the stateful-session header extension to retain the existing upstream session header value.

### Stateful-session cookie attributes (1.35.0)

The cookie-based stateful-session extension accepts attributes for the session cookie.

### Stateful-session statistics (1.36.0)

The stateful-session filter reports override-routing outcomes under `http.<stat_prefix>.stateful_session.`. Set the filter’s own `stat_prefix` to insert an instance-specific segment after `stateful_session`.

### Stateful-session status with a missing destination (1.38.0)

For strict sessions, set `status_on_strict_destination_not_found` to override the default `503` when the requested endpoint is absent. An existing unhealthy endpoint follows the usual health handling.

## Filter composition and response transformation

### Composite filter chains (1.37.0)

A composite match action can run multiple filters via `ExecuteFilterAction.filter_chain`. Define reusable chains in `Composite.named_filter_chains` and refer to them by `ExecuteFilterAction.filter_chain_name`. Per-route matching also works with `HttpResponseHeaderMatchInput` and `HttpResponseTrailerMatchInput`.

### Route-selected HTTP subchains (1.39.0)

The HTTP filter chain filter can install multiple subchains at one position in the main filter chain. Configure the filter per route to select the applicable subchain.

### Transform HTTP filter (1.37.0)

The transform filter can modify request and response bodies at any position in the HTTP filter chain. It can refresh the route based on request body attributes.

### HTTP file server (1.38.0)

The `file_server` HTTP filter can serve responses from files on the local filesystem.

## Compression and bandwidth

### Compression exclusions by status (1.34.0)

Set `uncompressible_response_codes` in the compressor filter to skip compression for the listed response status codes.

### Per-route compression libraries (1.36.0)

Set `compressor_library` in the compressor’s per-route configuration to choose a different compression library or library settings for that route.

### Compression result header (1.36.0)

Set `status_header_enabled: true` on the compressor filter to emit `x-envoy-compression-status`, which reports compression or the reason it was skipped. Enabling the header also changes the order in which the filter checks compression eligibility.

### ETags on compressed responses (1.38.0)

Set `weaken_etag_on_compress` to keep a strong response ETag as a weak `W/` ETag after compression. It takes precedence over `disable_on_etag_header`, and strong ETag stripping now also removes two-character strong values.

```yaml
response_direction_config:
  weaken_etag_on_compress: true
```

### Weighted HTTP bandwidth sharing (1.39.0)

The HTTP bandwidth share filter distributes local request and response bandwidth among tenants using configurable weights. Limits can be set per filter chain or per route.

## External processor transport and streaming

### External processing over HTTP (1.33.0)

The external-processing filter can now exchange HTTP messages with its processor as an alternative to gRPC.

### Full-duplex external-processing bodies (1.34.0)

Select `FULL_DUPLEX_STREAMED` as the body mode in `ext_proc`’s `processing_mode` to use full-duplex body streaming.

### External-processing gRPC shutdown (1.34.0)

Set `envoy.reloadable_features.ext_proc_graceful_grpc_close: true` to have the client half-close the gRPC stream and wait for the processor to half-close. `envoy.filters.http.ext_proc.remote_close_timeout_milliseconds` sets the wait, which defaults to 1000 ms.

### External processing stream lifetime (1.37.0)

HTTP ext-proc closes its gRPC stream once it detects that no work remains. `BUFFERED` and `BUFFERED_PARTIAL` still close at filter destruction. Set `envoy.reloadable_features.ext_proc_stream_close_optimization: false` to restore the previous close timing.

### External processing of local replies (1.34.0)

`ext_proc` skips local replies when deciding which responses to send to the processor.

### Chaining external processors (1.38.0)

An HTTP filter chain can now contain two `ext_proc` filters. Set `envoy.reloadable_features.ext_proc_inject_data_with_state_update` to `false` to restore the old behavior. Use `allow_content_length_header: true` to preserve the original `Content-Length` or let the processor change it.

### Network external processing stream control (1.39.0)

The processor can set `ProcessingResponse.close_stream_to_ext_proc_server` to close the gRPC stream so subsequent data bypasses processing. Use `receiving_namespaces` on the filter to accept untyped dynamic metadata from the processor.

## External processor modes, context, and extension APIs

### External-processing mode overrides (1.34.0)

An unset or `DEFAULT` header or trailer mode in `mode_override` inherits the configured mode. Envoy ignores `request_header_mode` when comparing an override with `allowed_override_modes`.

### External-processing response in filter state (1.34.0)

The external-processing response extension can save the processor’s response in filter state before the remaining filters run.

### External-processing request modifiers (1.36.0)

Use the `ProcessingRequestModifier` extension interface to change a `ProcessingRequest` before it is sent to the processor, for example to rename metadata keys. Routes can override the modifier.

### External processing responses and context (1.37.0)

A processor can stream a local reply with `StreamedImmediateResponse`. HTTP ext-proc can forward cluster metadata, and `MappedAttributeBuilder` can remap response attributes as well as request attributes.

### External-processing extension APIs (1.38.0)

Custom processing-effect extensions must update `processing_effect_lib` references to `extensions/filters/common/processing_effect`. `ExtProcLoggingInfo` exposes `received_immediate_response`. Message-valued CEL attributes sent to the processor now use parseable protobuf text format, including with protobuf 30 and later.

## External processor failures and observability

### External-processing failure policy (1.35.0)

Unexpected processor responses now follow `failure_mode_allow`, which can also be overridden per route. Set `envoy.reloadable_features.ext_proc_fail_close_spurious_resp: false` to restore the previous handling of unexpected responses temporarily.

### Fail-open external processing (1.36.0)

`failure_mode_allow: true` can be used again with `FULL_DUPLEX_STREAMED`. When the processor returns a gRPC error and the filter fails open, its filter-state `call_status` now records the returned status code.

### External-processing error responses (1.36.0)

Set `status_on_error` on the external-processing filter to select the downstream HTTP status for processor communication failures that terminate the request. The default is `500`.

### External processing client startup failures (1.39.0)

When the HTTP external processing filter cannot create its gRPC client, it reports `INTERNAL` and applies `failure_mode_allow`. The temporary compatibility guard is `envoy.reloadable_features.ext_proc_report_client_creation_error`.

### External processing observability (1.37.0)

`ExtProcLoggingInfo.processingEffects` reports whether processing effects such as mutations were applied or rejected for headers, body, and trailers. HTTP ext-proc adds `immediate_responses_sent` and `server_half_closed` counters, and network ext-proc publishes logging information in filter state.

## Rate-limit descriptors and precedence

### Rate-limit descriptor precedence (1.33.0)

When the rate-limit filter specifies `rate_limits`, those rules generate descriptors in place of `VirtualHost.rate_limits` and `RouteAction.rate_limits`.

### Per-route rate-limit precedence (1.36.0)

`RateLimitPerRoute.rate_limits` takes precedence over the filter-level `rate_limits` when generating descriptors.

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

### JWT claims in authentication and rate limits (2026-10-envoyproxy-envoy-release-notes)

JWT authentication supports claim paths. A JWT-claim rate-limit descriptor can use a claim value for rate-limit decisions.

## Rate-limit accounting and failure behavior

### Stream-completion rate-limit accounting (1.33.0)

Use `apply_on_stream_done` to charge the rate-limit budget based on request or response context when the stream completes.

### Stream-completion rate-limit formatting (1.36.0)

Descriptors generated via `apply_on_stream_done` can now use substitution formatters with stream-completion context.

### Local rate-limit descriptor cost (1.33.0)

The local rate-limit filter supports `hits_addend` per descriptor to customize how many hits a request consumes.

### Rate-limit budget refunds (1.38.0)

Set `HitsAddend.is_negative_hits: true` to add hits back to the budget. `RateLimitDescriptor.is_negative_hits` applies the refund to a single descriptor.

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

## Adaptive concurrency

### Adaptive concurrency minimum RTT (1.34.0)

Set `fixed_value` in the adaptive concurrency minimum RTT configuration to use a fixed minimum round-trip time.
