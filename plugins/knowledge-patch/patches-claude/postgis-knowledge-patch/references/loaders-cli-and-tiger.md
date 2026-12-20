# Loaders, CLI, and Tiger Geocoder

## TIGER geocoder installation and upgrades

### Standalone TIGER geocoder
Version boundary: Added in 2025.1

`postgis_tiger_geocoder` is now released separately. PostGIS 3.6 is the last series to bundle it, and PostGIS 3.7 ships without it. The standalone release requires PostgreSQL 16 or later and should work with any supported PostGIS version.

Source: <https://postgis.net/2026/06/PostGIS-Tiger-Geocoder-2025.1/>

### TIGER geocoder schema qualification and geometry types
Version boundary: Changed in 3.6.0

On PostgreSQL 16 or later, the TIGER geocoder uses `@extschema:extension@` to schema-qualify dependent extensions. Geometry columns in TIGER tables switch to type modifiers.

Source: <https://postgis.net/2025/09/PostGIS-3.6.0/>

### Building without the TIGER geocoder
Version boundary: Added in 3.6.0

A source build can omit the TIGER geocoder with `./configure --without-tiger`.

Source: <https://postgis.net/2025/09/PostGIS-3.6.0/>

### Extension upgrade fallback
Version boundary: Changed in 2025.1

Run `ALTER EXTENSION postgis_tiger_geocoder UPDATE;` to upgrade an older release. If PostgreSQL reports no update path to 2025.1, or if you are upgrading from a development version, run both commands in order.

```sql
ALTER EXTENSION postgis_tiger_geocoder UPDATE TO "ANY";
ALTER EXTENSION postgis_tiger_geocoder UPDATE;
```

Source: <https://postgis.net/2026/06/PostGIS-Tiger-Geocoder-2025.1/>

### TIGER schema in the search path
Version boundary: Changed in 2025.1

The extension no longer adds `tiger` to the database's `search_path`. Users are expected to add it themselves.

Source: <https://postgis.net/2026/06/PostGIS-Tiger-Geocoder-2025.1/>

## TIGER loading and geocoding

### TIGER dataset and release numbering
Version boundary: Changed in 2025.1

The geocoder loads U.S. Census TIGER 2025 data. Standalone release numbers are based on the TIGER dataset year current at release time.

Source: <https://postgis.net/2026/06/PostGIS-Tiger-Geocoder-2025.1/>

### Loader identifier quoting
Version boundary: Changed in 2025.1

The TIGER loader uses `quote_ident` for schema and table names.

Source: <https://postgis.net/2026/06/PostGIS-Tiger-Geocoder-2025.1/>

### Loader data schema
Version boundary: Changed in 2025.1

The TIGER loader shell scripts create the `tiger_data` schema.

Source: <https://postgis.net/2026/06/PostGIS-Tiger-Geocoder-2025.1/>

### Index generation for LIKE searches
Version boundary: Changed in 2025.1

`missing_indexes_generate_script()` generates SP-GiST indexes for its `LIKE` search helpers.

Source: <https://postgis.net/2026/06/PostGIS-Tiger-Geocoder-2025.1/>

### Trailing country names in addresses
Version boundary: Changed in 2025.1

The built-in `normalize_address()` strips trailing country names before parsing an address.

Source: <https://postgis.net/2026/06/PostGIS-Tiger-Geocoder-2025.1/>

### Regular-expression characters in address fragments
Version boundary: Changed in 2025.1

`normalize_address()` escapes user-provided address fragments before inserting them into regular expressions, so regex metacharacters in those fragments are treated literally.

Source: <https://postgis.net/2026/06/PostGIS-Tiger-Geocoder-2025.1/>

### State highway addresses
Version boundary: Changed in 2025.1

State highway geocoding accepts the `SH` abbreviation and compact inputs such as `SH121`.

Source: <https://postgis.net/2026/06/PostGIS-Tiger-Geocoder-2025.1/>

### Highway names in intersections
Version boundary: Changed in 2025.1

`geocode_intersection()` tolerates irregular spacing in highway names, such as `I- 635` and `I-635`.

Source: <https://postgis.net/2026/06/PostGIS-Tiger-Geocoder-2025.1/>

## Shapefile export

### Shapefile export query keywords
Version boundary: Changed in 3.7.0

`pgsql2shp` recognizes query keywords regardless of letter case.

Source: <https://postgis.net/docs/release_notes.html#release_notes_3_7_0>

## PostGIS 3.7.0alpha1

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

### Standalone address standardizer
Version boundary: Removed in 3.7.0alpha1

The `address_standardizer` extension is no longer bundled with PostGIS. It moved to the standalone repository at <https://github.com/postgis/address_standardizer>.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

### Shapefile and raster loader options
Version boundary: Added in 3.7.0alpha1

Both `shp2pgsql` and `raster2pgsql` expose loader actions as long options, provide long aliases for existing options, and accept `-if-not-exists` to make creation actions idempotent. `shp2pgsql` can create `UNLOGGED` tables and choose the feature ID column name. Use `--drop-table` to emit a `DROP TABLE` before the prepare output.

```sh
shp2pgsql --drop-table -p parcels.shp public.parcels
```

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

### Reprojecting rasters during loading
Version boundary: unversioned, documented as of 2026-07-01

Use `raster2pgsql -s FROM_SRID:SRID` to reproject from the source SRID to the target SRID during loading.

```sh
raster2pgsql -s 4326:3857 input.tif public.rasters
```

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

### Raster loader overviews
Version boundary: Changed in 3.7.0alpha1

`raster2pgsql -l` reuses matching source raster overviews. The loader leaves single-tile overviews unpadded unless padding is requested.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

### Permissions for shapefile query exports
Version boundary: Changed in 3.7.0alpha1

`pgsql2shp` can export query results without temporary-table privileges.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

### IDs for geometry-only shapefile exports
Version boundary: Changed in 3.7.0alpha1

`pgsql2shp` generates a `GID` field for geometry-only shapefile exports.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

### Numeric metadata in shapefile exports
Version boundary: Changed in 3.7.0alpha1

`pgsql2shp` preserves numeric precision and scale in exported DBF metadata.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

### Utility installation directory
Version boundary: Changed in 3.7.0alpha1

PostGIS utilities install into the directory returned by `pg_config --bindir` by default.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>
