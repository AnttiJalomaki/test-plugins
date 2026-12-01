# PROJ Deployment and Compatibility

## Database and definition compatibility

### EPSG rollback in PROJ 9.8.1

PROJ 9.8.0 shipped EPSG 12.049, whose new national ETRS89 realizations disrupted some transformations between ETRS89 and national CRSs based on other datums, including in Austria, Belgium, Catalonia, the Netherlands, Romania, and Serbia. PROJ 9.8.1 restores EPSG 12.029, the snapshot in 9.7.1, so applications that use EPSG datum or CRS identifiers introduced in 9.8.0 need to check whether those identifiers resolve after the update. [9.8.1 release warning](https://proj.org/en/stable/news.html#warning)

### WKT2 defining transformations

The WKT2 parser in PROJ 9.7.0 recognizes and discards `DEFININGTRANSFORMATION`. If a workflow depends on that transform, supply an explicit coordinate operation. [9.7.0 release notes](https://proj.org/en/stable/news.html#id45)

### NTv2 grid units

PROJ 7.0 rejects NTv2 files whose header `GS_TYPE` differs from `SECONDS`. Check the grid units before migrating older NTv2 files. [7.0.0 release notes](https://proj.org/en/stable/news.html#id804)

## Embedding, resources, certificates, and build requirements

### Calling projinfo from a library

PROJ 9.8.0 exposes the `projinfo` application as a library function and installs the declaration in `projapps_lib.h`. Applications embedding the command can use that header. [9.8.0 release notes](https://proj.org/en/stable/news.html#id9)

### Embedded resource builds

In PROJ 9.6, `EMBED_RESOURCE_FILES` bundles `proj.db` and `proj.ini` in libproj, and `EMBED_RESOURCE_DIRECTORY` adds TIFF grids and JSON resources. Enable `USE_ONLY_EMBEDDED_RESOURCE_FILES` to rely exclusively on embedded resources. [9.6.0 release notes](https://proj.org/en/stable/news.html#id96)

```sh
cmake -S . -B build -DEMBED_RESOURCE_FILES=ON   -DEMBED_RESOURCE_DIRECTORY="$PWD/grids" -DUSE_ONLY_EMBEDDED_RESOURCE_FILES=ON
```

### Native certificate stores

PROJ 9.6 lets curl use the operating system trust store through `native_ca` in `proj.ini` or the `PROJ_NATIVE_CA` environment variable. PROJ 9.0 added `ca_bundle_path` in `proj.ini` for installations that supply a CA bundle file. [9.6.0](https://proj.org/en/stable/news.html#id96) · [9.0.0](https://proj.org/en/stable/news.html#id436)

### Header and build requirements

In PROJ 9.4 include `proj.h` for the declarations formerly in `proj_experimental.h`, and use CMake 3.16 or later when building from source. PROJ 9.6 increases the C++ standard required to build the library to C++17. [9.4.0](https://proj.org/en/stable/news.html#id201) · [9.6.0](https://proj.org/en/stable/news.html#id96)

## C API behavior and compatibility

### Direct geodesic C API

PROJ 9.7.0 adds `proj_geod_direct()` for a `PJ` transformation object. Use it for the direct geodesic problem when starting from a point with an azimuth and distance. [C API reference](https://proj.org/en/stable/development/reference/functions.html#c.proj_geod_direct)

### Bounds transformation compatibility

`proj_trans_bounds()` arrived in 8.2, and 9.6 added compound targets plus `proj_trans_bounds_3D()` for bounds with a third ordinate. In 9.6.2 the 2D function gained interior sampling for cases such as world bounds into the Spilhaus projection and improved support for pipeline-created objects, while 9.7.0 fixed a regression projecting geographic bounds that cross the antimeridian. [8.2.0](https://proj.org/en/stable/news.html#id474) · [9.6.0](https://proj.org/en/stable/news.html#id96) · [9.6.2](https://proj.org/en/stable/news.html#id69) · [9.7.0](https://proj.org/en/stable/news.html#id45)

### Longitude wrapping after cloning

PROJ 9.0 added the option to force `+over` through `proj_create_crs_to_crs_from_pj()`. When relying on `FORCE_OVER=YES` after cloning the operation, use 9.7.1 or later for the fix that propagates the option through `proj_clone()`. [9.0.0](https://proj.org/en/stable/news.html#id436) · [9.7.1](https://proj.org/en/stable/news.html#id34)
