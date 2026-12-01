# TLS, QUIC, and networking

## Certificate validation, policies, and key exchange

### Empty trusted CA configuration (1.35.0)

An empty trusted CA file or inline string is rejected during configuration. The temporary compatibility guard is `envoy.reloadable_features.reject_empty_trusted_ca_file`.

### RSA key usage enforcement

(1.38.0) `enforce_rsa_key_usage` now defaults to `true`. A TLS handshake fails if an RSA certificate has a `keyUsage` extension that is incompatible with its TLS use.

(1.39.0) `enforce_rsa_key_usage` is deprecated and ignored. TLS always enforces the `keyUsage` extension when an RSA peer certificate specifies it.

### TLS compliance policies (1.34.0)

TLS parameters can specify a compliance policy to enforce its restrictions, such as a FIPS policy.

### SPIFFE trust bundles (1.34.0)

The SPIFFE certificate validator accepts a trust bundle mapping as a `DataSource` in `trust_bundles`. It takes precedence over `trust_domains` when both are supplied.

### TLS certificate selection (1.38.0)

The upstream TLS transport socket can use the on-demand certificate selector to fetch certificates via SDS. The SPIFFE validator can select a workload trust domain using per-connection filter state.

### TLS validation and connection attributes (1.39.0)

Use `connection.peer_certificate_valid` in CEL to require a downstream peer certificate that was both presented and validated, including under `trust_chain_verification: ACCEPT_UNTRUSTED`. Read the established upstream TLS SNI through `upstream.server_name` in CEL or `%UPSTREAM_SERVER_NAME%` in access logs.

### TLS compliance policies and negotiated groups (1.39.0)

`CNSA1_202603` and `CNSA2_202603` are accepted compliance policies. Use `%DOWNSTREAM_TLS_GROUP%` and `%UPSTREAM_TLS_GROUP%` to log the negotiated group.

### Suppressing client CA names in TLS handshakes (1.39.0)

Set `CertificateValidationContext.suppress_client_ca_list` to `true` to omit CA names from the handshake while the built-in or SPIFFE validator continues to use the configured CAs.

### TLS server certificate curves (1.33.0)

TLS server certificates can now use elliptic curves P-384 and P-521.

### Default hybrid TLS key exchange (2026-10-envoyproxy-envoy-release-notes)

The upstream and downstream TLS defaults now include `X25519MLKEM768`, including in FIPS builds. To restore the earlier defaults, set `envoy.reloadable_features.pqc_default_ecdh_curves` to `false`.

## Certificate loading, compression, and data

### File-backed SDS generic secrets (1.34.0)

SDS watches the file that supplies a `GenericSecret` for changes.

### SDS certificate loading (1.37.0)

Use the on-demand certificate selector in the downstream TLS transport socket to fetch certificates via SDS when needed. File-backed SDS TLS certificates can now recover automatically when files missing at initial load appear.

### Watched-directory updates on in-place writes (1.39.0)

Set `WatchedDirectory.watch_modify` to `true` to receive both in-place modification and move events. This permits SDS rotation when a writer updates certificate files directly.

### TLS certificate configuration (2026-10-envoyproxy-envoy-release-notes)

TLS parameters can be configured per certificate, and an upstream TLS context can use a certificate selector with multiple certificates. SPIFFE validation supports upstream SAN checks, SDS can poll certificate files, and the upstream TLS session cache is scoped by SNI.

### Certificate compression

(1.38.0) Brotli and zlib certificate compression are now available for both QUIC and TCP TLS. Setting `envoy.reloadable_features.tls_certificate_compression_brotli` to `false` leaves QUIC with zlib and disables TCP TLS certificate compression.

(1.39.0) `envoy.reloadable_features.tls_certificate_compression_brotli` now defaults to `false`, so QUIC defaults to zlib and TCP TLS defaults to uncompressed certificates.

### TLS issuer and peer certificate data (1.38.0)

