# Upgrades and Platform Compatibility

## HTTP and streaming transports

### Arrow Flight during mixed-version operation (2026-09-opensearch-project-opensearch-release-notes)

In a mixed-version cluster, stream connections skip nodes that lack a stream address.

### Arrow Flight memory defaults (2026-09-opensearch-project-opensearch-release-notes)

`arrow.flight.channel.outbound_buffer_threshold` defaults to 512 KB, down from 64 MB. Arrow native memory pools stay bounded when `node.native_memory.limit` is unknown.

### Compressed HTTP request bodies (3.8.0-update-2)

The `reactor-netty4` transport accepts gzip- and deflate-compressed request bodies. Send the corresponding `Content-Encoding` header with the compressed body.

### Cross-cluster streaming (3.8.0-update-2)

The remote cluster client supports cross-cluster streaming over Arrow Flight.

### Experimental Arrow Flight streaming (3.3.0)

The opt-in Arrow Flight transport exposes `StreamTransportService` for node-to-node streaming. Experimental streaming aggregations send partial results per Lucene segment to coordinators for reduction.

### Experimental HTTP/3 (3.5.0)

Server-side HTTP/3 support is available as an opt-in feature and is disabled by default.

### HTTP client fallback on platforms without AWS CRT (github-releases)

OpenSearch 3.6.0 uses the Netty HTTP client as a fallback when the AWS CRT HTTP client is unavailable on the target platform.

### HTTP clients (3.8.0-update-2)

The JDK `HttpClient` supports client-side HTTP/3. OpenSearch deprecates its `RestClient` in favor of its internal HTTP client.

### HTTP/3 advertisement (3.5.0-update-2)

The server can advertise HTTP/3 availability to clients using the `Alt-Svc` response header.

### Streaming REST response headers (3.5.0-update-2)

The Reactor Netty 4 streaming transport propagates `X-Opaque-Id` and other response headers on streaming responses.

### Zstandard HTTP request encoding (2026-10-opensearch-project-opensearch-release-notes)

Netty4 and NIO treat `Content-Encoding: zstd` as an unsupported request encoding. Use a supported encoding or send the body uncompressed.

## Java, builds, packaging, and operating systems

### 2.19 artifact verification key (ersion-history)

The 2.19.2 release introduces a new PGP key for verifying artifacts. Account for the key change when updating automated signature verification on the 2.19 branch.

### 2.19 container base image (github-releases)

The 2.19.4 container build switches from `centos:8` to `almalinux:8`.

### Adding nodes to a Gradle development cluster (2026-11-opensearch-project-opensearch-release-notes)

In 3.10.0, a second `./gradlew run` invocation can add nodes to the development cluster started by the first invocation.

### Amazon Linux 2 support (3.8.0-update-2)

Amazon Linux 2 is scheduled for deprecation as a supported operating system and build image in a future release.

### Artifact signing key (3.0.0)

