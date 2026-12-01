# HTTP routing and filters

## HTTP parsing, limits, and resets

### HTTP/1 request separators (1.34.0)

The Balsa HTTP/1 parser accepts an empty line ahead of a request line. Set `envoy.reloadable_features.http1_balsa_allow_cr_or_lf_at_request_start: false` to restore the previous behavior temporarily.

### Strict HTTP/1 chunk parsing (1.38.0)

Set `envoy.reloadable_features.strict_chunk_parsing` to `true` to enable strict parsing of chunked encoding. The guard defaults to `false`.

### HTTP/1.1 Upgrade exclusions (1.34.0)

Use `ignore_http_11_upgrade` to ignore Upgrade values that match any configured string matcher.

```yaml
ignore_http_11_upgrade:
  - exact: h2c
```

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

### JSON parser nesting limit (1.39.0)

The JSON parser caps nesting at 1,000 levels. Setting `envoy.reloadable_features.limit_json_parser_nesting_depth` to `false` raises the cap to 10,000.

### HTTP/2 reset callbacks (1.33.0)

Sending an HTTP/2 `RST_STREAM` now propagates codec reset events. The temporary fallback is `envoy.reloadable_features.http2_propagate_reset_events: false`.

### HTTP reset defaults (1.37.0)

The default reset code is `INTERNAL_ERROR`. Envoy also stops propagating the upstream protocol error reason in downstream resets. Set `envoy.reloadable_features.reset_with_error: false` to restore `NO_ERROR` or `envoy.reloadable_features.reset_ignore_upstream_reason: false` to restore propagation of the upstream reason.

### Router-enforced gRPC deadlines (1.38.0)

Set `envoy.reloadable_features.grpc_timeout_returns_deadline_exceeded` to `true` to get `DEADLINE_EXCEEDED` (status `4`) when the router enforces a gRPC request timeout. With the default guard setting these timeouts still return `UNAVAILABLE` (status `14`).

### HTTP QUERY method (2026-10-envoyproxy-envoy-release-notes)

Envoy 1.40.0 accepts the RFC 10008 `QUERY` method over HTTP/1. A `QUERY` request must include `Content-Type` on every HTTP version.

## Local replies, WebSockets, and CONNECT

### Local replies after informational responses (1.33.0)

Local replies traverse the HTTP filter chain after a `1xx` response has gone to the client. The temporary fallback is `envoy.reloadable_features.local_reply_traverses_filter_chain_after_1xx: false`.

### WebSocket handshake responses (1.36.0)

WebSocket upgrade responses in the `4xx` and `5xx` ranges now traverse the HTTP filter chain, and the upgrade handshake honors route and per-try timeouts. Disable the changes individually with `envoy.reloadable_features.websocket_allow_4xx_5xx_through_filter_chain: false` and `envoy.reloadable_features.websocket_enable_timeout_on_upgrade_response: false`.

### WebSocket failure response headers (1.39.0)

Set `envoy.reloadable_features.strip_upgrade_header_on_failed_websocket_upgrades` to `true` to remove `Upgrade` and `Connection: upgrade` from failed WebSocket handshakes.

### Early CONNECT data (1.37.0)

Set `reject_connect_request_early_data: true` in the router HTTP filter configuration to reject CONNECT requests that send data before the `200` response. Rejection is opt-in. Migrate overrides of the removed `envoy.reloadable_features.reject_early_connect_data` runtime guard to this field.

### HTTP/1.1 proxy CONNECT (1.36.0)

The HTTP/1.1 proxy transport socket now sends a `Host` header with `CONNECT` and prefers `hostname:port` when the proxy address comes from endpoint metadata and a hostname is available. Set `envoy.reloadable_features.http_11_proxy_connect_legacy_format: true` to restore the previous format.

### HTTP/1.1 upstream proxy fallback (1.38.0)

The HTTP/1.1 proxy transport socket can use a configured default proxy address when metadata supplies no proxy address.

## Matching routes and headers

### Prefix-map fallback after a subtree miss (1.35.0)

A `prefix_match_map` tries shorter matching prefixes when a longer match leads to a subtree that produces no action. Set `envoy.reloadable_features.prefix_map_matcher_resume_after_subtree_miss: false` for temporary compatibility, or give each subtree a 404 `on_no_match` action to make the miss terminal in configuration.