Log the verified downstream issuer with `%DOWNSTREAM_PEER_ISSUER_FINGERPRINT_256%` and `%DOWNSTREAM_PEER_ISSUER_SERIAL%`. Lua exposes the same data with `sha256PeerCertificateIssuerDigest()` and `serialNumberPeerCertificateIssuer()` on `downstreamSslConnection()`. The `connection.peer_certificate` and `upstream.peer_certificate` attributes expose the PEM-encoded downstream and upstream peer certificates.

### TLS revocation diagnostics (1.38.0)

For CRL verification failures, `%DOWNSTREAM_TRANSPORT_FAILURE_REASON%` and `%UPSTREAM_TRANSPORT_FAILURE_REASON%` now include the certificate's CRL distribution points.

### TLS certificate expiration metrics (1.35.0)

TLS and CA certificate expiration times are emitted as seconds since the Unix epoch. Look for each certificate’s metrics under `cluster.<cluster_name>.ssl.certificate.<cert_name>.` or `listener.<address>.ssl.certificate.<cert_name>.`.

## TLS and HTTP inspection

### TLS ClientHello JA4 fingerprinting (1.35.0)

Set `enable_ja4_fingerprinting: true` on the TLS inspector to compute a JA4 fingerprint from the client hello.

### TLS inspection and failure details (1.37.0)

TLS inspector can cap the accepted ClientHello size and extracts SNI before the handshake completes, enabling SNI logging when a later handshake step fails. Inspector errors are available in `%DOWNSTREAM_TRANSPORT_FAILURE_REASON%`. That formatter and `%UPSTREAM_TRANSPORT_FAILURE_REASON%` now include specific certificate verification reasons.

### TLS Inspector version checks (1.39.0)

The TLS Inspector checks the client version against the range TLS 1.0 through 1.3. Set `envoy.reloadable_features.tls_inspector_enforce_client_tls_version` to `false` for the temporary compatibility behavior.

### HTTP Inspector parser default (1.39.0)

The HTTP Inspector listener filter uses Balsa by default and checks the request-line method prefix before parsing so non-HTTP traffic can pass through promptly. Set `envoy.reloadable_features.http_inspector_use_balsa_parser` to `false` for the temporary legacy parser.

## HTTP/3 and QUIC

### HTTP/3 and QUIC certificates (2026-10-envoyproxy-envoy-release-notes)

HTTP/3 is stable in 1.40.0 for upstream and downstream use, including the QUIC extensions. QUIC listeners can authenticate clients with mTLS, upstream QUIC connections can present client certificates, and QUIC supports P-384 and P-521 ECDSA curves.

### UDP GRO for QUIC clients (1.33.0)

QUIC client connections enable UDP GRO by default. Set `envoy.reloadable_features.prefer_quic_client_udp_gro: false` to disable it.

### QUIC-LB connection IDs (1.34.0)

A QUIC extension can generate connection IDs according to the QUIC-LB draft.

### QUIC-LB server ID encoding (1.36.0)

QUIC-LB configuration now accepts base64-encoded server IDs.

### HTTP/3 QPACK control (1.34.0)

Set `Http3ProtocolOptions.disable_qpack: true` to try the experimental mode with QPACK compression disabled.

### HTTP/3 pseudo-header validation (1.35.0)

HTTP/3 pseudo-headers are now validated. Set `envoy.restart_features.validate_http3_pseudo_headers: false` to disable the new check.

### HTTP/3 connection-level flow control (1.35.0)

Set `disable_connection_flow_control_for_streams: true` in HTTP/3 protocol options to try the experimental mode that lets individual streams make progress without a shared connection-level flow-control limit.

### Upstream HTTP/3 Happy Eyeballs (1.36.0)

Upstream HTTP/3 Happy Eyeballs is disabled by default. Set `envoy.reloadable_features.http3_happy_eyeballs: true` to re-enable it.

### HTTP/2 header encoding and QUIC controls (1.37.0)

