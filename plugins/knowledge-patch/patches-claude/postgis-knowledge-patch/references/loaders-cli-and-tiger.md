# Loaders, CLI, and Tiger Geocoder

## Database-wide commands

### Database-wide postgis commands (3.5.0)

Use `postgis list-enabled` to list databases with PostGIS and `postgis list-all` to list all databases. `postgis status` now reports across all databases, and `postgis upgrade` upgrades every database that needs it.

## Shapefile and raster loading and export

### Loader command-line options (3.7.0alpha1)

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

`shp2pgsql` and `raster2pgsql` now expose load actions as long options, accept long aliases for existing flags, and support `-if-not-exists` for idempotent creation. `shp2pgsql` can create `UNLOGGED` tables, set the feature ID column name, and emit `DROP TABLE` before prepare output with `--drop-table`.

### Raster loader reprojection (3.7.0alpha1)

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

Use `raster2pgsql -s FROM_SRID:SRID` to reproject a raster from the source SRID to the target SRID.

```sh
raster2pgsql -s 3857:4326 input.tif public.imagery
```

### Raster loader overviews (3.7.0alpha1)

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

`raster2pgsql -l` reuses matching overviews from the source raster. It leaves single-tile overviews unpadded unless padding is requested.

### Shapefile exports (3.7.0alpha1)

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

Query exports with `pgsql2shp` no longer need temporary-table privileges, and the tool recognizes query keywords case-insensitively. Geometry-only exports get a generated `GID` field, and numeric precision and scale are preserved in DBF metadata.

## Installing the geocoder and address standardizer

### Standalone TIGER geocoder (2025.1)

`postgis_tiger_geocoder` 2025.1 is the first standalone release. It requires PostgreSQL 16 or later and is expected to work with any supported PostGIS version. PostGIS 3.6 is the last series to bundle it, so install the geocoder separately with PostGIS 3.7. [Installation instructions](https://gitea.osgeo.org/postgis/postgis_tiger_geocoder/src/tag/2025.1/README.md#installing-the-extension)

### TIGER dataset and release numbering (2025.1)

The loader uses the US Census TIGER 2025 dataset. Standalone geocoder versions now track the Census TIGER dataset year.

### Standalone TIGER geocoder 2025.2 (news)

The PostGIS `3.7.0rc1` announcement recommends standalone `postgis_tiger_geocoder` 2025.2 for TIGER geocoding. [Geocoder release](https://postgis.net/2026/08/PostGIS-Tiger-Geocoder-2025.2/)

### Building without the TIGER geocoder (3.6.0)

Pass `--without-tiger` to `configure` to omit the TIGER geocoder from a source build.

### Standalone address standardizer (3.7.0alpha1)

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

Install `address_standardizer` separately when moving to PostGIS 3.7. [Standalone extension source](https://github.com/postgis/address_standardizer)

## Geocoder extension upgrades and schemas

### Extension upgrade fallback (2025.1)

Start with `ALTER EXTENSION postgis_tiger_geocoder UPDATE`. If PostgreSQL reports no update path to 2025.1, or if upgrading from a development version, update through `"ANY"`.

```sql
ALTER EXTENSION postgis_tiger_geocoder UPDATE TO "ANY";
ALTER EXTENSION postgis_tiger_geocoder UPDATE;
```

### TIGER search path (2025.1)

The extension no longer adds `tiger` to the database search path. Add `tiger` to the applicable `search_path` for unqualified calls, or call functions by their qualified names, such as `tiger.normalize_address(...)`.

### TIGER geocoder schema changes (3.6.0)

TIGER table geometry columns now use typmods. On PostgreSQL 16 or later, the extension scripts qualify dependency schemas using `@extschema:extension@`.

## Loader SQL and search indexes

### Loader identifier quoting (2025.1)

The TIGER loader now quotes schema and table names as SQL identifiers. Mixed-case names therefore retain their case in the generated SQL.

### Loader data schema (2025.1)

TIGER shell loader scripts now create the `tiger_data` schema.

### Index generation for LIKE searches (2025.1)

`missing_indexes_generate_script()` now emits SP-GiST index definitions for the geocoder's `LIKE` search helpers.

## Address normalization and highway geocoding

### Country names in addresses (2025.1)

The built-in `normalize_address()` strips trailing country names before parsing. Related normalization wrappers also handle country information.

### Address fragments containing regex metacharacters (2025.1)

`normalize_address()` escapes user-supplied address fragments before inserting them into regular expressions, so regex metacharacters in those fragments are treated literally.

### State highway addresses (2025.1)

State-highway geocoding accepts the `SH` abbreviation and compact forms such as `SH121`.

### Highway names in intersections (2025.1)

`geocode_intersection()` accepts irregular spacing in highway names, including both `I- 635` and `I-635`.
