# Security, Cluster Operations, and Storage

## Credentials, realms, and authentication

### API key credential hashing

**9.0.0.** The API key credential store supports salted SHA-256. To select it, set `xpack.security.authc.api_key.hashing.algorithm: ssha256`.

### Cloning API keys

In 9.4.0, the security API can create a new credential by cloning an existing API key. [Release note reference](https://github.com/elastic/elasticsearch/pull/142633)

### JWT access-token headers

**9.1.0.** JWT realms accept the `at+jwt` value in the `typ` header of access tokens.

### HTTP proxies for JWT realms

In 9.0.2, a JWT realm can use an HTTP proxy when fetching its remote JWK set. [Release note reference](https://github.com/elastic/elasticsearch/pull/127337)

### JWT and cross-cluster credentials

**9.3.0.** JWT realms can periodically reload their public-key JWK set. Cross-cluster API keys support a certificate identity that is validated against the connecting credentials.

### SAML realm configuration

**9.2.0.** SAML realms support configuring private attributes and setting HTTP connect and read timeouts for URL-based metadata resolution.

### SAML identity provider attributes

In 9.1.0, the SAML identity provider supports custom attributes in its assertions. [Release note reference](https://github.com/elastic/elasticsearch/pull/128176)

### SAML authentication response metadata

In 9.3.0 and 9.2.8, successful SAML authentication includes the response's `InResponseTo` value, and failures carry additional error metadata.

### PKI principal extraction

In 9.1.8 and 9.2.2, a PKI realm can derive the username from a selected relative distinguished name attribute in the client certificate. [Release note reference](https://github.com/elastic/elasticsearch/pull/137230)

### LDAP and Active Directory bind credentials

In 9.0.0, a node fails to start if an LDAP or Active Directory realm specifies a bind DN without a corresponding bind password.

### Service account token store extensions

In 9.1.0, a security extension can supply a custom `ServiceAccountTokenStore` for service account tokens. [Release note reference](https://github.com/elastic/elasticsearch/pull/126612)

### User profile update limits

In 9.1.8, profile updates enforce a size limit on the resulting user profile.

## Privileges and audit logging

### Querying built-in roles

The Query Role API at `/_security/_query/role` can return reserved built-in roles. [Release note](https://github.com/elastic/elasticsearch/pull/117581)

### Connector API privileges

In 9.0.0, Connector APIs require the `manage_connector` or `monitor_connector` cluster privilege, depending on the operation.

### Cross-cluster search privileges

**9.4.0.** The `read` index privilege covers the index actions needed for cross-cluster search with either value of `ccs_minimize_roundtrips`.

### Third-party agent index privileges

In 9.4.6, `kibana_system` gains the access ILM needs to delete PingDirectory indices. The 9.5.4 notes list `manage`, `create_index`, `read`, `index`, `write`, and `delete` for third-party agent indices. [Release note](https://github.com/elastic/elasticsearch/pull/156029)

*Batch attribution: 2026-09-elasticsearch-release-notes.*

### Restricted indices in delegated roles

In 9.4.7 and 9.5.4, role grants made using the `manage_roles` privilege reject `allow_restricted_indices: true`. Omit that field or set it to `false` on the index privilege entry. [Release note](https://github.com/elastic/elasticsearch/pull/158831)

*Batch attribution: 2026-09-elasticsearch-release-notes.*

### Field-level security for percolation

In 9.4.9 and 9.5.6, field-level security applies to `constant_keyword` fields at runtime in new or reindexed percolator queries. [Release note](https://github.com/elastic/elasticsearch/pull/162302)

*Batch attribution: 2026-11-elasticsearch-release-notes.*

### Security statistics

**9.2.0.** Use `GET /_security/stats` to retrieve security statistics, including document-level security stats.

### Dynamic audit logging

In 9.5.0, audit logging can be turned on or off while the server is running.

### Audit logging for request bodies

In 9.5.3, audit events record protobuf request bodies in `request.raw_body`. Enabling request-body auditing also causes oversized request bodies to be rejected.

## TLS and trust

### TLS protocol and cipher defaults

TLS 1.1 is removed from the default protocols in 9.0.0, and `TLS_RSA` ciphers are unsupported when running on JDK 24.

### Transport TLS handshake timeout

In 9.2.0, the transport TLS handshake timeout is configurable. [Release note reference](https://github.com/elastic/elasticsearch/pull/130909)

### Node enrollment certificate checks

In 9.4.9 and 9.5.6, node enrollment requires the HTTP leaf certificate to chain to the pinned CA and be within its validity period. [Release note](https://github.com/elastic/elasticsearch/pull/160525)

*Batch attribution: 2026-11-elasticsearch-release-notes.*

### Bundled JDK trust store

Versions 9.4.9 and 9.5.6 remove the compromised roots listed in the release note from the bundled JDK's `cacerts`. TLS connections that depended on those roots need a certificate chain anchored in a trusted root. [Release note](https://github.com/elastic/elasticsearch/pull/162901)

*Batch attribution: 2026-11-elasticsearch-release-notes.*

## Cluster allocation, connectivity, licensing, and diagnostics

### Cluster resolution without an index pattern

**9.0.0.** Use `GET /_resolve/cluster?timeout=5s` to check cluster connectivity without supplying an index expression. Set `timeout` to bound the wait for remote cluster responses.

### Index resolution by mode

**9.2.0.** `GET /_resolve/index/<pattern>` reports index mode and supports filtering by mode.

### Per-tier shard balancing

**9.1.0.** Set shard-balancing weights per data tier to let different tiers prioritize different allocation factors.

### Shard allocation settings and response

In 9.0.0, the `cluster.routing.allocation.disk.watermark.enable_for_single_data_node` setting is removed. Clients that need cluster state after calling `/_cluster/reroute` must fetch it separately because reroute no longer returns it.

### Cluster health with provisional replicas

**9.4.0.** Cluster health can report green when a replica is provisionally unassigned.

### Shard availability grace period

The default `replica_unassigned_buffer_time` rises from 3 seconds to 5 seconds, giving replicas more time to be assigned before they affect shard health reporting. [Release note](https://github.com/elastic/elasticsearch/pull/112834)

### Allocation explain and shard data fetches

In 9.4.8 and 9.5.5, a call to `GET /_cluster/allocation/explain` leaves gateway shard-data fetching to normal cluster allocation. [Release note](https://github.com/elastic/elasticsearch/pull/157766)

*Batch attribution: 2026-10-elasticsearch-release-notes.*

### Persistent tasks during node shutdown

In 9.4.0, persistent tasks can opt into reassignment when their node shuts down. [Release note reference](https://github.com/elastic/elasticsearch/pull/143306)

### Cross-cluster replication retries

In 9.4.10 and 9.5.7, cross-cluster replication retries when the remote cluster is unavailable. [Release note](https://github.com/elastic/elasticsearch/pull/165885)

*Batch attribution: 2026-11-elasticsearch-release-notes.*

### Operational diagnostics

**9.3.0.** The secure-settings reload response includes setting names and the keystore modification time. The CAT API exposes circuit-breaker statistics, the `shard_capacity` health indicator has configurable thresholds, and S3 repositories support an API-call timeout.

### Starting a new trial after upgrading

Version 9.0.0 allows a fresh trial after a previous major version's trial. Start it with `POST /_license/start_trial?acknowledge=true`. [Release note](https://github.com/elastic/elasticsearch/pull/120198)

## S3 credentials, endpoints, and repository behavior

### S3 snapshot repository SDK migration

**8.19.0.** The `repository-s3` plugin moves from SDK v1 to v2. Test existing production repository settings before upgrading because the SDK versions differ in behavior and configuration.

### S3 instance metadata

**9.0.0.** The S3 snapshot repository supports IMDSv2 for obtaining instance credentials on EC2.

### EC2 discovery settings for SDK v2

During the 9.1.0 SDK upgrade, both `discovery-ec2` and `repository-s3` require IMDSv2 when they use instance metadata and stop honoring the `com.amazonaws.sdk.ec2MetadataServiceEndpointOverride` system property. For discovery, specify the scheme in `discovery.ec2.endpoint` in place of `discovery.ec2.protocol`, and configure both `discovery.ec2.access_key` and `discovery.ec2.secret_key` in the keystore or omit both after removing any use of the `aws.secretKey` system property.

### S3 repository signing and endpoints

Set `s3.client.<name>.region` on each node if the signing region cannot be inferred, and specify the scheme in `s3.client.<name>.endpoint`. The client signs with Signature V4, uses regional STS endpoints, drops the `log-delivery-write` canned ACL, and ignores the client settings `protocol`, `use_throttle_retries`, and `signer_override`.

### S3 snapshot repository writes

**9.2.0.** The `s3` snapshot repository uses conditional writes to prevent accidental object overwrites. This protection also applies to S3-compatible storage that supports conditional writes.

### Snapshot repository overwrite protection

In 9.5.0, repository analysis verifies that the backing store protects objects against overwrites. Use repository analysis to check that an S3-compatible backend honors those writes.

### Idle connections for S3 repositories

In 9.2.0, the S3 repository client exposes a setting for how long an idle connection may remain open. [Release note reference](https://github.com/elastic/elasticsearch/pull/125552)

### Chunked encoding in snapshot repositories

In 9.2.4, an S3 repository accepts `"disable_chunked_encoding": true` in its repository settings for backends that require chunked encoding to be disabled.

### Fatal S3 multipart upload errors

In 9.4.6, a fatal error during an S3 snapshot multipart upload halts the node. [Release note](https://github.com/elastic/elasticsearch/pull/156765)

*Batch attribution: 2026-09-elasticsearch-release-notes.*

### Legacy MD5 checksums for S3 clients

In 9.5.6, set `s3.client.default.legacy_content_md5: true` in `elasticsearch.yml` to enable legacy `Content-MD5` checksums for the default snapshot client. Replace `default` with the repository's client name when it uses a named client. [Release note](https://github.com/elastic/elasticsearch/pull/162197)

*Batch attribution: 2026-11-elasticsearch-release-notes.*

### Omitting S3 request body checksums

Version 9.5.7 adds a per-client option to omit S3 request body checksums. The client setting takes precedence over `AWS_REQUEST_CHECKSUM_CALCULATION` and the `aws.requestChecksumCalculation` system property. [Release note](https://github.com/elastic/elasticsearch/pull/164634)

*Batch attribution: 2026-11-elasticsearch-release-notes.*

## Snapshot management, storage tiers, and archive compatibility

### Filtering snapshots by state

**9.1.0.** Use the Get Snapshots API's `state` query parameter to narrow the response, for example `GET /_snapshot/my-repo/_all?state=SUCCESS`.

### Snapshot repository storage tiers

In 9.5.0, Azure repositories accept separate `data_access_tier` and `metadata_access_tier` settings, and GCS repositories accept `data_storage_class` and `metadata_storage_class`. S3 repositories also support distinct storage classes for data and metadata.

### Snapshot repository statistics

Repository statistics expose operation counts separately from request counts. Use the request count to measure repository traffic. [Release note](https://github.com/elastic/elasticsearch/pull/117530)

### Archive and searchable snapshot compatibility

**9.0.0.** Archive and searchable snapshot indices may come from two major versions back, allowing 7.x indices in those modes on 9.0.

### Archiving indices with mixed codecs

Indices created in 6.x and later updated in 7.x can be opened as archives even if their segments use different codecs. [Release note](https://github.com/elastic/elasticsearch/pull/119503)

### Restoring system data streams

**9.0.0.** Restoring system features requires a complete snapshot of the relevant system data streams. A partial snapshot of those streams cannot restore the features.

### Searchable snapshot identity on restore

In 9.4.10 and 9.5.7, a restore request for an index backed by a searchable snapshot must preserve the searchable snapshot's identity. [Release note](https://github.com/elastic/elasticsearch/pull/164229)

*Batch attribution: 2026-11-elasticsearch-release-notes.*
