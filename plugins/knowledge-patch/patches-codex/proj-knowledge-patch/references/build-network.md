# Build, Packaging, and Network Resources

## Build prerequisites

### C++17 builds (9.6.0)

Building PROJ from source now requires a C++17-capable compiler.

### CMake version and language requirements (2026-09-osgeo-proj-release-notes)

The minimum CMake version rises from 3.16 to 3.22.1. PROJ declares its C and C++ standard requirements through CMake's `target_compile_features()`.

## Embedded resources

### Embedded resource configuration and compiler support

(9.6.0) `EMBED_RESOURCE_FILES` embeds `proj.db` and `proj.ini` in libproj, and `USE_ONLY_EMBEDDED_RESOURCE_FILES` restricts PROJ to embedded resources. Set `EMBED_RESOURCE_DIRECTORY` to a directory of additional `.tif` and `.json` files to embed them as well.

```sh
cmake -S . -B build -DEMBED_RESOURCE_FILES=ON -DUSE_ONLY_EMBEDDED_RESOURCE_FILES=ON
```

(9.6.1) Windows builds support enabling `EMBED_RESOURCE_FILES` and `USE_ONLY_EMBEDDED_RESOURCE_FILES` together.

(proj-9.6.1-tagged-news) CMake now avoids selecting C23 `#embed` for embedded-resource builds on compilers too old to support it.

## CMake installation and packaging

### CMake data installation path (2026-09-osgeo-proj-release-notes)

The data installation path is now `${CMAKE_INSTALL_DATADIR}/proj`. Use `CMAKE_INSTALL_DATADIR` in build scripts that previously set `PROJ_DATA_PATH`.

```sh
cmake -S . -B build -DCMAKE_INSTALL_DATADIR=share/custom
```

### CPack options in subprojects (2026-09-osgeo-proj-release-notes)

PROJ adds its CPack options only when built as the top-level CMake project.

### SQLite target in CMake 4.3 (9.8.1)

PROJ builds handle the deprecation of the `SQLite::SQLite3` target in CMake 4.3.

### SQLite3 version checks in CMake (2026-09-osgeo-proj-release-notes)

CMake checks the SQLite3 version through `find_package()`.

## Windows builds and library linking

### Windows library builds

On Windows, consumers of static PROJ builds that bypass the CMake package must define `PROJ_DLL=` starting in 8.2.0. The default DLL filename for PROJ 9.5.0 is `proj_${PROJ_MAJOR_VERSION}.dll`.

### PDB packaging (9.6.1)

Windows builds can optionally ship PDB debug symbol files.

### Library name in pkg-config (9.8.0)

The generated `proj.pc` reports the correct library name for linking through pkg-config.

## Network access and certificates

### Operating system CA store (9.6.0)

Use `native_ca` in `proj.ini` or the `PROJ_NATIVE_CA` environment variable to make curl use the operating system's certificate store for PROJ network requests.

### Network access in Emscripten builds (9.8.0)

PROJ uses Emscripten Fetch for network file access in Emscripten builds, including requests for remote grids.

## Grid availability, URLs, and downloads

### Checking known grid availability

In PROJ 9.4.1, `PROJ_GRID_AVAILABILITY_KNOWN_AVAILABLE` can resolve grid availability without a network request when all required grids are known. The corresponding `projinfo` option is `--grid-check known_available`.

### Grid URLs (9.6.1)

Grid lookup honors known URLs in `grid_alternatives`, including URLs hosted outside `cdn.proj.org`.

### Grid name resolution (9.8.1)

`pj_obj_create()` uses the database context for grid name resolution when the context is already open.

### Grid and resource downloads (9.6.0)

`proj_download_file()` invalidates in-memory caches for the downloaded file in the current context. Network requests are now retried on an SSL connection timeout.

## Resource archives and grid requirements

### Grid resource archives

Use `proj-data` with PROJ 7.0.0 and later and `proj-datumgrid` with PROJ 5.x and 6.x. The download index lists `proj-data` 1.24 as the current resource release. [Download `proj-data-1.24.tar.gz`](https://download.osgeo.org/proj/proj-data-1.24.tar.gz)

### Built-in null grid

PROJ 7.0.0 handles the `null` grid internally, so definitions such as `+nadgrids=@null` no longer need a bundled grid file.

### NTv2 shift units

Starting in PROJ 7.0.0, an NTv2 grid must declare `GS_TYPE=SECONDS`.
