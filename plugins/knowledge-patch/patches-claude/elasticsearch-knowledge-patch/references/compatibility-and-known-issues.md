# Compatibility, Deprecations, and Known Issues

## Startup, plugins, and runtime configuration

### JVM launcher options

**9.0.0.** The launcher ignores `_JAVA_OPTIONS`. Set Elasticsearch JVM overrides in `jvm.options.d/` or through `ES_JAVA_OPTS`.

### Default container base image

**9.0.0.** The default container image uses UBI Minimal. Update derived images that install or rely on base-image packages.

### Plugin permission enforcement and bundled runtimes

Version 9.0.0 bundles Java 24 and permanently switches plugin permission enforcement from the Java Security Manager to Entitlements. Review plugin entitlement policies when upgrading custom plugins. [Entitlements](https://github.com/elastic/elasticsearch/pull/124865) · [Bundled JDK](https://github.com/elastic/elasticsearch/pull/125159)

The 9.0.6 and 9.1.3 distributions bundle JDK 24.0.2+12. The 9.1.7 and 9.2.1 distributions bundle JDK 25.0.1+8.

The 9.2.6 and 9.3.1 distributions bundle JDK 25.0.2+10. Version 9.3.4 updates its bundled JDK to Java 26. In 9.4.0, the `cloud-ess-fips` package defaults to FIPS 140-3.

The 9.3.5 and 9.4.1 distributions bundle JDK 26.0.1. The 9.4.6 and 9.5.2 distributions bundle JDK 26.0.2.

### Plugin file entitlements

Starting in 9.0.1, plugin `files` entitlements cannot grant read or write access to protected directories. Check plugin entitlement declarations if installation or startup fails after an upgrade. [Release note reference](https://github.com/elastic/elasticsearch/pull/126852)

### Local plugin installation

In 9.1.7 and 9.2.1, the plugin installer rejects archives inside the node’s `plugins/` directory. Put a local archive outside that directory before installing it. [Release note reference](https://github.com/elastic/elasticsearch/pull/137398)

### Startup failure when upgrading from 9.1.10 to 9.2.4

Upgrading from 9.1.10 to 9.2.4 can fail at startup with `unknown field [shutdown_started_millis]` while loading node shutdown metadata. Use 9.2.5 as the upgrade target to avoid the issue.

### Windows path casing in 9.0.0

On Windows in 9.0.0, entitlement checks can reject paths whose casing differs from the filesystem, causing startup failures or denied file operations. Match the stored casing in command lines, configuration files, environment variables, and secure settings.

### Watcher startup after upgrades from older 7.x versions

Watcher can fail to start on 9.x if the cluster previously ran a version from 7.10.0 through 7.12.1. Delete the two legacy index templates, then start Watcher.

```http
DELETE _index_template/.triggered_watches
DELETE _index_template/.watches
POST /_watcher/_start
```

### Reloading CSI-mounted configuration

**9.1.0.** Watched configuration reloads when a CSI volume rotates its `..data` symlink.

### Byte-size parsing

In 9.0.0, byte-size values accept at most two decimal places.

### Removed APM tracing settings

Remove deprecated `tracing.apm.*` settings from configuration when upgrading to 9.0.0.

## Deprecations and removed interfaces

### Deprecation checks for hidden indices

The Deprecation Info API includes hidden user indices in its checks and filters out system indices and system data streams. [Hidden indices](https://github.com/elastic/elasticsearch/pull/118035) · [System resources](https://github.com/elastic/elasticsearch/pull/122951)

### ES|QL query logging

ES|QL query logging emits a deprecation warning in 9.4.2.

### Generic `logs` stream type

The `logs` data stream type is deprecated in 9.4.0.

### `aggregate_metric_double` mapping parameter

The `default_metric` parameter is deprecated in 9.4.0. Check field mappings and templates that set it.

### ILM rollover size condition

Starting in 9.3.0, using `max_size` in an ILM `rollover` action emits a deprecation warning.

### Lenient boolean values

In 9.3.0, lenient boolean values are deprecated for boolean system properties and boolean analysis settings in third-party plugins. Use `true` or `false` in those settings.

### Built-in reporting role

The built-in `reporting_user` role uses reserved Kibana privileges in 9.0.6 and 9.1.3.

### Merge-scheduler thread-pool setting

The `indices.merge.scheduler.use_thread_pool` setting is deprecated in 9.0.3. Check node configuration for explicit overrides.

### ES|QL metadata syntax

ES|QL removes bracketed `METADATA` lists in 9.0.0. Write the fields as a comma-separated list after `METADATA`.

```esql
FROM my-index METADATA _id, _index
```

### Machine-learning job flush API

The machine-learning job flush API emits a deprecation warning in 9.0.0.

### `elser` inference service

The Inference API deprecates `elser` as a service identifier in 9.0.0. Check inference endpoint definitions that select this service.

### Behavioral Analytics collections

The Behavioral Analytics APIs for creating, reading, updating, and deleting collections are deprecated in 9.0.0.

### Legacy monitoring REST APIs

The legacy monitoring REST APIs are deprecated in 9.5.3. Check monitoring integrations that call these endpoints directly.

### Implicit child logger configuration

In 9.5.0, logger setting updates that implicitly configure child loggers are deprecated. Configure affected child loggers explicitly before 10.0, when implicit configuration on updates is removed.

### Monitoring plugin collection and shipping

Using the built-in Monitoring plugin to collect and ship monitoring data is deprecated in 9.5.0. Move both collection and shipping off the plugin before upgrading to 10.0, when this functionality is removed.

### Deprecation logging keyword

In 9.0.0, update consumers of deprecation logs to match `elasticsearch.deprecation` in place of `deprecation.elasticsearch`.

## Write consistency, query correctness, and merge failures

### Bulk writes can leave replicas divergent in 9.5.0–9.5.2

If a primary node crosses its indexing-pressure limit while processing a bulk request, it can apply some items without replicating them, leaving unacknowledged writes intermittently visible in searches and preventing translog trimming, which can increase disk usage and prolong recovery. Upgrade to 9.5.3 or later. [Detection and workarounds](https://github.com/elastic/elasticsearch/issues/158212)

### Boolean queries can return false positives on unindexed fields

In 9.5.0, Query DSL and ES|QL searches using bulk scoring can return false positives on fields with `index: false`, including in time-series and columnar indices and data streams, when a Boolean query combines `must_not` with `must`, `filter`, or `should`. Version 9.5.1 fixes the `term` and `range` query paths, and 9.5.2 completes the fix for multi-value `terms` queries.

### Incorrect ES|QL results with two grouping keys

Starting in 8.16.0, `STATS ... BY keyword1, keyword2` can return incorrect results when there are exactly two `keyword` grouping fields and the first has more than 65k distinct values (fixed in 8.17.9, 8.18.7, and 9.0.4). On affected versions, put the lower-cardinality field first or filter rows before `STATS` to reduce the first field's cardinality.

### Merge failures after shrinking TSDB and LogsDB indices

In 9.1.0 and 9.1.1, merges can fail on shrunk TSDB and LogsDB indices. Omit force merges after shrink in ILM, or set the following JVM option on all data nodes and perform a rolling restart, removing the option when upgrading to 9.1.2.

```text
-Dorg.elasticsearch.index.codec.tsdb.es819.ES819TSDBDocValuesConsumer.enableOptimizedMerge=false
```

### Merge disk checks in 9.0.3

Version 9.0.3 defaults `indices.merge.disk.check_interval` to `0s`. Keep the check disabled because re-enabling it can leave shard closure or relocation waiting for more disk space.

## Inference, GPU, and vector upgrade issues

### Trained model request limits in 9.3.6

The create trained model API can reject previously valid requests in 9.3.6 due to caps on `description`, `tags`, `prefix_strings.ingest_prefix`, `prefix_strings.search_prefix`, `input.field_names`, `default_field_map`, and `metadata`. The fix is in 9.3.7.

### GPU usage stats and transport warnings in 9.3.1

On multi-node clusters in 9.3.1, `_xpack/usage` can omit GPU stats for nodes without a GPU and repeatedly emit `OutboundHandler` warnings. Temporarily raise the handler's log level to `ERROR` until upgrading to 9.3.2.

```http
PUT /_cluster/settings
{
  "persistent": {
    "logger.org.elasticsearch.transport.OutboundHandler": "ERROR"
  }
}
```

### DiskBBQ licensing on upgrade

From 9.3.0, creating a `bbq_disk` index requires an Enterprise license. `bbq_disk` indices created on 9.2 without that license can still be updated and queried after upgrading.

### Direct I/O for `bbq_hnsw` rescoring in 9.1.0

In 9.1.0, direct I/O is enabled by default and can slow `bbq_hnsw` searches when vector data fits in memory (`bbq_hnsw` is the default for new dense vector fields with more than 384 dimensions in that release). Set the following JVM option on all search nodes and restart them, then remove the override in 9.1.1.

```text
-Dvector.rescoring.directio=false
```

## Authentication and repository workarounds

### Active Directory authentication in 9.0.0

In 9.0.0, the default entitlement policy blocks outbound LDAP connections used by Active Directory authentication. To temporarily permit those connections, add this JVM option to `workaround-127061.options` in the JVM options directory.

```text
-Des.entitlements.policy.x-pack-core=dmVyc2lvbnM6CiAgLSA4LjE4LjAKICAtIDkuMC4wCnBvbGljeToKICB1bmJvdW5kaWQubGRhcHNkazoKICAgIC0gc2V0X2h0dHBzX2Nvbm5lY3Rpb25fcHJvcGVydGllcwogICAgLSBvdXRib3VuZF9uZXR3b3Jr
```

### GCS repositories using Application Default Credentials

GCS repository operations using Application Default Credentials can fail with `NotEntitledException` in 9.2.8 and 9.3.3 (fixed in 9.2.9 and 9.3.4, respectively). Until upgrading, add only the JVM option for your version to `workaround-gcsadc.options` in the JVM options directory.

```text
# 9.2.8
-Des.entitlements.policy.repository-gcs=dmVyc2lvbnM6CiAgLSA5LjIuOApwb2xpY3k6CiAgQUxMLVVOTkFNRUQ6CiAgICAtIHNldF9odHRwc19jb25uZWN0aW9uX3Byb3BlcnRpZXMKICAgIC0gb3V0Ym91bmRfbmV0d29yawogICAgLSBmaWxlczoKICAgICAgICAtIHJlbGF0aXZlX3BhdGg6ICIuY29uZmlnL2djbG91ZCIKICAgICAgICAgIHJlbGF0aXZlX3RvOiBob21lCiAgICAgICAgICBtb2RlOiByZWFkCg==
# 9.3.3
-Des.entitlements.policy.repository-gcs=dmVyc2lvbnM6CiAgLSA5LjMuMwpwb2xpY3k6CiAgQUxMLVVOTkFNRUQ6CiAgICAtIHNldF9odHRwc19jb25uZWN0aW9uX3Byb3BlcnRpZXMKICAgIC0gb3V0Ym91bmRfbmV0d29yawogICAgLSBmaWxlczoKICAgICAgICAtIHJlbGF0aXZlX3BhdGg6ICIuY29uZmlnL2djbG91ZCIKICAgICAgICAgIHJlbGF0aXZlX3RvOiBob21lCiAgICAgICAgICBtb2RlOiByZWFkCg==
```

### S3 repository analysis before 9.3.0

If an S3 repository analysis fails on linearizable register operations before 9.3.0, run the analysis on a one-node cluster with `?register_operation_count=1` to skip those checks. The fix is in 9.3.0.
