# Discovery, DNS, and load balancing

## DNS clusters and resolvers

### DNS cluster migration (1.33.0)

DNS-related `Cluster` fields for strict and logical DNS clusters are deprecated. Configure `cluster_type.typed_config` with a `DnsCluster`.

### DNS cluster implementation default (1.39.0)

`envoy.reloadable_features.enable_new_dns_implementation` now defaults to `true` and selects the shared implementation of strict and logical DNS clusters. Set it to `false` for temporary compatibility with the earlier implementations.

### Minimum TTL-based DNS refresh interval (1.39.0)

Set `DnsCluster.dns_min_refresh_rate` with `respect_dns_ttl: true` to impose a floor on the TTL-derived refresh interval.

```yaml
respect_dns_ttl: true
dns_min_refresh_rate: 5s
```

### c-ares query settings (1.33.0)

Set `query_timeout_seconds` and `query_tries` in the c-ares resolver configuration to configure DNS query timeouts and tries. `rotate_nameservers` selects among configured nameservers in round-robin order for each resolution.

```yaml
query_timeout_seconds: 2
query_tries: 3
rotate_nameservers: true
```

### getaddrinfo resolver threads (1.35.0)

Set `num_resolver_threads` in the getaddrinfo resolver configuration to run lookups in a configurable thread pool.

### c-ares UDP channel lifetime (1.36.0)

Set `max_udp_channel_duration` in the c-ares resolver configuration to periodically refresh its UDP channel.

### c-ares timeout recovery (1.37.0)

Set `reinit_channel_on_timeout: true` in the c-ares resolver configuration to reinitialize the channel after a DNS timeout. The DNS filter also supports its own `access_log` configuration.

### Shared c-ares query caching (1.39.0)

Clusters with identical c-ares resolver configurations share a resolver by default. A positive `CaresDnsResolverConfig.qcache_max_ttl` enables query caching, and setting `envoy.restart_features.shared_cares_dns_resolver` to `false` gives clusters separate resolvers.

### Hickory DNS resolver (1.38.0)

Use `HickoryDnsResolverConfig` to select the Hickory-based DNS resolver.

### DNS filter resolver inheritance (1.36.0)

When the DNS filter’s `client_config` is empty, the filter uses the bootstrap `typed_dns_resolver_config`.

## Dynamic forward proxy

### Dynamic forward proxy DNS resolution (1.34.0)

Set `dns_query_timeout: 0s` to use the underlying resolver’s timeout, or `disable_dns_refresh_on_failure: true` to stop refreshing failures and treat failed hosts as cache misses. The cluster now resolves hosts asynchronously when it has no host object, with `envoy.reloadable_features.dfp_cluster_resolves_hosts: false` available as a temporary fallback.

### Empty authority in dynamic forward proxy (1.34.0)

The dynamic forward proxy rejects an empty authority or Host header when loading from the DNS cache. The temporary fallback is `envoy.reloadable_features.dfp_fail_on_empty_host_header: false`.

### Dynamic forward proxy resolver inheritance (1.35.0)

The dynamic forward proxy filter’s DNS cache inherits the bootstrap `typed_dns_resolver_config` when its `dns_cache_config` leaves the resolver unspecified.

### Dynamic forward proxy host from filter state (1.35.0)

Set `allow_dynamic_host_from_filter_state: true` on the HTTP dynamic forward proxy filter to check `envoy.upstream.dynamic_host` and `envoy.upstream.dynamic_port` before the HTTP Host header. The setting defaults to false.

### Resolved address from SNI dynamic forward proxy (1.33.0)

The SNI dynamic forward proxy can publish the resolved upstream address as `envoy.stream.upstream_address` in filter state.

### Dynamic forward proxy DNS subclusters (1.39.0)

Set `sub_clusters_config.dns_cluster_config` to use the `envoy.cluster.dns` extension and configure subcluster refresh, failure backoff, TTL handling, address family, and resolver selection. Subclusters use legacy `STRICT_DNS` discovery and inherit parent DNS settings by default.

### Dynamic forward proxy DNS address filtering (1.39.0)

Set `resolved_address_filter` in the DNS cache to drop resolved addresses in configured CIDR ranges. The cache counts dropped addresses in `dns_cache.<dns_cache_name>.dns_address_filter_out`.

### DNS timeout response details (1.39.0)

Set `envoy.reloadable_features.dns_cache_distinguish_resolution_timeout` to `true` to report dynamic forward proxy query timeouts as `dns_resolution_timeout`.

## Discovery, scoped routes, and host updates

### Dynamic SDS backing clusters (1.33.0)

Secret Discovery Service can now use a dynamically discovered backing cluster. Set `envoy.restart_features.skip_backing_cluster_check_for_sds: false` to require a bootstrap-defined, non-EDS cluster again.

### Inline routes in SRDS (1.33.0)

An SRDS-delivered `ScopedRouteConfiguration` can now carry its routes inline in `route_configuration`.

### RDS provider reuse (1.33.0)

An xDS update that changes only `initial_fetch_timeout` reuses the existing RDS provider and loaded routes. The temporary fallback is `envoy.reloadable_features.normalize_rds_provider_config: false`.

### Custom cluster type resolution (1.33.0)

