# Upgrade and compatibility

Batch attributions qualify the guidance below. Later changes to defaults, APIs, and runtime controls are recorded alongside the related topics. Retired controls are also collected in [Upgrade and compatibility](upgrade-and-compatibility.md).

## Build systems and toolchains

### Bazel module migration (2026-10-envoyproxy-envoy-release-notes)

Envoy 1.40.0 removes `WORKSPACE` and publishes `envoy`, `envoy_api`, and `envoy-docs` as Bazel modules. Migrate downstream builds to `MODULE.bazel` and configure this registry alongside the Bazel Central Registry to resolve Envoy-specific dependencies and patches.

```text
common --registry=https://raw.githubusercontent.com/envoyproxy/bazel-registry
```

### Bazel 8 source builds (1.39.0)

Source builds now use Bazel 8 with WORKSPACE mode selected by `--enable_workspace --noenable_bzlmod` in `.bazelrc`. Look for external repository runfiles directly under the runfiles root.

### C++ build toolchains (2026-10-envoyproxy-envoy-release-notes)

The hermetic toolchain moves from LLVM/Clang 18 to 22 and defaults to Clang with libc++. Drop `--config=clang`, `--config=clang-local`, `--@envoy//bazel:libc++`, `--@envoy//bazel:libstdc++`, and the `force_libcpp` define. Select GCC with `--config=gcc` or see `bazel/tests/codeql` for host LLVM builds.

### Source-build toolchains (1.35.0)

Source builds use C++20. Use `--config=clang` for Clang with libc++ or `--config=gcc` for GCC with libstdc++ because the `clang-libstdc++` toolchain setup has been removed.

### Wasm build flags (2026-10-envoyproxy-envoy-release-notes)

Select the Wasm engine with `--@proxy-wasm-cpp-host//bazel:engine=<engine>`. Builds fail if they still pass `--define wasm=` or `--define engine=`.

### TLS library selection (2026-10-envoyproxy-envoy-release-notes)

Envoy 1.40.0 removes AWS-LC as a build option, including `--config=aws-lc-fips`. Use `--config=openssl` for ppc64le builds.

### Source builds with FIPS or OpenSSL (1.38.0)

For FIPS builds, switch from `--define=boringssl=fips` to Bazel `--config=boringssl-fips`. `--config=openssl` builds against OpenSSL with QUIC and HTTP/3 disabled. The project's security policy excludes OpenSSL builds.

### DLB build availability (1.39.0)

The contrib balancer `envoy.network.connection_balance.dlb` is disabled at the Bazel layer on all platforms.

## Removed extensions and deprecated APIs

### OpenCensus tracer removal (1.33.0)

Remove OpenCensus tracer configuration when upgrading because the extension has been removed.

### IAM extension deprecation (1.33.0)

The `aws_iam` extension is deprecated and scheduled for removal by 1.35.

### Removed extensions (1.35.0)

Remove references to `grpc_credentials/aws_iam` before upgrading because configurations that use it fail to load. The contrib Squash HTTP filter has also been removed.

### Deprecated extension APIs (2026-10-envoyproxy-envoy-release-notes)

Type-URL-keyed factories in `envoy.extensions.config.validators`, dynamic-module log and timing-info callbacks, legacy HTTP filter factory base classes, and Wasm plugin-level capability restrictions are deprecated.

## Retired runtime controls

Remove overrides for these retired runtime controls.

