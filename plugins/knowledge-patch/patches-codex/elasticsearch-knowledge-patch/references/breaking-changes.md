# Breaking Changes

## Search responses and query compatibility

### ES|QL partial-result defaults and failure reporting

ES|QL returns partial results by default in 8.19.0 and 9.1.0, so check `is_partial` before treating a response as complete. To require complete results, pass `?allow_partial_results=false` or set `esql.query.allow_partial_results` to `false` on the cluster.

*Attribution: 9.1.0.*

In 9.1.0, partial results are supported for cross-cluster queries. Partial responses report failures, and `skip_unavailable=true` can skip a remote cluster that fails during execution.

### ES|QL errors from missing remote indices

With `skip_unavailable=true`, a missing index on a remote cluster is nonfatal in 9.1.0. Check the cluster metadata for `skipped` or `partial` status.

### Quoting ES|QL index patterns

Quote a pattern containing parentheses, as in `FROM "logs-(prod)"`. For remote patterns, quote the entire expression or leave it entirely unquoted, as in `FROM "remote:logs-*"` or `FROM remote:logs-*`.

### ES|QL `FUSE` passthrough values

In 9.5.0, `FUSE` uses `FIRST` to select the value of each passthrough column when combining results.

### Cross-cluster search exclusion order

In 9.5.0, a remote cluster exclusion applies only to targets listed before it. For example, `GET /remote*:logs-*,-remote1:*,remote1:logs-keep/_search` excludes `remote1` from the wildcard target and then explicitly includes `remote1:logs-keep`.

### Fleet search endpoints

In 9.3.0, `/_fleet/_fleet_search` and `/_fleet/_fleet_msearch` search only the local cluster.

### EQL partial search results

In 9.0.0, EQL defaults `allow_partial_search_results` to `true`. Set it to `false` to fail on partial searches.

### Timeout HTTP status

In 9.0.0, timeout errors can return HTTP 429. Include that status when reviewing client timeout and retry handling.

### Boolean date histograms

In 9.0.0, `date_histogram` rejects boolean fields.

### Highlighting source option

Remove `force_source` from highlight requests for 9.0.0 because the highlighter no longer accepts it.

### Default field for random scoring

In 9.0.0, `random_score` defaults to the `_seq_no` field.

## Indexing, mappings, and lifecycle

### Time-series look-ahead default

In 9.5.0, `index.look_ahead_time` defaults to `9m` instead of `30m`, so time-series data streams reject documents with `@timestamp` more than nine minutes in the future under the new default. If producers send future-dated documents, set `index.look_ahead_time: 30m` or another suitable value in the data stream's composable or component template.

### Optimistic concurrency in time-series indices

Set `index.disable_sequence_numbers: false` in the time-series index template if your writes require optimistic concurrency control. When sequence numbers are disabled, index, update, and delete requests using `if_seq_no` fail, and searches with `seq_no_primary_term=true` return sentinel sequence numbers.

### ILM downsampling force merge

In 9.4.0, ILM's `downsample` action stops force-merging by default. Set `"force_merge_index": true` in the action or add a separate force-merge action in the same or a later phase.

### ILM allocation clears automatic replica expansion

In 9.4.5 and 9.5.1, the ILM `allocate` action removes `index.auto_expand_replicas` from an index when the action specifies `number_of_replicas`. Omit `number_of_replicas` from the action if the index should keep automatic replica expansion.

### Vector storage in new indices

Starting in 9.2.0, `exclude_source_vectors` is enabled by default for new indices, so stored `_source` omits vector values.

### Text norms in LogsDB and time-series indices

In 9.2.0, `text` fields in LogsDB and time-series indices have norms disabled by default.

### OTLP histogram mapping

The OTLP metrics endpoint uses `exponential_histogram` by default in 9.4.0.

### Synthetic source for normalized keywords

In 9.3.0, `keyword` fields with a normalizer support native synthetic `_source`.

### Ingest simulation errors

In 9.2.0, ingest simulation returns HTTP 400 for invalid processors.

### Removed ingest processor options

In 9.0.0, remove `ecs` from `user_agent` processors and `fallback` from GeoIP processors.

### LogsDB eligibility by default

In 9.0.0, data streams matching `logs-*-*` can default to LogsDB when eligible. Check the effective index mode if your templates rely on standard-mode behavior.

### Mapping metadata restrictions

In 9.0.0, metadata field definitions no longer accept `type`, `fields`, `copy_to`, or `boost`. The `mode` attribute in the `_source` mapping has no effect.

## Cloud repositories and discovery

### EC2 discovery settings for SDK v2

During the 9.1.0 SDK upgrade, both `discovery-ec2` and `repository-s3` require IMDSv2 when they use instance metadata and stop honoring the `com.amazonaws.sdk.ec2MetadataServiceEndpointOverride` system property. For discovery, specify the scheme in `discovery.ec2.endpoint` in place of `discovery.ec2.protocol`, and configure both `discovery.ec2.access_key` and `discovery.ec2.secret_key` in the keystore or omit both after removing any use of the `aws.secretKey` system property.

### S3 repository signing and endpoints

Set `s3.client.<name>.region` on each node if the signing region cannot be inferred, and specify the scheme in `s3.client.<name>.endpoint`. The client signs with Signature V4, uses regional STS endpoints, drops the `log-delivery-write` canned ACL, and ignores the client settings `protocol`, `use_throttle_retries`, and `signer_override`.

## Security, analysis, and node configuration

### Inference secret parameters

In 9.3.8 and 9.4.4, the Inference API rejects attempts to override `secret_parameters`.

### LDAP and Active Directory bind credentials

In 9.0.0, a node fails to start if an LDAP or Active Directory realm specifies a bind DN without a corresponding bind password.

### Connector API privileges

In 9.0.0, Connector APIs require the `manage_connector` or `monitor_connector` cluster privilege, depending on the operation.

### TLS protocol and cipher defaults

TLS 1.1 is removed from the default protocols in 9.0.0, and `TLS_RSA` ciphers are unsupported when running on JDK 24.

### Analyzer output changes

The `persian` analyzer stems by default in 9.0.0, and the `german2` Snowball stemmer is an alias for `german`. The Snowball stemmers and Nori's Korean dictionary were also updated, which can change emitted tokens.

### Shard allocation settings and response

In 9.0.0, the `cluster.routing.allocation.disk.watermark.enable_for_single_data_node` setting is removed. Clients that need cluster state after calling `/_cluster/reroute` must fetch it separately because reroute no longer returns it.

### Byte-size parsing

In 9.0.0, byte-size values accept at most two decimal places.

### Deprecation logging keyword

In 9.0.0, update consumers of deprecation logs to match `elasticsearch.deprecation` in place of `deprecation.elasticsearch`.

### Removed APM tracing settings

Remove deprecated `tracing.apm.*` settings from configuration when upgrading to 9.0.0.