### Query parameter absence matching (1.34.0)

A route query-parameter matcher with `present_match: false` now matches when the parameter is absent.

### Router filter-state matching (1.34.0)

The router’s matcher can use filter state as a match input.

### IP ranges in filter-state matches (1.33.0)

Use `FilterStateMatcher.ip_range` to interpret a filter-state object as an IP address and match it against a list of CIDR ranges. The underlying matcher is `AddressMatcher`.

### Server-name matcher (1.35.0)

`ServerNameMatcher` supports trie-based matching for server names.

### URL-template wildcard matching (1.35.0)

The URL-template `*` and `**` operators now match a literal asterisk in the path. Set `envoy.reloadable_features.uri_template_match_on_asterisk: false` to restore the previous matching behavior temporarily.

### URI templates with mixed segments (1.39.0)

URI templates can capture part of a path segment alongside literal prefixes or suffixes. For example, `/api/v{version}/users/{id}.json` captures `2` and `42` in `/api/v2/users/42.json`. `envoy.reloadable_features.uri_template_mixed_variable_literals` defaults to enabled.

### Repeated values in HeaderMatcher (1.39.0)

`HeaderMatcher` now checks each separate entry for a repeated header, so an exact matcher for `b` matches separate `x-label: a` and `x-label: b` entries. A single `x-label: a,b` entry is one value, and CEL and generic header match inputs continue to read comma-concatenated values.

### Virtual host and cookie routing (1.37.0)

Set `RouteConfiguration.vhost_header` to select the virtual host using a different request header. Use `cookies` in the route match to match individual cookies directly.

## Cluster selection and routing policies

### Matcher-based cluster selection (1.35.0)

Use the matcher-based cluster specifier plugin to choose the router’s upstream cluster through a matcher tree.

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

### Cluster-level HTTP routing policies (1.37.0)

Set `request_mirror_policies`, `retry_policy`, or `hash_policy` in a cluster's upstream `HttpProtocolOptions` to configure the corresponding policy at cluster scope. Cluster-level mirroring takes precedence over route-level mirroring.

### Route specifiers after matching (2026-10-envoyproxy-envoy-release-notes)

Configure `route_specifiers` at the route configuration, virtual-host, or route level to refine, drop, or synthesize the matched route. New extensions include a dynamic-module route specifier and a priority-group cluster specifier.

## Rewrites, header mutation, and client certificates

### Route rewrite formatters (1.37.0)

Use `RouteAction.host_rewrite` and `RouteAction.path_rewrite` for substitution-formatted host and path rewrites. Router-generated headers are also available in `request_headers_to_add` on the first attempt, for example through `%REQ(x-envoy-attempt-count)%`.

### Router local-response headers (1.35.0)

The router now applies `response_headers_to_add` and `response_headers_to_remove` to local responses it generates.

### Original Host header recording (1.35.0)

The `x-envoy-original-host` header records the Host value before the router rewrites it.

### HTTP trailer mutations (1.35.0)

The Header Mutation filter can add or remove request and response trailers through `request_trailers_mutations` and `response_trailers_mutations`.

### Header removal by name matcher (1.36.0)

Use `remove_on_match` in a header mutation to remove all headers whose keys match the supplied pattern.

### Query mutation encoding and repeated RBAC headers (1.38.0)

Query values inserted by `query_parameter_mutations` are now URL-encoded, including formatter output. The runtime guard is `envoy.reloadable_features.header_mutation_url_encode_query_params`. With `envoy.reloadable_features.rbac_match_headers_individually` enabled, RBAC header matching evaluates repeated values individually.

### Configured HTTP Keep-Alive response headers (1.38.0)

`Keep-Alive` added through `response_headers_to_add` now survives HTTP connection manager sanitization. The router strips the upstream value before applying the configured headers. The runtime guard is `envoy.reloadable_features.preserve_downstream_keepalive`.

### Per-request client certificate forwarding (1.37.0)

Set `HttpConnectionManager.forward_client_cert_matcher` to select XFCC header handling by request properties. A match uses the action's forwarding configuration. A miss uses `forward_client_cert_details` and `set_current_client_cert_details`.

