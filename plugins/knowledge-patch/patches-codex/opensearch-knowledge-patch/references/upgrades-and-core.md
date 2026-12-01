# Upgrades and Core Compatibility

## Upgrade prerequisites, distributions, and runtimes

### 2.19 container base image

(github-releases) The 2.19.4 container build switches from `centos:8` to `almalinux:8`.

### Amazon Linux 2 support

(3.8.0-update-2) Amazon Linux 2 is scheduled for deprecation as a supported operating system and build image in a future release.

### Artifact signing keys

(3.0.0) Verify artifacts for 3.0.0 and later with the `release@opensearch.org` PGP key, which is scheduled to expire on March 6, 2027. The previous key is reserved for 2.x releases. [Download the signing key](https://opensearch.org/verify-signatures.html)

(ersion-history) The 2.19.2 release introduces a new PGP key for verifying artifacts. Account for the key change when updating automated signature verification on the 2.19 branch.

### Bundled Java

(3.7.0-update-2) The distribution bundles JDK 25.0.3.

### Bundled Java

(2026-10-opensearch-project-opensearch-release-notes) OpenSearch 2.19.7 bundles JDK `21.0.12.1+1`.

### Bundled Java and build tooling

(3.4.0-update-2) The distribution bundles JDK 25. Source builds use Gradle 9.2, and the build tooling and test suite can run in a FIPS environment.

### Bundled Java and build tooling

(2026-09-opensearch-project-opensearch-release-notes) OpenSearch 3.9.0 bundles JDK 25.0.4.1+1, uses Lucene 10.5.1, and builds with Gradle 9.7.1.

### Bundled Java and Lucene

(2026-11-opensearch-project-opensearch-release-notes) OpenSearch 3.10.0 bundles JDK `25.0.5+8` and uses Lucene `10.6.0`. OpenSearch 3.10.1 bundles JDK `25.0.5.1+2` in all distributions, and 2.19.8 bundles JDK `21.0.13.1+2`.

### Container base image

(3.5.0-update-2) The OpenSearch container build moves to `almalinux:10`.

### Dashboards compatibility with 3.3.2

(github-releases) OpenSearch 3.3.2 pairs with OpenSearch Dashboards 3.3.0.

### Dashboards runtime and builds

(3.5.0) Dashboards deprecates Node.js 20 in favor of Node.js 22. Builds use Rspack in place of Webpack 4.

### Dashboards visualization plugin

(breaking-changes) Dashboards 3.0 removes the `dashboards-visualizations` plugin, including its Gantt chart. Use Vega for custom visualizations or Trace Analytics for trace views.

### Discover DataGrid

(breaking-changes) Dashboards 3.0 removes the DataGrid table from Discover.

### Docker build architectures

(3.6.0-update-2) Docker distribution builds support `ppc64le`, `arm64`, and `s390x` targets.

### Experimental Views removal

(2026-11-opensearch-project-opensearch-release-notes) OpenSearch 3.10.0 removes the experimental Views feature. Deployments using it must migrate those workloads before upgrading.

### Index compatibility on upgrade

(breaking-changes) Before upgrading to 3.0, reindex all indexes created before OpenSearch 2.x, including system indexes.

### Intel macOS archives

(2026-11-opensearch-project-opensearch-release-notes) OpenSearch 3.10.0 drops the macOS x64 archive distribution.

### Jackson 2.x in extensions

(2026-09-opensearch-project-opensearch-release-notes) OpenSearch core removes its Jackson 2.x dependencies. Extensions that use Jackson 2.x directly should declare their own dependencies.

### Java runtime and plugin permissions

(3.0.0) OpenSearch requires Java 21 or later. A Java agent now enforces privileged calls, using policy files to grant permissions to individual codebases.

### Legacy distribution availability

(ersion-history) On the 1.3 branch, RPM installation is available as of 1.3.2, Windows support as of 1.3.7, and Debian support as of 1.3.9. The 2.x release history lists Windows support in 2.4.0 and Debian packages in 2.5.0.

### Legacy Observability notebooks and migration

(3.0.0-update-2) Dashboards Observability removes support for legacy notebooks.

(breaking-changes) Before upgrading to 3.0, migrate notebooks stored in `.opensearch-observability` to the `.kibana`-backed notebook format introduced in 2.17.

### Main-response version override

(breaking-changes) Remove `compatibility.override_main_response_version` before upgrading to 3.0.

### Nested objects during 6.8 migration

(breaking-changes) Shard relocation from Elasticsearch OSS 6.8 to OpenSearch 1.x can fail if any document contains more than 10,000 nested JSON objects across all fields. Check the data before migration because 6.8 has no `index.mapping.nested_objects.limit` setting.

### Node configuration compatibility

(3.0.0-update-2) Remove `mmap.extensions` from node configuration and drop `transport-nio` from plugin installation. The release also drops the `COMPAT` locale provider.

### Performance Analyzer Java compatibility

(3.4.0) Performance Analyzer's minimum compatible Java version is 21.

### Performance Analyzer Java selection

(ersion-history) Starting in 1.3.0, Performance Analyzer honors `OPENSEARCH_JAVA_HOME` when choosing its Java runtime.

### Performance Analyzer RCA

(breaking-changes) OpenSearch 3.0 removes the `performance-analyzer-rca` agent. Use the Telemetry plugin with OpenTelemetry for performance metrics.

### Removed Dashboards options

(3.0.0-update-2) Discover drops the `newExperience` table option. Dashboards extensions must remove references to `CssDistFilename`, `HttpFetchOptions.withLongNumerals`, and the bundled `@elastic/filesaver` package.

### Removed test thread-pool settings

(breaking-changes) Remove `thread_pool.test.max_queue_size` and `thread_pool.test.min_queue_size` from configurations for 3.0.

### Searchable snapshot node role

(breaking-changes) Before upgrading to 3.0, assign the `warm` role to nodes that host searchable snapshot shards. Searchable snapshot support moves from the `search` role to `warm`.

### Shiro identity plugin removal

(3.5.0-update-2) The core distribution's plugin tree drops `identity-shiro`.

### Upcoming operating-system deprecations

(3.0.0-update-2) The release announces future deprecation of Ubuntu Linux 20.04 for both the server and Dashboards, and of Amazon Linux 2 for Dashboards.

### Windows services with OpenJDK

(github-releases) OpenSearch 3.6.0 updates the Windows service wrapper to procrun 1.5.1, allowing the service to start with OpenJDK on affected installations.

## Client and plugin development

### Adding nodes to a Gradle development cluster

(2026-11-opensearch-project-opensearch-release-notes) In 3.10.0, a second `./gradlew run` invocation can add nodes to the development cluster started by the first invocation.

### Authorization plugin metadata

(2026-11-opensearch-project-opensearch-release-notes) In 3.10.0, REST route metadata identifies administrative routes for authorization plugins. Plugins can discover registered action names through `DynamicActionRegistry`.

### Case-insensitive map filtering

(3.4.0-update-2) The Java `XContentMapValues.filter` utility matches field names case-insensitively. Include and exclude patterns can match keys that differ only in case.

### Composite indexes with Custom Codecs

(3.2.0-update-2) The Custom Codecs plugin supports composite indexes.

### Cross-cluster replication engine policy

(2026-09-opensearch-project-opensearch-release-notes) Replication extensions can supply a `PrimaryOperationPolicy` through `EngineConfig` to control primary operations.

### Demo security in Gradle runs

(3.5.0-update-2) From a source checkout, `./gradlew run -PinstalledPlugins="['opensearch-security']"` installs demo security configuration in the local development cluster.

### Dynamic mapping extension points

(2026-09-opensearch-project-opensearch-release-notes) The mapping SPI lets plugins supply dynamic field-type inference and types for dynamic templates.

### Extended plugin dependencies

(3.5.0-update-2) The plugin loader allows plugins being extended to share transitive dependencies. You can uninstall a plugin when other installed plugins extend it only optionally.

### Field filtering for plugins

(2026-11-opensearch-project-opensearch-release-notes) In 3.10.0, plugins can access the extended `getFieldFilter()` contract through `FieldFilterProvider` and `PluginComponentRegistry`.

### Index reader wrapper composition

(2026-11-opensearch-project-opensearch-release-notes) In 3.10.0, additional index reader wrappers compose beneath the wrapper set through `setReaderWrapper`.

### Java client transport migration

(3.0.0-update-2) Java client transports move to Apache HttpClient and HttpCore 5.x. Server plugins using the internal client need to update imports such as `import org.opensearch.transport.client.Client;`.

### Java high-level REST client compatibility

(breaking-changes-update-2) The Java high-level REST client drops JDK 8 support in 2.0.0. Upgrade the application runtime before upgrading the client dependency.

(2026-09-opensearch-project-opensearch-release-notes) `RestHighLevelClient` is deprecated in 3.9.0. Use the `opensearch-java` client for Java integrations.

### Java map filter case sensitivity

(github-releases) In 2.19.5, Java callers of `XContentMapValues.filter` can pass case sensitivity as an argument when matching keys against include and exclude patterns.

### Local Security plugin development

(3.8.0) Run `./gradlew run` from the Security plugin checkout to start the plugin locally.

### Parent action in system-generated processors

(github-releases) In 3.8.0, `ProcessorGenerationContext` exposes the parent action name. Plugins that generate processors can use it to vary the generated logic by action.

### Plugin codec registration

(3.5.0) `EnginePlugin.getAdditionalCodecs()` lets plugins register additional codecs. Custom Codecs uses this extension so its codecs can work with indexes that also use k-NN or Neural Search.

### Plugin configuration directories

(github-releases) Starting in 2.19.4, plugin installation can copy directories into the plugin's configuration directory. Plugin packages can preserve a directory hierarchy for bundled configuration files.

### Plugin dependency ranges

(3.4.0-update-2) The `dependencies` entry in `plugin-descriptor.properties` supports SemVer ranges for declaring compatibility.

### Plugin REST headers

(3.4.0-update-2) `ActionPlugin.getRestHandlerWrapper` receives the registry of headers declared by `ActionPlugin.getRestHeaders`. Security carries those declared headers into the thread context for tracing.

### QAT-accelerated compression

(3.1.0) The Custom Codecs plugin supports Zstandard compression accelerated by QuickAssist Technology (QAT).

### Routing in change data capture

(2026-09-opensearch-project-opensearch-release-notes) `Translog.Delete` preserves document routing for replication consumers that process delete records.

### Security package migration

(3.0.0-update-2) Security classes in `com.amazon.dlic` move under `org.opensearch.security`. Update Java imports for integrations that reference those classes.

### Shard pruning metadata

(2026-09-opensearch-project-opensearch-release-notes) Plugins can produce `FieldDomain` metadata for the `can_match` phase to use when deciding which shards to skip.

### Snapshot restore callbacks

(2026-11-opensearch-project-opensearch-release-notes) Plugins can implement `RestoreListenerPlugin` in 3.10.0 to receive a callback after a snapshot restore finishes.

### Streaming search context for plugins

(github-releases) In 3.6.0, plugins can use the streaming-request flag in `SearchRequestContext` to distinguish streaming searches.

### Thread-context permissions

(3.0.0-update-2) The Java agent checks `ThreadContextPermission` for `stashAndMergeHeaders`, `stashWithOrigin`, and `markAsSystemContext`. Review the policy grants for custom plugins that call these methods.

### Virtual-thread executors

(2026-09-opensearch-project-opensearch-release-notes) OpenSearch's `ThreadPool` supports executors that run each task on its own virtual thread.

## Mappings, analysis, ingest processors, and document source

### Base64 vector ingestion

(3.8.0-update-2) Send a base64-encoded string for a `knn_vector` value when indexing a document. This adds an input format alongside JSON arrays.

### Cartesian field mappings

(ersion-history) OpenSearch 2.4.0 adds `xy_point` and `xy_shape` for indexing Cartesian coordinates.

### Context-aware index criteria

(3.6.0-update-2) Updates to criteria fields on context-aware indexes are rejected.

### Data stream backing indexes

(3.8.0-update-2) Use `POST /_data_stream/_modify` to change the backing indexes of an existing data stream.

### Derived document source

(version-history) OpenSearch 3.2.0 introduces derived source for documents. When enabled, OpenSearch reconstructs `_source` from indexed data on retrieval.

### Derived source with match-only text

(2026-11-opensearch-project-opensearch-release-notes) In 3.10.0, OpenSearch stores `match_only_text` fields when derived source is enabled.

### Dotted fields in mappings with disabled objects

(github-releases) OpenSearch 3.8.0 preserves literal dotted field names when parsing arrays with `disable_objects` and resolves those field names in queries. A literal key such as `service.name` can be addressed by its full name.

### Dotted paths in legacy index templates

(github-releases) In 3.8.0, V1 index template merges preserve inherited dynamic-object settings for dotted field paths.

### Dynamic mapping for pluggable data formats

(github-releases) Starting in 3.7.0, indexes that use pluggable data formats support dynamic mapping of incoming fields.

### Empty list settings

(3.0.0-update-2) List-valued settings now parse the quoted string `"[]"` as an empty list.

### Field capabilities with disabled objects

(3.6.0-update-2) The `_field_caps` API returns field capabilities for `disable_objects` mappings and preserves the mapped field names.

### Field mapping metadata

(3.7.0-update-2) Field-level `meta` accepts any number of entries with string values.

### Geopoint copying

(3.6.0-update-2) `copy_to` works with `geo_point` values supplied in object or array form.

### Geospatial coordinate limits

(3.5.0-update-2) Geospatial validates coordinate limits for lines and polygons, including polygon holes.

### Hunspell dictionary packages

(3.6.0-update-2) Use `ref_path` to load a packaged Hunspell dictionary with tenant isolation.

### Hybrid store mmap extensions

(breaking-changes-update-2) OpenSearch 3.0 removes the `index.store.hybrid.mmap.extensions` setting. Remove the key from index settings and templates before upgrading.

### HyperLogLog rollup fields

(3.5.0-update-2) The `hll` field mapper supports cardinality rollups by storing HyperLogLog sketches for distinct counts.

### Index creation timestamps

(3.4.0-update-2) Set `index.creation_date` in epoch milliseconds when creating an index or in `index_settings` when restoring a snapshot. This lets migrations preserve the original creation time.

```http
PUT /events-v2
{
  "settings": {"index.creation_date": 1765843200000}
}
```

### Indexing fields outside the source

(3.7.0-update-2) Indexing supports `extra_fields` for values such as vectors that are indexed outside `_source`.

### IP2Geo redirects

(3.2.0-update-2) IP2Geo rejects redirects. Configure the source URL to serve the data directly.

### Literal dots in field names

(3.5.0-update-2) A dotted name such as `service.name` can identify a single literal field. This lets you keep dotted keys from incoming documents as field names.

### MinHash analyzer parameter limits

(2026-11-opensearch-project-opensearch-release-notes) OpenSearch 3.10.0 and 2.19.8 enforce bounds on `min_hash` token filter parameters.

### Nested and flat object fields in data formats

(2026-11-opensearch-project-opensearch-release-notes) In 3.10.0, pluggable data formats have extension points for `nested` and `flat_object` fields.

### Nested text embedding field maps

(breaking-changes) In 2.19.0, `text_embedding` stops resolving `_ingest._value` references in `field_map`. Map the nested input path directly to its embedding field.

```json
{
  "text_embedding": {
    "model_id": "<model-id>",
    "field_map": {"books.title": "title_embedding"}
  }
}
```

### Path hierarchy tokenizer

(3.0.0-update-2) The camel-case `PathHierarchy` tokenizer name is deprecated. Use `"tokenizer": "path_hierarchy"` in analyzer definitions.

### Pattern-based field definitions

(3.7.0-update-2) Dynamic properties let a mapping define fields by pattern. Indexing a new field that matches a pattern can use the definition without updating the cluster-state mapping.

### Pluggable index data formats

(3.7.0-update-2) The data-format-aware engine supports multi-format indexing with Lucene and a Parquet data-format plugin. Data-format defaults can be set cluster-wide, and Parquet encoding and compression can be configured per column.

### Reloading analyzer resources

(3.7.0) Use `_refresh_search_analyzers?reload_cached_resources=true` to reload cached resources such as Hunspell dictionaries without restarting nodes. The refresh API also works on indexes with a metadata-write block, such as replication followers.

### Romanian analyzer normalization

(breaking-changes) In 3.0, the `romanian` analyzer normalizes cedilla letters such as `ş` and `ţ` to `ș` and `ț`. Reindex existing Romanian documents to apply the same analysis to stored terms.

### Scripted source access

(2026-11-opensearch-project-opensearch-release-notes) OpenSearch 3.10.1 restores scripted source reads on compound segments when the Java agent is active.

### Source filtering validation

(3.7.0-update-2) Ambiguous `_source` filters are subject to validation and deprecation warnings. Java callers should use the static `FetchSourceContext` constants in place of its deprecated boolean constructor.

### Splitting values in ingest pipelines

(3.7.0-update-2) Use `SplitToFieldsProcessor` to distribute parts of a split value into separate target fields.

### Timestamp skip lists on upgrade

(3.3.1) The date mapping parameter `skip_list` defaults to `true` for new `@timestamp` fields created with 3.3.0 or later. When older indexes are upgraded, their `@timestamp` fields and date fields used for index sorting retain `skip_list: false`.

### Truncation in keyword normalizers

(3.4.0-update-2) Custom keyword normalizers can use the `truncate` token filter. This index configuration limits normalized `code` values to eight characters.

```http
PUT /catalog
{
  "settings": {
    "analysis": {
      "filter": {"code_length": {"type": "truncate", "length": 8}},
      "normalizer": {"short_code": {"type": "custom", "filter": ["code_length"]}}
    }
  },
  "mappings": {
    "properties": {"code": {"type": "keyword", "normalizer": "short_code"}}
  }
}
```

### Wildcard field doc values

(3.4.0-update-2) New `wildcard` field mappings default to `doc_values: true`. Set `doc_values` to `false` explicitly if the field should omit doc values.

### Wildcard field matching on 2.19

(github-releases) OpenSearch 2.19.6 corrects case-insensitive matching and escaped patterns in queries on fields mapped as `wildcard`.

## Request validation and query behavior

### 64-bit bitmap queries

(3.6.0-update-2) Bitmap queries support 64-bit values through `bitmap64`.

### Bulk request compatibility

(3.0.0) Bulk document IDs are limited to 512 bytes. Remove the deprecated `batch_size` parameter from `/_bulk` calls.

### CAT row limits

(2026-11-opensearch-project-opensearch-release-notes) In 3.10.0, CAT APIs accept `limit` to cap the result rows and reject invalid limit values. Combine it with a sort to retrieve the top rows.

```http
GET /_cat/indices?s=docs.count:desc&limit=5
```

### Cluster setting validation

(2026-11-opensearch-project-opensearch-release-notes) In 3.10.0, out-of-range cluster setting updates fail during validation, before OpenSearch applies them.

### Completion suggester state limit

(2026-09-opensearch-project-opensearch-release-notes) The completion suggester now caps `max_determinized_states`.

### Default BM25 similarity

(3.0.0) The default similarity changes from `LegacyBM25Similarity` to `BM25Similarity`. Recheck score thresholds against the new default when upgrading.

### JSON property name limit

(breaking-changes) In 3.0, the JSON parser defaults to a maximum property name length of 50,000 bytes or characters, depending on the input source.

### Multi-search template request limits

(2026-11-opensearch-project-opensearch-release-notes) In 3.10.0, `_msearch/template` enforces a subrequest count limit and applies circuit breaking.

### Multivalue document counts

(3.8.0-update-2) The `multivalue_doc_count` aggregation counts documents that have at least two values for the aggregated field.

### Mustache partials

(3.8.0-update-2) Core and Learning to Rank search templates no longer resolve Mustache partial includes. Inline the content of any partial that a template depends on.

### Nested query depth setting

(breaking-changes) In 3.0, `index.query.max_nested_depth` caps the number of levels of `nested` queries. It defaults to `20` and accepts values of at least `1`.

### Paginated CAT APIs

(ersion-history) OpenSearch 2.18.0 adds paginated CAT APIs for retrieving large listings in batches.

### Query clause limit responses

(2026-09-opensearch-project-opensearch-release-notes) `too_many_clauses` and `too_many_nested_clauses` now return HTTP 400.

### Query nesting limit

(3.0.0-update-2) Query parsing enforces a maximum nesting depth. Flatten generated query trees that exceed the limit.

### Query-string length limit on 2.19

(github-releases) OpenSearch 2.19.4 adds the cluster setting `search.query.max_query_string_length` to cap search query-string length.

```yaml
search.query.max_query_string_length: 4096
```

### Query-string length monitoring

(3.4.0-update-2) Set the cluster setting `search.query.max_query_string_length_monitor_only` to `true` to monitor queries that exceed the query-string length limit while continuing to accept them.

### Query-string parenthesis depth

(2026-10-opensearch-project-opensearch-release-notes) Set `search.query.max_query_nesting_depth` to cap parenthesis nesting inside `query_string` expressions.

```yaml
search.query.max_query_nesting_depth: 100
```

### Request depth limits

(3.8.0-update-2) The default content nesting limit is 1,000. The transport stream depth limit is independent of the XContent nesting limit.

### REST failure responses

(3.8.0-update-2) `OpenSearchTimeoutException` maps to HTTP 504. Malformed mappings that cause a type mismatch during index creation return HTTP 400.

### Scripted metric combine results

(3.7.0-update-2) A `scripted_metric` aggregation can handle a `null` result from its combine script.

### Terms lookup clause limits

(3.6.0-update-2) Terms lookup subqueries honor the cluster's `max_clause_count` setting.

### Wildcard case handling on text fields

(breaking-changes) Starting in 2.5.0, `wildcard` queries on `text` fields honor `case_insensitive`. Existing patterns that relied on the previous behavior can return different matches.

## Snapshots, remote storage, and tiering

### Azure repository blob operations

(2026-11-opensearch-project-opensearch-release-notes) In 3.10.0, Azure Blob Storage repositories support conditional blob writes. Blob existence checks propagate storage failures to the caller.

### Deletion-only snapshot policies

(3.8.0) Dashboards can open Snapshot Management policies that specify deletion without creation.

### Full-copy snapshots for pluggable formats

(2026-11-opensearch-project-opensearch-release-notes) OpenSearch 3.10.0 supports full-copy snapshots of shards that use a pluggable data format.

### Index-level encryption for snapshots and remote storage

(3.5.0-update-2) Index-level encryption supports snapshots and remote-store indexes. Crypto store settings are immutable once configured.

### Listing repositories with legacy snapshots

(github-releases) In 3.8.0, you can list snapshots in a repository that also contains legacy Elasticsearch snapshots.

### Remote-store flush controls

(2026-09-opensearch-project-opensearch-release-notes) Remote-backed shards again flush based on size. Cluster-level settings control flushing of uncommitted segments, and changes to `index.periodic_flush_interval` take effect on running shards.

```http
PUT /logs/_settings
{"index.periodic_flush_interval": "1m"}
```

### Remote-store primary recovery

(2026-09-opensearch-project-opensearch-release-notes) OpenSearch automatically restores a remote-backed primary after node loss if no valid shard copy survives.

### Remote-store segment replication

(2026-11-opensearch-project-opensearch-release-notes) In 3.10.0, segment replication works in `segments_only` remote-store mode. Segment replication lag metrics exclude recovering replicas.

### Repository and analyzer paths

(3.8.0-update-2) An FS snapshot repository's `base_path` must stay within `path.repo`. Analyzer file paths are also checked against their allowed directory.

### Rollover and index blocks

(3.8.0-update-2) For alias rollover, the block check applies only to the write index. Blocks on other indexes in the alias no longer prevent rollover.

### S3 API call timeout

(2026-11-opensearch-project-opensearch-release-notes) In 3.10.0, `s3.client.<name>.api_call_timeout` caps the total duration of an S3 API call for the named client.

```yaml
s3.client.default.api_call_timeout: 30s
```

### S3 repository address resolution

(3.5.0-update-2) The `repository-s3` plugin lets the S3 SDK resolve the service URL from the supplied bucket name or ARN.

### S3 repository checksums

(3.4.0-update-2) The `repository-s3` plugin recognizes the legacy MD5 checksum calculation setting defined by `S3Repository.LEGACY_MD5_CHECKSUM_CALCULATION`.

### S3 repository encryption compatibility

(breaking-changes-update-2) If S3-compatible storage rejects uploads after a 3.8.0 upgrade with `Server side encryption specified but KMS is not configured`, set `server_side_encryption_type` to `bucket_default` to omit the upload encryption header. Set it in the repository's settings when registering or updating a snapshot repository, or use the node attribute in `opensearch.yml` for remote-backed storage.

```json
{
  "type": "s3",
  "settings": {
    "bucket": "snapshot-bucket",
    "server_side_encryption_type": "bucket_default"
  }
}
```

```yaml
node.attr.remote_store.repository.my-repository.settings.server_side_encryption_type: bucket_default
```

### S3 server-side encryption default

(2026-09-opensearch-project-opensearch-release-notes) The default S3 `server_side_encryption_type` is `bucket_default` in 3.9.0.

### Search-only indexes on remote storage

(3.0.0) Remote store clusters can scale indexing and search separately. Use the `_scale` API to turn off all writers for a write-once index and keep serving searches.

### Shallow snapshots for pluggable data formats

(github-releases) In 3.7.0, shallow snapshots v2 support indexes that use the data-format-aware engine.

### Shallow snapshots of remote-backed indexes

(ersion-history) Starting in 2.11.0, shallow snapshots can reference index data already in remote-backed storage.

### Shard failure on snapshot corruption

(2026-11-opensearch-project-opensearch-release-notes) In 3.10.0, OpenSearch fails the shard when a snapshot encounters a corrupt commit.

### Snapshot deletion patterns

(3.4.0) Snapshot Management accepts comma-separated snapshot patterns for deletion, such as `daily-*,weekly-*`.

### Snapshot Management behavior

(3.3.0) Snapshot Management can delete snapshots that were created manually. Its snapshot creation step excludes cluster global state.

### Snapshot repository encryption

(3.4.0-update-2) Snapshot repositories can combine server-side and client-side encryption when the corresponding option is enabled.

### Snapshot repository settings

(3.8.0-update-2) Snapshot repository resilience controls include `snapshot.repository.io_timeout`, `max_outstanding_ops`, and `cleanup_stale_blobs`. The synchronous S3 client honors `request_timeout`, and the default S3 server-side encryption type sends the `AES256` header.

### Warm-node block cache

(3.7.0-update-2) Warm nodes can use the Foyer block cache plugin. REST APIs can prune the block cache and report detailed file-cache statistics.

### Writable warm tiering

(3.7.0-update-2) The server implements `HotToWarm`, `WarmToHot`, and `CancelTiering` for migrations and `GetTieringStatus` and `ListTieringStatus` for status checks. Hot-to-warm migration of data-format-aware indexes enforces a write block.

## Pull-based ingestion

### Adaptive shard selection for pull-based ingestion

(version-history) OpenSearch 3.6.0 adds adaptive shard selection for indexes that use pull-based ingestion.

### Experimental pull-based ingestion

(3.0.0) OpenSearch can pull records directly from Kafka or Kinesis and handle backpressure. Enable the feature explicitly before configuring a streaming source.

### Field mapping for ingestion messages

(3.6.0-update-2) Select the `field_mapping` message mapper to map fields from incoming records and supply its configuration in `mapper_settings`.

### Hive pull-based ingestion

(3.8.0-update-2) The `ingestion-hive` plugin lets OpenSearch pull ingestion data from Hive tables.

### Object-store pull-based ingestion

(2026-11-opensearch-project-opensearch-release-notes) In 3.10.0, pull-based ingestion can read from an object-store source.

### Pull-based ingestion availability

(3.6.0-update-2) Pull-based ingestion is now a public API. A warmup phase lets the index catch up with its streaming source before serving searches.

### Pull-based ingestion payload decoders

(2026-09-opensearch-project-opensearch-release-notes) The pull-based ingestion framework supports custom decoders for incoming message payloads.

### Pull-based ingestion payloads and consumer settings

(3.4.0-update-2) Pull-based ingestion accepts raw payloads and supports message mappers. Consumer configuration can be updated dynamically, and a pointer-based lag metric exposes ingestion backlog.

### Pull-based ingestion settings

(3.7.0-update-2) Pull-based ingestion can configure the strategy that maps shards to source partitions. For Kafka ingestion, the metadata lookup timeout is also configurable.
