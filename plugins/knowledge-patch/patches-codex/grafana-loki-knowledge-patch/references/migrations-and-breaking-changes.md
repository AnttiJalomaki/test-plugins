# Migrations and Breaking Changes

## Helm chart and monitoring migrations

### Community chart repository and migration

(3.7.0) Use the community-maintained repository for Loki Helm chart updates. The chart moved there on March 16, 2026. [Community chart repository](https://github.com/grafana-community/helm-charts)

(upgrade-guide) Follow the dedicated migration instructions when moving a release from the 6.x chart to the 18.x community chart. [Migration guide](https://grafana.com/docs/loki/latest/setup/upgrade/upgrade-to-community/)

### Sidecar image registry and digest migration

(3.7.0) The sidecar image uses the chart's global registry setting. Include the sidecar image when mirroring images to that registry. [Sidecar registry handling](https://github.com/grafana/loki/issues/19347)

(upgrade-guide) For a sidecar-specific registry, move the registry hostname from `sidecar.image.repository` to `sidecar.image.registry` and leave the repository path in `sidecar.image.repository`. [Sidecar registry upgrade](https://grafana.com/docs/loki/latest/setup/upgrade/#helm-chart-6500---respect-the-global-registry-in-the-sidecar-image)

```yaml
sidecar:
  image:
    registry: registry.example.com
    repository: kiwigrid/k8s-sidecar
```

(upgrade-guide) Move a sidecar image hash from `sidecar.image.tag` to `sidecar.image.digest` when upgrading the 6.x chart. [Sidecar digest upgrade](https://grafana.com/docs/loki/latest/setup/upgrade/#helm-chart-6500---uniform-naming-for-image-digest-also-in-the-sidecar-image)

### Default service account name in chart 6.46.0 (upgrade-guide)

With `serviceAccount.create: true` and no explicit name, the chart now uses its fullname template, typically changing `loki` to `<release-name>-loki`. To preserve an existing workload identity binding, pin `serviceAccount.name` to the previous account name (`loki` or `enterprise-logs`), or update the binding to the new name. [Service account migration](https://grafana.com/docs/loki/latest/setup/upgrade/#helm-chart-6460---default-service-account-name-change)

```yaml
serviceAccount:
  name: loki
```

### Zone-aware ingester StatefulSets in chart 6.34.0 (upgrade-guide)

If `ingester.zoneAwareReplication.enabled` is `true`, delete each zone-aware ingester StatefulSet with `--cascade=orphan` before upgrading to chart 6.34.0. This preserves the claims and lets Helm recreate the StatefulSets with the corrected immutable `serviceName`. [StatefulSet migration](https://grafana.com/docs/loki/latest/setup/upgrade/upgrade-to-6x/#breaking-zone-aware-ingester-statefulset-servicename-fix-6340)

```sh
kubectl -n "$LOKI_NAMESPACE" delete statefulset "$INGESTER_STATEFULSET" --cascade=orphan
```

### Helm object-store prefix key (3.5.0)

Set `object_store.storage_prefix` in the chart values to configure an object-store prefix. Rename any existing `object_store.prefix` value when upgrading.

### NGINX ServiceMonitor in Helm (3.5.0)

The chart disables the ServiceMonitor for the NGINX Service. Check the scrape configuration after upgrading if you rely on that ServiceMonitor for gateway metrics.

### Meta-monitoring chart migration (3.6.0)

Move Loki's telemetry collection and monitoring mixins from the meta-monitoring Helm chart to the Kubernetes Monitoring Helm chart. [Kubernetes Monitoring chart](https://github.com/grafana/k8s-monitoring-helm) · [Loki monitoring migration](https://github.com/grafana/loki/issues/16962)

## Container and deployment configuration changes

### Loki container shell and working directory

(3.6.0) The Loki container image drops BusyBox and its shell. Use a separate debug container for interactive troubleshooting and update scripts that invoke a shell in the Loki container. [Image change](https://github.com/grafana/loki/issues/19502)

(3.7.0) The Loki container starts in `/`. Resolve relative paths against that directory when configuring the container. [Container working directory](https://github.com/grafana/loki/issues/19941)

### Promtail image upgrade (3.4.0)

The Promtail Docker image dropped `wget`. Update any health checks and scripts that call it inside the container.

### Ksonnet configuration removals (3.5.0)

The ksonnet deployment templates remove deprecated configuration. Check local overrides against the removed settings before upgrading. [Ksonnet cleanup](https://github.com/grafana/loki/issues/16007)

## Storage and bloom migrations

### Shipper stores and index prefixes in Loki 3.0

(upgrade-guide) Remove `shared_store` from the TSDB and BoltDB shippers. Each schema period's `object_store` now serves both chunks and indexes, so copy or move existing index tables into that store wherever the old shipper store differed. [Shipper storage migration](https://grafana.com/docs/loki/latest/setup/upgrade/#removed-shared_store-and-shared_store_key_prefix-from-shipper-configuration)

(upgrade-guide) Move any custom shipper `shared_store_key_prefix` into `index.path_prefix` on each affected existing TSDB or BoltDB Shipper schema period. The default is `index/`, and a later period can use a different prefix. [Index prefix migration](https://grafana.com/docs/loki/latest/setup/upgrade/#removed-shared_store-and-shared_store_key_prefix-from-shipper-configuration)

```yaml
index:
  path_prefix: custom-index/
```

### Compactor storage and deletion configuration in Loki 3.0

(upgrade-guide) Remove the compactor's `shared_store` and `shared_store_key_prefix` settings. Compaction and retention now run across the stores from all TSDB and BoltDB Shipper schema periods. [Compactor storage migration](https://grafana.com/docs/loki/latest/setup/upgrade/#removed-shared_store-and-shared_store_key_prefix-from-compactor-configuration)

(upgrade-guide) Set `compactor.delete_request_store` explicitly when enabling retention. The delete request store prefix is controlled by `-compactor.delete-request-store.key-prefix` and defaults to `index/`. [Delete request storage](https://grafana.com/docs/loki/latest/setup/upgrade/#delete_request_store-should-be-explicitly-configured)

### Bloom planner and builder in Loki 3.2 (upgrade-guide)

Replace the bloom compactor with the bloom planner and builder. Move the `max-page-size`, `max-block-size`, `ngram-length`, `ngram-skip`, `false-positive-rate`, and `block-encoding` flags from `-bloom-compactor.*` to `-bloom-builder.*`, keeping their existing `limits_config` YAML keys and dropping the remaining bloom compactor options. [Bloom configuration migration](https://grafana.com/docs/loki/latest/setup/upgrade/#experimental-bloom-filters-1)

### Bloom blocks in Loki 3.3 (upgrade-guide)

Delete objects under the `bloom/` prefix in the configured object store before upgrading to Loki 3.3. Earlier bloom blocks and metadata are incompatible with the new format. [Bloom block upgrade](https://grafana.com/docs/loki/latest/setup/upgrade/#experimental-bloom-filters)

## Runtime configuration, shutdown, and cache migrations

### Ingester shutdown in Loki 3.0 (upgrade-guide)

Replace `max_transfer_retries` with WAL replay for rolling restarts, optionally enabling `flush_on_shutdown` to write chunks to storage at shutdown. Update calls to `/ingester/flush_shutdown` to use `/ingester/shutdown?flush=true`. [Chunk transfer migration](https://grafana.com/docs/loki/latest/setup/upgrade/#ingester-configuration-max_transfer_retries-is-removed) · [Shutdown endpoint](https://grafana.com/docs/loki/latest/setup/upgrade/#legacy-ingester-shutdown-handler-is-removed)

### Runtime override defaults in Loki 3.0 (upgrade-guide)

Move defaults from the runtime configuration file's `default` block to `operational_config` at the top level of the main Loki configuration. [Runtime configuration migration](https://grafana.com/docs/loki/latest/setup/upgrade/#removed-the-default-section-of-the-runtime-overrides-config-file)

### Removed configuration settings in Loki 3.0 (upgrade-guide)

Update or remove these options before starting Loki 3.0. [Removed settings](https://grafana.com/docs/loki/latest/setup/upgrade/#deprecated-configuration-options-are-removed) · [TSDB backup setting](https://grafana.com/docs/loki/latest/setup/upgrade/#configuration-use_boltdb_shipper_as_backup-is-removed)

- Move `querier.query_timeout` and `query_range.split_queries_by_interval` into `limits_config` and remove `-querier.engine.timeout`.
- Replace `-store.max-look-back-period` with `-querier.max-query-lookback` and `-querier.worker-parallelism` with `-querier.max-concurrent`.
- Remove `-frontend.cache-split-interval`. Results caching uses `-querier.split-queries-by-interval`.
- Replace `-s3.sse-encryption` with the S3 `sse.type` setting when specifying the encryption type. Drop `-tsdb.shipper.use-boltdb-shipper-as-backup`, which previously enabled dual writes to both index types.
- Replace the deprecated ruler flags with `-ruler.wal-cleaner.period` and `-ruler.enable-api`. Drop `-ruler.evaluation-delay-duration`, `-validation.enforce-metric-name`, and `-frontend.forward-headers-list`.
- For remaining compactor flags, switch from `-boltdb.shipper.compactor.*` to `-compactor.*`. Set deletion mode with `-compactor.deletion-mode` or `limits_config.deletion_mode`.

### Changed operational defaults in Loki 3.0 (upgrade-guide)

Deployments that relied on implicit settings inherit these defaults. [Default changes](https://grafana.com/docs/loki/latest/setup/upgrade/#changes-to-default-configuration-values-in-30)

- `compactor.delete-max-interval` is `24h`. `ingester.sync-period` is `1h` and `ingester.sync-min-utilization` is `0.1`.
- `frontend.max-querier-bytes-read` is `150GB`. Both `frontend.max-cache-freshness` and `frontend.max-stats-cache-freshness` are `10m`, and `frontend.embedded-cache.max-size-mb` is `100`.
- `memcached.batchsize` is `4` and `memcached.parallelism` is `5`. `querier.compress-http-responses` is enabled for requests that accept gzip.
- `querier.split-queries-by-interval` is `1h`, `querier.tsdb-max-query-parallelism` is `128`, and `query-scheduler.max-outstanding-requests-per-tenant` is `32000`.
- `legacy-read-mode` defaults to `false` and is deprecated.

### Cache writeback settings in Loki 3.0 (upgrade-guide)

Move `async_cache_write_back_concurrency` to `background.writeback_goroutines` and `async_cache_write_back_buffer_size` to `background.writeback_buffer` in the cache configuration. Use `background.writeback_size_limit` to cap queued writeback by memory size. [Cache configuration migration](https://grafana.com/docs/loki/latest/setup/upgrade/#configuration-async_cache_write_back_concurrency-and-async_cache_write_back_buffer_size-have-been-removed)

```yaml
background:
  writeback_goroutines: 2
  writeback_buffer: 100
```

### Results caching and write dedupe cache in Loki 3.0

(upgrade-guide) Caching is enabled by default for TSDB stats and volume queries and for label and series requests. All use `query_range.results_cache`, which defaults to an in-memory cache. [Results caching](https://grafana.com/docs/loki/latest/setup/upgrade/#more-results-caching-is-enabled-by-default)

(upgrade-guide) The write dedupe cache is deprecated. TSDB and BoltDB Shipper already operate without it. [Write dedupe cache](https://grafana.com/docs/loki/latest/setup/upgrade/#write-dedupe-cache-is-deprecated)

### Alertmanager API default in Loki 3.2 (upgrade-guide)

`-ruler.alertmanager-use-v2` now defaults to `true`. Alertmanager 0.27.0 and later require API v2. [Ruler configuration change](https://grafana.com/docs/loki/latest/setup/upgrade/#configuration)

## Metrics and command-line migrations

### Embedded cache metrics in Loki 3.0 (upgrade-guide)

Replace dashboards using the removed `querier_cache_added_total`, `querier_cache_gets_total`, `querier_cache_misses_total`, or `querier_cache_stale_gets_total` metrics with the applicable request metrics `loki_cache_fetched_keys`, `loki_cache_hits`, and `loki_cache_request_duration_seconds`. Change the prefix from `querier_cache_` to `loki_embeddedcache_` for the `added_new_total`, `evicted_total`, `entries`, and `memory_bytes` metrics. [Embedded cache metrics](https://grafana.com/docs/loki/latest/setup/upgrade/#embedded-cache-metric-changes)

### Distributor timeout metric in Loki 3.0 (upgrade-guide)

Update alerts that used the removed `loki_distributor_ingester_append_failures_total` metric to use `loki_distributor_ingester_append_timeouts_total` for ingester append timeouts. [Distributor metrics](https://grafana.com/docs/loki/latest/setup/upgrade/#distributor-metric-changes)

### Metrics namespace in Loki 3.0 (upgrade-guide)

Affected metrics such as `cortex_ring_members` and `cortex_query_scheduler_queue_length` switch to the `loki_` prefix. To keep the old prefix temporarily in 3.0, set the deprecated `metrics_namespace: cortex` option. [Affected metrics](https://grafana.com/docs/loki/latest/setup/upgrade/#metrics-namespace)

### LogCLI remote schema store in Loki 3.0 (upgrade-guide)

When using `remote-schema`, set the `schema-store` CLI flag to the object store from which LogCLI should fetch the schema. This replaces its use of `-boltdb.shipper.shared-store`. [Remote schema storage](https://grafana.com/docs/loki/latest/setup/upgrade/#store-for-retrieving-remote-schema)
