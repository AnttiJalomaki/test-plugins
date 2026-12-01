# PROJ Deployment and Compatibility

## Database and serialized-definition compatibility

### EPSG rollback in PROJ 9.8.1

PROJ 9.8.0 shipped EPSG 12.049, whose new national ETRS89 realizations disrupted some transformations between ETRS89 and national CRSs based on other datums, including in Austria, Belgium, Catalonia, the Netherlands, Romania, and Serbia. PROJ 9.8.1 restores EPSG 12.029, the snapshot in 9.7.1, so applications that use EPSG datum or CRS identifiers introduced in 9.8.0 need to check whether those identifiers resolve after the update. [9.8.1 release warning](https://proj.org/en/stable/news.html#warning)

### WKT2 defining transformations

The WKT2 parser in PROJ 9.7.0 recognizes and discards `DEFININGTRANSFORMATION`. If a workflow depends on that transform, supply an explicit coordinate operation. [9.7.0 release notes](https://proj.org/en/stable/news.html#id45)

## Cloning transformation objects

### Longitude wrapping after cloning

PROJ 9.0 added the option to force `+over` through `proj_create_crs_to_crs_from_pj()`. When relying on `FORCE_OVER=YES` after cloning the operation, use 9.7.1 or later for the fix that propagates the option through `proj_clone()`. [9.0.0](https://proj.org/en/stable/news.html#id436) · [9.7.1](https://proj.org/en/stable/news.html#id34)

## Embedding and building PROJ

### Calling projinfo from a library

PROJ 9.8.0 exposes the `projinfo` application as a library function and installs the declaration in `projapps_lib.h`. Applications embedding the command can use that header. [9.8.0 release notes](https://proj.org/en/stable/news.html#id9)

### Header and build requirements

In PROJ 9.4 include `proj.h` for the declarations formerly in `proj_experimental.h`, and use CMake 3.16 or later when building from source. PROJ 9.6 increases the C++ standard required to build the library to C++17. [9.4.0](https://proj.org/en/stable/news.html#id201) · [9.6.0](https://proj.org/en/stable/news.html#id96)

### Embedded resource builds

In PROJ 9.6, `EMBED_RESOURCE_FILES` bundles `proj.db` and `proj.ini` in libproj, and `EMBED_RESOURCE_DIRECTORY` adds TIFF grids and JSON resources. Enable `USE_ONLY_EMBEDDED_RESOURCE_FILES` to rely exclusively on embedded resources. [9.6.0 release notes](https://proj.org/en/stable/news.html#id96)

```sh
cmake -S . -B build -DEMBED_RESOURCE_FILES=ON   -DEMBED_RESOURCE_DIRECTORY="$PWD/grids" -DUSE_ONLY_EMBEDDED_RESOURCE_FILES=ON
```

### Native certificate stores

PROJ 9.6 lets curl use the operating system trust store through `native_ca` in `proj.ini` or the `PROJ_NATIVE_CA` environment variable. PROJ 9.0 added `ca_bundle_path` in `proj.ini` for installations that supply a CA bundle file. [9.6.0](https://proj.org/en/stable/news.html#id96) · [9.0.0](https://proj.org/en/stable/news.html#id436)
