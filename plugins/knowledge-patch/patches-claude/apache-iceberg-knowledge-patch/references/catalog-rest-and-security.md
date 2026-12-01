# Catalogs, REST, Security, and Cloud Integrations

## REST protocol, discovery, namespaces, and table loads

### REST existence-check endpoints and fallback

(1.9.0) The REST catalog's default endpoint set omits namespace, table, and view `HEAD` endpoints. Servers that support those endpoints can advertise them explicitly.

(1.8.1) When a REST catalog omits the corresponding `HEAD` endpoint, Iceberg uses `GET` to check whether a namespace, table, or view exists. [#12328](https://github.com/apache/iceberg/pull/12328)

### REST table creation properties

(apache-iceberg-1.9.0-github-releases) REST table creation applies the catalog's `table-default` and `table-override` settings. Explicit table properties take precedence over defaults, and overrides enforce the catalog's values. [#11646](https://github.com/apache/iceberg/pull/11646) [#12548](https://github.com/apache/iceberg/pull/12548)

### Nonempty namespaces in REST

(apache-iceberg-1.9.0-github-releases) Dropping a nonempty namespace through REST reports `NamespaceNotEmptyException`. [#12518](https://github.com/apache/iceberg/pull/12518) [#12505](https://github.com/apache/iceberg/pull/12505)

### Nullable HTTP request base URI

(apache-iceberg-1.9.0-github-releases) `HTTPRequest.baseUri()` can return `null`. Code that consumes the base URI must handle its absence. [#12556](https://github.com/apache/iceberg/pull/12556)

### REST table metadata location

(apache-iceberg-1.10.0-github-releases) REST clients must allow `metadata-location` to be null in a `LoadTableResult`. [#13904](https://github.com/apache/iceberg/pull/13904)

### REST snapshot-reference assertions

(apache-iceberg-1.10.0-github-releases) Include the `snapshot-id` field when serializing an `AssertRefSnapshotId` requirement. [#13902](https://github.com/apache/iceberg/pull/13902)

### Missing REST warehouses

(1.11.0) A REST catalog can return HTTP 404 from `/v1/config` for a missing warehouse. The Java client handles that response as a missing warehouse. [#16059](https://github.com/apache/iceberg/pull/16059)

### Freshness and ETags

(1.11.0) The REST catalog supports freshness-aware table loads when a client already has table metadata. [#14398](https://github.com/apache/iceberg/pull/14398)

(1.11.0-guides) A conditional table load can return HTTP 304, in which case the client can reuse its cached table metadata. A `CommitTableResponse` can also return an ETag for the committed metadata. [#14398](https://github.com/apache/iceberg/pull/14398) [#14760](https://github.com/apache/iceberg/pull/14760)

### Custom REST catalog operations

(1.11.0) Java integrations extending `RESTCatalog` can supply custom table and view operations. [#14465](https://github.com/apache/iceberg/pull/14465)

### REST namespace separator

(1.11.0-guides) A REST catalog can advertise its namespace separator through `/v1/config`. Clients should honor that separator when encoding multipart namespaces. [#14448](https://github.com/apache/iceberg/pull/14448)

### REST table dependency metadata

(1.11.0-guides) A table load can return `referenced-by`, which lists views and other objects that depend on the table. [#13810](https://github.com/apache/iceberg/pull/13810)

### Snapshot history after REST table replacement

(official-releases) Iceberg 1.7.2 fixes missing prior snapshot history after `CREATE OR REPLACE TABLE` through a REST catalog. [#11777](https://github.com/apache/iceberg/issues/11777)

### REST expression representation

(Iceberg 1.12.0; 2026-09-apache-iceberg-release-notes) The REST OpenAPI expression schema follows the new Iceberg expression specification. Use that representation when exchanging filter expressions with a REST catalog. [#16652](https://github.com/apache/iceberg/pull/16652) [#17138](https://github.com/apache/iceberg/pull/17138)

### Contextual REST table loads

(Iceberg 1.12.0; 2026-09-apache-iceberg-release-notes) The Java API adds contextual load operations and the REST table-load contract supports finer-grained read restrictions. The Java REST client sends the referencing view chain when loading a table through views. [#15895](https://github.com/apache/iceberg/pull/15895) [#13879](https://github.com/apache/iceberg/pull/13879) [#18015](https://github.com/apache/iceberg/pull/18015)

### REST catalog labels

(Iceberg 1.12.0; 2026-09-apache-iceberg-release-notes) REST table and view loads can return catalog-defined metadata in `labels`. On a loaded Java table, catalog labels are exposed through `SupportsLabels`. [#15750](https://github.com/apache/iceberg/pull/15750) [#18045](https://github.com/apache/iceberg/pull/18045) [#18046](https://github.com/apache/iceberg/pull/18046)

### REST path encoding

(Iceberg 1.12.0; 2026-09-apache-iceberg-release-notes) The Java REST client percent-encodes path segments according to RFC 3986. Deprecated REST namespace encoding helpers have been removed. [#15989](https://github.com/apache/iceberg/pull/15989) [#17697](https://github.com/apache/iceberg/pull/17697)

### PyIceberg: REST endpoint discovery

(python-0.11.0) PyIceberg checks requested operations against the endpoints advertised in the REST catalog's `ConfigResponse` and reports unsupported operations. If the server omits the endpoint field, PyIceberg uses the default endpoint set. [#2848](https://github.com/apache/iceberg-python/pull/2848)

### PyIceberg: REST namespaces

(python-0.11.0) PyIceberg's REST catalog supports a configurable separator for multipart namespaces. Use `namespace_exists` to check for a namespace directly. [#2826](https://github.com/apache/iceberg-python/pull/2826) [#2972](https://github.com/apache/iceberg-python/pull/2972)

### PyIceberg: Namespace validation on table rename

(python-0.11.0) Create the destination namespace before calling `rename_table`. The operation now checks that both the source and destination namespaces exist. [#2588](https://github.com/apache/iceberg-python/pull/2588)

### PyIceberg: REST client version header

(python-0.11.0) PyIceberg sends its client version in the `X-Client-Version` header on REST catalog requests. [#2910](https://github.com/apache/iceberg-python/pull/2910)

### Go: REST namespace pagination

(go-0.5.0) `ListNamespaces` now supports paginated REST responses. [#694](https://github.com/apache/iceberg-go/pull/694)

### Go: REST table rename responses

(go-0.5.0) The Go REST catalog accepts `204 No Content` as a successful table rename response. [#633](https://github.com/apache/iceberg-go/pull/633)

### C++: REST snapshot loading mode

(cpp-0.3.0) The C++ REST catalog supports a snapshot loading mode to control which snapshots are loaded with a table. [#543](https://github.com/apache/iceberg-cpp/pull/543)

### C++: REST namespace separators

(cpp-0.3.0) The C++ REST catalog supports namespace separators when encoding multipart namespace names. [#617](https://github.com/apache/iceberg-cpp/pull/617)

## REST registration, views, and catalog functions

### Overwrite-aware table registration

(apache-iceberg-1.9.0-github-releases) The REST table registration request supports an `overwrite` option for replacing an existing registration. [#12239](https://github.com/apache/iceberg/pull/12239)

(1.11.0) The Java catalog API supports an overwrite-aware table registration, allowing callers to replace an existing registration. [#15525](https://github.com/apache/iceberg/pull/15525)

### REST table unregistration

(Iceberg 1.12.0; 2026-09-apache-iceberg-release-notes) The REST spec defines a dedicated endpoint to remove a table's registration while retaining its files. [#16400](https://github.com/apache/iceberg/pull/16400)

### View registration API and endpoint

(1.11.0) Use the view catalog's `registerView` API to register an existing view. The REST catalog implements view registration. [#14868](https://github.com/apache/iceberg/pull/14868) [#14870](https://github.com/apache/iceberg/pull/14870)

(1.11.0-guides) The optional `/register-view` endpoint registers a view from its metadata location and can be authorized as a separate catalog capability. [#14869](https://github.com/apache/iceberg/pull/14869)

### Catalog view property overrides

(1.9.0) Catalogs can enforce view properties through `view-override` settings.

### Current view version retention

(apache-iceberg-1.7.2-github-releases) View version expiration preserves the current version even when it would otherwise be eligible for expiration.

### Timestamps for reactivated view versions

(apache-iceberg-1.9.1-github-releases) When an existing view version becomes current again, its version history records the time of reactivation. [#12821](https://github.com/apache/iceberg/pull/12821)

### Custom view locations

(apache-iceberg-1.11.0-github-releases) Use `location` when specifying a custom view location. Java catalog subclasses can override the view location. [#14212](https://github.com/apache/iceberg/pull/14212) [#14653](https://github.com/apache/iceberg/pull/14653)

### SQL UDF definitions and REST catalog functions

(1.11.0; 1.11.0-guides) Iceberg defines a specification for SQL user-defined functions that engine and catalog implementations can use for shared, versioned catalog functions with SQL representations for multiple dialects. [#14117](https://github.com/apache/iceberg/pull/14117)

(Iceberg 1.12.0; 2026-09-apache-iceberg-release-notes) The REST spec defines endpoints to list and load catalog functions. A UDF definition can include the optional `specific-name` field. [#15180](https://github.com/apache/iceberg/pull/15180) [#16727](https://github.com/apache/iceberg/pull/16727) [#17364](https://github.com/apache/iceberg/pull/17364)

### C++: REST catalog operations

(cpp-0.2.0) The C++ REST catalog client supports namespace operations and can create, load, list, update, and drop tables. It also supports staged table creation. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-cpp-0.2.0-release/#rest-catalog)

### Go: View metadata and REST catalog operations

(go-0.5.0) Go clients can load existing views and build, serialize, and validate view metadata. The REST catalog adds `UpdateView` and changes the signature of `rest.Catalog.CreateView`, so update existing create calls when upgrading. [#600](https://github.com/apache/iceberg-go/pull/600) [#629](https://github.com/apache/iceberg-go/pull/629) [#640](https://github.com/apache/iceberg-go/pull/640)

### Go: Staged REST table creation

(go-0.5.0) The Go REST catalog supports staged table creation. Build `catalog.CreateTableCfg` with `catalog.NewCreateTableCfg()` and its `With*` methods when migrating composite literals that set fields now promoted from the embedded configuration. [#754](https://github.com/apache/iceberg-go/pull/754)

### Go: REST multi-table commits

(go-0.6.0) Use the `TransactionalCatalog` interface to commit changes to multiple tables through the REST catalog. [#787](https://github.com/apache/iceberg-go/pull/787)

### Go: REST view registration

(go-0.6.0) Use `RegisterView` to register an existing view with the Go REST catalog. [#753](https://github.com/apache/iceberg-go/pull/753)

## Remote scan planning and credentials

### REST scan-planning models

(1.10.0) REST integration code can use the Java request and response models and parsers for scan planning. [#13004](https://github.com/apache/iceberg/pull/13004)

### REST scan filters and plan status

(apache-iceberg-1.10.1-github-releases) Use the OpenAPI representations for the filter in `PlanTableScanRequest` and for the plan status in scan-planning responses. [#14658](https://github.com/apache/iceberg/pull/14658) [#14643](https://github.com/apache/iceberg/pull/14643)

### Delete-file references in REST scan tasks

(apache-iceberg-1.10.1-github-releases) A REST file scan task can carry an empty list of delete-file references. Serialization also preserves tasks with multiple delete-file references. [#14568](https://github.com/apache/iceberg/pull/14568) [#14573](https://github.com/apache/iceberg/pull/14573)

### REST scan planning scope and mode

(1.11.0-guides) Remote planning covers incremental scans for Structured Streaming and metadata tables such as `history` and `snapshots`. The catalog can advertise a preferred `scan-planning-mode` in the `LoadTableResult` config, and individual tables can override the catalog-level mode. [#14661](https://github.com/apache/iceberg/pull/14661) [#14881](https://github.com/apache/iceberg/pull/14881) [#14867](https://github.com/apache/iceberg/pull/14867) [#15572](https://github.com/apache/iceberg/pull/15572)

### Storage credentials in scan plans

(1.11.0-guides) Set `include-credentials` to `true` when requesting a remote scan plan. `PlanTableScanResponse` and `FetchPlanningResultResponse` can then carry the storage credentials needed to read the planned files. [#15524](https://github.com/apache/iceberg/pull/15524)

### REST scan row-count hint

(apache-iceberg-1.11.0-github-releases) Set `min-rows-requested` in `PlanTableScanRequest` to communicate the minimum number of rows the plan should cover. The caller applies any upper limit to the results it reads. [#14565](https://github.com/apache/iceberg/pull/14565) [#14614](https://github.com/apache/iceberg/pull/14614)

### REST scan plan identifiers

(apache-iceberg-1.11.0-github-releases) A submitted scan plan and a `CompletedPlanningWithIDResult` both require `plan-id`. A request to cancel an unknown plan can return `NoSuchPlanId`. [#14626](https://github.com/apache/iceberg/pull/14626) [#14631](https://github.com/apache/iceberg/pull/14631) [#14796](https://github.com/apache/iceberg/pull/14796)

### Scan-scoped credential refresh

(apache-iceberg-1.11.0-github-releases) Send the access-delegation header on planning calls that request vended credentials. The credentials endpoint accepts the `planId` query parameter so a refresh can request credentials for the original scan plan. [#14781](https://github.com/apache/iceberg/pull/14781) [#14519](https://github.com/apache/iceberg/pull/14519) [#14767](https://github.com/apache/iceberg/pull/14767)

### REST scan-plan polling timeout

(apache-iceberg-1.11.0-github-releases) The Java REST client can configure how long to poll for a remote scan plan before timing out. [#15863](https://github.com/apache/iceberg/pull/15863)

### C++: REST scan planning

(cpp-0.3.0) The C++ REST catalog integration supports the endpoints for planning scans on the server. [#614](https://github.com/apache/iceberg-cpp/pull/614)

### PyIceberg: Synchronous REST scan planning

(python-0.11.0) A REST catalog can plan PyIceberg table scans server-side and return file scan tasks for the client to read. PyIceberg 0.11.0 supports synchronous planning only. [#2864](https://github.com/apache/iceberg-python/pull/2864)

## Retries, commit outcomes, and metrics delivery

### REST retries and idempotency

(apache-iceberg-1.9.2-github-releases) The REST client no longer retries requests automatically after an HTTP `502 Bad Gateway` or `504 Gateway Timeout` response. [#13461](https://github.com/apache/iceberg/pull/13461)

(1.10.0) The REST specification marks HTTP `503 Service Unavailable` as non-retryable. The Java client allows retries for idempotent requests on eligible response codes. [#13619](https://github.com/apache/iceberg/pull/13619) [#13449](https://github.com/apache/iceberg/pull/13449)

(1.11.0-guides) Send an `Idempotency-Key` header for a mutating REST catalog request and reuse the same key when retrying that operation. This lets a supporting server deduplicate retries of commits, creates, and drops. [#14740](https://github.com/apache/iceberg/pull/14740)

(apache-iceberg-1.11.0-github-releases) `ConfigResponse` can advertise `idempotency-key-lifetime`, the period during which a retry can rely on the server recognizing a previously used key. [#14649](https://github.com/apache/iceberg/pull/14649)

(Iceberg 1.12.0; 2026-09-apache-iceberg-release-notes) The Java client retries requests carrying an `Idempotency-Key` on eligible errors. Remote scan-plan polling has a separate retry setting in addition to its timeout. [#17947](https://github.com/apache/iceberg/pull/17947) [#17846](https://github.com/apache/iceberg/pull/17846)

### CREATE transactions that return HTTP 503

(apache-iceberg-1.10.2-github-releases) When a CREATE transaction returns HTTP 503, Iceberg leaves the transaction's files in place because the commit outcome may be unknown. Check whether the table was created before retrying or removing the files. [#15662](https://github.com/apache/iceberg/pull/15662)

### Asynchronous REST metrics

(1.10.0) The REST catalog reports metrics asynchronously, so completion of the table operation can precede delivery of its metrics. [#13507](https://github.com/apache/iceberg/pull/13507)

## Authentication and credential precedence

### Authentication manager API

(1.9.0) Catalog integrations can use Iceberg's Auth Manager API to handle authentication.

### Relative credential endpoints and OAuth2

(apache-iceberg-1.7.2-github-releases) The AWS and GCP credential integrations accept relative credential endpoint URLs. Iceberg passes the OAuth2 token to the credential provider.

### AWS credential precedence

(apache-iceberg-1.7.2-github-releases) When the properties already contain a valid AWS credential, Iceberg uses it and skips the credential endpoint request.

### Storage credentials on REST table load

(apache-iceberg-1.9.0-github-releases) Iceberg passes storage credentials from the REST `LoadTableResponse` to the table's `FileIO`. [#12591](https://github.com/apache/iceberg/pull/12591)

### Refreshing vended credentials in ADLSFileIO

(apache-iceberg-1.9.0-github-releases) `ADLSFileIO` can refresh vended credentials, allowing file access to continue after the initial credentials expire. [#11577](https://github.com/apache/iceberg/pull/11577)

### OAuth2 refresh base in the GCP integration

(apache-iceberg-1.9.0-github-releases) The GCP integration uses the catalog endpoint as the base URL when refreshing OAuth2 tokens. [#12638](https://github.com/apache/iceberg/pull/12638)

### REST client configuration

(1.10.0) The REST client supports an HTTP proxy, configurable TLS settings, and a custom user-agent. OAuth token refresh can be configured to skip token exchange. [#12406](https://github.com/apache/iceberg/pull/12406) [#13190](https://github.com/apache/iceberg/pull/13190) [#13234](https://github.com/apache/iceberg/pull/13234) [#13809](https://github.com/apache/iceberg/pull/13809)

### Multiple storage credential prefixes

(1.10.0) The S3 and Cloud Storage integrations accept credentials for multiple storage prefixes, allowing a catalog to vend credentials for different paths. [#12799](https://github.com/apache/iceberg/pull/12799) [#12881](https://github.com/apache/iceberg/pull/12881)

### Data Lake Storage access tokens

(1.10.0) Configure `ADLSFileIO` with `adls.token=<access-token>` to authenticate with an access token. [#13825](https://github.com/apache/iceberg/pull/13825)

### Google authentication for REST catalogs

(apache-iceberg-1.10.0-github-releases) Set the catalog property `rest.auth.type=google` to select Google's REST authentication manager. [#13564](https://github.com/apache/iceberg/pull/13564)

### Default asynchronous S3 credentials

(apache-iceberg-1.10.0-github-releases) The default asynchronous S3 client uses the same credential configuration as the synchronous client. [#13132](https://github.com/apache/iceberg/pull/13132)

### AWS credentials across catalogs

(apache-iceberg-1.10.1-github-releases) Iceberg keeps AWS credentials separate when the same process contacts multiple catalogs. [#14178](https://github.com/apache/iceberg/pull/14178)

### Scheduled storage-credential refresh

(1.11.0) `S3FileIO` and `GCSFileIO` can refresh their storage credentials on a schedule, allowing long-running processes to continue using vended credentials. [#15678](https://github.com/apache/iceberg/pull/15678) [#15696](https://github.com/apache/iceberg/pull/15696)

### ADLS credential providers and precedence

(1.11.0) The ADLS integration supports a configurable token credential provider. When the properties contain a valid credential, that credential takes precedence over an endpoint request. [#14136](https://github.com/apache/iceberg/pull/14136) [#13966](https://github.com/apache/iceberg/pull/13966)

### AWS credential-provider precedence

(1.11.0-guides) When an explicit AWS credential provider is configured, Iceberg prefers it over the default AWS provider chain. [#15249](https://github.com/apache/iceberg/pull/15249)

### Inline Google Cloud service account credentials

(1.11.0-guides) Set the catalog property `gcp.auth.credentials-key` to the base64-encoded service account key to supply the credential in catalog configuration. [#14713](https://github.com/apache/iceberg/pull/14713)

```properties
gcp.auth.credentials-key=<base64-encoded-service-account-key>
```

### AWS custom credential-provider properties

(apache-iceberg-1.11.0-github-releases) A custom AWS credential provider receives catalog properties together with the provider-specific settings under `client.credentials-provider.`. [#14608](https://github.com/apache/iceberg/pull/14608)

### REST OAuth token endpoint deprecation

(official-releases) The Iceberg 1.6.0 REST specification deprecates the catalog's `oauth/tokens` endpoint. [#10603](https://github.com/apache/iceberg/pull/10603)

### REST table-session credential inheritance

(official-releases) From Iceberg 1.6.0, a table session cannot override the REST catalog's `credential` setting. [#10345](https://github.com/apache/iceberg/pull/10345)

### C++: REST catalog authentication

(cpp-0.3.0) The C++ REST catalog client supports HTTP Basic authentication and OAuth2. It can refresh OAuth2 tokens automatically. [#564](https://github.com/apache/iceberg-cpp/pull/564) [#577](https://github.com/apache/iceberg-cpp/pull/577) [#646](https://github.com/apache/iceberg-cpp/pull/646)

### Go: REST catalog authentication

(go-0.5.0) The Go REST catalog accepts a pluggable `AuthManager` for custom credential flows. [#579](https://github.com/apache/iceberg-go/pull/579)

### Go: REST OAuth and storage credential refresh

(go-0.6.0) The Go REST catalog can refresh OAuth tokens and vended storage credentials, and supports the OAuth parameters `audience` and `resource`. Use `WithOAuthTLSConfig` to set TLS for the OAuth server separately. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-go-0.6.0-release/#catalog-improvements)

### PyIceberg: Entra ID authentication

(python-0.11.0) PyIceberg offers an Entra ID (Azure AD) authentication manager for REST catalogs. [#2974](https://github.com/apache/iceberg-python/pull/2974)

### PyIceberg: Named AWS profiles

(python-0.11.0) Use a named AWS profile with the Glue catalog or the fsspec S3 FileIO. [#2948](https://github.com/apache/iceberg-python/pull/2948)

### PyIceberg: Anonymous ADLS access

(python-0.11.0) The fsspec ADLS FileIO supports anonymous access through the `anon` option. [#2661](https://github.com/apache/iceberg-python/pull/2661)

## Encryption and key management

### Encryption-key metadata

(1.10.0) Iceberg adds encryption keys to the table metadata and REST specifications and exposes them through the Java metadata API. The S3 and Cloud Storage integrations provide `KeyManagementClient` implementations. [#12162](https://github.com/apache/iceberg/pull/12162) [#12987](https://github.com/apache/iceberg/pull/12987) [#12927](https://github.com/apache/iceberg/pull/12927) [#13136](https://github.com/apache/iceberg/pull/13136) [#13334](https://github.com/apache/iceberg/pull/13334)

### Key-management provider selection

(1.11.0) Set `encryption.kms-type` to `aws`, `azure`, or `gcp` to select the key-management provider. [#15272](https://github.com/apache/iceberg/pull/15272)

```properties
encryption.kms-type=aws
```

### Table encryption in Hive

(1.11.0-guides) Set the table property holding the table master key ID to enable encryption for a Hive table. Encryption covers manifest lists, and key encryption keys can rotate automatically. [#13066](https://github.com/apache/iceberg/pull/13066) [#7770](https://github.com/apache/iceberg/pull/7770) [#14396](https://github.com/apache/iceberg/pull/14396)

### Table encryption format requirement

(apache-iceberg-1.11.0-github-releases) Format-v1 and format-v2 tables reject encryption table properties. Upgrade to format v3 before setting them. [#14668](https://github.com/apache/iceberg/pull/14668)

### Integrity checks for encrypted Hive tables

(apache-iceberg-1.11.0-release-blog) The Hive catalog checks metadata integrity for encrypted tables. [#14685](https://github.com/apache/iceberg/pull/14685)

### AWS KMS retry modes

(1.8.0) The AWS KMS client supports the AWS SDK's retry modes.

### AWS KMS endpoint

(1.11.0-guides) Set `kms.endpoint` to use a custom or private AWS KMS endpoint. [#14246](https://github.com/apache/iceberg/pull/14246)

```properties
kms.endpoint=https://kms.example.com
```

### Dual-layer S3 encryption

(official-releases) Iceberg 1.6.0 supports dual-layer server-side encryption with KMS keys (DSSE-KMS) for S3 writes. [#8370](https://github.com/apache/iceberg/pull/8370)

### Go: Encryption-key metadata updates

(go-0.6.0) Go supports `AddEncryptionKey` and `RemoveEncryptionKey` to update encryption keys in table metadata. [#902](https://github.com/apache/iceberg-go/pull/902)

### Rust: Encrypted table writes

(rust-0.10.0) The Rust library rejects writes to encrypted tables in 0.10.0. [#2626](https://github.com/apache/iceberg-rust/pull/2626)

## Cloud signing, networking, and providers

### S3 cross-region access through REST

(1.8.0) The REST catalog specification documents a setting for enabling S3 cross-region access.

### Proxy settings for AWS HTTP clients

(1.11.0) The AWS integration supports proxy configuration through JVM system properties and environment variables for its HTTP clients. [#15506](https://github.com/apache/iceberg/pull/15506)

### S3 signing in the REST specification

(1.11.0-guides) The S3 signing endpoint is defined in the main REST catalog OpenAPI specification. [#15450](https://github.com/apache/iceberg/pull/15450)

### S3 chunked request encoding

(1.11.0-guides) The S3 integration lets deployments configure whether S3 requests use chunked encoding. [#15242](https://github.com/apache/iceberg/pull/15242)

### AWS Glue and DynamoDB retry policies

(1.11.0-guides) AWS retry policies now apply to the Glue and DynamoDB clients used by Iceberg. [#15094](https://github.com/apache/iceberg/pull/15094)

### RRSA for OSS

(1.11.0) The OSS integration supports RRSA workload authentication. [#14443](https://github.com/apache/iceberg/pull/14443)

### Go: S3 signing properties

(go-0.5.0) The Go S3 implementation accepts `s3.signer.uri` and rejects configurations that explicitly set `s3.remote-signing-enabled=true`. [#744](https://github.com/apache/iceberg-go/pull/744)

### Local credentials with S3 remote signing

(official-releases) Starting with the Iceberg 1.2.1 fix, enabling S3 remote signing disables local S3 credentials. [#7230](https://github.com/apache/iceberg/pull/7230)

### S3 remote signing and REST SigV4

(Iceberg 1.12.0; 2026-09-apache-iceberg-release-notes) Remote signing has a defined REST configuration model implemented by `RemoteSigningConfig`. Deprecated S3 signer classes and properties have been removed, and REST SigV4 uses assumed-role credentials when configured. [#16822](https://github.com/apache/iceberg/pull/16822) [#17709](https://github.com/apache/iceberg/pull/17709) [#17627](https://github.com/apache/iceberg/pull/17627) [#16794](https://github.com/apache/iceberg/pull/16794)

### PyIceberg: S3 addressing style

(python-0.11.0) PyIceberg supports the S3 `addressing_style` option for choosing between path-style and virtual-hosted-style requests. [#2517](https://github.com/apache/iceberg-python/pull/2517)

## Hive, JDBC, Nessie, and BigQuery catalogs

### Hive namespace listing

(1.10.0) Listing a missing namespace through the Hive catalog now raises `NoSuchNamespaceException`. Handle that exception if the caller treats a missing namespace as empty. [#13130](https://github.com/apache/iceberg/pull/13130)

### Nessie missing namespaces

(apache-iceberg-1.10.0-github-releases) Listing a namespace that does not exist in the Nessie catalog raises `NoSuchNamespaceException`. [#12901](https://github.com/apache/iceberg/pull/12901)

### Hive view lookup for a table

(apache-iceberg-1.10.0-github-releases) Looking up an Iceberg table through the Hive catalog's view API raises `NoSuchViewException`. [#13847](https://github.com/apache/iceberg/pull/13847)

### Dropping namespaces that contain views

(apache-iceberg-1.10.1-github-releases) A namespace that contains views cannot be dropped, even if it contains no tables. Drop its views before dropping the namespace. [#14456](https://github.com/apache/iceberg/pull/14456)

### Trailing slashes in Hive database locations

(apache-iceberg-1.10.2-github-releases) The Hive catalog handles trailing slashes in Hive Metastore database locations when resolving table paths. [#16010](https://github.com/apache/iceberg/pull/16010)

### Hive catalog lock selection

(1.11.0) Table creation in the Hive catalog uses the table's properties when selecting the lock. [#14236](https://github.com/apache/iceberg/pull/14236)

### View replacement in Hive Metastore

(1.11.0) Replacing an Iceberg view updates its stored query in Hive Metastore. [#14831](https://github.com/apache/iceberg/pull/14831)

### Hive table registration and view names

(1.11.0-guides) When registering a table in `HiveCatalog`, choose a name that is unused by both tables and views. Registration checks for an existing view with the requested name. [#15010](https://github.com/apache/iceberg/pull/15010)

### JDBC view metadata cleanup

(apache-iceberg-1.9.0-github-releases) `JdbcCatalog.dropView()` purges the view's metadata files when garbage collection is enabled. [#12511](https://github.com/apache/iceberg/pull/12511)

### JDBC catalog startup without table creation

(official-releases) Iceberg 1.6.0 allows applications to disable `JdbcCatalog`'s initialization of its internal tables. Use this when the database schema is provisioned separately. [#10124](https://github.com/apache/iceberg/pull/10124)

### JDBC connection retry codes

(official-releases) Iceberg 1.6.0 lets `JdbcCatalog` operators configure which database error codes trigger connection retries. [#10140](https://github.com/apache/iceberg/pull/10140)

### JDBC view catalog schema

(official-releases) To enable JDBC catalog views starting in Iceberg 1.5.0, set the catalog property `jdbc.schema-version=V1`. [Release notes](https://iceberg.apache.org/releases/#150-release)

### BigQuery metastore catalog

(1.10.0) Iceberg can use BigQuery metastore as its catalog backend. The cloud integration also adds native authentication support. [#12808](https://github.com/apache/iceberg/pull/12808) [#13212](https://github.com/apache/iceberg/pull/13212)

### BigQuery metastore service-account impersonation

(1.11.0) `BigQueryMetastoreCatalog` supports service-account impersonation for authentication. [#14447](https://github.com/apache/iceberg/pull/14447)

### BigQuery metastore commit conflicts

(1.11.0-guides) `BigQueryMetastoreCatalog` uses ETags to detect concurrent table updates at commit time and reject stale updates. [#14940](https://github.com/apache/iceberg/pull/14940)

### BigQuery metastore precondition failures

(apache-iceberg-1.11.0-github-releases) The BigQuery metastore integration maps a `FAILED_PRECONDITION` response during commit to Iceberg `CommitFailedException`. [#14801](https://github.com/apache/iceberg/pull/14801)

### Go: Hive metastore catalog

(go-0.5.0) The Go Hive catalog can create, load, list, and drop both tables and views. [#678](https://github.com/apache/iceberg-go/pull/678) [#742](https://github.com/apache/iceberg-go/pull/742)

### Go: Hive table registration

(go-0.6.0) The Go Hive catalog can register an existing table. [#816](https://github.com/apache/iceberg-go/pull/816)

## Catalog backends, locations, and table lifecycle

### Unique catalog-assigned table locations

(1.11.0) A catalog property enables unique generated table locations, so a table name can be reused with a different storage path. [#12892](https://github.com/apache/iceberg/pull/12892)

### Rust: SQL catalog registration and commits

(rust-0.8.0) `SqlCatalog` supports `register_table` for adding an existing table to the catalog and `update_table` for committing table changes. [#1724](https://github.com/apache/iceberg-rust/pull/1724) [#1911](https://github.com/apache/iceberg-rust/pull/1911)

### Rust: S3 Tables catalog commits

(rust-0.8.0) `S3TablesCatalog` implements `update_table`, enabling commits that update existing tables through this catalog. [#1594](https://github.com/apache/iceberg-rust/pull/1594)

### Rust: Absolute in-memory namespace identifiers

(rust-0.8.0) `MemoryCatalog` returns absolute `NamespaceIdent` values, so a child identifier includes its parent path. [#1970](https://github.com/apache/iceberg-rust/pull/1970)

### Rust: S3 Tables warehouse configuration

(rust-0.9.0) The `S3Tables` catalog uses the configured warehouse value as `table_location`. [#2115](https://github.com/apache/iceberg-rust/pull/2115)

### C++: In-memory catalog

(cpp-0.2.0) Use `InMemoryCatalog` to manage tables from C++ with an in-memory catalog. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-cpp-0.2.0-release/#catalog-and-metadata)

### C++: SQL catalog

(cpp-0.3.0) The C++ SQL catalog can store its catalog records in SQLite, PostgreSQL, or MySQL. [#693](https://github.com/apache/iceberg-cpp/pull/693)

### Go: Hadoop catalog

(go-0.6.0) The Go Hadoop catalog supports namespace and table management, including listing, dropping, and renaming tables. The CLI can also use this catalog. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-go-0.6.0-release/#hadoop-catalog)

### Rust: Catalog table purge

(rust-0.10.0) Call `Catalog::purge_table` to delete a table's data and metadata files. Some catalog implementations moved their file deletion from `drop_table` to `purge_table`. [#2232](https://github.com/apache/iceberg-rust/pull/2232)

### Rust: Glue table listing

(rust-0.10.0) The Rust Glue catalog returns only Iceberg tables when listing tables. [#2570](https://github.com/apache/iceberg-rust/pull/2570)
