# Virtual Filesystems and Cloud

Source annotations identify the supplied guidance; product versions stated in the text retain their original scope.

- [S3 credentials and object storage](#s3-credentials-and-object-storage)
- [Azure Blob and ADLS](#azure-blob-and-adls)
- [Google Cloud Storage and other cloud services](#google-cloud-storage-and-other-cloud-services)
- [HTTP requests, redirects, caching and retries](#http-requests-redirects-caching-and-retries)
- [Archives, memory files and custom VSI handlers](#archives-memory-files-and-custom-vsi-handlers)

## S3 credentials and object storage

### Aborting pending multipart uploads

*Source: `gdal-3.10.2-past-releases-part-002`.*

Use `VSIAbortPendingUploads()` to cancel outstanding multipart uploads under a `/vsis3/` or `/vsigs/` path. GDAL 3.4 adds this cleanup operation.

### AWS SSO cache and region

*Source: `3.11.4`.*

For `/vsis3/` users with an AWS SSO profile, 3.11.4 corrects the token-cache lookup and the region parameter used for SSO.

### Container credentials for S3

*Source: `gdal-3.11.5-past-releases-part-001`.*

The `/vsis3/` credential chain honors `AWS_CONTAINER_CREDENTIALS_FULL_URI` from GDAL 3.8.2. GDAL 3.9.1 also honors `AWS_CONTAINER_CREDENTIALS_TOKEN` when authenticating to the container credentials endpoint.

### Directory buckets and process credentials for S3

*Source: `3.12.0`.*

`/vsis3/` supports directory buckets and the `credential_process` setting in an S3 credentials profile.

### EC2 credentials on new S3 connections

*Source: `3.11.5`.*

New `/vsis3/` connections use the selected EC2 credentials, fixing an incorrect attempt at Web Identity authentication.

### File metadata and S3 object tags

*Source: `gdal-3.10.2-past-releases-part-003`.*

GDAL 3.1 adds `VSIGetFileMetadata()` and `VSISetFileMetadata()` for backend file metadata. The filesystem implementations support HTTP headers and access to S3 object tags.

### IAM Identity Center credentials in `/vsis3/`

*Source: `3.10.1`.*

`/vsis3/` supports IAM Identity Center single sign-on, so it can access buckets using credentials from an SSO profile.

### Path-specific options for S3 listings

*Source: `3.11.4`.*

`ReadDir()` on `/vsis3/` applies the options configured for the path being listed.

### Recursive S3 deletion without DeleteObjects

*Source: `gdal-3.10.2-past-releases-part-002`.*

Set `CPL_VSIS3_USE_BASE_RMDIR_RECURSIVE=YES` for S3-compatible services that lack the batch `DeleteObjects` API. Starting in GDAL 3.6, the setting can be scoped to a path prefix.

### S3 archival storage classes

*Source: `gdal-3.10.2-past-releases-part-002`.*

GDAL 3.5 skips `DEEP_ARCHIVE` objects in S3 listings as well as `GLACIER` objects. Set `CPL_VSIL_CURL_IGNORE_STORAGE_CLASSES` to control which storage classes are skipped.

### S3 directory marker objects

*Source: `gdal-3.11.0-past-releases-part-001`.*

GDAL 3.7 adds `CPL_VSIS3_CREATE_DIR_OBJECT` for applications that create directory paths on S3. Set it to `NO` to suppress creation of marker objects.

### S3 endpoint URLs

*Source: `3.11.0`.*

`AWS_S3_ENDPOINT` accepts an `http://` or `https://` prefix when configuring `/vsis3/` for a custom S3 endpoint.

### S3 profiles and EC2 credential discovery

*Source: `gdal-3.11.2-past-releases-part-003`.*

GDAL 3.2 recognizes `AWS_PROFILE` when selecting a named profile for `/vsis3/`. On EC2, the handler uses IMDSv2 to discover the instance role and retrieve its credentials.

### S3 profiles that assume IAM roles

*Source: `gdal-3.13.0-past-releases-part-003`.*

In GDAL 3.5, `/vsis3/` can use an AWS profile that assumes an IAM role. Select an existing role profile with `AWS_PROFILE=survey-role gdalinfo /vsis3/survey-bucket/scene.tif`.

### S3 profiles with web identity

*Source: `gdal-3.10.2-past-releases-part-002`.*

GDAL 3.6 supports web identity credentials on EKS. A selected profile in `.aws/config` can also use `source_profile` to reference another profile that supplies `web_identity_token_file`.

## Azure Blob and ADLS

### Anonymous Azure directory listings

*Source: `3.11.4`.*

`ReadDir()` can list public `/vsiaz/` paths with `AZURE_NO_SIGN_REQUEST=YES`.

### Azure and ADLS token discovery

*Source: `3.13.2`.*

The Azure Blob Storage and ADLS filesystem options XML now lists `AZURE_STORAGE_ACCESS_TOKEN` and `AZURE_STORAGE_SAS_TOKEN`, so clients that discover settings from that XML can expose both token options.

### Azure Blob container operations

*Source: `gdal-3.13.0-past-releases-part-003`.*

In GDAL 3.5, `VSIMkdir()` and `VSIRmdir()` can create and remove containers through `/vsiaz/`. For example, call `gdal.Mkdir("/vsiaz/survey-results", 0)` against a configured storage account to create the container.

### Azure Blob SAS and access tokens

*Source: `gdal-3.10.2-past-releases-part-002`.*

For `/vsiaz/` in GDAL 3.5, set `AZURE_STORAGE_SAS_TOKEN` in place of the deprecated `AZURE_SAS`. For bearer authentication, set `AZURE_STORAGE_ACCOUNT` and `AZURE_STORAGE_ACCESS_TOKEN`.

### Azure block blob writes

*Source: `gdal-3.10.2-past-releases-part-001`.*

When opening a `/vsiaz/` file for writing through `VSIFOpenEx2L()`, pass `BLOB_TYPE=BLOCK` to select block blobs. The `CHUNK_SIZE` open option controls upload chunk size.

### Azure connection strings with only a SAS

*Source: `gdal-3.11.0-past-releases-part-002`.*

From GDAL 3.6.1, `/vsiaz/` accepts an `AZURE_STORAGE_CONNECTION_STRING` containing just `BlobEndpoint` and `SharedAccessSignature`, for example `BlobEndpoint=https://account.blob.core.windows.net;SharedAccessSignature=<sas>`.

### Azure managed identity selection

*Source: `gdal-3.10.3-past-releases-part-001`.*

For Azure Blob access via IMDS, GDAL 3.7.2 accepts `AZURE_IMDS_OBJECT_ID`, `AZURE_IMDS_CLIENT_ID`, or `AZURE_IMDS_MSI_RES_ID` to select the managed identity. The same release adds Azure Workload Identity support for deployments such as AKS.

### Cross-service copies to Azure Blob Storage

*Source: `gdal-3.12.1-past-releases-part-002`.*

From GDAL 3.8, a copy to `/vsiaz/` can use Azure server-side copying with a source on `/vsis3/`, `/vsigs/`, `/vsiadls/`, or `/vsicurl/`.

## Google Cloud Storage and other cloud services

### Application credentials for Swift

*Source: `gdal-3.12.1-past-releases-part-003`.*

The GDAL 3.4 `/vsiswift/` handler supports the OpenStack `application_credential` authentication method.

### Billing requester-pays Cloud Storage access

*Source: `gdal-3.10.2-past-releases-part-002`.*

For objects in a requester-pays bucket, set `GS_USER_PROJECT` to the billing project. For example, use `gdalinfo --config GS_USER_PROJECT billing-project /vsigs/bucket/image.tif`.

### Custom authorization for Google Cloud Storage

*Source: `gdal-3.12.1-past-releases-part-002`.*

In GDAL 3.7, `/vsigs/` accepts `GDAL_HTTP_HEADERS` as its authentication method when the supplied headers include a line beginning with `Authorization:`.

### Google Cloud Storage object ACLs

*Source: `gdal-3.11.1-past-releases-part-002`.*

GDAL 3.4 adds the `ACL` domain for reading and writing `/vsigs/` object access-control lists through the VSI metadata API. For example, read an ACL with `gdal.GetFileMetadata("/vsigs/bucket/image.tif", "ACL")`.

### Google Cloud Storage user credentials

*Source: `gdal-3.11.1-past-releases-part-002`.*

GDAL 3.4.2 accepts Google Cloud credential JSON with `"type": "authorized_user"` for `/vsigs/` access. For example, set `GOOGLE_APPLICATION_CREDENTIALS=/path/to/credentials.json` before running `gdalinfo /vsigs/bucket/image.tif`.

### Path-specific credentials for Earth Engine

*Source: `gdal-3.10.3-past-releases-part-001`.*

The EEDA and EEDAI drivers accept `VSI_PATH_FOR_AUTH` as an open option. For example, set `GOOGLE_APPLICATION_CREDENTIALS` on the VSI prefix `/vsigs/project-bucket/` and open the dataset with `VSI_PATH_FOR_AUTH=/vsigs/project-bucket/` to use that prefix's credentials.

### Unsigned Google Cloud Storage reads

*Source: `gdal-3.11.0-past-releases-part-002`.*

GDAL 3.4 can read publicly accessible Google Cloud Storage objects through `/vsigs/` without signing requests. Run `gdalinfo --config GS_NO_SIGN_REQUEST YES /vsigs/public-bucket/image.tif`.

## HTTP requests, redirects, caching and retries

### `/vsicurl/` file sizes without `Content-Length`

*Source: `3.12.4`.*

When the initial HTTP `HEAD` response advertises `Accept-Ranges: bytes` and omits `Content-Length`, `/vsicurl/` retries with a limited range `GET` to discover the file size.

### Checking VSI metadata without network access

*Source: `gdal-3.11.0-past-releases-part-002`.*

GDAL 3.4 adds `VSI_STAT_CACHE_ONLY` to `VSIStatExL()`. For example, use `VSIStatExL(path, &st, VSI_STAT_EXISTS_FLAG | VSI_STAT_CACHE_ONLY)` when the existence check must use cached information.

### Curl connection limits

*Source: `3.11.0`.*

Use `GDAL_HTTP_MAX_CACHED_CONNECTIONS` to cap cached connections and `GDAL_HTTP_MAX_TOTAL_CONNECTIONS` to cap total connections used by `/vsicurl/`.

### Curl redirects to a different host

*Source: `gdal-3.10.2-past-releases-part-001`.*

Starting in 3.10, `/vsicurl/` drops the `Authorization` header on redirects to another host. Use a URL whose redirect target can authorize the request independently.

### Custom netrc files for HTTP requests

*Source: `gdal-3.11.0-past-releases-part-001`.*

GDAL 3.7 accepts `GDAL_HTTP_NETRC_FILE` for `/vsicurl/` and `CPLHTTPFetch()`. For example, use `gdalinfo --config GDAL_HTTP_NETRC_FILE /path/to/credentials.netrc /vsicurl/https://example.org/scene.tif`.

### Default HTTP user agent

*Source: `gdal-3.11.2-past-releases-part-002`.*

GDAL 3.7 sends `GDAL/x.y.z` as its default HTTP User-Agent. An application can supply its own default with `CPLHTTPSetDefaultUserAgent("myapp/1.0")`.

### File size on streaming reads

*Source: `3.12.2`.*

`/vsicurl_streaming/` correctly records the remote file size when it is available.

### File sizes from nginx directory listings

*Source: `3.13.2`.*

`/vsicurl/` reports correct file sizes for directories served by nginx with `autoindex_exact_size off`.

### Filename restrictions for `/vsicurl?` header files

*Source: `3.13.2`.*

GDAL restricts the filenames accepted by the `header_file` option in `/vsicurl?` paths.

### GDAL-specific curl CA bundle

*Source: `gdal-3.11.1-past-releases-part-002`.*

GDAL 3.2 adds `GDAL_CURL_CA_BUNDLE` for supplying a CA certificate bundle to curl-backed access. For example, run `GDAL_CURL_CA_BUNDLE=/path/to/ca.pem gdalinfo /vsicurl/https://example.org/image.tif`.

### GSSAPI delegation for HTTP requests

*Source: `gdal-3.11.0-past-releases-part-002`.*

GDAL 3.3 exposes credential delegation through the `GSSAPI_DELEGATION` option to `CPLHTTPFetch()` and the `GDAL_GSSAPI_DELEGATION` configuration option.

### HTTP authentication for curl-backed files

*Source: `gdal-3.13.0-past-releases-part-002`.*

GDAL 3.9 adds `ANYSAFE` and `BEARER` as `GDAL_HTTP_AUTH` values for `/vsicurl/`. For a service that uses bearer tokens, run `GDAL_HTTP_AUTH=BEARER GDAL_HTTP_BEARER="$ACCESS_TOKEN" gdalinfo /vsicurl/https://example.org/scene.tif`.

### HTTP cache control for remote VSI reads

*Source: `gdal-3.11.3-past-releases-part-001`.*

In GDAL 3.10, `/vsicurl/` honors a server's `Cache-Control: no-cache` response header.

### HTTP redirects during remote file probes

*Source: `3.12.2`.*

`/vsicurl/` handles HTTP 302 responses to HEAD requests. When `GetFileSizeOrHeaders()` follows an S3-style redirect, it omits the authentication sent to the original URL.

### HTTP retries after SSL connection timeouts

*Source: `3.10.3`.*

GDAL treats `SSL connection timeout` as a retryable error when HTTP retries are enabled.

### HTTP retry codes

*Source: `gdal-3.10.2-past-releases-part-001`.*

Choose which HTTP response codes qualify for retry with the `RETRY_CODES` option to `CPLHTTPFetch()` or the `GDAL_HTTP_RETRY_CODES` configuration option. For example, `gdalinfo --config GDAL_HTTP_MAX_RETRY=3 --config GDAL_HTTP_RETRY_CODES=429 /vsicurl/https://example.org/image.tif` permits retries on rate limiting.

### HTTP settings for cloud filesystem operations

*Source: `3.11.1`.*

On `/vsigs/`, `UnlinkBatch()` and `GetFileMetadata()` accept OAuth2 bearer authentication supplied through `GDAL_HTTP_HEADERS`. `/vsiswift/` applies HTTP options to directory listing, and `/vsiwebhdfs/` applies them to listing, deletion, and directory creation.

### Network filesystem request statistics

*Source: `gdal-3.10.2-past-releases-part-002`.*

GDAL 3.2 adds request statistics for network VSI handlers such as `/vsicurl/` and `/vsis3/`. Set `CPL_VSIL_NETWORK_STATS_ENABLED=YES` to collect them, read them with `VSINetworkStatsGetAsSerializedJSON()`, and clear them with `VSINetworkStatsReset()`.

### Path helpers for curl-backed URLs

*Source: `3.10.1`.*

`CPLGetPath()` and `CPLGetDirname()` handle the `/vsicurl?` URL form and URL-encoded paths.

### Path-specific HTTP settings for streaming reads

*Source: `gdal-3.11.2-past-releases-part-001`.*

In GDAL 3.10, HTTP option lookup for a streaming VSI path falls back to its non-streaming counterpart when the streaming path has no path-specific setting. For example, a path-specific HTTP retry setting on `/vsicurl/https://example.org/data/` can also apply when reading under `/vsicurl_streaming/https://example.org/data/`.

### Path-specific URL signing

*Source: `gdal-3.10.2-past-releases-part-001`.*

Enable Planetary Computer signing for one curl prefix with `gdal.SetPathSpecificOption("/vsicurl/https://account.blob.core.windows.net/container/", "VSICURL_PC_URL_SIGNING", "YES")` in Python.

### Per-file directory scans on network filesystems

*Source: `gdal-3.11.0-past-releases-part-002`.*

GDAL 3.6 accepts `DISABLE_READDIR_ON_OPEN=YES` in the option list of `VSIFOpenEx2L()` for `/vsicurl/` and related network filesystems. This suppresses the sibling directory listing for that open.

### Per-path curl query strings and request headers

*Source: `3.11.0`.*

Set the path-specific option `VSICURL_QUERY_STRING` to supply a query string for a `/vsicurl/` path. In the `/vsicurl?` form, pass per-request headers as `header.<name>=<value>`, for example `gdalinfo '/vsicurl?url=https%3A%2F%2Fexample.org%2Fimage.tif&header.X-Request-ID=test'`.

### Retries for HTTP multi-range reads

*Source: `gdal-3.13.0-past-releases-part-001`.*

In GDAL 3.13.0, `/vsicurl/` multi-range reads can retry requests that receive HTTP 429 or 5xx responses.

### Retries for streaming HTTP reads

*Source: `gdal-3.13.0-past-releases-part-002`.*

In GDAL 3.8, `/vsicurl_streaming/` honors `GDAL_HTTP_MAX_RETRY`. For example, run `gdalinfo --config GDAL_HTTP_MAX_RETRY 3 /vsicurl_streaming/https://example.org/scene.tif` to allow retries on supported failures.

### Starting HTTP/2 directly

*Source: `gdal-3.11.1-past-releases-part-001`.*

GDAL 3.10 accepts `GDAL_HTTP_VERSION=2PRIOR_KNOWLEDGE` for HTTP fetches to an endpoint known to support HTTP/2. For example, run `gdalinfo --config GDAL_HTTP_VERSION=2PRIOR_KNOWLEDGE /vsicurl/http://tiles.example.org/scene.tif`.

### Streaming a named netCDF variable over HTTP

*Source: `gdal-3.11.1-past-releases-part-002`.*

GDAL 3.6 accepts a `/vsicurl_streaming/` filename in a named netCDF subdataset. For example, run `gdalinfo 'NETCDF:"/vsicurl_streaming/https://example.org/data.nc":temperature'`.

### Substituting an HTTP implementation

*Source: `gdal-3.11.0-past-releases-part-002`.*

GDAL 3.2 lets applications supply an HTTP fetch callback through `CPLHTTPSetFetchCallback()`. Use `CPLHTTPPushFetchCallback()` and `CPLHTTPPopFetchCallback()` to bracket operations that need a temporary callback.

### TCP keepalive for HTTP

*Source: `gdal-3.10.2-past-releases-part-002`.*

Set `GDAL_HTTP_TCP_KEEPALIVE=YES` to enable TCP keepalive for GDAL HTTP requests. GDAL 3.6 also exposes `GDAL_HTTP_TCP_KEEPIDLE` and `GDAL_HTTP_TCP_KEEPINTVL` for its timing.

### Timestamp checks for network-to-network sync

*Source: `gdal-3.12.1-past-releases-part-002`.*

GDAL 3.8 honors `SYNC_STRATEGY=TIMESTAMP` when both `VSISync()` paths are on network filesystems. In Python, for example, use `gdal.Sync("/vsiaz/source/a.tif", "/vsiaz/target/a.tif", options=["SYNC_STRATEGY=TIMESTAMP"])`.

### Timestamps beyond 2038 in `/vsicurl/`

*Source: `3.13.1`.*

`/vsicurl/` handles timestamps beyond the 32-bit Unix time limit on 32-bit systems and Windows.

### Updating network-backed files

*Source: `gdal-3.10.2-past-releases-part-001`.*

When `CPL_VSIL_USE_TEMP_FILE_FOR_RANDOM_WRITE=YES` is enabled, network VSI filesystems can open a file in `r+` mode by copying the existing contents to a local temporary file first.

## Archives, memory files and custom VSI handlers

### 7z archive access through VSI

*Source: `gdal-3.11.2-past-releases-part-002`.*

GDAL 3.7 adds read-only `/vsi7z/` and `/vsirar/` handlers when built with libarchive. Open a member directly with `gdalinfo /vsi7z/archive.7z/tile.tif`.

### Anonymous VSI memory files

*Source: `gdal-3.13.0-past-releases-part-002`.*

In GDAL 3.6, pass a null filename to `VSIFileFromMemBuffer()` to create an anonymous file. Use the returned `VSILFILE *` for I/O and close it with `VSIFCloseL()`.

### ArcGIS Pro Project Packages through VSI

*Source: `gdal-3.12.0-past-releases-part-002`.*

GDAL 3.7.3 lets `/vsi7z/` open ArcGIS Pro Project Packages and access their contents as archive members.

### Arrow access to VSI filesystems

*Source: `gdal-3.11.0-past-releases-part-001`.*

GDAL 3.10 adds an Arrow filesystem adapter when built with libarrow 16 or newer. It lets Arrow-backed operations use paths managed by GDAL VSI, including object storage paths.

### Cloud credentials in gdalrc

*Source: `gdal-3.13.0-past-releases-part-003`.*

GDAL 3.5 accepts a `[credentials]` section in `gdalrc` for credentials scoped to a VSI path prefix. For example, configure a named S3 prefix with the keys issued for that path.

```ini
[credentials]
[.survey]
path=/vsis3/survey-bucket/
AWS_ACCESS_KEY_ID=<access-key-id>
AWS_SECRET_ACCESS_KEY=<secret-access-key>
```

### Cloud filesystem caches after authentication changes

*Source: `3.10.3`.*

`/vsigs/` and `/vsiaz/` invalidate cached file and directory state when authentication parameters change.

### Cloud filesystem compatibility

*Source: `3.13.0`.*

`/vsis3/`, `/vsigs/`, and `/vsioss/` list objects with `ListObjectsV2`. S3-compatible endpoints must provide `NextContinuationToken` for paginated listings. `/vsigs/` recognizes Cloud Run for compute environment authentication.

### Cloud sync options

*Source: `gdal-3.10.2-past-releases-part-003`.*

Pass `NUM_THREADS=4` and `CHUNK_SIZE=16777216` in the options list to `VSISync()` to parallelize supported cloud transfers and split large objects into chunks. GDAL 3.1 also uses server-side copies when both paths use the same S3, Google Cloud Storage, or Azure Blob filesystem.

### Content headers for new cloud objects

*Source: `gdal-3.12.0-past-releases-part-003`.*

GDAL 3.3 adds `VSIFOpenEx2L()` so applications can set headers such as `Content-Type` or `Content-Encoding` when creating an object. For example, pass a null-terminated option list containing `Content-Type=image/tiff` when opening a `/vsis3/` path in `"wb"` mode.

### Custom VSI handles

*Source: `3.13.0`.*

The `VSIVirtualHandle::Read()` and `Write()` overrides take a single `size_t` byte count. `VSIFileManager::InstallHandler()` accepts a shared pointer, and `GDALOpenInfo` can take a `std::unique_ptr<VSIVirtualHandle>` for use with `GDALDataset::Open(GDALOpenInfo*)`.

### Direct reads from single-file RAR archives

*Source: `3.11.4`.*

A path such as `/vsirar/the.rar` can be read directly when the archive contains a single file.

### Directory enumeration in custom VSI handlers

*Source: `gdal-3.11.1-past-releases-part-001`.*

From GDAL 3.8, custom `VSIFilesystemHandler` implementations override `ReadDirEx()` for directory enumeration. The public `ReadDir()` method forwards to that hook.

### Duplicate VSI handlers with separate settings

*Source: `gdal-3.12.0-past-releases-part-002`.*

GDAL 3.7 adds `VSIDuplicateFileSystemHandler()` so applications can expose a remote filesystem under a separate prefix and configure that prefix independently.

### Empty files in multithreaded cloud sync

*Source: `3.13.2`.*

`VSISync()` includes zero-byte files when syncing to or from cloud storage with multiple threads.

### Error hooks for custom VSI handles

*Source: `migration-guide`.*

From GDAL 3.10, `VSIVirtualHandle` subclasses must implement `int Error()` and `void ClearErr()` with `ferror()` and `clearerr()` semantics so a short read can report an I/O error separately from EOF. Plugins using `VSIFilesystemPluginCallbacksStruct` can supply the corresponding optional `error` and `clear_err` callbacks.

### Errors creating memory files from bindings

*Source: `migration-guide`.*

In GDAL 3.8, creating a file under `/vsimem/` fails if an existing file occupies the parent directory path. Check the error code from the SWIG `FileFromMemBuffer()` function when exceptions are disabled.

### Errors from archive-backed VSI stat calls

*Source: `3.11.1`.*

`/vsizip/` and `/vsitar/` honor `VSI_STAT_SET_ERROR_FLAG`, including for archives accessed through `/vsicurl/`. Callers can use the flag to request an error when a stat operation fails.

### Extension filtering on remote VSI reads

*Source: `gdal-3.11.4-past-releases-part-001`.*

GDAL 3.8 adds the `IGNORE_FILENAME_RESTRICTIONS=YES` option for `/vsicurl/` and `/vsicurl_streaming/`. For a known GeoTIFF whose URL has an unusual extension, use `gdalinfo '/vsicurl?url=https%3A%2F%2Fexample.org%2Fscene.dat&ignore_filename_restrictions=yes'`.

### Forcing a VSI sync to overwrite

*Source: `gdal-3.11.2-past-releases-part-003`.*

GDAL 3.2 adds `SYNC_STRATEGY=OVERWRITE` to `VSISync()` to replace the destination on every sync. In Python, call `gdal.Sync("local.tif", "/vsis3/bucket/local.tif", options=["SYNC_STRATEGY=OVERWRITE"])`.

### Globbing in virtual filesystems

*Source: `gdal-3.11.0-past-releases-part-001`.*

GDAL 3.11 adds `VSIGlob()` for matching VSI paths. Its patterns support `*`, `?`, and bracket expressions, so callers can discover matching inputs on a VSI filesystem before opening them.

### Migrating path-specific VSI credentials

*Source: `gdal-3.10.2-past-releases-part-002`.*

GDAL 3.6 replaces the credential-specific C functions with `VSISetPathSpecificOption()`, `VSIGetPathSpecificOption()`, and `VSIClearPathSpecificOptions()`. Prefix settings can also control behavior such as `GDAL_DISABLE_READDIR_ON_OPEN`. For example, use `VSISetPathSpecificOption("/vsis3/bucket/prefix/", "GDAL_DISABLE_READDIR_ON_OPEN", "YES")` for one prefix.

### Object storage path normalization

*Source: `3.12.0`.*

Object storage handlers such as `/vsis3/`, `/vsigs/`, and `/vsiaz/` normalize `/./` and `/../` path segments by default. Set `GDAL_HTTP_PATH_VERBATIM=YES` when a request must preserve the literal path.

### Parent directories in memory filesystems

*Source: `gdal-3.13.0-past-releases-part-002`.*

GDAL 3.8 creates missing parent directories when it creates a file under `/vsimem/`. For example, `gdal.FileFromMemBuffer("/vsimem/results/run1/data.txt", b"sample")` also creates `/vsimem/results/` and `/vsimem/results/run1/` when needed.

### Per-file VSI caching

*Source: `gdal-3.11.0-past-releases-part-001`.*

GDAL 3.8 adds the `/vsicached?` wrapper to opt individual paths into read caching. For example, use `gdalinfo '/vsicached?file=/vsicurl/https://example.org/scene.tif'`.

### Positional reads on VSI handles

*Source: `gdal-3.11.2-past-releases-part-002`.*

GDAL 3.6 adds `VSIVirtualHandle::PRead()` for thread-safe reads at explicit offsets. The Unix and `/vsimem/` handlers implement it, allowing parallel reads without moving the handle's current position.

### Prefix filtering in VSI directory listings

*Source: `gdal-3.11.0-past-releases-part-002`.*

GDAL 3.4 adds the `PREFIX` option to `VSIOpenDir()`. Pass an option such as `PREFIX=tile_` to enumerate only entries whose names start with `tile_`.

### Rasters inside nested TAR archives

*Source: `gdal-3.13.2-past-releases-part-001`.*

GDAL 3.9.3 restores nested `/vsitar/` reads. For example, use `gdalinfo '/vsitar/{/vsitar/outer.tar/inner.tar}/raster.tif'` to inspect a file inside the inner archive.

### Renaming cloud objects

*Source: `gdal-3.10.2-past-releases-part-003`.*

GDAL 3.1 implements VSI rename for `/vsis3/`, `/vsigs/`, and `/vsiaz/` as a copy followed by deletion of the original object. Treat the two operations as non-atomic.

### Repeated closure of VSI handles

*Source: `3.11.2`.*

On Unix and Windows file handles and on sparse-file and archive VSI handles, `Close()` may be called more than once. The handle destructor also calls `Close()`.

### Replacing files with VSI on Windows

*Source: `gdal-3.12.1-past-releases-part-001`.*

From GDAL 3.12.0, `VSIRename()` on the Windows local filesystem can replace an existing destination file.

### Restartable VSI uploads

*Source: `gdal-3.10.2-past-releases-part-001`.*

Use `VSICopyFileRestartable()` for large uploads that need to resume after an interruption. GDAL 3.10 also exposes a separate VSI multipart upload API for callers that manage individual parts.

### Seek-optimized ZIP archives

*Source: `gdal-3.12.0-past-releases-part-002`.*

GDAL 3.7 adds the `sozip` utility and support for random access to Seek Optimized ZIP members through `/vsizip/`. The same filesystem can also read ZIP members compressed with Deflate64.

### VSI cache lifetime

*Source: `3.12.0`.*

Supply `CACHE=OFF` in the options passed to `VSIFOpenEx2L()` to disable caching for the file after it closes on `/vsicurl/` and similar filesystems.

### VSI file handles in C

*Source: `gdal-3.11.1-past-releases-part-001`.*

GDAL 3.7 gives `VSILFILE` its own type in non-debug builds, matching the distinction already present in debug builds. Keep the handle returned by `VSIFOpenL()` as a `VSILFILE *` and pass it to the VSI file functions.

### VSI read errors

*Source: `gdal-3.10.3-past-releases-part-001`.*

GDAL 3.10 adds `VSIFErrorL()` and `VSIFClearErrL()`. After a short `VSIFReadL()`, check `VSIFErrorL(file)` to distinguish a read error from normal end of file.

### Windows write-through file handles

*Source: `gdal-3.12.1-past-releases-part-002`.*

On Windows, GDAL 3.8 allows `VSIFOpenEx2L()` callers to request write-through on a local file. Pass `WRITE_THROUGH=YES` in the open option list.