### XFCC JSON format (1.38.0)

Set the XFCC forwarding configuration's `format` field to emit JSON in `x-forwarded-client-cert`.

## Request mirroring

### Streaming request shadows (1.33.0)

Shadow requests now stream alongside the primary request, so bodies larger than the buffer limit can be shadowed and shadows can start before a later client cancellation. Set `envoy.reloadable_features.streaming_shadow: false` to restore buffered shadowing temporarily.

### Shadow trace sampling (1.33.0)

A shadow policy with no explicit sampling setting inherits the primary request’s trace sampling decision. Set `envoy.reloadable_features.shadow_policy_inherit_trace_sampling: false` to restore the previous default temporarily.

### Mirror request header mutations (1.36.0)

Use `request_headers_mutations` to modify headers on mirrored requests and `host_rewrite_literal` in `request_mirror_policies` to set the mirror request’s Host header.

## Stateful sessions

### Stateful-session header envelopes (1.35.0)

Use envelope `mode` in the stateful-session header extension to retain the existing upstream session header value.

### Stateful-session cookie attributes (1.35.0)

The cookie-based stateful-session extension accepts attributes for the session cookie.

### Stateful-session statistics (1.36.0)

The stateful-session filter reports override-routing outcomes under `http.<stat_prefix>.stateful_session.`. Set the filter’s own `stat_prefix` to insert an instance-specific segment after `stateful_session`.

### Stateful-session status with a missing destination (1.38.0)

For strict sessions, set `status_on_strict_destination_not_found` to override the default `503` when the requested endpoint is absent. An existing unhealthy endpoint follows the usual health handling.

## Filter chains and response generation

### Composite filter chains (1.37.0)

A composite match action can run multiple filters via `ExecuteFilterAction.filter_chain`. Define reusable chains in `Composite.named_filter_chains` and refer to them by `ExecuteFilterAction.filter_chain_name`. Per-route matching also works with `HttpResponseHeaderMatchInput` and `HttpResponseTrailerMatchInput`.

### Transform HTTP filter (1.37.0)

The transform filter can modify request and response bodies at any position in the HTTP filter chain. It can refresh the route based on request body attributes.

### Route-selected HTTP subchains (1.39.0)

The HTTP filter chain filter can install multiple subchains at one position in the main filter chain. Configure the filter per route to select the applicable subchain.

### Response-path matching (1.38.0)

A local reply matcher input returns `true` for proxy-generated replies and `false` for upstream responses, so `custom_response` can target local errors. CEL matches that read response data during request evaluation now run again once that data is available. Set `envoy.reloadable_features.enable_cel_response_path_matching` to `false` to disable reevaluation.

### Request properties in custom response matching (1.39.0)

The custom response filter can match request properties alongside response status and headers. For example, match the request `Accept` header when selecting a custom error body.

### Direct response body formatting (1.37.0)

Set `DirectResponseAction.body_format` to generate a direct response body using substitution formatting.

### Redirect path formatting (1.39.0)

Set `RedirectAction.path_rewrite` to construct a redirect path with substitution format specifiers or CEL. It also works in a custom response redirect policy.

### HTTP file server (1.38.0)

The `file_server` HTTP filter can serve responses from files on the local filesystem.

### File-backed IP tags (1.39.0)

The HTTP IP tagging filter accepts YAML or JSON tag definitions from a file-based `DataSource`. Configure its `watched_directory` to reload definitions when the file changes.

## Body buffering and size limits

### Router request buffering (1.36.0)

Set `request_body_buffer_limit` to allow router request-body buffering beyond the connection buffer limit.

### Request buffer limits (1.37.0)

The route body buffer limit now takes effect as soon as the route matches, so it applies to buffering by filters before the router. A configured per-route request buffer limit takes precedence over the virtual host limit.

### HTTP body size limits (2026-10-envoyproxy-envoy-release-notes)

A dedicated HTTP filter can enforce a body size limit.

## Compression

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

## Connection lifetime

### HTTP connection jitter (1.39.0)

Set `HttpConnectionManager.drain_timeout_jitter` to stagger the final GOAWAY and `HttpProtocolOptions.max_connection_duration_jitter` to stagger connection expiration. Each extends its base timer by a random amount up to the configured percentage of that timer.
