# Cloud storage and security

## Catalog authentication and token handling

### Java authentication managers

(1.9.0) Catalog integrations can use Iceberg's Auth Manager API to handle authentication.

(apache-iceberg-1.11.0-github-releases) `RefreshingAuthManager` has been removed. Migrate custom REST authentication integrations that reference it to the supported OAuth2 authentication manager. [#14229](https://github.com/apache/iceberg/pull/14229)

### REST OAuth token endpoint deprecation

(official-releases) The Iceberg 1.6.0 REST specification deprecates the catalog's `oauth/tokens` endpoint. [#10603](https://github.com/apache/iceberg/pull/10603)

### REST table-session credential inheritance

(official-releases) From Iceberg 1.6.0, a table session cannot override the REST catalog's `credential` setting. [#10345](https://github.com/apache/iceberg/pull/10345)

### Relative credential endpoints and OAuth2

(apache-iceberg-1.7.2-github-releases) The AWS and GCP credential integrations accept relative credential endpoint URLs. Iceberg passes the OAuth2 token to the credential provider.

### OAuth2 refresh base in the GCP integration

(apache-iceberg-1.9.0-github-releases) The GCP integration uses the catalog endpoint as the base URL when refreshing OAuth2 tokens. [#12638](https://github.com/apache/iceberg/pull/12638)

### Google authentication for REST catalogs

(apache-iceberg-1.10.0-github-releases) Set the catalog property `rest.auth.type=google` to select Google's REST authentication manager. [#13564](https://github.com/apache/iceberg/pull/13564)

### Inline Google Cloud service account credentials

(1.11.0-guides) Set the catalog property `gcp.auth.credentials-key` to the base64-encoded service account key to supply the credential in catalog configuration. [#14713](https://github.com/apache/iceberg/pull/14713)

```properties
gcp.auth.credentials-key=<base64-encoded-service-account-key>
```

### BigQuery metastore service-account impersonation

(1.11.0) `BigQueryMetastoreCatalog` supports service-account impersonation for authentication. [#14447](https://github.com/apache/iceberg/pull/14447)

### C++: REST catalog authentication

(cpp-0.3.0) The C++ REST catalog client supports HTTP Basic authentication and OAuth2. It can refresh OAuth2 tokens automatically. [#564](https://github.com/apache/iceberg-cpp/pull/564) [#577](https://github.com/apache/iceberg-cpp/pull/577) [#646](https://github.com/apache/iceberg-cpp/pull/646)

### Go: REST catalog authentication

(go-0.5.0) The Go REST catalog accepts a pluggable `AuthManager` for custom credential flows. [#579](https://github.com/apache/iceberg-go/pull/579)

### Go: REST OAuth and storage credential refresh

(go-0.6.0) The Go REST catalog can refresh OAuth tokens and vended storage credentials, and supports the OAuth parameters `audience` and `resource`. Use `WithOAuthTLSConfig` to set TLS for the OAuth server separately. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-go-0.6.0-release/#catalog-improvements)

### PyIceberg: Entra ID authentication

(python-0.11.0) PyIceberg offers an Entra ID (Azure AD) authentication manager for REST catalogs. [#2974](https://github.com/apache/iceberg-python/pull/2974)

## Credential selection, delegation, and refresh

### Storage credentials on REST table load

(apache-iceberg-1.9.0-github-releases) Iceberg passes storage credentials from the REST `LoadTableResponse` to the table's `FileIO`. [#12591](https://github.com/apache/iceberg/pull/12591)

### Multiple storage credential prefixes

(1.10.0) The S3 and Cloud Storage integrations accept credentials for multiple storage prefixes, allowing a catalog to vend credentials for different paths. [#12799](https://github.com/apache/iceberg/pull/12799) [#12881](https://github.com/apache/iceberg/pull/12881)

### Scheduled storage-credential refresh

(1.11.0) `S3FileIO` and `GCSFileIO` can refresh their storage credentials on a schedule, allowing long-running processes to continue using vended credentials. [#15678](https://github.com/apache/iceberg/pull/15678) [#15696](https://github.com/apache/iceberg/pull/15696)

### AWS credential precedence

(apache-iceberg-1.7.2-github-releases) When the properties already contain a valid AWS credential, Iceberg uses it and skips the credential endpoint request.

### AWS credential-provider precedence

(1.11.0-guides) When an explicit AWS credential provider is configured, Iceberg prefers it over the default AWS provider chain. [#15249](https://github.com/apache/iceberg/pull/15249)

### AWS custom credential-provider properties

(apache-iceberg-1.11.0-github-releases) A custom AWS credential provider receives catalog properties together with the provider-specific settings under `client.credentials-provider.`. [#14608](https://github.com/apache/iceberg/pull/14608)

### Default asynchronous S3 credentials

(apache-iceberg-1.10.0-github-releases) The default asynchronous S3 client uses the same credential configuration as the synchronous client. [#13132](https://github.com/apache/iceberg/pull/13132)

### AWS credentials across catalogs

(apache-iceberg-1.10.1-github-releases) Iceberg keeps AWS credentials separate when the same process contacts multiple catalogs. [#14178](https://github.com/apache/iceberg/pull/14178)

### Refreshing vended credentials in ADLSFileIO

(apache-iceberg-1.9.0-github-releases) `ADLSFileIO` can refresh vended credentials, allowing file access to continue after the initial credentials expire. [#11577](https://github.com/apache/iceberg/pull/11577)

### ADLS credential providers and precedence

(1.11.0) The ADLS integration supports a configurable token credential provider. When the properties contain a valid credential, that credential takes precedence over an endpoint request. [#14136](https://github.com/apache/iceberg/pull/14136) [#13966](https://github.com/apache/iceberg/pull/13966)

### Data Lake Storage access tokens

(1.10.0) Configure `ADLSFileIO` with `adls.token=<access-token>` to authenticate with an access token. [#13825](https://github.com/apache/iceberg/pull/13825)

### PyIceberg: Named AWS profiles

(python-0.11.0) Use a named AWS profile with the Glue catalog or the fsspec S3 FileIO. [#2948](https://github.com/apache/iceberg-python/pull/2948)

## S3 signing, access, and client configuration

### S3 cross-region access through REST

(1.8.0) The REST catalog specification documents a setting for enabling S3 cross-region access.

### Local credentials with S3 remote signing

(official-releases) Starting with the Iceberg 1.2.1 fix, enabling S3 remote signing disables local S3 credentials. [#7230](https://github.com/apache/iceberg/pull/7230)

### S3 signing in the REST specification

(1.11.0-guides) The S3 signing endpoint is defined in the main REST catalog OpenAPI specification. [#15450](https://github.com/apache/iceberg/pull/15450)

### S3 remote signing and REST SigV4

(2026-09-apache-iceberg-release-notes) Remote signing has a defined REST configuration model implemented by `RemoteSigningConfig`. Deprecated S3 signer classes and properties have been removed, and REST SigV4 uses assumed-role credentials when configured. [#16822](https://github.com/apache/iceberg/pull/16822) [#17709](https://github.com/apache/iceberg/pull/17709) [#17627](https://github.com/apache/iceberg/pull/17627) [#16794](https://github.com/apache/iceberg/pull/16794)

### Go: S3 signing properties

(go-0.5.0) The Go S3 implementation accepts `s3.signer.uri` and rejects configurations that explicitly set `s3.remote-signing-enabled=true`. [#744](https://github.com/apache/iceberg-go/pull/744)

### S3 chunked request encoding

(1.11.0-guides) The S3 integration lets deployments configure whether S3 requests use chunked encoding. [#15242](https://github.com/apache/iceberg/pull/15242)

### S3 directory bucket listing

(official-releases) Iceberg 1.7.0 supports listing files in S3 directory buckets. [#11021](https://github.com/apache/iceberg/pull/11021)

### Go: S3 Table Bucket redirects

(go-0.6.0) Go resolves `PermanentRedirect` responses for S3 Table Buckets. [#975](https://github.com/apache/iceberg-go/pull/975)

### PyIceberg: S3 addressing style

(python-0.11.0) PyIceberg supports the S3 `addressing_style` option for choosing between path-style and virtual-hosted-style requests. [#2517](https://github.com/apache/iceberg-python/pull/2517)

### Rust: S3 addressing default

(rust-0.10.0) The OpenDAL S3 backend now defaults to virtual-hosted-style addressing. [#2330](https://github.com/apache/iceberg-rust/pull/2330)

### AWS SDK version

(1.9.0) The AWS SDK dependency is downgraded to `2.29.52`.

### AWS HTTP client upgrade

(2026-09-apache-iceberg-release-notes) Iceberg upgrades the AWS SDK to 2.54.17 and moves its AWS integration to Apache HttpClient 5. [#18195](https://github.com/apache/iceberg/pull/18195)

### Proxy settings for AWS HTTP clients

(1.11.0) The AWS integration supports proxy configuration through JVM system properties and environment variables for its HTTP clients. [#15506](https://github.com/apache/iceberg/pull/15506)

### AWS Glue and DynamoDB retry policies

(1.11.0-guides) AWS retry policies now apply to the Glue and DynamoDB clients used by Iceberg. [#15094](https://github.com/apache/iceberg/pull/15094)

## Encryption, keys, and KMS

### Encryption-key metadata

(1.10.0) Iceberg adds encryption keys to the table metadata and REST specifications and exposes them through the Java metadata API. The S3 and Cloud Storage integrations provide `KeyManagementClient` implementations. [#12162](https://github.com/apache/iceberg/pull/12162) [#12987](https://github.com/apache/iceberg/pull/12987) [#12927](https://github.com/apache/iceberg/pull/12927) [#13136](https://github.com/apache/iceberg/pull/13136) [#13334](https://github.com/apache/iceberg/pull/13334)

### Key-management provider selection

(1.11.0) Set `encryption.kms-type` to `aws`, `azure`, or `gcp` to select the key-management provider. [#15272](https://github.com/apache/iceberg/pull/15272)

```properties
encryption.kms-type=aws
```

### AWS KMS retry modes

(1.8.0) The AWS KMS client supports the AWS SDK's retry modes.

### AWS KMS endpoint

(1.11.0-guides) Set `kms.endpoint` to use a custom or private AWS KMS endpoint. [#14246](https://github.com/apache/iceberg/pull/14246)

```properties
kms.endpoint=https://kms.example.com
```

### Hive encryption and format requirements

(1.11.0-guides) Set the table property holding the table master key ID to enable encryption for a Hive table. Encryption covers manifest lists, and key encryption keys can rotate automatically. [#13066](https://github.com/apache/iceberg/pull/13066) [#7770](https://github.com/apache/iceberg/pull/7770) [#14396](https://github.com/apache/iceberg/pull/14396)

(apache-iceberg-1.11.0-github-releases) Format-v1 and format-v2 tables reject encryption table properties. Upgrade to format v3 before setting them. [#14668](https://github.com/apache/iceberg/pull/14668)

(apache-iceberg-1.11.0-release-blog) The Hive catalog checks metadata integrity for encrypted tables. [#14685](https://github.com/apache/iceberg/pull/14685)

### Dual-layer S3 encryption

(official-releases) Iceberg 1.6.0 supports dual-layer server-side encryption with KMS keys (DSSE-KMS) for S3 writes. [#8370](https://github.com/apache/iceberg/pull/8370)

### Go: Encryption-key metadata updates

(go-0.6.0) Go supports `AddEncryptionKey` and `RemoveEncryptionKey` to update encryption keys in table metadata. [#902](https://github.com/apache/iceberg-go/pull/902)

### Rust: Encrypted table writes

(rust-0.10.0) The Rust library rejects writes to encrypted tables in 0.10.0. [#2626](https://github.com/apache/iceberg-rust/pull/2626)

## Storage paths, backends, and file access

### ADLS WASB path behavior by release

(apache-iceberg-1.7.2-github-releases) Iceberg 1.7.2 reverts support for `wasb://` paths in `ADLSFileIO`.

(1.8.0) `ADLSFileIO` accepts `wasb://` paths.

### Missing cloud input files

(apache-iceberg-1.11.0-github-releases) `GCSFileIO` and `ADLSFileIO` report missing input files as Iceberg `NotFoundException`. [#15734](https://github.com/apache/iceberg/pull/15734) [#15806](https://github.com/apache/iceberg/pull/15806)

### PyIceberg: Anonymous ADLS access

(python-0.11.0) The fsspec ADLS FileIO supports anonymous access through the `anon` option. [#2661](https://github.com/apache/iceberg-python/pull/2661)

### RRSA for OSS

(1.11.0) The OSS integration supports RRSA workload authentication. [#14443](https://github.com/apache/iceberg/pull/14443)

### Go: Cloud FileIO registration

(go-0.5.0) Only local filesystem I/O is registered by default. To use S3, GCS, Azure Blob Storage, or in-memory blobs, add the blank import below. Call `gocloud.ParseAWSConfig` in place of `io.ParseAWSConfig`. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-go-0.5.0-release/#breaking-changes)

```go
import _ "github.com/apache/iceberg-go/io/gocloud"
```

### C++: S3 FileIO

(cpp-0.3.0) C++ applications can use the Arrow filesystem integration to access Iceberg files on S3 through `FileIO`. [#548](https://github.com/apache/iceberg-cpp/pull/548)

### Go: In-memory and object storage I/O

(go-0.6.0) Go adds a native in-memory filesystem and registers `oss://` for S3-compatible Object Storage Service locations. [#1025](https://github.com/apache/iceberg-go/pull/1025) [#1074](https://github.com/apache/iceberg-go/pull/1074)

### Rust: Storage backends through FileIO

(rust-0.9.0) Implement the `Storage` trait to add a backend to `FileIO`, or use the built-in `LocalFsStorage` and `MemoryStorage` for local files and in-memory storage. To keep using OpenDAL, add the separate `iceberg-storage-opendal` crate. [#2061](https://github.com/apache/iceberg-rust/pull/2061) [#2116](https://github.com/apache/iceberg-rust/pull/2116) [#2094](https://github.com/apache/iceberg-rust/pull/2094) [#2097](https://github.com/apache/iceberg-rust/pull/2097) [#2207](https://github.com/apache/iceberg-rust/pull/2207)

### Rust: Hugging Face Hub storage

(rust-0.10.0) Use the Hugging Face Hub storage backend to access Iceberg tables hosted on Hugging Face datasets. [Release notes](https://iceberg.apache.org/blog/apache-iceberg-rust-0.10.0-release/#new-storage-backend-huggingface-hub)

### Rust: OpenDAL backend resolution

(rust-0.10.0) OpenDAL's resolving storage selects the backend from each file path's scheme. [#2231](https://github.com/apache/iceberg-rust/pull/2231)

### Rust: OpenDAL request timeouts

(rust-0.10.0) OpenDAL applies a timeout to each attempt, so a stalled request can time out and be retried. [#2455](https://github.com/apache/iceberg-rust/pull/2455)