Verify artifacts for 3.0.0 and later with the `release@opensearch.org` PGP key, which is scheduled to expire on March 6, 2027. The previous key is reserved for 2.x releases. [Download the signing key](https://opensearch.org/verify-signatures.html)

### Bundled Java

**Bundled Java (3.7.0-update-2).**

The distribution bundles JDK 25.0.3.

**Bundled Java (2026-10-opensearch-project-opensearch-release-notes).**

OpenSearch 2.19.7 bundles JDK `21.0.12.1+1`.

### Bundled Java and build tooling

**Bundled Java and build tooling (3.4.0-update-2).**

The distribution bundles JDK 25. Source builds use Gradle 9.2, and the build tooling and test suite can run in a FIPS environment.

**Bundled Java and build tooling (2026-09-opensearch-project-opensearch-release-notes).**

OpenSearch 3.9.0 bundles JDK 25.0.4.1+1, uses Lucene 10.5.1, and builds with Gradle 9.7.1.

### Bundled Java and Lucene (2026-11-opensearch-project-opensearch-release-notes)

OpenSearch 3.10.0 bundles JDK `25.0.5+8` and uses Lucene `10.6.0`. OpenSearch 3.10.1 bundles JDK `25.0.5.1+2` in all distributions, and 2.19.8 bundles JDK `21.0.13.1+2`.

### Container base image (3.5.0-update-2)

The OpenSearch container build moves to `almalinux:10`.

### Dashboards runtime and builds (3.5.0)

Dashboards deprecates Node.js 20 in favor of Node.js 22. Builds use Rspack in place of Webpack 4.

### Demo security in Gradle runs (3.5.0-update-2)

From a source checkout, `./gradlew run -PinstalledPlugins="['opensearch-security']"` installs demo security configuration in the local development cluster.

### Docker build architectures (3.6.0-update-2)

Docker distribution builds support `ppc64le`, `arm64`, and `s390x` targets.

### FIPS defaults for plugin builds (3.6.0-update-2)

Flow Framework and SQL source builds default to FIPS 140-3, and ML Commons enables its FIPS flag by default for build and run. To set the SQL build mode explicitly, pass `-Pcrypto.standard=FIPS-140-3` to Gradle.

### Intel macOS archives (2026-11-opensearch-project-opensearch-release-notes)

OpenSearch 3.10.0 drops the macOS x64 archive distribution.

### Jackson 2.x in extensions (2026-09-opensearch-project-opensearch-release-notes)

OpenSearch core removes its Jackson 2.x dependencies. Extensions that use Jackson 2.x directly should declare their own dependencies.

### Java deserialization filtering (3.8.0-update-2)

`bootstrap.serial_filter` controls the process-wide Java `ObjectInputFilter`. With the filter enabled, Java deserialization is rejected by default.

### Java high-level REST client deprecation (2026-09-opensearch-project-opensearch-release-notes)

`RestHighLevelClient` is deprecated in 3.9.0. Use the `opensearch-java` client for Java integrations.

### Java map filter case sensitivity (github-releases)

In 2.19.5, Java callers of `XContentMapValues.filter` can pass case sensitivity as an argument when matching keys against include and exclude patterns.

### Java runtime and plugin permissions (3.0.0)

OpenSearch requires Java 21 or later. A Java agent now enforces privileged calls, using policy files to grant permissions to individual codebases.

### JDK 8 support in the Java high-level REST client (breaking-changes-update-2)

The Java high-level REST client drops JDK 8 support in 2.0.0. Upgrade the application runtime before upgrading the client dependency.

### Legacy distribution availability (ersion-history)

On the 1.3 branch, RPM installation is available as of 1.3.2, Windows support as of 1.3.7, and Debian support as of 1.3.9. The 2.x release history lists Windows support in 2.4.0 and Debian packages in 2.5.0.

### Local Security plugin development (3.8.0)

Run `./gradlew run` from the Security plugin checkout to start the plugin locally.

### Windows services with OpenJDK (github-releases)

OpenSearch 3.6.0 updates the Windows service wrapper to procrun 1.5.1, allowing the service to start with OpenJDK on affected installations.

## Plugin and engine extension contracts

### Case-insensitive map filtering (3.4.0-update-2)

The Java `XContentMapValues.filter` utility matches field names case-insensitively. Include and exclude patterns can match keys that differ only in case.

### Composite indexes with Custom Codecs (3.2.0-update-2)

The Custom Codecs plugin supports composite indexes.

### Cross-cluster replication engine policy (2026-09-opensearch-project-opensearch-release-notes)

Replication extensions can supply a `PrimaryOperationPolicy` through `EngineConfig` to control primary operations.

### Dynamic mapping extension points (2026-09-opensearch-project-opensearch-release-notes)

The mapping SPI lets plugins supply dynamic field-type inference and types for dynamic templates.

### Extended plugin dependencies (3.5.0-update-2)

The plugin loader allows plugins being extended to share transitive dependencies. You can uninstall a plugin when other installed plugins extend it only optionally.

### Index reader wrapper composition (2026-11-opensearch-project-opensearch-release-notes)

In 3.10.0, additional index reader wrappers compose beneath the wrapper set through `setReaderWrapper`.

### Parent action in system-generated processors (github-releases)

In 3.8.0, `ProcessorGenerationContext` exposes the parent action name. Plugins that generate processors can use it to vary the generated logic by action.

### Plugin codec registration (3.5.0)

`EnginePlugin.getAdditionalCodecs()` lets plugins register additional codecs. Custom Codecs uses this extension so its codecs can work with indexes that also use k-NN or Neural Search.

### Plugin configuration directories (github-releases)

Starting in 2.19.4, plugin installation can copy directories into the plugin's configuration directory. Plugin packages can preserve a directory hierarchy for bundled configuration files.

### Plugin dependency ranges (3.4.0-update-2)

The `dependencies` entry in `plugin-descriptor.properties` supports SemVer ranges for declaring compatibility.

### Plugin REST headers (3.4.0-update-2)

`ActionPlugin.getRestHandlerWrapper` receives the registry of headers declared by `ActionPlugin.getRestHeaders`. Security carries those declared headers into the thread context for tracing.

### Snapshot restore callbacks (2026-11-opensearch-project-opensearch-release-notes)

Plugins can implement `RestoreListenerPlugin` in 3.10.0 to receive a callback after a snapshot restore finishes.

### Streaming search context for plugins (github-releases)

In 3.6.0, plugins can use the streaming-request flag in `SearchRequestContext` to distinguish streaming searches.

### Virtual-thread executors (2026-09-opensearch-project-opensearch-release-notes)

OpenSearch's `ThreadPool` supports executors that run each task on its own virtual thread.

## Request parsing and error responses

### JSON property name limit (breaking-changes)

In 3.0, the JSON parser defaults to a maximum property name length of 50,000 bytes or characters, depending on the input source.

### QAT-accelerated compression (3.1.0)

The Custom Codecs plugin supports Zstandard compression accelerated by QuickAssist Technology (QAT).

### Request depth limits (3.8.0-update-2)

The default content nesting limit is 1,000. The transport stream depth limit is independent of the XContent nesting limit.

### REST failure responses (3.8.0-update-2)

`OpenSearchTimeoutException` maps to HTTP 504. Malformed mappings that cause a type mismatch during index creation return HTTP 400.

### Upcoming operating-system deprecations (3.0.0-update-2)

The release announces future deprecation of Ubuntu Linux 20.04 for both the server and Dashboards, and of Amazon Linux 2 for Dashboards.

## Upgrade removals and compatibility

### Dashboards compatibility with 3.3.2 (github-releases)

OpenSearch 3.3.2 pairs with OpenSearch Dashboards 3.3.0.

### Experimental Views removal (2026-11-opensearch-project-opensearch-release-notes)

OpenSearch 3.10.0 removes the experimental Views feature. Deployments using it must migrate those workloads before upgrading.

### Index compatibility on upgrade (breaking-changes)

Before upgrading to 3.0, reindex all indexes created before OpenSearch 2.x, including system indexes.

### Java client transport migration (3.0.0-update-2)

Java client transports move to Apache HttpClient and HttpCore 5.x. Server plugins using the internal client need to update imports such as `import org.opensearch.transport.client.Client;`.

### Main-response version override (breaking-changes)

Remove `compatibility.override_main_response_version` before upgrading to 3.0.

### Nested objects during 6.8 migration (breaking-changes)

Shard relocation from Elasticsearch OSS 6.8 to OpenSearch 1.x can fail if any document contains more than 10,000 nested JSON objects across all fields. Check the data before migration because 6.8 has no `index.mapping.nested_objects.limit` setting.

### Node configuration compatibility (3.0.0-update-2)

Remove `mmap.extensions` from node configuration and drop `transport-nio` from plugin installation. The release also drops the `COMPAT` locale provider.

### Performance Analyzer Java compatibility (3.4.0)

Performance Analyzer's minimum compatible Java version is 21.

### Removed Dashboards options (3.0.0-update-2)

Discover drops the `newExperience` table option. Dashboards extensions must remove references to `CssDistFilename`, `HttpFetchOptions.withLongNumerals`, and the bundled `@elastic/filesaver` package.

### Removed test thread-pool settings (breaking-changes)

Remove `thread_pool.test.max_queue_size` and `thread_pool.test.min_queue_size` from configurations for 3.0.

### Shiro identity plugin removal (3.5.0-update-2)

The core distribution's plugin tree drops `identity-shiro`.

## gRPC APIs and client bindings

### Experimental gRPC transport (3.0.0)

OpenSearch supports protobuf requests over gRPC and concurrent requests on a single connection. The transport is disabled by default.

### gRPC authentication (3.6.0)

The Security plugin supports Basic authentication on the gRPC transport.

### gRPC availability and bulk ingestion

**gRPC bulk ingestion (3.2.0-update-2).**

Bulk document ingestion over gRPC is generally available. The transport also supports k-NN queries and encryption in transit.

**gRPC API general availability (version-history).**

OpenSearch 3.2.0 promotes the gRPC APIs to general availability.

### gRPC bulk indexing outside the source (3.8.0-update-2)

Use `extra_field_values` in gRPC bulk requests to index values outside `_source`. `ExtraFieldValue` supports `double`, `int`, and `long` values.

### gRPC plugin extensions (3.4.0-update-2)

Plugins can register gRPC interceptors with explicit ordering and supply services through the `BindableServices` extension point in `transport-grpc-spi`.

### gRPC point-in-time operations (3.8.0-update-2)

gRPC clients can create and delete point-in-time (PIT) contexts.

### gRPC protobuf versions (github-releases)

The gRPC transport in OpenSearch 3.4.0 uses `opensearch-protobufs` 0.24.0. OpenSearch 3.5.0 updates it to 1.0.0. Use the corresponding schema when generating client bindings for either release.

### gRPC query coverage (3.3.0)

gRPC search adds term-level, full-text, geographic, boolean, script, and nested queries. Python clients can install the `opensearch-protobufs` package from PyPI.

### gRPC search and authentication (3.5.0)

gRPC supports hybrid queries and circuit breaker protection. The Security plugin supports JWT authentication over gRPC and treats JWT metadata header names case-insensitively.

### gRPC search and bulk formats (3.4.0)

Search requests add `ConstantScoreQuery`, `FuzzyQuery`, `MatchBoolPrefixQuery`, `MatchPhrasePrefixQuery`, `PrefixQuery`, and `MatchQuery`. Bulk requests accept CBOR, Smile, and YAML document payloads.

### gRPC search and error handling (3.4.0-update-2)

Search requests support highlighting, sorting, and `FunctionScoreQuery`, and bulk requests support `error_trace`. The transport returns full error details and rejects unsupported request fields.

### gRPC search requests (3.7.0-update-2)

gRPC search supports min, max, and terms aggregations, and accepts an array of per-index boosts in `indices_boost_2`.

### Unsigned long values over gRPC (3.5.0-update-2)

The gRPC transport supports `BigInteger` for `unsigned_long` fields, including values above the signed 64-bit range.
