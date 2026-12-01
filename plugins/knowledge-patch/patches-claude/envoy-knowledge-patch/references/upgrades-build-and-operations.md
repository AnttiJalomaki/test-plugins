# Upgrades, builds, and operations

## Build systems and toolchains

### C++ toolchain migration

(1.35.0) Source builds use C++20. Use `--config=clang` for Clang with libc++ or `--config=gcc` for GCC with libstdc++ because the `clang-libstdc++` toolchain setup has been removed.

(2026-10-envoyproxy-envoy-release-notes) The hermetic toolchain moves from LLVM/Clang 18 to 22 and defaults to Clang with libc++. Drop `--config=clang`, `--config=clang-local`, `--@envoy//bazel:libc++`, `--@envoy//bazel:libstdc++`, and the `force_libcpp` define. Select GCC with `--config=gcc` or see `bazel/tests/codeql` for host LLVM builds.

### Bazel workspaces and modules

(1.39.0) Source builds now use Bazel 8 with WORKSPACE mode selected by `--enable_workspace --noenable_bzlmod` in `.bazelrc`. Look for external repository runfiles directly under the runfiles root.

(2026-10-envoyproxy-envoy-release-notes) Envoy 1.40.0 removes `WORKSPACE` and publishes `envoy`, `envoy_api`, and `envoy-docs` as Bazel modules. Migrate downstream builds to `MODULE.bazel` and configure this registry alongside the Bazel Central Registry to resolve Envoy-specific dependencies and patches.

```text
common --registry=https://raw.githubusercontent.com/envoyproxy/bazel-registry
```

### TLS libraries and FIPS builds

(1.38.0) For FIPS builds, switch from `--define=boringssl=fips` to Bazel `--config=boringssl-fips`. `--config=openssl` builds against OpenSSL with QUIC and HTTP/3 disabled. The project's security policy excludes OpenSSL builds.

(2026-10-envoyproxy-envoy-release-notes) Envoy 1.40.0 removes AWS-LC as a build option, including `--config=aws-lc-fips`. Use `--config=openssl` for ppc64le builds.

### Wasm build flags (2026-10-envoyproxy-envoy-release-notes)

Select the Wasm engine with `--@proxy-wasm-cpp-host//bazel:engine=<engine>`. Builds fail if they still pass `--define wasm=` or `--define engine=`.

### DLB build availability (1.39.0)

The contrib balancer `envoy.network.connection_balance.dlb` is disabled at the Bazel layer on all platforms.

## Extension removal and runtime cleanup

### OpenCensus tracer removal (1.33.0)

Remove OpenCensus tracer configuration when upgrading because the extension has been removed.

### IAM and Squash extension removal

(1.33.0) The `aws_iam` extension is deprecated and scheduled for removal by 1.35.

(1.35.0) Remove references to `grpc_credentials/aws_iam` before upgrading because configurations that use it fail to load. The contrib Squash HTTP filter has also been removed.

### Retired runtime overrides

(1.33.0) Remove stale overrides for `envoy.reloadable_features.http_route_connect_proxy_by_default`, `envoy.reloadable_features.defer_processing_backedup_streams`, `envoy.reloadable_features.validate_grpc_header_before_log_grpc_status` and `envoy.restart_features.sanitize_te`. Other removed controls include `envoy.reloadable_features.dns_reresolve_on_eai_again`, `envoy.reloadable_features.exclude_host_in_eds_status_draining`, `envoy.reloadable_features.use_http_client_to_fetch_aws_credentials`, `envoy.restart_features.allow_client_socket_creation_failure` and `envoy.restart_features.quic_handle_certs_with_shared_tls_code`.

(1.34.0) Remove overrides for the retired runtime settings.

- For HTTP and access logs, remove `envoy.reloadable_features.consistent_header_validation`, `envoy.reloadable_features.sanitize_http2_headers_without_nghttp2`, and `envoy.reloadable_features.upstream_remote_address_use_connection`.
- For configuration and xDS, remove `envoy.reloadable_features.xdstp_path_avoid_colon_encoding`, `envoy.reloadable_features.strict_duration_validation`, and `envoy.reloadable_features.reject_invalid_yaml`.
- For DNS and local rate limiting, remove `envoy.reloadable_features.dns_details`, `envoy.reloadable_features.dns_nodata_noname_is_success`, and `envoy.reloadable_features.no_timer_based_rate_limit_token_bucket`.

(1.35.0) Remove overrides for these retired guards.

- HTTP and logging: `envoy.reloadable_features.switch_protocol_websocket_handshake`, `envoy.reloadable_features.http2_no_protocol_error_upon_clean_close`, `envoy.reloadable_features.internal_authority_header_validator`, `envoy.reloadable_features.sanitize_sni_in_access_log`, `envoy.reloadable_features.logging_with_fast_json_formatter`, `envoy_reloadable_features_filter_access_loggers_first`, and `envoy.reloadable_features.envoy_reloadable_features_http1_use_balsa_parser`.
- Transport and TLS: `envoy.reloadable_features.quic_connect_client_udp_sockets`, `envoy.reloadable_features.quic_support_certificate_compression`, `envoy.reloadable_features.extend_h3_accept_untrusted`, `envoy.reloadable_features.tcp_tunneling_send_downstream_fin_on_upstream_trailers`, and `envoy.reloadable_features.use_route_host_mutation_for_auto_sni_san`.
- Other guards: `envoy.reloadable_features.ext_proc_timeout_error`, `envoy.reloadable_features.lua_flow_control_while_http_call`, and `envoy_reloadable_features_boolean_to_string_fix`.

(1.36.0) Remove overrides for these retired compatibility settings when upgrading.

