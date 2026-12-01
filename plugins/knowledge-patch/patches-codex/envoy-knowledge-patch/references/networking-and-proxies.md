# Networking and protocol proxies

Batch attributions qualify the guidance below. Later changes to defaults, APIs, and runtime controls are recorded alongside the related topics. Retired controls are also collected in [Upgrade and compatibility](upgrade-and-compatibility.md).

## Listener sockets, keepalive, and namespaces

### Listener options for additional addresses (1.34.0)

Socket options on an additional listener address now apply even when the listener has no top-level `socket_options`.

### Listener socket network namespace (1.35.0)

Set `network_namespace_filepath` on a listener’s `SocketAddress` to bind the socket in that network namespace.

```yaml
socket_address:
  address: 0.0.0.0
  port_value: 8080
  network_namespace_filepath: /var/run/netns/edge
```

### Matching the listener network namespace (1.36.0)

`NetworkNamespaceInput` exposes the listener address’s `network_namespace_filepath` to `filter_chain_matcher` and to both HTTP and network RBAC matchers. On non-Linux platforms the input is empty, and filter-chain selection uses the default chain.

### Listener keepalive (1.37.0)

Set `tcp_keepalive` on the listener and override it per additional address as needed. Setting any keepalive field to zero disables keepalive for that address or, on the listener, for the primary address and additional addresses that inherit the setting.

### Connection filter state (1.37.0)

Accepting a connection on a listener with `network_namespace_filepath` populates the read-only `envoy.network.network_namespace` filter-state key. An upstream bind extension can override the Linux network namespace using shared filter state. To populate connection state from downstream peer certificate data, use `on_downstream_tls_handshake` in the network `set_filter_state` filter.

### Namespaced listeners during hot restart (1.38.0)

Hot restart can now hand off listening sockets bound in a Linux network namespace to the new process.

### Worker CPU affinity and TCP accept locality (1.39.0)

On Linux, `enable_worker_cpu_affinity` pins workers to CPUs in ascending process affinity-mask order. `cpu_locality_balance` steers new TCP connections to the receiving CPU's worker when reuse port, kernel reuse-port BPF support, and at least one affinity-mask CPU per worker are available, with kernel reuse-port hashing as the fallback.

## Listener matching and network filter control

### Matching network filters (1.34.0)

`ExtensionWithMatcher` can wrap a network filter. `SkipFilter` is the supported match action.

### Connection closing through network filters (1.34.0)

Set `envoy.reloadable_features.connection_close_through_filter_manager: true` to allow network filters to suppress a connection close. The guard defaults to `false`.

### Server-name matcher (1.35.0)

`ServerNameMatcher` supports trie-based matching for server names.

### Stable matcher APIs (1.37.0)

The listener's `filter_chain_matcher` and the HTTP and network RBAC filters' `matcher` and `shadow_matcher` are now stable.

### HTTP Inspector parser default (1.39.0)

The HTTP Inspector listener filter uses Balsa by default and checks the request-line method prefix before parsing so non-HTTP traffic can pass through promptly. Set `envoy.reloadable_features.http_inspector_use_balsa_parser` to `false` for the temporary legacy parser.

## TCP proxy connection timing and limits

### Early reads in TCP proxy filters (1.34.0)

Set the filter-state object with key `envoy.tcp_proxy.receive_before_connect` to allow filters to read downstream data before the upstream connection opens.

### TCP proxy upstream connection timing (1.37.0)

Use `upstream_connect_mode` to defer opening the upstream connection until downstream information is available, such as SNI or client certificate details. Set `max_early_data_bytes` to control how much early downstream data can be buffered.

### Required TCP early-data limit (1.38.0)

The TCP proxy rejects configurations that omit `max_early_data_bytes` when `upstream_connect_mode` is `ON_DOWNSTREAM_DATA` or `ON_DOWNSTREAM_TLS_HANDSHAKE`. Use an explicit zero to delay the upstream connection with early-data buffering disabled.

```yaml
upstream_connect_mode: ON_DOWNSTREAM_TLS_HANDSHAKE
max_early_data_bytes: 0
```

### TCP proxy idle timeout (1.36.0)

The TCP proxy starts the downstream idle timer as soon as the downstream connection is created, including while the upstream connection is still being established. Set `envoy.reloadable_features.tcp_proxy_set_idle_timer_immediately_on_new_connection: false` to restore the previous behavior.

### TCP proxy timeout and reset handling (1.38.0)

The `envoy.reloadable_features.tcp_proxy_set_idle_timer_immediately_on_new_connection` guard and its delayed idle-timer path were removed.