| Runtime control | Removed in |
| --- | --- |
| `envoy.reloadable_features.allow_alt_svc_for_ips` | 1.36.0 |
| `envoy.reloadable_features.avoid_dfp_cluster_removal_on_cds_update` | 1.36.0 |
| `envoy.reloadable_features.consistent_header_validation` | 1.34.0 |
| `envoy.reloadable_features.defer_processing_backedup_streams` | 1.33.0 |
| `envoy.reloadable_features.dfp_fail_on_empty_host_header` | 1.36.0 |
| `envoy.reloadable_features.dns_details` | 1.34.0 |
| `envoy.reloadable_features.dns_nodata_noname_is_success` | 1.34.0 |
| `envoy.reloadable_features.dns_reresolve_on_eai_again` | 1.33.0 |
| `envoy.reloadable_features.enable_include_histograms` | 1.36.0 |
| `envoy.reloadable_features.enable_udp_proxy_outlier_detection` | 1.36.0 |
| `envoy.reloadable_features.envoy_reloadable_features_http1_use_balsa_parser` | 1.35.0 |
| `envoy.reloadable_features.exclude_host_in_eds_status_draining` | 1.33.0 |
| `envoy.reloadable_features.explicit_internal_address_config` | 1.36.0 |
| `envoy.reloadable_features.ext_proc_timeout_error` | 1.35.0 |
| `envoy.reloadable_features.extend_h3_accept_untrusted` | 1.35.0 |
| `envoy.reloadable_features.gcp_authn_use_fixed_url` | 1.36.0 |
| `envoy.reloadable_features.getaddrinfo_num_retries` | 1.36.0 |
| `envoy.reloadable_features.http1_balsa_allow_cr_or_lf_at_request_start` | 1.37.0 |
| `envoy.reloadable_features.http1_balsa_delay_reset` | 1.37.0 |
| `envoy.reloadable_features.http1_balsa_disallow_lone_cr_in_chunk_extension` | 1.37.0 |
| `envoy.reloadable_features.http2_no_protocol_error_upon_clean_close` | 1.35.0 |
| `envoy.reloadable_features.http2_propagate_reset_events` | 1.37.0 |
| `envoy.reloadable_features.http3_remove_empty_cookie` | 1.37.0 |
| `envoy.reloadable_features.http3_remove_empty_trailers` | 1.36.0 |
| `envoy.reloadable_features.http_route_connect_proxy_by_default` | 1.33.0 |
| `envoy.reloadable_features.internal_authority_header_validator` | 1.35.0 |
| `envoy.reloadable_features.jwt_authn_remove_jwt_from_query_params` | 1.36.0 |
| `envoy.reloadable_features.jwt_authn_validate_uri` | 1.36.0 |
| `envoy.reloadable_features.jwt_fetcher_use_scheme_from_uri` | 1.37.0 |
| `envoy.reloadable_features.local_reply_traverses_filter_chain_after_1xx` | 1.36.0 |
| `envoy.reloadable_features.logging_with_fast_json_formatter` | 1.35.0 |
| `envoy.reloadable_features.lua_flow_control_while_http_call` | 1.35.0 |
| `envoy.reloadable_features.mmdb_files_reload_enabled` | 1.36.0 |
| `envoy.reloadable_features.no_timer_based_rate_limit_token_bucket` | 1.34.0 |
| `envoy.reloadable_features.normalize_rds_provider_config` | 1.36.0 |
| `envoy.reloadable_features.oauth2_use_refresh_token` | 1.36.0 |
| `envoy.reloadable_features.original_src_fix_port_exhaustion` | 1.37.0 |
| `envoy.reloadable_features.prefer_ipv6_dns_on_macos` | 1.36.0 |
| `envoy.reloadable_features.prefer_quic_client_udp_gro` | 1.36.0 |
| `envoy.reloadable_features.proxy_104` | 1.36.0 |
| `envoy.reloadable_features.proxy_status_mapping_more_core_response_flags` | 1.36.0 |
| `envoy.reloadable_features.quic_connect_client_udp_sockets` | 1.35.0 |
| `envoy.reloadable_features.quic_support_certificate_compression` | 1.35.0 |
| `envoy.reloadable_features.reject_invalid_yaml` | 1.34.0 |
| `envoy.reloadable_features.report_load_with_rq_issued` | 1.37.0 |
| `envoy.reloadable_features.router_filter_resetall_on_local_reply` | 1.37.0 |
| `envoy.reloadable_features.sanitize_http2_headers_without_nghttp2` | 1.34.0 |
| `envoy.reloadable_features.sanitize_sni_in_access_log` | 1.35.0 |
| `envoy.reloadable_features.shadow_policy_inherit_trace_sampling` | 1.36.0 |
| `envoy.reloadable_features.streaming_shadow` | 1.36.0 |
| `envoy.reloadable_features.strict_duration_validation` | 1.34.0 |
| `envoy.reloadable_features.switch_protocol_websocket_handshake` | 1.35.0 |
| `envoy.reloadable_features.tcp_proxy_retry_on_different_event_loop` | 1.37.0 |
| `envoy.reloadable_features.tcp_tunneling_send_downstream_fin_on_upstream_trailers` | 1.35.0 |
| `envoy.reloadable_features.upstream_remote_address_use_connection` | 1.34.0 |
| `envoy.reloadable_features.use_config_in_happy_eyeballs` | 1.36.0 |
| `envoy.reloadable_features.use_http_client_to_fetch_aws_credentials` | 1.33.0 |
| `envoy.reloadable_features.use_route_host_mutation_for_auto_sni_san` | 1.35.0 |
| `envoy.reloadable_features.use_typed_metadata_in_proxy_protocol_listener` | 1.36.0 |
| `envoy.reloadable_features.validate_grpc_header_before_log_grpc_status` | 1.33.0 |
| `envoy.reloadable_features.xdstp_path_avoid_colon_encoding` | 1.34.0 |
| `envoy.restart_features.allow_client_socket_creation_failure` | 1.33.0 |
| `envoy.restart_features.quic_handle_certs_with_shared_tls_code` | 1.33.0 |
| `envoy.restart_features.sanitize_te` | 1.33.0 |
| `envoy.restart_features.skip_backing_cluster_check_for_sds` | 1.37.0 |
| `envoy_reloadable_features_boolean_to_string_fix` | 1.35.0 |
| `envoy_reloadable_features_filter_access_loggers_first` | 1.35.0 |
| `envoy_restart_features_use_eds_cache_for_ads` | 1.37.0 |

