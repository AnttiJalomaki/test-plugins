# Bounds, Command-Line Tools, Contexts, and Library APIs

## C API declarations and object settings

### Header migration

Starting in PROJ 9.4.0, include `proj.h` for declarations previously found in `proj_experimental.h`.

### Angle-formatting deprecation

PROJ 9.2.0 deprecates `proj_rtodms()` in favor of `proj_rtodms2()`. [C API reference](https://proj.org/en/stable/development/reference/functions.html#c.proj_rtodms2)

### Cloning transformation flags

(9.6.0) `proj_clone()` now preserves the source object's `errorIfBestTransformationNotAvailable` setting along with other flags.

(9.7.1) `proj_clone()` preserves `FORCE_OVER=YES` from the original object.

### Multiple domains of use

Starting in PROJ 9.2.0, call `proj_get_domain_count()` to count an object's domains of use. Use `proj_get_area_of_use_ex()` and `proj_get_scope_ex()` to retrieve the area and scope for a particular domain.

### Vertical CRS accuracy

PROJ 7.2.0 adds an `ACCURACY` option to `proj_create_vertical_crs_ex()`. You can supply an explicit accuracy or let PROJ derive it from a recognized grid name. [C API reference](https://proj.org/en/stable/development/reference/functions.html#c.proj_create_vertical_crs_ex)

## Transforming bounds

### Compound targets and three-dimensional bounds

(9.6.0) `proj_trans_bounds()` now accepts a compound target CRS. Use `proj_trans_bounds_3D()` to transform bounds that include a third coordinate dimension.

### Interior sampling for worldwide Spilhaus bounds

(9.6.2) `proj_trans_bounds()` samples points inside the source bounds to capture extent that boundary sampling can miss. This matters for worldwide bounds transformed from `EPSG:4326` to `ESRI:54099` (Spilhaus).

### Objects constructed directly from pipelines

(9.6.2) `proj_trans_bounds()` can succeed in cases that previously returned an error when given a `PJ*` constructed directly from a PROJ pipeline.

### Antimeridian-crossing bounds

(9.7.0) `proj_trans_bounds()` again handles longitude and latitude bounds that cross the antimeridian when the target CRS is projected. This corrects a regression in 9.6.2.

## Coordinate time and dynamic CRSs

### Required per-coordinate input time

PROJ 9.5.0 adds `proj_coordoperation_requires_per_coordinate_input_time()` to check whether a coordinate operation needs a time value on each input coordinate. The release also adds `PROJ_ERR_COORD_TRANSFM_MISSING_TIME` for missing coordinate time.

### Missing time in arrays

Starting in PROJ 6.2.1, `proj_trans_generic()` sets the coordinate time to `HUGE_VAL` when the caller supplies no time values.

### Dynamic CRS detection and epoch warnings

(2026-09-osgeo-proj-release-notes) Use `proj_crs_is_dynamic()` to test whether a CRS is dynamic. `cs2cs` now warns when a dynamic source or target CRS is used without its coordinate epoch.

### Leap years in date parsing

(2026-09-osgeo-proj-release-notes) Date parsing now handles leap years correctly.

## Command-line tools and library entry points

### CRS-only object lookup

(9.7.1) `projinfo -k crs` restricts object lookup to coordinate reference systems.

```sh
projinfo -k crs EPSG:4326
```

### Time-dependence reporting and Bash completion

(9.6.0) `projinfo` reports whether a coordinate operation is time-dependent.

(9.6.0) PROJ provides a Bash completion script for `projinfo`.

### Calling projinfo from a library

(9.8.0) Applications can call `projinfo` as a library function. The installed declaration is in `projapps_lib.h`.

### CRS extent option

(2026-09-osgeo-proj-release-notes) `projinfo --crs-extent-use none` now honors the command-line setting during coordinate operation lookup.

### Known grid availability

In PROJ 9.4.1, `PROJ_GRID_AVAILABILITY_KNOWN_AVAILABLE` can resolve grid availability without a network request when all required grids are known. The corresponding `projinfo` option is `--grid-check known_available`.

### Operation input to cct

Starting in PROJ 8.0.0, `cct` accepts an operation's database code or name. Use `cct @operation.proj` to read an operation definition from a file.

### CRS directives in gie tests

(proj-9.8.1-tagged-news) PROJ 9.8.1 fixes how `gie` handles `crs_src` and `crs_dst`, which specify the source and destination CRS in transformation tests. The release adds EPSG transformation test cases with and without grids in `test/gie/epsg_grid.gie` and `test/gie/epsg_no_grid.gie`.

### Whitespace in operation definitions

PROJ 5.0.0 accepts whitespace around the equals sign in operation definitions, as in `proj = merc lat_0 = 45`.
