# Cloud, VSI, builds, and bindings

## Contents

- [Build configuration and dependencies](#build-configuration-and-dependencies)
- [Packaging and source distributions](#packaging-and-source-distributions)
- [Configuration and diagnostics](#configuration-and-diagnostics)
- [HTTP transport and remote reads](#http-transport-and-remote-reads)
- [Cloud credentials and object storage](#cloud-credentials-and-object-storage)
- [VSI files, archives, and custom handlers](#vsi-files-archives-and-custom-handlers)
- [Python bindings and NumPy](#python-bindings-and-numpy)
- [C#, Java, and other bindings](#c-java-and-other-bindings)

## Build configuration and dependencies

### Arrow and Parquet build dependencies

In GDAL 3.5, the read/write Arrow IPC and Parquet vector drivers are available through CMake builds with the Arrow C++ libraries. GDAL 3.6 adds `libarrow_dataset` as an optional dependency for its Parquet driver.

### Automatic selection of language bindings at build time

In GDAL 3.7, CMake defaults for `BUILD_JAVA_BINDINGS`, `BUILD_CSHARP_BINDINGS`, and `BUILD_PYTHON_BINDINGS` depend on available dependencies. Set an option explicitly, such as `-DBUILD_PYTHON_BINDINGS=ON`, to make missing requirements a configuration error.

### Building GDAL 3.9 Python bindings

GDAL 3.9 declares NumPy as a Python build dependency in `pyproject.toml`, with `numpy>=2.0.0rc1` for Python 3.9 and newer, and requires setuptools 67.0 or newer. Include these dependencies when preparing an offline build environment.

### Building GDAL documentation with CMake

GDAL 3.10 adds the `html`, `man`, `latexpdf`, `doxygen`, `doxygen_check_warnings`, and `clean_doc` targets. Restore the `doc/` subdirectory if the source tree omits it, then run a target such as `cmake --build build --target man`.

### Building Python bindings without NumPy (3.11.0)

Set `GDAL_PYTHON_BINDINGS_WITHOUT_NUMPY=YES` to build the Python bindings without NumPy support. The setting accepts `YES`, `1`, `ON`, or `TRUE` to enable it and `NO`, `0`, `OFF`, or `FALSE` to disable it.

### Building with Poppler 25.02.00 (3.10.2)

GDAL can build its PDF driver against Poppler 25.02.00.

### Building without the algorithm commands

*3.12.0.*

Set `-DGDAL_ENABLE_ALGORITHMS=OFF` to disable the algorithms provided under the `gdal` command.

GDAL 3.12.4 fixes a build failure with `-DGDAL_ENABLE_ALGORITHMS=OFF`.

### Building without the Linux filesystem header

GDAL 3.7 can be configured on Linux without `linux/fs.h` by passing `-DACCEPT_MISSING_LINUX_FS_HEADER=ON` to CMake.

### Builds with HDF5 2.1 headers (3.12.4)

The HDF5 driver builds with libhdf5 2.1 headers that redefine `_POSIX_C_SOURCE`.

### C# builds with CMake 3.31 (3.10.1)

The C# bindings can be configured and built with CMake 3.31.

### C++ module scanning in CMake builds (3.10.2)

The GDAL CMake build sets `CMAKE_CXX_SCAN_FOR_MODULES=0` to disable automatic C++ module dependency scanning.

### CMake 4.4 builds (3.13.2)

GDAL supports builds with CMake 4.4.

### CMake builds without Python bindings (3.13.2)

Configuring with `-DBUILD_PYTHON_BINDINGS=OFF` skips CMake's Python package discovery.

### CMake pinning to a minor release (3.11-migration)

Use a version range in `find_package()` to limit builds to a specific GDAL minor release. This range accepts 3.11 patch releases.

```cmake
find_package(GDAL 3.11...<3.12 CONFIG REQUIRED)
```

### CMake settings for optional drivers

In GDAL 3.12.0, enabling `GDAL_BUILD_OPTIONAL_DRIVERS` or `OGR_BUILD_OPTIONAL_DRIVERS` for the first time clears the corresponding per-driver `GDAL_ENABLE_DRIVER_*` or `OGR_ENABLE_DRIVER_*` settings.

### CMake support for additional Apple platforms

GDAL 3.8.5 adds CMake build support for visionOS, tvOS, and watchOS.

### Compiler and dependency compatibility

*3.11.1.*

The Python bindings build on Windows with setuptools 80.0, LIBERTIFF builds with GCC 12, and GDAL builds on OpenBSD with libc++ 19.1.7.

*3.12.2.*

Arrow and Parquet build with libarrow 23.0 when using precompiled headers. The PDF driver builds with Poppler 26.01.0, and LIBKML builds with Boost 1.90 and Clang 21 in C++23 mode.

### Deferred driver plugins

GDAL 3.9 can register a driver for later plugin loading with CMake variables such as `OGR_REGISTER_DRIVER_PARQUET_FOR_LATER_PLUGIN`. Rebuild in-tree deferred plugins compiled against 3.9.0 before deploying them with 3.9.1, which changes their ABI.

### Driver registration order in plugin installations

GDAL 3.5 installs `lib/gdalplugins/drivers.ini` to define driver registration order. Include it when packaging the plugins so registration order is deterministic.

### Embedded GDAL resources (3.11.0)

Configure with `-DEMBED_RESOURCE_FILES=ON` to embed resource files in libgdal. Add `-DUSE_ONLY_EMBEDDED_RESOURCE_FILES=ON` to use the embedded copies exclusively.

### Enabling the NAS driver

GDAL 3.7 requires `NAS_GFS_TEMPLATE` for the NAS driver to recognize an input. Set it to the NAS feature schema, for example `ogrinfo --config NAS_GFS_TEMPLATE schema.gfs exchange.xml`.

### Free-threaded Python builds (3.12.1)

The Python bindings support free-threaded builds of Python 3.13 and later.

### GDAL’s transition to CMake builds

GDAL 3.5 introduces CMake and deprecates the autoconf and NMake build paths. GDAL 3.6 removes those build paths, making CMake the sole in-tree build system.

### Generating configure from a Git checkout

For a Unix build from a GDAL 3.4 Git checkout, run `autogen.sh` before invoking `configure`. The checkout omits the generated script, and regeneration requires Autoconf 2.69 or newer.

### Generating Python wrappers without building GDAL

GDAL 3.6.1 adds the CMake target `python_generated_files`. With the Python bindings configured, run `cmake --build build --target python_generated_files` to generate their wrapper sources without building the library.

### GRASS drivers in a separate package

GDAL 3.5 moves the GDAL and OGR GRASS drivers out of the main source tree. Build or install them from the separate GRASS driver package when upgrading a deployment that opens GRASS data. [gdal-grass](https://github.com/OSGeo/gdal-grass)

### HDF5 builds without a thread-safe library

Configure GDAL with `-DGDAL_ENABLE_HDF5_GLOBAL_LOCK=ON` to serialize HDF5 calls when the linked HDF5 library lacks thread safety.

### HFA, Derived, MapInfo, OGR VRT, and KML in minimal builds

In GDAL 3.10, builds with `GDAL_BUILD_OPTIONAL_DRIVERS=OFF` can retain HFA and Derived by passing `-DGDAL_ENABLE_DRIVER_HFA=ON` and `-DGDAL_ENABLE_DRIVER_DERIVED=ON` to CMake. Builds with `OGR_BUILD_OPTIONAL_DRIVERS=OFF` can retain MapInfo, OGR VRT, and KML with `-DOGR_ENABLE_DRIVER_TAB=ON`, `-DOGR_ENABLE_DRIVER_VRT=ON`, and `-DOGR_ENABLE_DRIVER_KML=ON`.

### Installing Python bindings on Debian (3.10.2)

The Python bindings' install target works on Debian with a Python version supplied outside the distribution.

### ISO 8211 command-line tools

GDAL 3.13 builds `8211view`, `8211dump`, and `8211createfromxml` by default. Run them from the build tree.

### JP2Grok build requirements

*3.13.1.*

Building the JP2Grok driver requires Grok 20.3.2 or newer.

*3.13.2.*

Building the JP2Grok driver now requires `libjp2grok` 20.3.5 or later.

### MapML template source path (3.10.2)

Packaging scripts that copy `template_tiles.mapml` from the source tree should use `gcore/data/template_tiles.mapml`. The template previously lived in `swig/python/data`.

### MongoDB C++ driver compatibility (3.11.4)

GDAL's MongoDB driver can build with `mongo-cpp-driver` 4 and later.

### OpenCL warping at runtime

From GDAL 3.7, an OpenCL-enabled build leaves OpenCL warping disabled by default at runtime. Opt in with `gdalwarp -wo USE_OPENCL=YES -r bilinear input.tif output.tif` or set the `GDAL_USE_OPENCL` configuration option.

### Optional KML driver

From GDAL 3.10, the KML vector driver can be omitted from a build or built as a plugin.

### Optional libavif version check (3.11.4)

The GDAL build has an option to skip the libavif version check.

### Out-of-tree Rasdaman driver

GDAL 3.7 removes the in-tree Rasdaman driver. Build it from the `gdal-extra-drivers` repository if the deployment uses Rasdaman.

### Parallel HDF5 builds (3.12.3)

GDAL can build against a parallel build of the HDF5 library.

### PDF backend build versions

The GDAL 3.12.0 PDF driver builds with PoDoFo 1.0. Its PDFium backend targets revision 7391.

### PDF builds with PDFium

GDAL 3.11 updates the PDFium backend to PDFium 7047 and requires the matching PDFium build for GDAL 3.11. [PDFium build for GDAL 3.11](https://github.com/rouault/pdfium_build_gdal_3_11)

### PDF builds with Poppler 26.02.0 (3.12.3)

The PDF driver builds against Poppler 26.02.0.

### PDF builds with Poppler 26.04.00 (3.12.4)

The PDF driver builds against Poppler 26.04.00.

### PDF builds with Poppler 26.06.00 (3.13.1)

The PDF driver builds against Poppler 26.06.00.

### PDF builds with Poppler 26.08dev (3.13.2)

The PDF driver builds against Poppler 26.08dev.

### Plugin installation directory

From GDAL 3.8, query the configured driver plugin directory with `gdal-config --plugindir`.

### Poppler 25.10 builds (3.11.5)

The PDF driver builds with Poppler 25.10 and continues to support earlier compatible versions.

### Precompiled headers in CMake builds

GDAL 3.11 leaves precompiled headers disabled by default. Enable them with `cmake -S . -B build -DUSE_PRECOMPILED_HEADERS=ON`.

### Python bindings with SWIG 4.5.0dev (3.13.2)

The Python bindings build with SWIG 4.5.0dev following the removal of its `PyInt_*` compatibility layer.

### Python extension install RPATH

GDAL 3.6 honors `CMAKE_INSTALL_RPATH` for the Python bindings when the path is absolute. For example, configure with `-DCMAKE_INSTALL_RPATH=/opt/gdal/lib` when the extensions must find an installed GDAL library there.

### Python packaging with setuptools 77 or later (3.13.2)

When built with setuptools 77 or later, the Python package declares Python 3.9 as its minimum supported version.

### Relative install RPATH (3.13.0)

With `GDAL_SET_INSTALL_RELATIVE_RPATH` enabled, GDAL sets the `INSTALL_RPATH` property on its shared-library and executable targets. This option no longer sets the global CMake variable `CMAKE_INSTALL_RPATH`.

### SQLite driver enablement for GeoPackage

In GDAL 3.8, configuring CMake with `-DOGR_ENABLE_DRIVER_GPKG=ON` automatically enables the SQLite vector driver.

### Standalone driver builds

GDAL 3.10 supports configuring the MrSID, JP2KAK, OCI, Arrow, Parquet, JP2OpenJPEG, TileDB, ECW, and GeoRaster drivers with `-DSTANDALONE=ON`.

### Static Expat and curl builds

GDAL 3.7.1 adds CMake hints for locating static Expat and curl libraries. Configure with `cmake -S . -B build -DEXPAT_USE_STATIC_LIBS=ON -DCURL_USE_STATIC_LIBS=ON` to request both.

### Static zlib in CMake builds

GDAL 3.6.3 adds the `ZLIB_IS_STATIC` build option. Configure with `cmake -S . -B build -DZLIB_IS_STATIC=ON` when building against static zlib.

### Suppressing deferred driver loading

In GDAL 3.11, `GDAL_NO_AUTOLOAD` also prevents deferred drivers from loading their plugins when first used. Set `GDAL_NO_AUTOLOAD=YES` before registering drivers in a process that controls plugin loading itself.

### SWIG for building Python bindings

Starting in GDAL 3.7, the source distribution omits the generated Python binding files. Install SWIG before building the bindings from source.

### Top-level commands in static builds

GDAL 3.12.2 fixes top-level `gdal` command registration in static builds.

### Update capability on deferred drivers

GDAL 3.12.1 caches `DCAP_UPDATE` on deferred driver proxies. A driver metadata query can check update support while leaving the plugin unloaded.

### Windows builds with `WIN32_LEAN_AND_MEAN` (3.10.3)

GDAL can be built with the `WIN32_LEAN_AND_MEAN` preprocessor macro defined.

## Packaging and source distributions

### Conda-forge driver packages

`gdal` supplies the Python bindings and Python utilities and pulls in `libgdal-core`, which supplies the shared library, C++ utilities, and built-in drivers. The `libgdal` metapackage adds the optional driver packages except `libgdal-arrow-parquet`, which must be requested separately for GeoArrow IPC and GeoParquet support.

Plugins can also be installed individually. The core split and the FITS, GRIB, HDF4, HDF5, JP2OpenJPEG, KEA, netCDF, PDF, PostgreSQL, TileDB, and XLS packages are available from GDAL 3.9.1. AVIF and HEIF plugins are available from 3.10.0. Use `libgdal-pg` for PostgreSQL/PostGIS vector data and `libgdal-postgisraster` for PostGIS raster data.

```sh
conda install -c conda-forge gdal libgdal-arrow-parquet
```

### Detached signatures for past source releases

The past-release index links matching `.tar.gz.sig` files for the listed 3.12 and 3.13 source tarballs, starting with 3.12.0. Use the signature for the exact tarball version when verifying a pinned source download. [Past releases](https://gdal.org/en/stable/download_past.html#past-releases)

### Legacy source tarball paths

For source builds pinned to older GDAL releases, the index uses `download.osgeo.org/gdal/<version>/` for releases such as 3.0.0 and 2.4.4. It uses `download.osgeo.org/gdal/old_releases/` for the listed tarballs from 1.9.2 and earlier. [Past releases](https://gdal.org/en/stable/download_past.html#past-releases)

### Nightly Conda builds

Install GDAL master from the `gdal-master` channel with dependencies from `conda-forge`. Request optional drivers as `gdal-master::libgdal-<driver>`. Consecutive nightlies can share a version such as `3.12.99`, so check installed builds with `conda list gdal` and reinstall the affected packages from `gdal-master` if needed to refresh them.

```sh
conda install -c gdal-master -c conda-forge gdal-master::gdal
```

### Published container builds

The upstream `ghcr.io/osgeo/gdal` registry publishes both nightly master builds and tagged releases. The source tree's `docker/` directory documents the available image configurations. [Image configurations](https://github.com/OSGeo/gdal/tree/master/docker)

### Retracted source releases

GDAL officially retracted 3.6.0 and named 3.6.1 as its replacement. The index also marks 1.7.0 as retracted and lists 1.7.1 as the first available 1.7.x source tarball. [Past releases](https://gdal.org/en/stable/download_past.html#past-releases)

### Source archive signing key

The GDAL 3.13.3 source archive has a detached signature, `gdal-3.13.3.tar.gz.sig`. Verify it with the published release key whose fingerprint is `7B13 0E95 5B44 D87C CE27 65F0 DBD8 1FF5 2EC2 A42A`. [Release archive and public key](https://gdal.org/en/stable/download.html#current-release)

### Spack netCDF support

The default Spack build has a reduced driver set. Enable the netCDF driver with the `+netcdf` variant.

```sh
spack install gdal +netcdf
```

### Upstream maintenance window

Upstream issues bugfix releases roughly every two months for the branch that shipped the latest release. While the next minor version is in development, its predecessor remains the maintained release branch until the new version ships.

### vcpkg features and Android builds

The GDAL port accepts `poppler` and `netcdf` as optional features. From a bootstrapped vcpkg checkout, use `./vcpkg search gdal --featurepackages` to list features. For Android ARM64, set `ANDROID_NDK_HOME` to the NDK directory and select the `arm64-android` triplet.

```sh
export ANDROID_NDK_HOME=/path/to/android-ndk
./vcpkg install 'gdal[poppler,netcdf]:arm64-android'
```

## Configuration and diagnostics

### Boolean values for CPL debug logging (3.10.1)

`CPL_DEBUG` accepts `YES`, `TRUE`, and `1` to enable debug logging. For example, run `gdalinfo --config CPL_DEBUG YES input.tif`.

### Configuration file precedence

In GDAL 3.6, put `ignore-env-vars=yes` in a leading `[general]` section of `gdalrc` to prevent environment variables from overriding its configuration settings.

### Configuration overrides (3.13.0)

Pass the literal string `"CPL_NULL_VALUE"` to `CPLSetConfigOption()` to mask an environment variable and make GDAL treat the option as unset. `CPL_VSIL_CURL_AUTHORIZATION_HEADER_ALLOWED_IF_REDIRECT` can be set per VSI path.

### Explicit memory units for cache settings (3.11.0)

`GDAL_CACHEMAX`, `CPL_VSIL_CURL_CACHE_SIZE`, and `CPL_VSIL_CURL_CHUNK_SIZE` accept sizes with units. For example, run `gdalinfo --config GDAL_CACHEMAX 512MB input.tif`.

### Network filesystem request statistics

GDAL 3.2 adds request statistics for network VSI handlers such as `/vsicurl/` and `/vsis3/`. Set `CPL_VSIL_NETWORK_STATS_ENABLED=YES` to collect them, read them with `VSINetworkStatsGetAsSerializedJSON()`, and clear them with `VSINetworkStatsReset()`.

### Observing GDAL configuration changes

Use `CPLSubscribeToSetConfigOption()` in GDAL 3.7 to register a callback for configuration option changes.

### Scoped error accumulation

In GDAL 3.13.0, `CPLErrorAccumulator::InstallForCurrentScope()` leaves debug messages out of the accumulator. Read the accumulator for diagnostics at warning and error levels.

## HTTP transport and remote reads

### `/vsicurl/` file sizes without `Content-Length` (3.12.4)

When the initial HTTP `HEAD` response advertises `Accept-Ranges: bytes` and omits `Content-Length`, `/vsicurl/` retries with a limited range `GET` to discover the file size.

### Checking VSI metadata without network access

GDAL 3.4 adds `VSI_STAT_CACHE_ONLY` to `VSIStatExL()`. For example, use `VSIStatExL(path, &st, VSI_STAT_EXISTS_FLAG | VSI_STAT_CACHE_ONLY)` when the existence check must use cached information.

### Curl connection limits (3.11.0)

Use `GDAL_HTTP_MAX_CACHED_CONNECTIONS` to cap cached connections and `GDAL_HTTP_MAX_TOTAL_CONNECTIONS` to cap total connections used by `/vsicurl/`.

### Curl redirects to a different host

Starting in 3.10, `/vsicurl/` drops the `Authorization` header on redirects to another host. Use a URL whose redirect target can authorize the request independently.

### Custom netrc files for HTTP requests

GDAL 3.7 accepts `GDAL_HTTP_NETRC_FILE` for `/vsicurl/` and `CPLHTTPFetch()`. For example, use `gdalinfo --config GDAL_HTTP_NETRC_FILE /path/to/credentials.netrc /vsicurl/https://example.org/scene.tif`.

### Default HTTP user agent

GDAL 3.7 sends `GDAL/x.y.z` as its default HTTP User-Agent. An application can supply its own default with `CPLHTTPSetDefaultUserAgent("myapp/1.0")`.

### Extension filtering on remote VSI reads

GDAL 3.8 adds the `IGNORE_FILENAME_RESTRICTIONS=YES` option for `/vsicurl/` and `/vsicurl_streaming/`. For a known GeoTIFF whose URL has an unusual extension, use `gdalinfo '/vsicurl?url=https%3A%2F%2Fexample.org%2Fscene.dat&ignore_filename_restrictions=yes'`.

### File sizes from nginx directory listings (3.13.2)

`/vsicurl/` reports correct file sizes for directories served by nginx with `autoindex_exact_size off`.

### Filename restrictions for `/vsicurl?` header files (3.13.2)

GDAL restricts the filenames accepted by the `header_file` option in `/vsicurl?` paths.

### GDAL-specific curl CA bundle

GDAL 3.2 adds `GDAL_CURL_CA_BUNDLE` for supplying a CA certificate bundle to curl-backed access. For example, run `GDAL_CURL_CA_BUNDLE=/path/to/ca.pem gdalinfo /vsicurl/https://example.org/image.tif`.

### GSSAPI delegation for HTTP requests

GDAL 3.3 exposes credential delegation through the `GSSAPI_DELEGATION` option to `CPLHTTPFetch()` and the `GDAL_GSSAPI_DELEGATION` configuration option.

### HTTP authentication for curl-backed files

GDAL 3.9 adds `ANYSAFE` and `BEARER` as `GDAL_HTTP_AUTH` values for `/vsicurl/`. For a service that uses bearer tokens, run `GDAL_HTTP_AUTH=BEARER GDAL_HTTP_BEARER="$ACCESS_TOKEN" gdalinfo /vsicurl/https://example.org/scene.tif`.

### HTTP cache control for remote VSI reads

In GDAL 3.10, `/vsicurl/` honors a server's `Cache-Control: no-cache` response header.

### HTTP redirects during remote file probes (3.12.2)

`/vsicurl/` handles HTTP 302 responses to HEAD requests. When `GetFileSizeOrHeaders()` follows an S3-style redirect, it omits the authentication sent to the original URL.

### HTTP retries after SSL connection timeouts (3.10.3)

GDAL treats `SSL connection timeout` as a retryable error when HTTP retries are enabled.

### HTTP retry codes

Choose which HTTP response codes qualify for retry with the `RETRY_CODES` option to `CPLHTTPFetch()` or the `GDAL_HTTP_RETRY_CODES` configuration option. For example, `gdalinfo --config GDAL_HTTP_MAX_RETRY=3 --config GDAL_HTTP_RETRY_CODES=429 /vsicurl/https://example.org/image.tif` permits retries on rate limiting.

### HTTP settings for cloud filesystem operations (3.11.1)

On `/vsigs/`, `UnlinkBatch()` and `GetFileMetadata()` accept OAuth2 bearer authentication supplied through `GDAL_HTTP_HEADERS`. `/vsiswift/` applies HTTP options to directory listing, and `/vsiwebhdfs/` applies them to listing, deletion, and directory creation.

### Path-specific HTTP settings for streaming reads

In GDAL 3.10, HTTP option lookup for a streaming VSI path falls back to its non-streaming counterpart when the streaming path has no path-specific setting. For example, a path-specific HTTP retry setting on `/vsicurl/https://example.org/data/` can also apply when reading under `/vsicurl_streaming/https://example.org/data/`.

### Path-specific URL signing

Enable Planetary Computer signing for one curl prefix with `gdal.SetPathSpecificOption("/vsicurl/https://account.blob.core.windows.net/container/", "VSICURL_PC_URL_SIGNING", "YES")` in Python.

### Per-file directory scans on network filesystems

GDAL 3.6 accepts `DISABLE_READDIR_ON_OPEN=YES` in the option list of `VSIFOpenEx2L()` for `/vsicurl/` and related network filesystems. This suppresses the sibling directory listing for that open.

### Per-path curl query strings and request headers (3.11.0)

Set the path-specific option `VSICURL_QUERY_STRING` to supply a query string for a `/vsicurl/` path. In the `/vsicurl?` form, pass per-request headers as `header.<name>=<value>`, for example `gdalinfo '/vsicurl?url=https%3A%2F%2Fexample.org%2Fimage.tif&header.X-Request-ID=test'`.

### Retries for HTTP multi-range reads

In GDAL 3.13.0, `/vsicurl/` multi-range reads can retry requests that receive HTTP 429 or 5xx responses.

### Retries for streaming HTTP reads

In GDAL 3.8, `/vsicurl_streaming/` honors `GDAL_HTTP_MAX_RETRY`. For example, run `gdalinfo --config GDAL_HTTP_MAX_RETRY 3 /vsicurl_streaming/https://example.org/scene.tif` to allow retries on supported failures.

### Starting HTTP/2 directly

GDAL 3.10 accepts `GDAL_HTTP_VERSION=2PRIOR_KNOWLEDGE` for HTTP fetches to an endpoint known to support HTTP/2. For example, run `gdalinfo --config GDAL_HTTP_VERSION=2PRIOR_KNOWLEDGE /vsicurl/http://tiles.example.org/scene.tif`.

### Substituting an HTTP implementation

GDAL 3.2 lets applications supply an HTTP fetch callback through `CPLHTTPSetFetchCallback()`. Use `CPLHTTPPushFetchCallback()` and `CPLHTTPPopFetchCallback()` to bracket operations that need a temporary callback.

### TCP keepalive for HTTP

Set `GDAL_HTTP_TCP_KEEPALIVE=YES` to enable TCP keepalive for GDAL HTTP requests. GDAL 3.6 also exposes `GDAL_HTTP_TCP_KEEPIDLE` and `GDAL_HTTP_TCP_KEEPINTVL` for its timing.

### Timestamps beyond 2038 in `/vsicurl/` (3.13.1)

`/vsicurl/` handles timestamps beyond the 32-bit Unix time limit on 32-bit systems and Windows.

## Cloud credentials and object storage

### Aborting pending multipart uploads

Use `VSIAbortPendingUploads()` to cancel outstanding multipart uploads under a `/vsis3/` or `/vsigs/` path. GDAL 3.4 adds this cleanup operation.

### Anonymous Azure directory listings (3.11.4)

`ReadDir()` can list public `/vsiaz/` paths with `AZURE_NO_SIGN_REQUEST=YES`.

### Application credentials for Swift

The GDAL 3.4 `/vsiswift/` handler supports the OpenStack `application_credential` authentication method.

### AWS SSO cache and region (3.11.4)

For `/vsis3/` users with an AWS SSO profile, 3.11.4 corrects the token-cache lookup and the region parameter used for SSO.

### Azure and ADLS token discovery (3.13.2)

The Azure Blob Storage and ADLS filesystem options XML now lists `AZURE_STORAGE_ACCESS_TOKEN` and `AZURE_STORAGE_SAS_TOKEN`, so clients that discover settings from that XML can expose both token options.

### Azure Blob container operations

In GDAL 3.5, `VSIMkdir()` and `VSIRmdir()` can create and remove containers through `/vsiaz/`. For example, call `gdal.Mkdir("/vsiaz/survey-results", 0)` against a configured storage account to create the container.

### Azure Blob SAS and access tokens

For `/vsiaz/` in GDAL 3.5, set `AZURE_STORAGE_SAS_TOKEN` in place of the deprecated `AZURE_SAS`. For bearer authentication, set `AZURE_STORAGE_ACCOUNT` and `AZURE_STORAGE_ACCESS_TOKEN`.

### Azure block blob writes

When opening a `/vsiaz/` file for writing through `VSIFOpenEx2L()`, pass `BLOB_TYPE=BLOCK` to select block blobs. The `CHUNK_SIZE` open option controls upload chunk size.

### Azure connection strings with only a SAS

From GDAL 3.6.1, `/vsiaz/` accepts an `AZURE_STORAGE_CONNECTION_STRING` containing just `BlobEndpoint` and `SharedAccessSignature`, for example `BlobEndpoint=https://account.blob.core.windows.net;SharedAccessSignature=<sas>`.

### Azure managed identity selection

For Azure Blob access via IMDS, GDAL 3.7.2 accepts `AZURE_IMDS_OBJECT_ID`, `AZURE_IMDS_CLIENT_ID`, or `AZURE_IMDS_MSI_RES_ID` to select the managed identity. The same release adds Azure Workload Identity support for deployments such as AKS.

### Billing requester-pays Cloud Storage access

For objects in a requester-pays bucket, set `GS_USER_PROJECT` to the billing project. For example, use `gdalinfo --config GS_USER_PROJECT billing-project /vsigs/bucket/image.tif`.

### Cloud credentials in gdalrc

GDAL 3.5 accepts a `[credentials]` section in `gdalrc` for credentials scoped to a VSI path prefix. For example, configure a named S3 prefix with the keys issued for that path.

```ini
[credentials]
[.survey]
path=/vsis3/survey-bucket/
AWS_ACCESS_KEY_ID=<access-key-id>
AWS_SECRET_ACCESS_KEY=<secret-access-key>
```

### Cloud filesystem caches after authentication changes (3.10.3)

`/vsigs/` and `/vsiaz/` invalidate cached file and directory state when authentication parameters change.

### Cloud filesystem compatibility (3.13.0)

`/vsis3/`, `/vsigs/`, and `/vsioss/` list objects with `ListObjectsV2`. S3-compatible endpoints must provide `NextContinuationToken` for paginated listings. `/vsigs/` recognizes Cloud Run for compute environment authentication.

### Cloud sync options

Pass `NUM_THREADS=4` and `CHUNK_SIZE=16777216` in the options list to `VSISync()` to parallelize supported cloud transfers and split large objects into chunks. GDAL 3.1 also uses server-side copies when both paths use the same S3, Google Cloud Storage, or Azure Blob filesystem.

### Container credentials for S3

The `/vsis3/` credential chain honors `AWS_CONTAINER_CREDENTIALS_FULL_URI` from GDAL 3.8.2. GDAL 3.9.1 also honors `AWS_CONTAINER_CREDENTIALS_TOKEN` when authenticating to the container credentials endpoint.

### Content headers for new cloud objects

GDAL 3.3 adds `VSIFOpenEx2L()` so applications can set headers such as `Content-Type` or `Content-Encoding` when creating an object. For example, pass a null-terminated option list containing `Content-Type=image/tiff` when opening a `/vsis3/` path in `"wb"` mode.

### Cross-service copies to Azure Blob Storage

From GDAL 3.8, a copy to `/vsiaz/` can use Azure server-side copying with a source on `/vsis3/`, `/vsigs/`, `/vsiadls/`, or `/vsicurl/`.

### Custom authorization for Google Cloud Storage

In GDAL 3.7, `/vsigs/` accepts `GDAL_HTTP_HEADERS` as its authentication method when the supplied headers include a line beginning with `Authorization:`.

### Directory buckets and process credentials for S3 (3.12.0)

`/vsis3/` supports directory buckets and the `credential_process` setting in an S3 credentials profile.

### EC2 credentials on new S3 connections (3.11.5)

New `/vsis3/` connections use the selected EC2 credentials, fixing an incorrect attempt at Web Identity authentication.

### Empty files in multithreaded cloud sync (3.13.2)

`VSISync()` includes zero-byte files when syncing to or from cloud storage with multiple threads.

### File metadata and S3 object tags

GDAL 3.1 adds `VSIGetFileMetadata()` and `VSISetFileMetadata()` for backend file metadata. The filesystem implementations support HTTP headers and access to S3 object tags.

### Forcing a VSI sync to overwrite

GDAL 3.2 adds `SYNC_STRATEGY=OVERWRITE` to `VSISync()` to replace the destination on every sync. In Python, call `gdal.Sync("local.tif", "/vsis3/bucket/local.tif", options=["SYNC_STRATEGY=OVERWRITE"])`.

### Google Cloud Storage object ACLs

GDAL 3.4 adds the `ACL` domain for reading and writing `/vsigs/` object access-control lists through the VSI metadata API. For example, read an ACL with `gdal.GetFileMetadata("/vsigs/bucket/image.tif", "ACL")`.

### Google Cloud Storage user credentials

GDAL 3.4.2 accepts Google Cloud credential JSON with `"type": "authorized_user"` for `/vsigs/` access. For example, set `GOOGLE_APPLICATION_CREDENTIALS=/path/to/credentials.json` before running `gdalinfo /vsigs/bucket/image.tif`.

### IAM Identity Center credentials in `/vsis3/` (3.10.1)

`/vsis3/` supports IAM Identity Center single sign-on, so it can access buckets using credentials from an SSO profile.

### Migrating path-specific VSI credentials

GDAL 3.6 replaces the credential-specific C functions with `VSISetPathSpecificOption()`, `VSIGetPathSpecificOption()`, and `VSIClearPathSpecificOptions()`. Prefix settings can also control behavior such as `GDAL_DISABLE_READDIR_ON_OPEN`. For example, use `VSISetPathSpecificOption("/vsis3/bucket/prefix/", "GDAL_DISABLE_READDIR_ON_OPEN", "YES")` for one prefix.

### Object storage path normalization (3.12.0)

Object storage handlers such as `/vsis3/`, `/vsigs/`, and `/vsiaz/` normalize `/./` and `/../` path segments by default. Set `GDAL_HTTP_PATH_VERBATIM=YES` when a request must preserve the literal path.

### Path-specific credentials for Earth Engine

The EEDA and EEDAI drivers accept `VSI_PATH_FOR_AUTH` as an open option. For example, set `GOOGLE_APPLICATION_CREDENTIALS` on the VSI prefix `/vsigs/project-bucket/` and open the dataset with `VSI_PATH_FOR_AUTH=/vsigs/project-bucket/` to use that prefix's credentials.

### Path-specific options for S3 listings (3.11.4)

`ReadDir()` on `/vsis3/` applies the options configured for the path being listed.

### Prefix filtering in VSI directory listings

GDAL 3.4 adds the `PREFIX` option to `VSIOpenDir()`. Pass an option such as `PREFIX=tile_` to enumerate only entries whose names start with `tile_`.

### Recursive S3 deletion without DeleteObjects

Set `CPL_VSIS3_USE_BASE_RMDIR_RECURSIVE=YES` for S3-compatible services that lack the batch `DeleteObjects` API. Starting in GDAL 3.6, the setting can be scoped to a path prefix.

### Renaming cloud objects

GDAL 3.1 implements VSI rename for `/vsis3/`, `/vsigs/`, and `/vsiaz/` as a copy followed by deletion of the original object. Treat the two operations as non-atomic.

### Restartable VSI uploads

Use `VSICopyFileRestartable()` for large uploads that need to resume after an interruption. GDAL 3.10 also exposes a separate VSI multipart upload API for callers that manage individual parts.

### S3 archival storage classes

GDAL 3.5 skips `DEEP_ARCHIVE` objects in S3 listings as well as `GLACIER` objects. Set `CPL_VSIL_CURL_IGNORE_STORAGE_CLASSES` to control which storage classes are skipped.

### S3 directory marker objects

GDAL 3.7 adds `CPL_VSIS3_CREATE_DIR_OBJECT` for applications that create directory paths on S3. Set it to `NO` to suppress creation of marker objects.

### S3 endpoint URLs (3.11.0)

`AWS_S3_ENDPOINT` accepts an `http://` or `https://` prefix when configuring `/vsis3/` for a custom S3 endpoint.

### S3 profiles and EC2 credential discovery

GDAL 3.2 recognizes `AWS_PROFILE` when selecting a named profile for `/vsis3/`. On EC2, the handler uses IMDSv2 to discover the instance role and retrieve its credentials.

### S3 profiles that assume IAM roles

In GDAL 3.5, `/vsis3/` can use an AWS profile that assumes an IAM role. Select an existing role profile with `AWS_PROFILE=survey-role gdalinfo /vsis3/survey-bucket/scene.tif`.

### S3 profiles with web identity

GDAL 3.6 supports web identity credentials on EKS. A selected profile in `.aws/config` can also use `source_profile` to reference another profile that supplies `web_identity_token_file`.

### TileDB datasets through Azure VSI

GDAL 3.12.0 adds `/vsiaz/` support to the TileDB driver. For a dataset in a configured container, use a path such as `/vsiaz/container/dataset.tdb`.

### Timestamp checks for network-to-network sync

GDAL 3.8 honors `SYNC_STRATEGY=TIMESTAMP` when both `VSISync()` paths are on network filesystems. In Python, for example, use `gdal.Sync("/vsiaz/source/a.tif", "/vsiaz/target/a.tif", options=["SYNC_STRATEGY=TIMESTAMP"])`.

### Unsigned Google Cloud Storage reads

GDAL 3.4 can read publicly accessible Google Cloud Storage objects through `/vsigs/` without signing requests. Run `gdalinfo --config GS_NO_SIGN_REQUEST YES /vsigs/public-bucket/image.tif`.

### Updating network-backed files

When `CPL_VSIL_USE_TEMP_FILE_FOR_RANDOM_WRITE=YES` is enabled, network VSI filesystems can open a file in `r+` mode by copying the existing contents to a local temporary file first.

## VSI files, archives, and custom handlers

### 7z archive access through VSI

GDAL 3.7 adds read-only `/vsi7z/` and `/vsirar/` handlers when built with libarchive. Open a member directly with `gdalinfo /vsi7z/archive.7z/tile.tif`.

### Anonymous VSI memory files

In GDAL 3.6, pass a null filename to `VSIFileFromMemBuffer()` to create an anonymous file. Use the returned `VSILFILE *` for I/O and close it with `VSIFCloseL()`.

### ArcGIS Pro Project Packages through VSI

GDAL 3.7.3 lets `/vsi7z/` open ArcGIS Pro Project Packages and access their contents as archive members.

### Direct reads from single-file RAR archives (3.11.4)

A path such as `/vsirar/the.rar` can be read directly when the archive contains a single file.

### Directory enumeration in custom VSI handlers

From GDAL 3.8, custom `VSIFilesystemHandler` implementations override `ReadDirEx()` for directory enumeration. The public `ReadDir()` method forwards to that hook.

### Duplicate VSI handlers with separate settings

GDAL 3.7 adds `VSIDuplicateFileSystemHandler()` so applications can expose a remote filesystem under a separate prefix and configure that prefix independently.

### Errors creating memory files from bindings

In GDAL 3.8, creating a file under `/vsimem/` fails if an existing file occupies the parent directory path. Check the error code from the SWIG `FileFromMemBuffer()` function when exceptions are disabled.

### Errors from archive-backed VSI stat calls (3.11.1)

`/vsizip/` and `/vsitar/` honor `VSI_STAT_SET_ERROR_FLAG`, including for archives accessed through `/vsicurl/`. Callers can use the flag to request an error when a stat operation fails.

### File size on streaming reads (3.12.2)

`/vsicurl_streaming/` correctly records the remote file size when it is available.

### Globbing in virtual filesystems

GDAL 3.11 adds `VSIGlob()` for matching VSI paths. Its patterns support `*`, `?`, and bracket expressions, so callers can discover matching inputs on a VSI filesystem before opening them.

### Object storage error constants

GDAL 3.12.0 renames the `VSIE_AWS*` and `CPLE_AWS*` object storage error constants to `VSIE_*` and `CPLE_*`. Update code that compares those error codes.

### Parent directories in memory filesystems

GDAL 3.8 creates missing parent directories when it creates a file under `/vsimem/`. For example, `gdal.FileFromMemBuffer("/vsimem/results/run1/data.txt", b"sample")` also creates `/vsimem/results/` and `/vsimem/results/run1/` when needed.

### Path helpers for curl-backed URLs (3.10.1)

`CPLGetPath()` and `CPLGetDirname()` handle the `/vsicurl?` URL form and URL-encoded paths.

### Per-file VSI caching

GDAL 3.8 adds the `/vsicached?` wrapper to opt individual paths into read caching. For example, use `gdalinfo '/vsicached?file=/vsicurl/https://example.org/scene.tif'`.

### Positional reads on VSI handles

GDAL 3.6 adds `VSIVirtualHandle::PRead()` for thread-safe reads at explicit offsets. The Unix and `/vsimem/` handlers implement it, allowing parallel reads without moving the handle's current position.

### Rasters inside nested TAR archives

GDAL 3.9.3 restores nested `/vsitar/` reads. For example, use `gdalinfo '/vsitar/{/vsitar/outer.tar/inner.tar}/raster.tif'` to inspect a file inside the inner archive.

### Repeated closure of VSI handles (3.11.2)

On Unix and Windows file handles and on sparse-file and archive VSI handles, `Close()` may be called more than once. The handle destructor also calls `Close()`.

### Replacing files with VSI on Windows

From GDAL 3.12.0, `VSIRename()` on the Windows local filesystem can replace an existing destination file.

### Seek-optimized ZIP archives

GDAL 3.7 adds the `sozip` utility and support for random access to Seek Optimized ZIP members through `/vsizip/`. The same filesystem can also read ZIP members compressed with Deflate64.

### Timestamps for single-file VSI listings (3.13.1)

`gdal vsi list` shows the last modification timestamp when listing a single file.

### VSI cache lifetime (3.12.0)

Supply `CACHE=OFF` in the options passed to `VSIFOpenEx2L()` to disable caching for the file after it closes on `/vsicurl/` and similar filesystems.

### VSI file handles in C

GDAL 3.7 gives `VSILFILE` its own type in non-debug builds, matching the distinction already present in debug builds. Keep the handle returned by `VSIFOpenL()` as a `VSILFILE *` and pass it to the VSI file functions.

### VSI read errors

GDAL 3.10 adds `VSIFErrorL()` and `VSIFClearErrL()`. After a short `VSIFReadL()`, check `VSIFErrorL(file)` to distinguish a read error from normal end of file.

### Windows write-through file handles

On Windows, GDAL 3.8 allows `VSIFOpenEx2L()` callers to request write-through on a local file. Pass `WRITE_THROUGH=YES` in the open option list.

## Python bindings and NumPy

### Binary fields in Python

In GDAL 3.8, pass bytes directly to `SetField()` for a binary field or call `SetFieldBinary()` explicitly, for example `feature.SetFieldBinary("payload", b"\x00\xff")`.

### Boolean NumPy raster inputs (3.12.0)

GDAL recognizes NumPy boolean arrays when mapping NumPy types to GDAL types and writes them without promoting them to `Float64`.

### Dataset lifetimes in Python

In GDAL 3.8, `gdal.Dataset` and `ogr.DataSource` can be used as context managers, as in `with gdal.Open("image.tif") as ds:`. Use dataset-owned bands, layers, masks, and overviews within the block because their references are invalidated when the dataset closes.

### DLL discovery for Python on Windows

On Windows with Python 3.8 or later, the GDAL 3.5 bindings register the first directory containing a matching `gdal*.dll` or `libgdal*.dll` through `os.add_dll_directory()`. Put the directory for the intended build first among GDAL DLL locations on `PATH`.

### Empty group and array listings in Python

From GDAL 3.8.0, `gdal.Group.GetGroupNames()` and `GetMDArrayNames()` return an empty list when there are no matching groups or arrays, so the results can be iterated directly.

### Escaping byte strings in Python

In GDAL 3.4, `gdal.EscapeString()` returns a `bytearray` for `bytes` input so escaping can preserve non-ASCII bytes. Use `bytes(gdal.EscapeString(data, scheme))` when the result must be immutable.

### Failed statistics calls in Python

In GDAL 3.10, Python's `Band.GetStatistics()` and `Band.ComputeStatistics()` return `None` on error when exceptions are disabled. Check for `None` before unpacking the statistics.

### Feature definition lifetime in SWIG bindings (3.12.1)

`Feature.GetDefnRef()` takes a counted reference to the returned definition, so the definition can stay alive after the feature is released.

### Input open options in Python translation (3.13.1)

Pass source open options as `-oo` entries in the option list for `gdal.VectorTranslate()`.

```python
from osgeo import gdal

def translate(dst, src, open_option):
    return gdal.VectorTranslate(dst, src, options=["-oo", open_option])
```

### Integer types in Python VRT pixel functions

From GDAL 3.8.5, a VRT derived band can use `Int8`, `Int64`, or `UInt64` with a Python pixel function.

### JSON multidimensional attributes in Python

Starting in GDAL 3.4, `Read()` returns a Python dictionary for a JSON-typed attribute. On a writable JSON attribute, pass a dictionary directly, for example `attr.Write({"units": "m"})`.

### NumPy data types in raster creation

In GDAL 3.11.0, Python's `Driver.Create()` accepts a NumPy type for the raster band data type. With `numpy` imported as `np`, use `gdal.GetDriverByName("MEM").Create("", 32, 32, 1, np.float32)`.

### Open-ended range domains in Python (3.11.1)

`ogr.CreateRangeFieldDomain()` and `ogr.CreateRangeFieldDomainDateTime()` accept `None` for a missing bound. `AddFieldDomain()` reports errors through the bindings and can raise an exception when exceptions are enabled.

### Python access to VSI files (3.11.0)

Use `osgeo.gdal.VSIFile` to access a GDAL virtual file from Python. Import `osgeo.gdal_fsspec` to register the VSI filesystem handlers with fsspec.

### Python cache-size configuration (3.13.0)

`gdal.config_option()` and `gdal.config_options()` apply `GDAL_CACHEMAX` through `gdal.SetCacheMax()`. They reject that setting when `thread_local=True`.

### Python color interpretation in translation and tile indexes (3.10.1)

`gdal.Translate()` accepts `colorInterpretation` to assign output band roles. Handling of the corresponding argument to `gdal.TileIndex()` is also corrected.

```python
gdal.Translate("output.tif", "rgb.tif", colorInterpretation=["red", "green", "blue"])
```

### Python footprint options for multiband rasters

`gdal.Footprint()` accepts `combineBands` from GDAL 3.8.1 and `minRingArea` from 3.8.2. For example, use `gdal.Footprint("footprint.gpkg", "image.tif", combineBands="intersection", minRingArea=10)` to keep the shared valid area and filter small rings.

### Python geometry string formatting

GDAL 3.6.1 makes `str(geometry)` emit ISO WKT, including its dimension markers. Call `geometry.ExportToWkt()` explicitly if a caller expects the older WKT representation.

### Python layer iteration resets the cursor

Starting a Python feature iterator in GDAL 3.1 calls `ResetReading()` on the layer. If a loop must continue from the current cursor position, use `GetNextFeature()` directly.

### Python raster and feature arguments (3.13.0)

`Dataset.AdviseRead()` and `Band.AdviseRead()` accept keyword arguments, and the dataset method queries all bands by default. `Feature.SetField()` accepts NumPy values, and `gdal.alg` functions accept aliases and hidden aliases for their arguments.

### Python raster mask resampling (3.11.0)

`Dataset.ReadAsMaskedArray()` reads raster values with a mask, and `mask_resample_alg` lets Python callers select a separate resampler for the mask.

### Python warning filters on import

Starting in GDAL 3.10.0, importing the Python bindings preserves the application's existing warning filters.

### Read-only NumPy arrays as datasets

In GDAL 3.1, `gdal_array.OpenArray()` uses the NumPy array's writable flag to determine update access. Provide a writable array if GDAL needs to write pixels through the dataset.

### Reusable Python utility samples

GDAL 3.3 introduces the `gdal-utils` package and moves scripts such as `gcps2vec.py` and `gdalchksum.py` into `osgeo_utils.samples`. For example, invoke the relocated checksum sample with `python -m osgeo_utils.samples.gdalchksum input.tif`.

### Shared exception policy in Python

GDAL 3.7 shares exception settings across `gdal`, `ogr`, and `osr` and issues a `FutureWarning` when the setting is left implicit. Call `gdal.UseExceptions()` or `gdal.DontUseExceptions()` to select the policy, or use `gdal.ExceptionMgr()` to enable exceptions for a scoped operation.

### Writing Arrow data from Python

An `ogr.Layer` implements `__arrow_c_stream__()` and can be consumed directly by Arrow-aware code. With a compatible destination schema, `destination_layer.WriteArrow(source_layer)` writes from a layer or another object that exposes `__arrow_c_stream__` or `__arrow_c_array__`.

### Writing broadcast NumPy arrays (3.11.4)

Python's `Dataset.WriteArray()` and `Band.WriteArray()` support zero-stride NumPy arrays, such as a view produced by `np.broadcast_to()`.

### Writing scalar strings in Python

In GDAL 3.9.2, pass a one-element list to write a scalar string into a writable, zero-dimensional `MDArray`, as in `array.Write(["station A"])`.

### Writing vector drivers in Python

GDAL 3.1 adds support for implementing vector drivers in Python under RFC 76. A Python driver can expose a vector source to GDAL applications through the driver interface.

## C#, Java, and other bindings

### C# build target

The GDAL 3.6.1 C# bindings default to .NET 6.

### Closing a Java dataset obtained from a band (3.11.4)

`Band.GetDataset().Close()` avoids the double free present in earlier releases.

### Java bindings on headless systems

GDAL 3.9.3 removes the Java bindings' dependency on AWT.

### Java native library installation directory

GDAL 3.8 changes the default installation directory for the Java JNI shared library. To retain a package's expected location, pass `-DGDAL_JAVA_JNI_INSTALL_DIR=lib/jni` when configuring the build.

### Reading a memory file from Java (3.10.1)

`org.gdal.gdal.GetMemFileBuffer(String filename)` returns a `byte[]` for a file in `/vsimem/`. For a file already written there, call `org.gdal.gdal.gdal.GetMemFileBuffer("/vsimem/output.tif")`.

### UTF-8 strings in C# bindings

GDAL 3.12.0 marshals native strings as UTF-8 in the C# bindings. The `FieldDefn` constructor and `GetName()` handle UTF-8 field names.