## Packaging, release assembly, and trust bundles

### Distroless container user (1.36.0)

The distroless image now runs as a non-root user.

### Contrib binary version string (1.38.0)

Published contrib binaries now report a `-contrib` suffix in their version string.

### Debian packaging and release signing (2026-10-envoyproxy-envoy-release-notes)

Debian 11 (bullseye) packaging was removed in 1.36.11, 1.37.7, 1.38.5, and 1.39.2. In 1.37.7, 1.38.5, and 1.39.2, Debian `.changes` and release checksum signing moved into Bazel release assembly.

### Docker image trust bundles (2026-10-envoyproxy-envoy-release-notes)

The October CA distrust update reached the standard Docker images in 1.37.10, 1.38.8, 1.39.5, and 1.40.1. Use distroless images from 1.37.11 or 1.38.9 for Debian bookworm's patched `ca-certificates` (`20250419~deb12u2`), or from 1.39.6 or 1.40.2 for the patched Debian 13 package (`20250419+deb13u1`).

### Mobile and Hickory DNS trust bundles (2026-10-envoyproxy-envoy-release-notes)

Envoy Mobile removes `AAA Certificate Services` and `emSign ECC Root CA - G3` from its built-in trust bundle in 1.37.10, 1.38.8, 1.39.5, and 1.40.1. In 1.38.8, 1.39.5, and 1.40.1, Hickory's updated trust dependencies also remove trust in the affected intermediates for DNS-over-TLS and DNS-over-HTTPS upstreams.

## Extension and route test migrations

### Header matchers in extension tests (1.36.0)

Replace `Http::HeaderValueOf`, `HasHeader`, and `HeaderHasValueRef` with `ContainsHeader`. For tests that used `HeaderHasValue(...)`, use `::testing::Pointee(ContainsHeader(...))`.

### Dynamic metadata in route tests (1.36.0)

Set `dynamic_metadata` in a `router_check_tool` test case to supply the input for route metadata matchers.
