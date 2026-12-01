# Command-Line and Library Interfaces

## CRS inspection with projinfo

### CRS-only lookup in `projinfo` (9.7.1)

`projinfo -k crs` restricts object lookup to coordinate reference systems.

```sh
projinfo -k crs EPSG:4326
```

### Time-dependent operations in `projinfo` (9.6.0)

`projinfo` reports whether a coordinate operation is time-dependent.

### Bash completion for `projinfo` (9.6.0)

PROJ provides a Bash completion script for `projinfo`.

### Calling `projinfo` from a library client (9.8.0)

Applications can call `projinfo` as a library function. The installed declaration is in `projapps_lib.h`.

### CRS extent option in projinfo (2026-09-osgeo-proj-release-notes)

`projinfo --crs-extent-use none` now honors the command-line setting during coordinate operation lookup.

## Coordinate operation input and transformation tests

### Coordinate operation input to cct

Starting in PROJ 8.0.0, `cct` accepts an operation's database code or name. Use `cct @operation.proj` to read an operation definition from a file.

### CRS directives in `gie` (proj-9.8.1-tagged-news)

PROJ 9.8.1 fixes how `gie` handles `crs_src` and `crs_dst`, which specify the source and destination CRS in transformation tests. The release adds EPSG transformation test cases with and without grids in `test/gie/epsg_grid.gie` and `test/gie/epsg_no_grid.gie`.

### Whitespace in operation definitions

PROJ 5.0.0 accepts whitespace around the equals sign in operation definitions, as in `proj = merc lat_0 = 45`.

## C API compatibility and object state

### C API header for formerly experimental declarations

Starting in PROJ 9.4.0, include `proj.h` for declarations previously found in `proj_experimental.h`.

### Formatting angles as degrees, minutes, and seconds

PROJ 9.2.0 deprecates `proj_rtodms()` in favor of `proj_rtodms2()`. [C API reference](https://proj.org/en/stable/development/reference/functions.html#c.proj_rtodms2)

### Cloned transformation settings

(9.6.0) `proj_clone()` now preserves the source object's `errorIfBestTransformationNotAvailable` setting along with other flags.

(9.7.1) `proj_clone()` preserves `FORCE_OVER=YES` from the original object.

### Error reporting with the best transformation required

In PROJ 9.2.1, `proj_trans()` sets `PROJ_ERR_COORD_TRANSFM_NO_OPERATION` when `ONLY_BEST=YES` prevents it from falling back after a required grid is unavailable.

### Multiple domains of use

Starting in PROJ 9.2.0, call `proj_get_domain_count()` to count an object's domains of use. Use `proj_get_area_of_use_ex()` and `proj_get_scope_ex()` to retrieve the area and scope for a particular domain.

## Logging and date parsing

### Debug log level aliases

PROJ 9.3.0 interprets `PROJ_DEBUG=ON` as level 2 and `PROJ_DEBUG=OFF` as level 1. The default log level since PROJ 8.0.0 is `PJ_LOG_ERROR`.

### Leap years in date parsing (2026-09-osgeo-proj-release-notes)

Date parsing now handles leap years correctly.