- HTTP and routing settings include `envoy.reloadable_features.shadow_policy_inherit_trace_sampling`, `envoy.reloadable_features.explicit_internal_address_config`, `envoy.reloadable_features.local_reply_traverses_filter_chain_after_1xx`, `envoy.reloadable_features.streaming_shadow`, `envoy.reloadable_features.http3_remove_empty_trailers`, `envoy.reloadable_features.proxy_status_mapping_more_core_response_flags`, `envoy.reloadable_features.allow_alt_svc_for_ips`, `envoy.reloadable_features.use_config_in_happy_eyeballs`, and `envoy.reloadable_features.proxy_104`.
- DNS and discovery settings include `envoy.reloadable_features.prefer_ipv6_dns_on_macos`, `envoy.reloadable_features.avoid_dfp_cluster_removal_on_cds_update`, `envoy.reloadable_features.dfp_fail_on_empty_host_header`, `envoy.reloadable_features.normalize_rds_provider_config`, and `envoy.reloadable_features.getaddrinfo_num_retries`.
- Transport and observability settings include `envoy.reloadable_features.prefer_quic_client_udp_gro`, `envoy.reloadable_features.enable_udp_proxy_outlier_detection`, `envoy.reloadable_features.enable_include_histograms`, `envoy.reloadable_features.mmdb_files_reload_enabled`, and `envoy.reloadable_features.use_typed_metadata_in_proxy_protocol_listener`.
- Authentication settings include `envoy.reloadable_features.oauth2_use_refresh_token`, `envoy.reloadable_features.gcp_authn_use_fixed_url`, `envoy.reloadable_features.jwt_authn_remove_jwt_from_query_params`, and `envoy.reloadable_features.jwt_authn_validate_uri`.

(1.37.0) Remove these retired overrides when upgrading.

- HTTP parsing and protocol behavior: `envoy.reloadable_features.http1_balsa_disallow_lone_cr_in_chunk_extension`, `envoy.reloadable_features.http1_balsa_delay_reset`, `envoy.reloadable_features.http1_balsa_allow_cr_or_lf_at_request_start`, `envoy.reloadable_features.http2_propagate_reset_events`, and `envoy.reloadable_features.http3_remove_empty_cookie`.
- Routing and transport: `envoy.reloadable_features.router_filter_resetall_on_local_reply`, `envoy.reloadable_features.original_src_fix_port_exhaustion`, and `envoy.reloadable_features.tcp_proxy_retry_on_different_event_loop`.
- Authentication and discovery: `envoy.reloadable_features.jwt_fetcher_use_scheme_from_uri`, `envoy.reloadable_features.report_load_with_rq_issued`, `envoy_restart_features_use_eds_cache_for_ads`, and `envoy.restart_features.skip_backing_cluster_check_for_sds`.

## Workers and startup

### Container-aware worker count

(1.37.0) When cgroup detection is active on Linux, Envoy sizes workers from the smallest of the hardware thread count, CPU affinity, and cgroup CPU limit, rounding the cgroup limit down. The 1.37.0 notes document `ENVOY_CGROUP_CPU_DETECTION=false` as the opt-out to use hardware threads and affinity.

(2026-10-envoyproxy-envoy-release-notes) The 1.40.0 release notes clarify that cgroup CPU detection in 1.37 required `--cpuset-threads`. In 1.40.0, it applies whenever `--concurrency` is unset.

### Worker CPU affinity and TCP accept locality (1.39.0)

On Linux, `enable_worker_cpu_affinity` pins workers to CPUs in ascending process affinity-mask order. `cpu_locality_balance` steers new TCP connections to the receiving CPU's worker when reuse port, kernel reuse-port BPF support, and at least one affinity-mask CPU per worker are available, with kernel reuse-port hashing as the fallback.

### File-descriptor soft limit (1.35.0)

The server now raises its soft file-descriptor limit to the hard limit at startup. The `envoy_restart_features_raise_file_limits` guard controls this behavior.

### Worker watchdog configuration (1.38.0)

Worker watchdogs now use the worker thread configuration. Set `envoy.restart_features.worker_threads_watchdog_fix` to `false` to restore the earlier use of the main-thread configuration.

### Bootstrap extensions in validation mode (1.38.0)

`--mode validate` now instantiates bootstrap extensions, validates their configuration, and makes providers and singletons they register available to dependent configuration. Dynamic modules can detect this mode with `envoy_dynamic_module_callback_is_validation_mode`.

## Draining and hot restart

### Directional listener draining (1.34.0)

Use `/drain_listeners?inbound_only&graceful` to start a graceful drain for inbound listeners only.

### Inbound-only network proxy drain (2026-10-envoyproxy-envoy-release-notes)

Draining now signals connections as soon as the drain starts. This makes inbound-only drain effective for the Mongo, Redis, Thrift, and generic proxies.

### Namespaced listeners during hot restart (1.38.0)

Hot restart can now hand off listening sockets bound in a Linux network namespace to the new process.

### UDP proxy hot restart (2026-10-envoyproxy-envoy-release-notes)

During hot restart, the parent retains established UDP proxy sessions and hands datagrams for unknown sessions to the child. UDP listeners can keep serving traffic during the handoff.

## Images, packaging, and trust bundles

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

## Admin endpoints

### Admin endpoint allowlist (1.37.0)

Set `allow_paths` in the admin configuration to allow only matching paths. Other paths return `403 Forbidden`.

```yaml
allow_paths:
  - exact: /ready
```

The `/memory/tcmalloc` endpoint exposes TCMalloc memory statistics.

### Cluster admin filtering (1.38.0)

Use a RE2 expression in the `filter` query parameter to match cluster names, with either text or JSON output.

```text
/clusters?filter=service&format=json
```

### Peak heap profile endpoint (1.39.0)

`/peak_heap_dump` emits a peak heap profile when TCMalloc is enabled.
