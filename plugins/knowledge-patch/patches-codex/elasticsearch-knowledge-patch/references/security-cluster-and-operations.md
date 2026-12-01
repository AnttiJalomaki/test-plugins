# Security, Cluster APIs, and Operations

## Credentials, realms, roles, and authorization

### API key credential hashing

*Attribution: 9.0.0.*

The API key credential store supports salted SHA-256. To select it, set `xpack.security.authc.api_key.hashing.algorithm: ssha256`.

### Cloning API keys

In 9.4.0, the security API can create a new credential by cloning an existing API key. [Release note reference](https://github.com/elastic/elasticsearch/pull/142633)

### JWT access-token headers

*Attribution: 9.1.0.*

JWT realms accept the `at+jwt` value in the `typ` header of access tokens.

### JWT and cross-cluster credentials

*Attribution: 9.3.0.*

JWT realms can periodically reload their public-key JWK set. Cross-cluster API keys support a certificate identity that is validated against the connecting credentials.

### HTTP proxies for JWT realms

In 9.0.2, a JWT realm can use an HTTP proxy when fetching its remote JWK set. [Release note reference](https://github.com/elastic/elasticsearch/pull/127337)

### SAML realm configuration

*Attribution: 9.2.0.*

SAML realms support configuring private attributes and setting HTTP connect and read timeouts for URL-based metadata resolution.

### SAML authentication response metadata

In 9.3.0 and 9.2.8, successful SAML authentication includes the response's `InResponseTo` value, and failures carry additional error metadata.

### SAML identity provider attributes

In 9.1.0, the SAML identity provider supports custom attributes in its assertions. [Release note reference](https://github.com/elastic/elasticsearch/pull/128176)

### PKI principal extraction

In 9.1.8 and 9.2.2, a PKI realm can derive the username from a selected relative distinguished name attribute in the client certificate. [Release note reference](https://github.com/elastic/elasticsearch/pull/137230)

### User profile update limits

In 9.1.8, profile updates enforce a size limit on the resulting user profile.

### Service account token store extensions

In 9.1.0, a security extension can supply a custom `ServiceAccountTokenStore` for service account tokens. [Release note reference](https://github.com/elastic/elasticsearch/pull/126612)

### Querying built-in roles

The Query Role API at `/_security/_query/role` can return reserved built-in roles. [Release note](https://github.com/elastic/elasticsearch/pull/117581)

### Third-party agent index privileges

*Attribution: 2026-09-elasticsearch-release-notes.*

In 9.4.6, `kibana_system` gains the access ILM needs to delete PingDirectory indices. The 9.5.4 notes list `manage`, `create_index`, `read`, `index`, `write`, and `delete` for third-party agent indices. [Release note](https://github.com/elastic/elasticsearch/pull/156029)

### Restricted indices in delegated roles

*Attribution: 2026-09-elasticsearch-release-notes.*

In 9.4.7 and 9.5.4, role grants made using the `manage_roles` privilege reject `allow_restricted_indices: true`. Omit that field or set it to `false` on the index privilege entry. [Release note](https://github.com/elastic/elasticsearch/pull/158831)

### Cross-cluster search privileges

*Attribution: 9.4.0.*

The `read` index privilege covers the index actions needed for cross-cluster search with either value of `ccs_minimize_roundtrips`.

## Audit logs, query logs, and diagnostics

### Dynamic audit logging

In 9.5.0, audit logging can be turned on or off while the server is running.

### Audit logging for request bodies

In 9.5.3, audit events record protobuf request bodies in `request.raw_body`. Enabling request-body auditing also causes oversized request bodies to be rejected.

### Query logging coverage and captured fields

In 9.4.0, query logging covers `_search`, ES|QL, EQL, and SQL.

In 9.4.3, query logging can capture request filters for ES|QL, SQL, and EQL. In 9.5.0, ES|QL and SQL query logging also supports query parameters.

### Security statistics

*Attribution: 9.2.0.*

Use `GET /_security/stats` to retrieve security statistics, including document-level security stats.

### Operational diagnostics

*Attribution: 9.3.0.*

The secure-settings reload response includes setting names and the keystore modification time. The CAT API exposes circuit-breaker statistics, the `shard_capacity` health indicator has configurable thresholds, and S3 repositories support an API-call timeout.

## Cluster connectivity, allocation, and task management

### Cluster resolution without an index pattern

*Attribution: 9.0.0.*

Use `GET /_resolve/cluster?timeout=5s` to check cluster connectivity without supplying an index expression. Set `timeout` to bound the wait for remote cluster responses.

### Index resolution by mode

*Attribution: 9.2.0.*

`GET /_resolve/index/<pattern>` reports index mode and supports filtering by mode.

### Per-tier shard balancing

*Attribution: 9.1.0.*

Set shard-balancing weights per data tier to let different tiers prioritize different allocation factors.

### Cluster health with provisional replicas

*Attribution: 9.4.0.*

Cluster health can report green when a replica is provisionally unassigned.

### Shard availability grace period

The default `replica_unassigned_buffer_time` rises from 3 seconds to 5 seconds, giving replicas more time to be assigned before they affect shard health reporting. [Release note](https://github.com/elastic/elasticsearch/pull/112834)

### Allocation explain and shard data fetches

*Attribution: 2026-10-elasticsearch-release-notes.*

In 9.4.8 and 9.5.5, a call to `GET /_cluster/allocation/explain` leaves gateway shard-data fetching to normal cluster allocation. [Release note](https://github.com/elastic/elasticsearch/pull/157766)

### Persistent tasks during node shutdown

In 9.4.0, persistent tasks can opt into reassignment when their node shuts down. [Release note reference](https://github.com/elastic/elasticsearch/pull/143306)

### Cross-cluster replication retries

*Attribution: 2026-11-elasticsearch-release-notes.*

In 9.4.10 and 9.5.7, cross-cluster replication retries when the remote cluster is unavailable. [Release note](https://github.com/elastic/elasticsearch/pull/165885)

### Transport TLS handshake timeout

In 9.2.0, the transport TLS handshake timeout is configurable. [Release note reference](https://github.com/elastic/elasticsearch/pull/130909)

### Retryable transport errors

A `ConnectTransportException` returned over HTTP has status 502, which clients can treat as retryable. [Release note](https://github.com/elastic/elasticsearch/pull/118681)

## Node configuration, plugins, and runtime

### JVM launcher options

*Attribution: 9.0.0.*

The launcher ignores `_JAVA_OPTIONS`. Set Elasticsearch JVM overrides in `jvm.options.d/` or through `ES_JAVA_OPTS`.

### Default container base image

*Attribution: 9.0.0.*

The default container image uses UBI Minimal. Update derived images that install or rely on base-image packages.

### Reloading CSI-mounted configuration

*Attribution: 9.1.0.*

Watched configuration reloads when a CSI volume rotates its `..data` symlink.

### Entitlements and the bundled JDK

Version 9.0.0 bundles Java 24 and permanently switches plugin permission enforcement from the Java Security Manager to Entitlements. Review plugin entitlement policies when upgrading custom plugins. [Entitlements](https://github.com/elastic/elasticsearch/pull/124865) · [Bundled JDK](https://github.com/elastic/elasticsearch/pull/125159)

### Plugin file entitlements

Starting in 9.0.1, plugin `files` entitlements cannot grant read or write access to protected directories. Check plugin entitlement declarations if installation or startup fails after an upgrade. [Release note reference](https://github.com/elastic/elasticsearch/pull/126852)

### Local plugin installation

In 9.1.7 and 9.2.1, the plugin installer rejects archives inside the node’s `plugins/` directory. Put a local archive outside that directory before installing it. [Release note reference](https://github.com/elastic/elasticsearch/pull/137398)

### Bundled Java runtimes and FIPS packaging

The 9.0.6 and 9.1.3 distributions bundle JDK 24.0.2+12. The 9.1.7 and 9.2.1 distributions bundle JDK 25.0.1+8.

The 9.2.6 and 9.3.1 distributions bundle JDK 25.0.2+10. Version 9.3.4 updates its bundled JDK to Java 26. In 9.4.0, the `cloud-ess-fips` package defaults to FIPS 140-3.

The 9.3.5 and 9.4.1 distributions bundle JDK 26.0.1. The 9.4.6 and 9.5.2 distributions bundle JDK 26.0.2.

### Node enrollment certificate checks

*Attribution: 2026-11-elasticsearch-release-notes.*

In 9.4.9 and 9.5.6, node enrollment requires the HTTP leaf certificate to chain to the pinned CA and be within its validity period. [Release note](https://github.com/elastic/elasticsearch/pull/160525)

### Bundled JDK trust store

*Attribution: 2026-11-elasticsearch-release-notes.*

Versions 9.4.9 and 9.5.6 remove the compromised roots listed in the release note from the bundled JDK's `cacerts`. TLS connections that depended on those roots need a certificate chain anchored in a trusted root. [Release note](https://github.com/elastic/elasticsearch/pull/162901)

### Mustache output limit

*Attribution: 9.0.0.*

Set `mustache.max_output_size_bytes` to cap the rendered output of Mustache scripts.

### Starting a new trial after upgrading

Version 9.0.0 allows a fresh trial after a previous major version's trial. Start it with `POST /_license/start_trial?acknowledge=true`. [Release note](https://github.com/elastic/elasticsearch/pull/120198)

## Prometheus ingestion and discovery APIs

### Prometheus-compatible REST APIs

*Attribution: 9.4.0.*

The Prometheus plugin is enabled by default, and its REST endpoints are in technical preview. Under `/_prometheus/api/v1`, use `POST /write` for remote-write payloads, `GET /query` for instant vectors, `GET /series` for matching label sets, and `GET /labels` for label names. The `/query_range` endpoint accepts `query`, `start`, `end`, `step`, and an optional `index`, and returns a Prometheus matrix.

### Prometheus endpoints and index defaults

In 9.4.2, PromQL and Prometheus discovery default to `metrics-*` when no index is specified. In 9.5.0, the Prometheus API adds `GET /_prometheus/api/v1/metadata` and `GET /_prometheus/api/v1/status/buildinfo`.

### Prometheus HTTP inputs

In 9.5.0, PromQL query and discovery endpoints accept form-encoded POST requests when security and HTTP TLS are enabled. Prometheus remote write can route data using the `data_stream` label.

### Prometheus remote write protocol

*Attribution: 2026-10-elasticsearch-release-notes.*

Use remote write 1.0 payloads with `POST /_prometheus/api/v1/write`. Versions 9.4.8 and 9.5.5 reject remote write 2.0 requests. [Release note](https://github.com/elastic/elasticsearch/pull/159987)

## Connectors

### Connector deletion

*Attribution: 9.0.0.*

Connector deletion supports soft deletion and permanent removal. Use `DELETE /_connector/<id>?hard=true` to permanently remove a connector.

### Index names for managed connectors

When assigning a destination index to a managed connector, use a name beginning with `search-`, such as `search-catalog`. [Release note](https://github.com/elastic/elasticsearch/pull/117778)

### Connector description length

*Attribution: 2026-10-elasticsearch-release-notes.*

Versions 9.4.8 and 9.5.5 enforce a maximum length for connector descriptions. [Release note](https://github.com/elastic/elasticsearch/pull/159638)

## Transforms and machine-learning datafeeds

### Transform deletion through a destination alias

*Attribution: 9.0.0.*

If a transform writes to an alias, `DELETE /_transform/<id>?delete_dest_index=true` deletes the write index behind that alias.

### Transforms with remote sources

In 9.2.6 and 9.3.1, creating or starting a transform checks the caller's permissions on its remote source indices.

### Running transform frequency

In 9.1.6, a running transform can change its polling frequency. Send `POST /_transform/my-transform/_update` with `{"frequency":"30s"}`. [Release note reference](https://github.com/elastic/elasticsearch/pull/136757)

### Transform upgrade mode

Use `POST /_transform/_set_upgrade_mode?enabled=true` to pause transform tasks during an upgrade. Send the same request with `enabled=false` to resume them. [Release note](https://github.com/elastic/elasticsearch/pull/117858)

### Extended statistics in pivot transforms

Pivot transforms accept `extended_stats` in `pivot.aggregations`, as in `{"latency_stats": {"extended_stats": {"field": "latency_ms"}}}`. [Release note](https://github.com/elastic/elasticsearch/pull/120340)

### Transform indexer request timeout

*Attribution: 2026-11-elasticsearch-release-notes.*

Versions 9.4.9 and 9.5.6 add `settings.indexer_request_timeout` to transform configuration, for example `{"settings":{"indexer_request_timeout":"30s"}}`. The checkpoint request timeout also applies to the requests sent to individual nodes. [Release note](https://github.com/elastic/elasticsearch/pull/157746)

### Machine-learning datafeeds and allocations

*Attribution: 9.3.0.*

Set `close_job: true` when stopping a datafeed to also close its associated job. Low-priority model deployments reject `max_number_of_allocations` values above 1.

### Skipped clusters in datafeed stats

*Attribution: 2026-09-elasticsearch-release-notes.*

In 9.4.7 and 9.5.3, machine-learning datafeed stats report skipped clusters after a cross-cluster search failure. [Release note](https://github.com/elastic/elasticsearch/pull/157567)

### Datafeed shutdown after extraction failures

*Attribution: 2026-10-elasticsearch-release-notes.*

In 9.4.8, a machine-learning datafeed stops automatically after consecutive extraction failures. [Release note](https://github.com/elastic/elasticsearch/pull/159554)