The TCP proxy propagates remote upstream TCP resets downstream, including over HTTP tunnels. Remote-originated HTTP stream resets and connection failures are mapped to TCP remote resets. Set `envoy.reloadable_features.map_http_stream_reset_to_tcp_rst` to `false` to disable the mapping or `envoy.reloadable_features.propagate_upstream_rst_through_tunneled_tcp_proxy` to `false` to disable propagation.

### TCP proxy retry backoff (1.34.0)

Set `backoff_options` on the TCP proxy to configure backoff between connection retries.

### TCP connection duration jitter (1.36.0)

Set `max_downstream_connection_duration_jitter_percentage` on the TCP proxy to stagger closures caused by the maximum downstream connection duration.

### TCP proxy drain handling (1.39.0)

Set `check_drain_close` to flush pending writes and close the downstream connection when draining is requested during a read or write.

### TCP proxy late route selection (1.39.0)

Enable `envoy.reloadable_features.tcp_proxy_delay_route_selection` to defer route selection until the upstream connection is about to be established, with timing set by `upstream_connect_mode`.

### Connection buffer watermark timeout (1.38.0)

Set `per_connection_buffer_high_watermark_timeout` on a listener or cluster to close connections that stay above the buffer high watermark for the specified duration. The timeout is disabled by default.

## HTTP proxy transport and TCP tunneling

### HTTP/1.1 proxy CONNECT (1.36.0)

The HTTP/1.1 proxy transport socket now sends a `Host` header with `CONNECT` and prefers `hostname:port` when the proxy address comes from endpoint metadata and a hostname is available. Set `envoy.reloadable_features.http_11_proxy_connect_legacy_format: true` to restore the previous format.

### HTTP/1.1 upstream proxy fallback (1.38.0)

The HTTP/1.1 proxy transport socket can use a configured default proxy address when metadata supplies no proxy address.

### TCP tunnel request IDs (1.36.0)

Configure `request_id_extension` to generate and propagate IDs on HTTP requests synthesized for TCP tunneling. `request_id_header` defaults to `x-request-id` and `request_id_metadata_key` defaults to `tunnel_request_id`.

### TCP tunnel byte counts (1.35.0)

TCP tunneling access logs support `%BYTES_RECEIVED%`, `%BYTES_SENT%`, `%UPSTREAM_HEADER_BYTES_SENT%`, `%UPSTREAM_HEADER_BYTES_RECEIVED%`, `%UPSTREAM_WIRE_BYTES_SENT%`, and `%UPSTREAM_WIRE_BYTES_RECEIVED%`.

## PROXY protocol TLVs

### Upstream PROXY protocol v2 TLVs (1.34.0)

Set transport-socket defaults with `ProxyProtocolConfig.added_tlvs` and use typed endpoint metadata under `envoy.transport_sockets.proxy_protocol` to add or override values by TLV type. The TCP proxy can also add TLVs to the upstream v2 header through `proxy_protocol_tlvs`.

### Dynamic PROXY protocol TLVs (1.36.0)

In the TCP proxy’s PROXY protocol TLV configuration, use `format_string` to derive a value from stream information. For example, `%DOWNSTREAM_REMOTE_ADDRESS%` inserts the downstream address.

### PROXY protocol TLV filter state (1.37.0)

Set the listener filter's `tlv_location: FILTER_STATE` to expose TLVs in one filter-state object at `envoy.network.proxy_protocol.tlv`. HTTP matchers can read it with `FilterStateInput`, and formatters can select a value with `%FILTER_STATE(envoy.network.proxy_protocol.tlv:FIELD:key)%`. The default `DYNAMIC_METADATA` keeps TLVs in dynamic metadata.

### TCP proxy logging and PROXY protocol TLVs (1.38.0)

The TCP proxy can emit an access-log entry at connection acceptance. Set `proxy_protocol_tlv_merge_policy` to control how `proxy_protocol_tlvs` merge with existing PROXY protocol state. The default is `ADD_IF_ABSENT`. Use `OVERWRITE_BY_TYPE_IF_EXISTS_OR_ADD` to replace by type or `APPEND_IF_EXISTS_OR_ADD` to append.

### Binary PROXY protocol TLVs (1.39.0)

Set a TLV's `encoding` to `BASE64` to preserve its raw bytes as base64 in dynamic metadata or filter state. The default sanitizes the value to UTF-8.

## UDP proxy sessions and hot restart

### UDP session routing (1.33.0)

A UDP session filter can choose a cluster through the per-session state key `envoy.udp_proxy.cluster`. A single proxy can send some sessions to dynamic clusters using `envoy.upstream.dynamic_host` and others to static clusters using the cluster key alone.

### UDP tunnel retry backoff (1.33.0)

Set `backoff_options` to configure the UDP proxy’s retry backoff when tunneling over HTTP.

### UDP proxy outlier detection (1.34.0)

The UDP proxy supports outlier detection. Set `envoy.reloadable_features.enable_udp_proxy_outlier_detection: false` to disable the new support.