Set `enable_huffman_encoding: false` in HTTP/2 protocol options to turn off outgoing header Huffman encoding. QUIC `max_sessions_per_event_loop` caps new sessions per loop iteration and defaults to `16`. Set `envoy.reloadable_features.use_migration_in_quiche: false` to restore prior QUIC migration behavior for path degradation and server-preferred addresses.

### QUIC SCONE (1.38.0)

Enable SCONE in `QuicProtocolOptions` with `enable_scone: true` or use `EngineBuilder.enableScone()` in the mobile client. Read the resulting bandwidth and timestamp from `scone_max_kbps` and `scone_timestamp_ms` in `envoy_stream_intel`.

### QUIC key logging (1.39.0)

Configure `key_log` and enable the restart guard `envoy.restart_features.quic_keylog_support` to write QUIC secrets in NSS key log format. The local and remote IP filters work as for TCP TLS.

### QUIC session tickets (1.39.0)

Enable `envoy.reloadable_features.quic_session_ticket_support` and configure `session_ticket_keys` to resume QUIC sessions using shared TLS ticket keys.

## Listeners, filter chains, and connection state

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

### Matching network filters (1.34.0)

`ExtensionWithMatcher` can wrap a network filter. `SkipFilter` is the supported match action.

### Connection closing through network filters (1.34.0)

Set `envoy.reloadable_features.connection_close_through_filter_manager: true` to allow network filters to suppress a connection close. The guard defaults to `false`.

## TCP upstream connection timing and draining

### TCP proxy retry backoff (1.34.0)

Set `backoff_options` on the TCP proxy to configure backoff between connection retries.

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

### TCP proxy late route selection (1.39.0)

Enable `envoy.reloadable_features.tcp_proxy_delay_route_selection` to defer route selection until the upstream connection is about to be established, with timing set by `upstream_connect_mode`.

### TCP proxy drain handling (1.39.0)

Set `check_drain_close` to flush pending writes and close the downstream connection when draining is requested during a read or write.

### TCP connection duration jitter (1.36.0)

Set `max_downstream_connection_duration_jitter_percentage` on the TCP proxy to stagger closures caused by the maximum downstream connection duration.

### TCP tunnel request IDs (1.36.0)

Configure `request_id_extension` to generate and propagate IDs on HTTP requests synthesized for TCP tunneling. `request_id_header` defaults to `x-request-id` and `request_id_metadata_key` defaults to `tunnel_request_id`.

## PROXY protocol TLVs and TCP logging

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

## UDP sessions

### UDP session routing (1.33.0)

A UDP session filter can choose a cluster through the per-session state key `envoy.udp_proxy.cluster`. A single proxy can send some sessions to dynamic clusters using `envoy.upstream.dynamic_host` and others to static clusters using the cluster key alone.

### UDP tunnel retry backoff (1.33.0)

Set `backoff_options` to configure the UDP proxy’s retry backoff when tunneling over HTTP.

### UDP proxy outlier detection (1.34.0)

The UDP proxy supports outlier detection. Set `envoy.reloadable_features.enable_udp_proxy_outlier_detection: false` to disable the new support.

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

## Address handling and socket I/O

### Mobile connection draining (1.36.0)

Mobile network-change events now drain connections independently of DNS cache refreshes. The compatibility setting is `envoy.reloadable_features.decouple_explicit_drain_pools_and_dns_refresh: false`.

### Non-IP addresses with Happy Eyeballs (1.38.0)

`additional_addresses` can now contain non-IP addresses. Set `envoy.reloadable_features.happy_eyeballs_sort_non_ip_addresses` to `false` to restore the earlier restriction.

### io_uring socket flow control (1.39.0)

io_uring writes can now return `EAGAIN` above `write_high_watermark_bytes` (default 128 KiB) and resume at or below `write_low_watermark_bytes` (default 16 KiB). Multishot reads require Linux 6.0 or later.