Custom cluster factories are looked up by the configuration type in `cluster_type` when that type is available. The extension type must be registered.

### Delta-xDS node messages (1.38.0)

Delta-xDS now honors `set_node_on_first_message_only`, which sends the node only in the first message of the stream. The runtime guard is `envoy.reloadable_features.xds_legacy_delta_skip_subsequent_node`.

### Scoped routes on dynamic listeners (1.38.0)

Listeners added after startup can now start their scoped RDS subscriptions.

### Dynamic updates to endpoint hostnames (1.39.0)

An EDS change to `hostname` or `health_check_config.hostname` now recreates the host and its connection pools even when its address stays the same. This also updates the hostname used by `auto_host_sni`.

### On-demand routing with request bodies (1.37.0)

Enable `envoy.reloadable_features.on_demand_track_end_stream` to let the on-demand filter recreate a stream when its request body is fully read.

### On-demand CDS stream reuse (1.38.0)

After on-demand CDS succeeds, the HTTP on-demand filter resumes the existing stream so earlier filters execute once. Set `envoy.reloadable_features.on_demand_cluster_no_recreate_stream` to `false` to restore the internal redirect.

## Host selection and transport selection

### Asynchronous HTTP load balancing (1.34.0)

HTTP routing has alpha support for load-balancing policies that select hosts asynchronously. Set `envoy.reloadable_features.async_host_selection: false` to disable the new support.

### Override Host load balancing (1.35.0)

The Override Host load-balancing policy can select an explicitly overridden upstream host.

### Ring Hash and Maglev hash policy precedence (1.35.0)

Ring Hash and Maglev can define a hash policy in the load-balancer configuration. When one is configured, the load balancer ignores the route-level hash policy.

### Connection metadata in subset load balancing (1.36.0)

Subset selection now considers connection-level metadata in the `envoy.lb` namespace.

### Transport socket selection (1.37.0)

Cluster `transport_socket_matcher` uses an xDS matcher to select a named entry in `transport_socket_matches`. It can match on endpoint metadata, locality metadata, and downstream connection filter state.

### Composite clusters (1.37.0)

The composite cluster extension chooses a sub-cluster according to the retry attempt. A request fails if it runs out of configured sub-clusters.

### Pending work in least-request balancing (1.39.0)

Enable `envoy.reloadable_features.least_request_lb_count_pending_requests` to include streams waiting for a connection in each host's load. The per-endpoint gauge is `cluster.<name>.endpoint.<addr>.rq_pending_active`.

### Worker subsets and load-aware localities (2026-10-envoyproxy-envoy-release-notes)

Use `per_worker_subset` to size each worker's host pool independently of the cluster size. Use `load_aware_locality` to select localities by available capacity derived from ORCA reports.

## Outlier detection and ORCA

### Matcher-based outlier detection (1.36.0)

Set `outlier_detection` in a cluster’s HTTP protocol options to classify responses as errors or successes with an HTTP matcher.

### Passive degraded-host detection (1.38.0)

Set `detect_degraded_hosts: true` in outlier detection to deprioritize hosts that return `x-envoy-degraded` while keeping them in rotation. The degraded state uses the ejection backoff to determine when to clear.

### Native HTTP ORCA report format (1.33.0)

Use `=` between keys and values in native HTTP ORCA reports. The parser still accepts `:` for compatibility.

### ORCA weight calculation (1.38.0)

ORCA weight calculation now prefers named metrics over application utilization. Set `envoy.reloadable_features.orca_weight_manager_use_named_metrics_first` to `false` to restore the previous precedence.

### Out-of-band ORCA reporting (1.39.0)

On `client_side_weighted_round_robin`, `enable_oob_load_report: true` opens a gRPC `OpenRcaService.StreamCoreMetrics` stream. Set `oob_reporting_config` to override its port, `:authority`, or `transport_socket_match_criteria`, and inspect cluster stats under `lb_orca_oob.`.

## Load reports and active health checks

### Load reporting for issued requests (1.34.0)

Load Reporting Service includes locality statistics when `rq_issued > 0`. Set `envoy.reloadable_features.report_load_with_rq_issued: false` to restore the previous reporting behavior.

### Endpoint load reports (1.36.0)

Locality load reports can include per-endpoint statistics and metrics. Only endpoints with updated statistics are included.

### Load reports with active requests (1.37.0)

Enable `envoy.reloadable_features.report_load_when_rq_active_is_non_zero` to keep sending locality load statistics while requests remain active, even in a reporting interval with no newly issued requests.

### HTTP health-check request bodies (1.36.0)

`HttpHealthCheck.send` accepts a hex-encoded text or binary payload. With a payload, choose `POST`, `PUT`, `PATCH`, or `OPTIONS`.

```yaml
http_health_check:
  path: /health
  method: POST
  send:
    text: "7b7d"
```

### Health-check startup with upstream SDS (1.38.0)

Active health checks wait for cluster warming, including fetching the upstream TLS secrets they need from SDS. Set `envoy.reloadable_features.health_check_after_cluster_warming` to `false` to restore the earlier startup timing.

### Health-check configuration (2026-10-envoyproxy-envoy-release-notes)

Envoy adds a UDP health checker and support for running multiple health checkers.