### UDP proxy hot restart (2026-10-envoyproxy-envoy-release-notes)

During hot restart, the parent retains established UDP proxy sessions and hands datagrams for unknown sessions to the child. UDP listeners can keep serving traffic during the handoff.

## QUIC, HTTP/3, and connection management

### UDP GRO for QUIC clients (1.33.0)

QUIC client connections enable UDP GRO by default. Set `envoy.reloadable_features.prefer_quic_client_udp_gro: false` to disable it.

### QUIC-LB connection IDs (1.34.0)

A QUIC extension can generate connection IDs according to the QUIC-LB draft.

### QUIC-LB server ID encoding (1.36.0)

QUIC-LB configuration now accepts base64-encoded server IDs.

### Upstream HTTP/3 Happy Eyeballs (1.36.0)

Upstream HTTP/3 Happy Eyeballs is disabled by default. Set `envoy.reloadable_features.http3_happy_eyeballs: true` to re-enable it.

### Mobile connection draining (1.36.0)

Mobile network-change events now drain connections independently of DNS cache refreshes. The compatibility setting is `envoy.reloadable_features.decouple_explicit_drain_pools_and_dns_refresh: false`.

### HTTP/2 header encoding and QUIC controls (1.37.0)

Set `enable_huffman_encoding: false` in HTTP/2 protocol options to turn off outgoing header Huffman encoding. QUIC `max_sessions_per_event_loop` caps new sessions per loop iteration and defaults to `16`. Set `envoy.reloadable_features.use_migration_in_quiche: false` to restore prior QUIC migration behavior for path degradation and server-preferred addresses.

### QUIC SCONE (1.38.0)

Enable SCONE in `QuicProtocolOptions` with `enable_scone: true` or use `EngineBuilder.enableScone()` in the mobile client. Read the resulting bandwidth and timestamp from `scone_max_kbps` and `scone_timestamp_ms` in `envoy_stream_intel`.

### Non-IP addresses with Happy Eyeballs (1.38.0)

`additional_addresses` can now contain non-IP addresses. Set `envoy.reloadable_features.happy_eyeballs_sort_non_ip_addresses` to `false` to restore the earlier restriction.

### HTTP connection jitter (1.39.0)

Set `HttpConnectionManager.drain_timeout_jitter` to stagger the final GOAWAY and `HttpProtocolOptions.max_connection_duration_jitter` to stagger connection expiration. Each extends its base timer by a random amount up to the configured percentage of that timer.

### io_uring socket flow control (1.39.0)

io_uring writes can now return `EAGAIN` above `write_high_watermark_bytes` (default 128 KiB) and resume at or below `write_low_watermark_bytes` (default 16 KiB). Multishot reads require Linux 6.0 or later.

## Reverse tunnels

### Experimental reverse tunnels (1.36.0)

Persistent reverse tunnels let Envoy peers carry traffic when direct upstream connectivity is unavailable, including deployments behind NAT or firewalls.

### Reverse tunnel cluster validation (1.37.0)

Set `required_cluster_name` to validate the initiator's `x-envoy-reverse-tunnel-upstream-cluster-name` header. A mismatch returns `400 Bad Request`.

### Reverse tunnel tenant isolation (1.38.0)

Set `enable_tenant_isolation: true` in the reverse tunnel network filter to scope cached sockets by `<tenant>@<node>` and `<tenant>@<cluster>`. Handshake identifiers containing `@` are rejected.

### Graceful reverse-tunnel draining (1.39.0)

Set `enable_drain_with_goaway` on the drain-aware HTTP connection manager to have the tunnel initiator dial a replacement after peer GOAWAY while the old tunnel finishes in-flight streams. For `envoy.clusters.reverse_connection`, enable the drain-aware HTTP/2 upstream codec through `typed_extension_protocol_options`.

### Reverse-tunnel handshake and maintenance (2026-10-envoyproxy-envoy-release-notes)

Reverse tunnels can authenticate handshakes with JWTs, configure a maintain interval, and fail closed on invalid identifiers. The `auto_close_connections` setting is deprecated.

## Draining and generic proxy buffers

### Directional listener draining (1.34.0)

Use `/drain_listeners?inbound_only&graceful` to start a graceful drain for inbound listeners only.

### Inbound-only network proxy drain (2026-10-envoyproxy-envoy-release-notes)

Draining now signals connections as soon as the drain starts. This makes inbound-only drain effective for the Mongo, Redis, Thrift, and generic proxies.

### Generic proxy buffer limit (1.36.0)

The generic proxy codec now inherits the connection buffer limit and closes the connection if the limit is exceeded. Set `envoy.reloadable_features.generic_proxy_codec_buffer_limit: false` to restore the previous behavior.
