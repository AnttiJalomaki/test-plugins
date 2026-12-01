# Vector Formats and Databases

Source annotations identify the supplied guidance; product versions stated in the text retain their original scope.

- [Arrow, Parquet and ADBC](#arrow-parquet-and-adbc)
- [GeoPackage and SQLite](#geopackage-and-sqlite)
- [PostgreSQL and enterprise databases](#postgresql-and-enterprise-databases)
- [File geodatabases and Shapefiles](#file-geodatabases-and-shapefiles)
- [GML, KML and XML schemas](#gml-kml-and-xml-schemas)
- [JSON formats and OGC API Features](#json-formats-and-ogc-api-features)
- [CAD, MapInfo and tabular data](#cad-mapinfo-and-tabular-data)
- [Vector tiles and other formats](#vector-tiles-and-other-formats)
- [Vector SQL, geometry and feature operations](#vector-sql-geometry-and-feature-operations)

## Arrow, Parquet and ADBC

### ADBC vector sources

*Source: `3.11.0`.*

The read-only Arrow Database Connectivity driver can open DuckDB and Parquet datasets when `libduckdb` is installed.

### Arrow and Parquet lists as JSON strings

*Source: `3.12.1`.*

Pass the `LISTS_AS_STRING_JSON=YES` open option to expose list columns as JSON strings in the Arrow and Parquet drivers.

```sh
ogrinfo -al -so -oo LISTS_AS_STRING_JSON=YES data.parquet
```

### Arrow cursor position

*Source: `gdal-3.10.2-past-releases-part-001`.*

`GetArrowStream()` starts at the layer's current read position and resets reading at the end. Call `SetNextByIndex()` before getting the stream to start at a chosen feature.

### Arrow field types and GeoParquet output

*Source: `3.13.0`.*

OGR accepts Arrow string-view fields in `CreateFieldFromArrow()` and `WriteArrowBatch()`. The Arrow and Parquet drivers support the Timestamp With Offset extension and the layer creation option `TIMESTAMP_WITH_OFFSET`. GeoParquet uses the layer creation option `COVERING_BBOX_NAME` to name its covering bounding box column.

### Arrow validity buffers for arrays with no nulls

*Source: `3.12.4`.*

OGR Arrow arrays with `null_count == 0` now have validity buffers that conform to the Arrow C Data Interface specification.

### Attribute projection and filtering in Parquet Dataset mode

*Source: `gdal-3.13.2-past-releases-part-001`.*

GDAL 3.10 implements `SetIgnoredFields()` and `SetAttributeFilter()` for Parquet layers opened in Dataset mode, including multifile datasets. Apply the projection and filter on the layer before iterating its features.

### BigQuery through ADBC

*Source: `3.12.0`.*

GDAL's ADBC vector driver can open BigQuery data when the BigQuery ADBC driver is installed.

### Date-time strings in Arrow streams

*Source: `3.11.0`.*

Pass `DATETIME_AS_STRING=YES` to `OGRLayer::GetArrowStream()` to request date-time strings. `ogr2ogr` uses this option on the Arrow path from GeoPackage and FlatGeobuf to preserve the source time zone.

### DuckDB 1.5 through ADBC

*Source: `3.12.3`.*

The ADBC vector driver supports DuckDB 1.5.

### DuckDB without an ADBC driver manager

*Source: `gdal-3.12.1-past-releases-part-001`.*

In GDAL 3.12.0 the ADBC driver can load DuckDB directly in builds where `OGR_ADBC_HAS_DRIVER_MANAGER` is disabled.

### Feather CRS without dataset-level geo metadata

*Source: `gdal-3.12.0-past-releases-part-001`.*

The GDAL 3.12.0 Arrow/Feather driver can recover a geometry column's CRS from the `geoarrow.wkb` extension even when the file has no `geo` metadata.

### Field selection on the Arrow translation path

*Source: `3.12.1`.*

`ogr2ogr -select` and Python's `VectorTranslate` with `selectFields` apply the field selection when translation uses the Arrow path.

### Filters on Hive-partitioned Parquet

*Source: `3.12.2`.*

The Parquet driver applies filters correctly to Hive-partitioned datasets.

### Flushing Arrow and Parquet output

*Source: `3.11.4`.*

Arrow and Parquet output datasets flush on `Close()`. Deleting the dataset also flushes the output because its destructor calls `Close()`.

### GeoArrow geometry metadata

*Source: `gdal-3.11.2-past-releases-part-001`.*

GDAL 3.8 lets callers request GeoArrow geometry metadata on a layer's Arrow stream. In Python, use `layer.GetArrowStream(options=["GEOMETRY_METADATA_ENCODING=GEOARROW"])`.

### GeoArrow Parquet without GeoParquet metadata

*Source: `3.12.2`.*

The Parquet driver can open GeoArrow-encoded files without GeoParquet metadata without conflicting with the `geoarrow.pyarrow` module.

### GeoParquet 1.1 spatial filtering

*Source: `gdal-3.10.2-past-releases-part-001`.*

The Parquet driver reads and writes GeoParquet 1.1 `covering.bbox` struct columns for spatial filtering. Use `ogr2ogr -f Parquet -lco SORT_BY_BBOX=YES output.parquet input.gpkg` to spatially sort features at creation.

### GeoParquet version on output

*Source: `gdal-3.11.5-past-releases-part-001`.*

From GDAL 3.9.1, the Parquet driver writes `1.1.0` in the GeoParquet version metadata.

### Ignoring Parquet fields with nested lists

*Source: `3.12.1`.*

`SetIgnoredFields()` works on Parquet files with fields containing lists of structures.

### Implicit CRS in GeoParquet 1.1

*Source: `gdal-3.13.0-past-releases-part-001`.*

With libarrow 21 or newer, the GDAL 3.13.0 Parquet driver recognizes the implicit CRS of GeoParquet 1.1 files that declare the `geoarrow.wkb` extension.

### Missing DuckDB databases through ADBC

*Source: `3.11.5`.*

The ADBC driver reports an error when asked to open a nonexistent DuckDB database.

### Parquet `LargeList` fields

*Source: `3.12.4`.*

The Parquet driver can read columns represented as Arrow `LargeList` values.

### Parquet column names at different nesting levels

*Source: `3.13.1`.*

Parquet's `SetIgnoredFields()` works when a top-level column and a nested column share a name.

### Parquet dataset creation option metadata

*Source: `3.13.1`.*

The Parquet driver exposes an explicit empty dataset creation option list in `GDAL_DMD_CREATIONOPTIONLIST`.

### Parquet Dataset mode for one file

*Source: `gdal-3.12.2-past-releases-part-001`.*

In GDAL 3.9.0, use `ogrinfo -al -so 'PARQUET:tiles.parquet'` to open a single file through the Parquet Dataset API.

### Parquet updates and native geometry

*Source: `3.12.0`.*

The Parquet driver supports opening datasets for update and adds the `COMPRESSION_LEVEL` layer creation option. With libarrow 21 or later it can read and write the Parquet `GEOMETRY` type.

### Partitioned Parquet in public blob containers

*Source: `3.10.1`.*

The Parquet driver can read partitioned datasets in public Azure Blob Storage containers through the `/vsicurl/` filesystem.

### Plain Parquet with a geometry column

*Source: `gdal-3.10.3-past-releases-part-001`.*

Use `GEOM_POSSIBLE_NAMES` and `CRS` to open a Parquet file whose geometry column and CRS are missing from GeoParquet dataset metadata. For example, use `ogrinfo -al -so -oo GEOM_POSSIBLE_NAMES=geom -oo CRS=EPSG:4326 data.parquet` for a file with WKB in the `geom` column.

### Rejecting lossy Arrow field conversions

*Source: `gdal-3.10.2-past-releases-part-001`.*

`WriteArrowBatch()` accepts conversions among 32-bit integer, 64-bit integer, and real fields. Pass `IF_FIELD_NOT_PRESERVED=ERROR` to report lossy conversions as errors.

### Reprojection on the Arrow path

*Source: `3.10.1`.*

`GetArrowStream()` on a warped layer returns reprojected geometry. The optimized `ogr2ogr -t_srs` path to Parquet works with GeoPackage, FlatGeobuf, and Parquet sources, and the Arrow path supports explicit `-ct` transformations.

### Spatial filters on Arrow streams

*Source: `gdal-3.11.5-past-releases-part-001`.*

From GDAL 3.8, the FlatGeobuf, GeoPackage, and TileDB drivers apply the full geometry intersection when reading Arrow batches with a spatial filter. Set the filter on the layer before requesting its Arrow stream.

### StringView and BinaryView columns in Arrow

*Source: `gdal-3.11.3-past-releases-part-001`.*

In GDAL 3.10, support for reading `StringView` and `BinaryView` columns is specific to the Arrow driver.

### Timezone metadata in Arrow streams

*Source: `gdal-3.11.2-past-releases-part-001`.*

The generic OGR Arrow stream in GDAL 3.8 accepts the `TIMEZONE` option. For example, use `layer.GetArrowStream(options=["TIMEZONE=UTC"])` to request UTC timestamp metadata.

### Vector partitioning and Parquet indexes

*Source: `3.13.0`.*

`gdal vector partition` can partition by geometry type using a geometry field, and `--field` is optional. Parquet partitioning writes the `_metadata` index automatically. Use `gdal driver parquet create-metadata-file` to generate that index for an existing partitioned dataset.

### Writing Arrow JSON extension fields

*Source: `gdal-3.11.3-past-releases-part-001`.*

GDAL 3.10 adds write support for the `arrow.json` extension type in the Arrow and Parquet drivers and in generic Arrow writes.

## GeoPackage and SQLite

### Assigning an SRID in GeoPackage SQL

*Source: `gdal-3.11.2-past-releases-part-002`.*

GDAL 3.7 exposes `SetSRID()` in the GeoPackage SQL dialect. Use `SELECT SetSRID(geom, 4326) FROM parcels` to label geometries whose coordinates are already in EPSG:4326.

### Choosing a GeoPackage raster zoom level

*Source: `gdal-3.11.1-past-releases-part-001`.*

GDAL 3.9 accepts `ZOOM_LEVEL` as a GeoPackage raster creation option. Set the output level explicitly with `gdal_translate -of GPKG -co TILING_SCHEME=GoogleMapsCompatible -co ZOOM_LEVEL=12 input.tif tiles.gpkg`.

### Column changes through GeoPackage SQL

*Source: `gdal-3.13.0-past-releases-part-003`.*

In GDAL 3.5, the GeoPackage driver handles `ALTER TABLE ... RENAME COLUMN` and `ALTER TABLE ... DROP COLUMN` through its layer schema operations. For example, on an update-open GeoPackage, call `ds.ExecuteSQL("ALTER TABLE roads RENAME COLUMN old_name TO road_name")`.

### Computed geometry columns in GeoPackage views

*Source: `gdal-3.12.0-past-releases-part-002`.*

GDAL 3.7.1 recognizes view geometries computed with SpatiaLite SQL functions and defines the `gdal_spatialite_computed_geom_column` extension for those columns.

### Copying vector datasets to GeoPackage

*Source: `3.10.1`.*

The GeoPackage driver's `CreateCopy()` accepts vector datasets, such as a source opened with `gdal.OpenEx("roads.fgb", gdal.OF_VECTOR)`.

### Creating GeoPackage 1.4 spatial indexes

*Source: `gdal-3.12.0-past-releases-part-002`.*

GDAL 3.7.1 introduces the GeoPackage 1.4 RTree triggers. Select that version explicitly with `ogr2ogr -f GPKG -dsco VERSION=1.4 output.gpkg input.geojson`.

### Custom raster tiling schemes in GeoPackage

*Source: `gdal-3.11.0-past-releases-part-002`.*

GDAL 3.2 accepts an OGC Tile Matrix Set JSON file as a GeoPackage raster tiling scheme. Use `gdal_translate -of GPKG -co TILING_SCHEME=grid.json input.tif output.gpkg`.

### Discarding excess GeoPackage coordinate bits

*Source: `gdal-3.11.0-past-releases-part-001`.*

GDAL 3.9 can zero least-significant coordinate bits when a geometry field has declared precision. For example, run `ogr2ogr -f GPKG -xyRes 0.01 -lco DISCARD_COORD_LSB=YES parcels.gpkg source.gpkg` to store coordinates at the requested precision and improve compressibility.

### Editing GeoPackage views through triggers

*Source: `gdal-3.12.1-past-releases-part-002`.*

GDAL 3.8.1 fixes `SetFeature()`, `UpdateFeature()`, and `DeleteFeature()` on GeoPackage views with `INSTEAD OF` triggers. The triggers can apply edits made through the view layer to the underlying tables.

### Generated columns in GeoPackage

*Source: `gdal-3.13.0-past-releases-part-002`.*

The GDAL 3.6.1 GeoPackage driver supports reading tables with SQLite generated columns.

### Geometry repair in the SQLite dialect

*Source: `gdal-3.10.2-past-releases-part-003`.*

GDAL 3.1 supplies `ST_MakeValid()` through OGR when SpatiaLite does not expose it, with GEOS 3.8 or later required for the OGR repair. For example, run `ogrinfo roads.gpkg -dialect SQLite -sql 'SELECT ST_MakeValid(geom) FROM roads'`.

### GeoPackage coordinate epoch extension

*Source: `gdal-3.10.2-past-releases-part-002`.*

A GeoPackage that adds `epoch` to `gpkg_spatial_ref_sys` must declare the `gpkg_crs_wkt_1_1` extension. GDAL 3.4.2 updates its writer to use that extension.

### GeoPackage creation version

*Source: `3.11.0`.*

New GeoPackages default to version 1.4. Set an explicit creation version when the output needs to work with software that requires an older GeoPackage version.

### GeoPackage date-time offsets

*Source: `gdal-3.10.2-past-releases-part-002`.*

The GDAL 3.2 GeoPackage creation option `DATETIME_FORMAT` defaults to `WITH_TZ`, which preserves time-zone offsets. Use `ogr2ogr -dsco DATETIME_FORMAT=UTC output.gpkg input.gpkg` to normalize date-times to UTC.

### GeoPackage field domain changes

*Source: `3.12.0`.*

Use `UpdateFieldDomain()` and `DeleteFieldDomain()` to modify or remove a field domain in an existing GeoPackage.

### GeoPackage foreign-key checks

*Source: `gdal-3.10.2-past-releases-part-003`.*

The default for `OGR_GPKG_FOREIGN_KEY_CHECK` changes to `NO` in GDAL 3.1. Set `OGR_GPKG_FOREIGN_KEY_CHECK=YES` when a workflow requires the driver to check foreign keys.

### GeoPackage raster table discovery limit

*Source: `gdal-3.11.2-past-releases-part-003`.*

GDAL 3.2 raises the GeoPackage raster table limit to 10,000 and makes it configurable. Set `OGR_TABLE_LIMIT` higher when opening a GeoPackage with more tables.

### GeoPackage relationship mapping tables

*Source: `gdal-3.13.0-past-releases-part-001`.*

When `AddRelationship()` creates a GeoPackage mapping table in GDAL 3.13.0, the table is immediately available as an OGR layer on the open dataset.

### GeoPackage single-band raster storage

*Source: `gdal-3.10.2-past-releases-part-002`.*

In GDAL 3.6, the GeoPackage raster driver defaults to PNG tiles for single-band datasets. Its `CreateCopy()` path for Byte data records the original band count so reopening can expose that count.

### GeoPackage spatial reference IDs

*Source: `gdal-3.10.2-past-releases-part-001`.*

GDAL 3.9 maps a null CRS to GeoPackage `srs_id=99999`. Use the `SRID` layer creation option to request a specific spatial reference ID.

### GeoPackage SQL fallback for CRS lookup

*Source: `gdal-3.11.2-past-releases-part-003`.*

In GDAL 3.2, GeoPackage `ST_Transform()` tries an SRID as an EPSG code when it has no matching row in `gpkg_spatial_ref_sys`. For example, `SELECT ST_Transform(geom, 3857) FROM parcels` can target EPSG:3857 even if that SRID is absent from the table.

### GeoPackage system metadata tables at creation

*Source: `gdal-3.11.2-past-releases-part-001`.*

GDAL 3.8 lets a writer request the GeoPackage system metadata tables at dataset creation. Use `ogr2ogr -f GPKG -dsco METADATA_TABLES=YES output.gpkg input.shp` when a downstream consumer expects those tables to exist.

### GeoPackage timestamp precision

*Source: `gdal-3.10.3-past-releases-part-001`.*

Control the precision of date-time strings written to GeoPackage with the `DATETIME_PRECISION` layer creation option. For example, `ogr2ogr -lco DATETIME_PRECISION=SECOND output.gpkg input.gpkg` writes timestamps at second precision.

### GeoPackage version and nonspatial tables

*Source: `gdal-3.12.0-past-releases-part-003`.*

GDAL 3.3 adds support for GeoPackage 1.3 while retaining 1.2 as the creation default. Use `ogr2ogr -dsco VERSION=1.3 output.gpkg input.gpkg` to select 1.3. The driver also drops creation support for legacy `data_type='aspatial'` tables.

### GeoPackage WKT extension on creation

*Source: `gdal-3.11.0-past-releases-part-001`.*

GDAL 3.8 adds the `CRS_WKT_EXTENSION` dataset creation option. Run `ogr2ogr -f GPKG -dsco CRS_WKT_EXTENSION=YES parcels.gpkg source.shp` to force creation of the `definition_12_063` column.

### GeoPackage Z and M flags

*Source: `gdal-3.13.0-past-releases-part-002`.*

The GDAL 3.9 GeoPackage writer updates the `z` and `m` flags in `gpkg_geometry_columns` when features with Z or M coordinates occur in a layer declared as 2D.

### Indexed feature reads in GeoPackage

*Source: `3.10.3`.*

On a GeoPackage layer, call `GetNextFeature()` directly after `SetNextByIndex()`. The sequence works without calling `GetLayerDefn()` first.

### Loading SQLite extensions

*Source: `gdal-3.11.0-past-releases-part-002`.*

The SQLite driver in GDAL 3.5 can load an extension specified by `OGR_SQLITE_LOAD_EXTENSIONS`. For example, run `ogrinfo --config OGR_SQLITE_LOAD_EXTENSIONS /path/to/extension.so input.sqlite`.

### Milliseconds in GeoPackage date-times

*Source: `gdal-3.12.1-past-releases-part-003`.*

GDAL 3.3 always writes a milliseconds component in GeoPackage `DATETIME` fields, including when it is zero. Code that compares the stored text needs to account for the fractional seconds.

### Named feature IDs in the SQLite dialect

*Source: `gdal-3.11.2-past-releases-part-001`.*

From GDAL 3.8, the SQLite dialect accepts a layer's declared FID column name as an alias for `ROWID`. For example, use `WHERE OBJECTID = 42` when the layer's FID column is named `OBJECTID`.

### NULL operands in SQLite REGEXP

*Source: `3.11.4`.*

The SQLite driver's `REGEXP` returns `NULL` when either operand is `NULL`, matching SQLite's regular-expression extension.

### Read-only GeoPackage without locking

*Source: `gdal-3.10.2-past-releases-part-002`.*

For a read-only GeoPackage open that must avoid SQLite file locks, use `ogrinfo -oo NOLOCK=YES input.gpkg`. GDAL 3.6.1 fixes that option for GeoPackages inside ZIP archives.

### Rebuilding affected GeoPackage spatial indexes

*Source: `gdal-3.10.2-past-releases-part-001`.*

GDAL 3.6.0 can corrupt the spatial index when creating a GeoPackage layer with at least 100,000 features. Upgrade to 3.6.1 or later and regenerate an affected vector-only file with `ogr2ogr repaired.gpkg affected.gpkg`. If still generating files with 3.6.0, set `OGR_GPKG_ALLOW_THREADED_RTREE=NO` before creation.

### Remote GeoPackage raster subdatasets

*Source: `gdal-3.12.1-past-releases-part-003`.*

GDAL 3.1 can open a raster subdataset in a GeoPackage accessed through `/vsicurl/`. Use the subdataset name reported by `gdalinfo` on the remote package to open a particular raster table.

### Renaming GeoPackage raster tables

*Source: `gdal-3.11.5-past-releases-part-001`.*

Starting in GDAL 3.10, raster tables can be renamed in place. On an update-open GeoPackage dataset, call `ds.ExecuteSQL("ALTER TABLE old_tiles RENAME TO new_tiles")`.

### Repeated names in GeoPackage column metadata

*Source: `gdal-3.13.0-past-releases-part-002`.*

GeoPackages created with GDAL 3.6.4 can have multiple rows with the same `name` in `gpkg_data_columns`. Use `table_name` and `column_name` together to identify a row.

### Sampling raster values from SQLite SQL

*Source: `gdal-3.11.1-past-releases-part-001`.*

GDAL 3.7 exposes `gdal_get_pixel_value()` in the SQLite and GeoPackage drivers for querying raster samples from SQL. In 3.10, `gdal_get_pixel_value()` and `gdal_get_layer_pixel_value()` also accept an interpolation method.

### Secure deletion in GeoPackage and SQLite

*Source: `gdal-3.10.3-past-releases-part-001`.*

In GDAL 3.10, the GeoPackage and SQLite drivers enable SQLite's `PRAGMA secure_delete=1` by default, so SQLite overwrites deleted row content in database pages.

### Spatial feature counts in GeoPackage

*Source: `gdal-3.11.2-past-releases-part-001`.*

GDAL 3.8 makes GeoPackage `GetFeatureCount()` apply the full geometry intersection when a spatial filter is active. Features whose envelopes intersect the filter but whose geometries miss it are excluded from the count.

### Spatially filtered counts after GeoPackage inserts

*Source: `3.12.3`.*

`GetFeatureCount()` with a spatial filter accounts for features inserted earlier in the current GeoPackage transaction.

### SQLite 3.49.1 with double-quoted strings disabled

*Source: `3.10.3`.*

The OGR SQLite SQL dialect and the GeoPackage driver work with SQLite 3.49.1 built with `SQLITE_DQS=0`.

### SQLite driver enablement for GeoPackage

*Source: `gdal-3.13.0-past-releases-part-002`.*

In GDAL 3.8, configuring CMake with `-DOGR_ENABLE_DRIVER_GPKG=ON` automatically enables the SQLite vector driver.

### SQLite spatial SQL

*Source: `3.13.0`.*

The GeoPackage and SQLite SQL paths support `ST_Hilbert()` and reject multiple statements in a single execution. The SQLite dialect recognizes a `geom` or `geometry` result column as geometry when its first row is NULL.

### SQLite STRICT tables

*Source: `gdal-3.10.2-past-releases-part-002`.*

Create a STRICT table with `ogr2ogr -f SQLite -lco STRICT=YES output.sqlite input.gpkg`. The option is available in GDAL 3.5 and requires SQLite 3.37 or newer.

### SQLite tables without rowids

*Source: `gdal-3.12.0-past-releases-part-002`.*

Starting in GDAL 3.4, the SQLite vector driver can read tables declared `WITHOUT ROWID`.

### SQLite transaction and startup controls

*Source: `3.11.0`.*

The SQLite driver supports `SAVEPOINT`. SQLite and GeoPackage run `PRELUDE_STATEMENTS` after driver initialization, including the loading of SpatiaLite.

### Zero feature IDs in GeoPackage

*Source: `gdal-3.11.5-past-releases-part-001`.*

From GDAL 3.9, GeoPackage accepts an explicitly assigned feature ID of zero when creating a feature. In Python, call `feature.SetFID(0)` before `layer.CreateFeature(feature)`.

### Zipped GeoPackages

*Source: `gdal-3.10.3-past-releases-part-001`.*

GDAL 3.7 reads and creates `.gpkg.zip` files directly. For example, use `ogr2ogr -f GPKG parcels.gpkg.zip parcels.shp` to create the archive and `ogrinfo parcels.gpkg.zip` to open it.

## PostgreSQL and enterprise databases

### Clipping to a PostgreSQL reference dataset

*Source: `gdal-3.12.1-past-releases-part-001`.*

GDAL 3.12.0 accepts a PostgreSQL vector dataset as the `--like` reference for both `gdal raster clip` and `gdal vector clip`. For example, with a single-layer PostgreSQL reference, run `gdal raster clip --like='PG:dbname=regions' scene.tif clipped.tif`.

### Conflict handling in PostgreSQL dumps

*Source: `gdal-3.12.1-past-releases-part-001`.*

GDAL 3.12.0 adds `SKIP_CONFLICTS` to the PGDump driver. Use `ogr2ogr -f PGDump -lco SKIP_CONFLICTS=YES output.sql parcels.gpkg` to generate a dump whose inserts can skip conflicts.

### Elasticsearch layers selected by wildcard

*Source: `gdal-3.13.0-past-releases-part-003`.*

The Elasticsearch driver in GDAL 3.5 accepts a wildcard in `GetLayerByName()` to select matching layers together. For example, use `ds.GetLayerByName("roads-*")` when each region has its own roads index.

### HANA vector columns

*Source: `gdal-3.13.3-download-part-001`.*

The GDAL 3.10 HANA driver supports columns of type `REAL_VECTOR`.

### MSSQLSpatial metadata in `dbo`

*Source: `3.10.3`.*

The MSSQLSpatial driver can create its metadata tables in the `dbo` schema.

### Oracle timestamps with milliseconds

*Source: `gdal-3.11.4-past-releases-part-001`.*

The OCI driver in GDAL 3.10 uses `TIMESTAMP(3)` and accepts milliseconds in its session date-time formats.

### PostGIS extension in a separate schema

*Source: `gdal-3.12.0-past-releases-part-003`.*

The GDAL 3.1 PostgreSQL vector driver supports installations where the PostGIS extension lives in a schema other than `public`.

### PostGIS geography in other geographic CRSs

*Source: `gdal-3.10.2-past-releases-part-002`.*

From GDAL 3.4.2, the PostgreSQL driver accepts geographic CRSs other than EPSG:4326 with the layer creation option `GEOM_TYPE=geography`.

### PostGIS spatial filters

*Source: `3.13.0`.*

`SetSpatialFilter()` uses full geometry intersection on PostGIS layers. Use the open option `SPATIAL_FILTER_INTERSECTION=LOCAL` or `SPATIAL_FILTER_INTERSECTION=SERVER` to choose where to evaluate it.

### PostgreSQL connection services

*Source: `gdal-3.10.2-past-releases-part-003`.*

The PostgreSQL driver accepts named libpq services in GDAL 3.1. Use `ogrinfo PG:service=roads` for a configured service, or specify the service through the `SERVICE` open option.

### PostgreSQL connection-string quoting

*Source: `gdal-3.11.2-past-releases-part-003`.*

In GDAL 3.2, the PostgreSQL driver applies libpq connection-string parsing rules to the GDAL parameters `schemas`, `active_schemas`, and `tables`. Use libpq quoting for values that contain spaces.

### PostgreSQL driver version floor

*Source: `gdal-3.11.2-past-releases-part-001`.*

The GDAL 3.9 PostgreSQL driver drops support for PostgreSQL versions below 9 and PostGIS versions below 2. Upgrade servers below either version before moving clients to this driver.

### PostgreSQL dumps without a feature ID column

*Source: `gdal-3.11.2-past-releases-part-002`.*

GDAL 3.7 lets the PGDump driver omit the feature ID column with an empty `FID` layer creation option. For example, run `ogr2ogr -f PGDUMP -lco FID= export.sql input.gpkg`. The driver also accepts `GEOM_COLUMN_POSITION` to control placement of the geometry column.

### PostgreSQL inserts that skip conflicts

*Source: `gdal-3.10.2-past-releases-part-001`.*

Set `OGR_PG_SKIP_CONFLICTS=YES` to use `ON CONFLICT DO NOTHING` for PostgreSQL inserts. Use the insert path with `PG_USE_COPY=NO`, as in `ogr2ogr --config OGR_PG_SKIP_CONFLICTS=YES --config PG_USE_COPY=NO -append 'PG:dbname=gis' parcels.gpkg`.

### PostgreSQL layer metadata storage

*Source: `gdal-3.10.3-past-releases-part-001`.*

The PostgreSQL driver stores GDAL layer metadata from multiple domains as XML in `ogr_system_tables.metadata`. Set `OGR_PG_ENABLE_METADATA=NO` to disable this metadata handling for connections that should avoid using the table.

### Removed PostgreSQL text transfer setting

*Source: `gdal-3.12.0-past-releases-part-002`.*

The PostgreSQL driver removes `PG_USE_TEXT` in GDAL 3.7.

### Restored PostgreSQL string field truncation

*Source: `3.11.3`.*

The PostgreSQL driver again truncates string values to the declared field width when writing features. This restores behavior that regressed in GDAL 3.11.1.

### Skipping PostgreSQL views

*Source: `gdal-3.10.2-past-releases-part-001`.*

Use the PostgreSQL open option `SKIP_VIEWS=YES` in place of the old `PG_SKIP_VIEWS` configuration setting, as in `ogrinfo -oo SKIP_VIEWS=YES 'PG:dbname=gis'`.

### Time-zone-aware OCI timestamps

*Source: `3.10.1`.*

The OCI layer creation option `TIMESTAMP_WITH_TIME_ZONE=YES` selects time-zone-aware timestamp columns for date-time fields. Pass `-lco TIMESTAMP_WITH_TIME_ZONE=YES` when creating an OCI layer with `ogr2ogr`.

### UTF-8 identifiers in PostgreSQL outputs

*Source: `3.11.1`.*

The PostgreSQL and PGDump drivers preserve character boundaries when truncating UTF-8 identifiers.

### Whitespace in ODBC text fields

*Source: `gdal-3.12.0-past-releases-part-003`.*

The GDAL 3.3 ODBC driver preserves the whitespace in text values that it previously trimmed. Apply trimming in the caller if comparisons depend on normalized strings.

### Writing to PostgreSQL tables with generated columns

*Source: `gdal-3.12.0-past-releases-part-003`.*

GDAL 3.2 accounts for generated columns in PostgreSQL 12 and later. The vector driver leaves them out of `INSERT`, `UPDATE`, and `COPY` writes so the server can compute their values.

### XYZM geometries in PostgreSQL dumps

*Source: `gdal-3.10.2-past-releases-part-003`.*

GDAL 3.0 uses ISO WKT for the PGDump driver's `WRITE_EWKT_GEOM=YES` output, allowing geometries with both Z and M coordinates. For example, run `ogr2ogr -f PGDump -lco WRITE_EWKT_GEOM=YES export.sql source.gpkg`.

## File geodatabases and Shapefiles

### 64-bit ObjectIDs in OpenFileGDB

*Source: `gdal-3.10.3-past-releases-part-001`.*

GDAL 3.10 adds partial read-only support for File Geodatabase tables with 64-bit ObjectIDs through OpenFileGDB. Workflows that need to edit such tables require a different path.

### Boolean attributes in Shapefiles

*Source: `gdal-3.11.4-past-releases-part-001`.*

The Shapefile driver in GDAL 3.9 reads and writes DBF Logical fields as OGR integer fields with the `OFSTBoolean` subtype.

### Date-time domains in file geodatabases

*Source: `gdal-3.13.0-past-releases-part-002`.*

The GDAL 3.8 OpenFileGDB driver supports date-time field domains. For a field with a declared domain, use `ds.GetFieldDomain(field.GetDomainName())` to retrieve it.

### Direct access to zipped Shapefiles

*Source: `gdal-3.12.0-past-releases-part-003`.*

GDAL 3.1 supports reading, creating, and updating `.shz` and `.shp.zip` files through the Shapefile driver. For example, use `ogr2ogr -f 'ESRI Shapefile' parcels.shz source.gpkg parcels` to create a compressed dataset.

### File geodatabase compaction

*Source: `gdal-3.11.1-past-releases-part-002`.*

The FileGDB driver in GDAL 3.5 supports the `REPACK` SQL command to compact the database. On a dataset opened for update with that driver, call `ds.ExecuteSQL("REPACK")`.

### File geodatabase creation and updates

*Source: `3.11.0`.*

The `FileGDB` driver delegates creation and update operations to `OpenFileGDB`. Use the OpenFileGDB layer creation option `CREATE_MULTIPATCH=YES` for compatibility with the FileGDB multipatch writer.

### File geodatabase layer groups

*Source: `gdal-3.10.2-past-releases-part-002`.*

Starting in GDAL 3.4, FileGDB and OpenFileGDB expose the feature-dataset hierarchy through the group API. Start at `ds.GetRootGroup()` and call `GetVectorLayerNames()` and `OpenVectorLayer(name)` on the group that contains the layer.

### Multipart and measured Personal Geodatabase layers

*Source: `gdal-3.12.1-past-releases-part-003`.*

In GDAL 3.4, PGeo promotes line and polygon layers to their multipart types. The layer type also reflects whether the geometries carry M values.

### OpenFileGDB spatial indexes

*Source: `gdal-3.11.2-past-releases-part-003`.*

GDAL 3.2 reads native `.spx` indexes in OpenFileGDB. A spatial filter on an indexed layer can use the existing on-disk index.

### Opening geodatabases stored at a ZIP archive root

*Source: `gdal-3.12.2-past-releases-part-001`.*

With GDAL 3.11.0, use `ogrinfo /vsizip/survey.zip` to open an OpenFileGDB dataset whose geodatabase files are stored directly at the archive root.

### Personal Geodatabase layer definitions and metadata

*Source: `gdal-3.11.0-past-releases-part-002`.*

The PGeo driver in GDAL 3.4 exposes layer definitions and metadata through driver-specific SQL. Run `ogrinfo survey.mdb -sql 'GetLayerDefinition parcels'` or use `GetLayerMetadata parcels` for the metadata.

### Polygon ring winding in Shapefile output

*Source: `gdal-3.11.2-past-releases-part-002`.*

From GDAL 3.7, the Shapefile writer determines the winding of polygon rings from their exterior or interior role in the input OGR geometry. Assign rings to the correct roles before writing, especially for polygons with Z coordinates.

### Preserving GlobalIDs on feature updates

*Source: `gdal-3.11.2-past-releases-part-002`.*

From GDAL 3.7.1, OpenFileGDB can update a record without regenerating its existing `GlobalID`. Keep that field intact on a feature passed to `SetFeature()` when external records reference its identifier.

### Raster access to version 9 file geodatabases

*Source: `gdal-3.12.1-past-releases-part-002`.*

GDAL 3.8 extends OpenFileGDB raster reads to version 9 file geodatabases. The driver reports the raster dataset’s name in the `RASTER_DATASET` metadata item.

### Raster datasets in file geodatabases

*Source: `gdal-3.11.0-past-releases-part-001`.*

GDAL 3.7 adds read-only raster access to version 10 file geodatabases through OpenFileGDB. Use `gdalinfo project.gdb` to inspect the raster contents of a geodatabase.

### Reading file geodatabase field aliases

*Source: `gdal-3.12.1-past-releases-part-003`.*

GDAL 3.2 exposes field aliases as alternative names on OGR field definitions. For example, read `layer.GetLayerDefn().GetFieldDefn(0).GetAlternativeNameRef()` on an OpenFileGDB layer to retrieve the first field's alias.

### Required OpenFileGDB range bounds

*Source: `3.11.1`.*

The OpenFileGDB writer requires both a minimum and a maximum when adding a range field domain. Supply both bounds before calling `AddFieldDomain()` on an OpenFileGDB dataset.

### Shapefile date-time conversion

*Source: `3.11.0`.*

`ogr2ogr` writes date-time values to Shapefile as ISO 8601 strings on both the Arrow and feature-by-feature paths.

### Shapefile output format inference

*Source: `gdal-3.12.0-past-releases-part-001`.*

GDAL 3.12.0's `gdal vector convert` no longer falls back to Shapefile for a filename without a `.shp` extension. Use a `.shp` filename or specify the Shapefile driver explicitly.

### Shapefile source encodings

*Source: `gdal-3.10.2-past-releases-part-003`.*

GDAL 3.1 reports the encoding information from `.dbf` and `.cpg` in a layer's `SHAPEFILE` metadata domain. Retrieve it with `layer.GetMetadata("SHAPEFILE")`.

### Triangulated surfaces in OpenFileGDB

*Source: `gdal-3.12.3-past-releases-part-001`.*

GDAL 3.11.0 fixes layer creation for 3D triangulated irregular networks in OpenFileGDB. Request `wkbTINZ` as the geometry type when creating the layer.

### UTC date-times in file geodatabases

*Source: `gdal-3.11.2-past-releases-part-003`.*

From GDAL 3.2, FileGDB and OpenFileGDB mark date-time values as UTC when the layer metadata contains `<IsTimeInUTC>true</IsTimeInUTC>`. Code reading an OGR date-time field can then use its time-zone flag.

## GML, KML and XML schemas

### AIXM elevated curves in GML

*Source: `3.10.1`.*

The GML driver reads AIXM `ElevatedCurve` geometries.

### CityGML 3 shell geometries

*Source: `gdal-3.12.2-past-releases-part-001`.*

The GDAL 3.12.0 GML driver reads CityGML 3 `Shell` geometries.

### CityGML coordinates without a dimension

*Source: `gdal-3.10.2-past-releases-part-002`.*

Starting in GDAL 3.6.2, the GML reader assumes three coordinate dimensions for CityGML when `srsDimension` is absent.

### CityGML schemas without a schema location

*Source: `gdal-3.11.5-past-releases-part-001`.*

Starting in GDAL 3.11, GMLAS maps the CityGML 2.0 namespace URI to the standard OGC schema location when a document omits `schemaLocation`.

### Controlling GML schema sidecars

*Source: `gdal-3.11.0-past-releases-part-002`.*

GDAL 3.2 adds the GML open option `WRITE_GFS=AUTO/YES/NO`. For example, run `ogrinfo -oo WRITE_GFS=NO input.gml` to prevent creation of a `.gfs` schema sidecar.

### Empty GML curves

*Source: `3.11.1`.*

The GML geometry parser reads `<gml:Curve><gml:segments/></gml:Curve>` as `LINESTRING EMPTY`.

### Enabling the NAS driver

*Source: `gdal-3.10.3-past-releases-part-001`.*

GDAL 3.7 requires `NAS_GFS_TEMPLATE` for the NAS driver to recognize an input. Set it to the NAS feature schema, for example `ogrinfo --config NAS_GFS_TEMPLATE schema.gfs exchange.xml`.

### Explicit GML coordinate swapping

*Source: `3.10.1`.*

The GML driver honors `SWAP_COORDINATES=YES` on geometries with no SRS. For example, run `ogrinfo -oo SWAP_COORDINATES=YES input.gml`.

### Geometry column names in GML

*Source: `3.12.1`.*

When features contain several geometry elements and the last element consistently has the same name, the GML reader exposes that name as the geometry column name.

### Geometry encoding in WFS 2 transactions

*Source: `gdal-3.12.1-past-releases-part-003`.*

The GDAL 3.3 WFS driver sends GML 3 for WFS 2 feature inserts and updates through `CreateFeature()` and `SetFeature()`.

### GeoServer placeholder CRS in WFS

*Source: `3.12.2`.*

The WFS driver skips GeoServer's placeholder `EPSG:404000` CRS.

### GML bounding boxes as feature geometry

*Source: `gdal-3.10.3-past-releases-part-001`.*

To use `gml:boundedBy` as feature geometry, opt in with `ogrinfo -oo USE_BBOX=YES parcels.gml`. GDAL 3.7.1 provides this option to restore the pre-3.7 behavior.

### GML circle radii in projected CRSs

*Source: `3.10.1`.*

For `gml:CircleByCenterPoint` in a projected CRS, the GML driver interprets the radius using its declared `uom`.

### GML circles as five-point circular strings

*Source: `3.10.2`.*

The GML driver reads `gml:CircleByCenterPoint` as a five-point `CIRCULARSTRING`, following ISO/IEC 13249-3:2011.

### GML recovery and XLink options

*Source: `gdal-3.12.1-past-releases-part-001`.*

GDAL 3.12.0 exposes `SKIP_CORRUPTED_FEATURES` and `SKIP_RESOLVE_ELEMS` as GML open options. Use `ogrinfo -oo SKIP_CORRUPTED_FEATURES=YES input.gml` to continue past corrupt features, or `-oo SKIP_RESOLVE_ELEMS=HUGE` to resolve XLinks in a large input.

### GML schema download configuration

*Source: `gdal-3.10.3-past-releases-part-001`.*

Use `GML_DOWNLOAD_SCHEMA` in place of the deprecated `GML_DOWNLOAD_WFS_SCHEMA`. For a single dataset, use the matching `DOWNLOAD_SCHEMA` open option, as in `ogrinfo -oo DOWNLOAD_SCHEMA=NO parcels.gml`.

### GML writer default version

*Source: `gdal-3.10.2-past-releases-part-002`.*

GDAL 3.4 switches the GML writer from GML 2 to GML 3.2 by default. To keep GML 2 output, run `ogr2ogr -f GML -dsco FORMAT=GML2 output.gml input.gpkg`.

### Implicit 3D coordinates in GML

*Source: `3.12.1`.*

The GML reader accepts 3D coordinates when `srsName` identifies a 3D CRS and the geometry lacks an explicit `srsDimension="3"`.

### Imported schemas in GML

*Source: `gdal-3.12.4-past-releases-part-001`.*

The GML reader in GDAL 3.10.0 resolves XSD imports when requested with `ogrinfo -oo USE_SCHEMA_IMPORT=YES input.gml`.

### JGD2024 in GML

*Source: `3.11.4`.*

The GML driver recognizes the JGD2024 CRS in Japan's Fundamental Geospatial Data (FGD).

### KML line breaks in text fields

*Source: `gdal-3.12.0-past-releases-part-001`.*

The GDAL 3.11.0 KML driver preserves line breaks when reassembling multiline text content, so a field value can contain newline characters.

### LIBKML creation field types

*Source: `3.11.1`.*

LIBKML advertises `Date`, `Time`, `DateTime`, and `Integer64` for field creation, with `Integer64` mapped to strings. Boolean fields are mapped correctly.

### LIBKML field-name collisions

*Source: `3.12.2`.*

When a simple field shares a name with a core KML attribute, LIBKML appends `2` to the simple field's name.

### Naming LIBKML network links

*Source: `gdal-3.13.2-past-releases-part-001`.*

The GDAL 3.10 LIBKML writer takes the `NetworkLink` name from the `NAME` layer creation option. For example, run `ogr2ogr -f LIBKML -lco 'NAME=Road network' roads.kmz roads.gpkg`.

### Optional KML driver

*Source: `gdal-3.13.3-download-part-001`.*

From GDAL 3.10, the KML vector driver can be omitted from a build or built as a plugin.

### Orientable curves in GML

*Source: `gdal-3.12.2-past-releases-part-001`.*

The GDAL 3.10.0 GML geometry reader accepts `gml:OrientableCurve`.

### Primitive geometry properties in GMLAS

*Source: `gdal-3.12.4-past-releases-part-001`.*

The GDAL 3.8.4 GMLAS driver recognizes schema properties of type `GeometricPrimitivePropertyType` as geometry properties.

### Repeated string-list elements in GMLAS

*Source: `3.10.3`.*

When a repeated XML element maps to an OGR `StringList` field, the GMLAS driver reads all its values.

### Root documents in directory KML datasets

*Source: `gdal-3.12.2-past-releases-part-001`.*

When LIBKML reads a directory dataset in GDAL 3.10.0, it omits the root `doc.kml` from the layer listing.

### Spaces in GMLAS schema paths

*Source: `gdal-3.13.0-past-releases-part-003`.*

In GDAL 3.0, the GMLAS `XSD` open option can accept a schema path containing spaces. For example, use `ogrinfo -oo 'XSD=schemas/road network.xsd' GMLAS:roads.gml`.

### Time instants in GML and GMLAS

*Source: `3.11.5`.*

Both drivers support schema fields declared as `gml:TimeInstantType`.

### Typed values in WFS transactions

*Source: `3.12.4`.*

WFS-T writes `xs:dateTime`, `xs:date`, and `xs:boolean` fields in the appropriate XML Schema formats.

### Unqualified NAS update properties

*Source: `3.12.2`.*

NAS updates accept property paths without namespace prefixes, for example `lebenszeitintervall/AA_Lebenszeitintervall/endet`.

### WFS feature counts with client-side filters

*Source: `3.10.3`.*

`GetFeatureCount()` works on a WFS layer with a client-side filter active.

### WFS spatial filters with unrecognized schemas

*Source: `3.11.5`.*

The WFS driver forwards a spatial filter to the server even when it cannot interpret the layer's XSD schema.

## JSON formats and OGC API Features

### Additional ESRIJSON field types

*Source: `3.11.5`.*

The ESRIJSON driver recognizes `esriFieldTypeDateOnly`, `esriFieldTypeTimeOnly`, `esriFieldTypeBigInteger`, `esriFieldTypeGUID`, and `esriFieldTypeGlobalID` in field declarations.

### Appending to GeoJSON sequences

*Source: `gdal-3.11.0-past-releases-part-002`.*

GDAL 3.6 can append features to an existing GeoJSON sequence. For example, run `ogr2ogr -f GeoJSONSeq -update -append -nln events events.geojsonl new.gpkg` to add features to the `events` layer.

### Bounding boxes in GeoJSON sequences

*Source: `gdal-3.11.0-past-releases-part-001`.*

The GeoJSONSeq writer in GDAL 3.10 accepts the `WRITE_BBOX` layer creation option. Use `ogr2ogr -f GeoJSONSeq -lco WRITE_BBOX=YES features.geojsonl source.gpkg` to include feature bounding boxes in the output.

### Compact GeoJSON output

*Source: `gdal-3.13.3-download-part-001`.*

In GDAL 3.13, the GeoJSON writer emits compact Feature objects, and the GeoJSONSeq writer emits compact output. Exports of the same features can differ in whitespace after an upgrade.

### Coordinate order in direct GeoJSON export

*Source: `gdal-3.12.0-past-releases-part-003`.*

GDAL 3.3's `Geometry.ExportToJson()` uses the geometry's assigned CRS and axis mapping to order coordinates. A point stored in the authority axis order of EPSG:4326 can thus be emitted in longitude–latitude order.

### Coordinate reference systems in TopoJSON

*Source: `gdal-3.11.5-past-releases-part-001`.*

The TopoJSON reader in GDAL 3.11 reads a top-level `crs` member. Check the layer's spatial reference when importing a topology with this member.

### Custom HTTP headers in GeoJSON-like drivers

*Source: `3.10.1`.*

Headers supplied via `GDAL_HTTP_HEADERS` are combined with the driver's `Accept` header, preserving content negotiation when callers add request headers.

### Empty polygons in GeoJSON

*Source: `gdal-3.13.0-past-releases-part-002`.*

In GDAL 3.9, the GeoJSON reader interprets `{"type":"Polygon","coordinates":[]}` as `POLYGON EMPTY`. Code that distinguishes null geometry from empty geometry can check the parsed geometry for emptiness.

### Features without geometry in Esri JSON

*Source: `gdal-3.12.0-past-releases-part-003`.*

The GDAL 3.1 ESRIJSON driver accepts a feature with an omitted `geometry` member, so attribute-only records can be read from the same feature collection.

### Field aliases from Esri JSON

*Source: `gdal-3.12.4-past-releases-part-001`.*

GDAL 3.10.0 exposes the `alias` member from an ESRIJSON field definition as its OGR alternative name. Read it with `field_defn.GetAlternativeNameRef()` in Python.

### Forcing GeoJSON reads of JSON-FG

*Source: `gdal-3.12.2-past-releases-part-001`.*

In GDAL 3.9.1, a `featureType` property alone no longer causes ordinary GeoJSON to be identified as JSON-FG. Use `ogrinfo -if GeoJSON data.json` to explicitly read a JSON-FG file through the GeoJSON driver.

### Foreign members on GeoJSON output

*Source: `gdal-3.11.0-past-releases-part-001`.*

GDAL 3.9 lets the GeoJSON writer add custom JSON properties at the collection or feature level. Use `-lco 'FOREIGN_MEMBERS_COLLECTION={"title":"Parcels"}'` for the collection or `FOREIGN_MEMBERS_FEATURE` for each feature.

### Generating missing GeoJSON feature IDs

*Source: `gdal-3.12.0-past-releases-part-003`.*

GDAL 3.1 adds the GeoJSON layer creation option `ID_GENERATE=YES` to generate IDs for features that lack one. For example, run `ogr2ogr -lco ID_GENERATE=YES numbered.geojson input.geojson`.

### GeoJSON date strings

*Source: `gdal-3.10.2-past-releases-part-003`.*

GDAL 3.1 writes GeoJSON date and datetime fields as ISO 8601 strings. Use `ogrinfo -oo DATE_AS_STRING=YES observations.geojson` to retain date, time, and datetime values as strings on input.

### GeoJSON features with geometry first

*Source: `3.10.3`.*

The GeoJSON driver recognizes features whose first member is `geometry`.

### GeoJSON foreign members

*Source: `3.11.0`.*

Select how the GeoJSON driver handles foreign members with the `FOREIGN_MEMBERS` open option. It accepts `AUTO`, `ALL`, `NONE`, and `STAC`, as in `ogrinfo -oo FOREIGN_MEMBERS=ALL input.geojson`.

### GeoJSON geometry export options

*Source: `3.12.1`.*

Geometry JSON export accepts `ALLOW_MEASURE`, `ALLOW_CURVE`, and `COORDINATE_ORDER` to control measures, curves, and coordinate ordering.

```python
from osgeo import ogr

geom = ogr.CreateGeometryFromWkt("POINT ZM (1 2 3 4)")
print(geom.ExportToJson(["ALLOW_MEASURE=YES"]))
```

### GeoJSON with three-dimensional coordinates

*Source: `gdal-3.11.1-past-releases-part-002`.*

In GDAL 3.5, the GeoJSON reader reports EPSG:4979 when it encounters 3D geometry in a file without a CRS. The writer also reprojects a 3D source CRS to EPSG:4979 with `ogr2ogr -f GeoJSON -lco RFC7946=YES out.geojson input.gpkg`.

### GeoJSON writer media types

*Source: `3.13.1`.*

The GeoJSON writer recognizes both `application/geo+json` and `application/vnd.geo+json`.

### HTTPS CRS identifiers in JSON-FG

*Source: `gdal-3.13.2-past-releases-part-001`.*

GDAL 3.9.3 accepts `coordRefSys` identifiers beginning with `https://www.opengis.net/def/crs/` in the JSONFG driver. For example, a source can declare `"coordRefSys": "https://www.opengis.net/def/crs/EPSG/0/4326"`.

### Initial page size for OGC API Features

*Source: `gdal-3.11.1-past-releases-part-001`.*

GDAL 3.8.1 adds `INITIAL_REQUEST_PAGE_SIZE` to control how many features the OAPIF driver requests on its first page. For example, use `ogrinfo -oo INITIAL_REQUEST_PAGE_SIZE=50 OAPIF:https://example.org/api`.

### JSON tags in OpenStreetMap imports

*Source: `gdal-3.10.2-past-releases-part-001`.*

Use `ogrinfo -oo TAGS_FORMAT=JSON input.osm.pbf` to get JSON text in `other_tags` and `all_tags`. Set `tags_format=json` in `osmconf.ini` to apply the setting through the import profile.

### JSON-FG curves and measures

*Source: `3.12.0`.*

The JSONFG driver implements specification 0.3.0 and reads and writes curve geometries and geometries with M coordinates.

### JSON-looking string fields

*Source: `gdal-3.11.0-past-releases-part-001`.*

GDAL 3.8 adds `AUTODETECT_JSON_STRINGS` to the GeoJSON and GeoJSONSeq writers. Pass `-lco AUTODETECT_JSON_STRINGS=NO` to keep string fields containing JSON text as strings in the output.

### List fields in formats with JSON but no lists

*Source: `gdal-3.10.2-past-releases-part-002`.*

With GDAL 3.6.4, `ogr2ogr` automatically converts list fields to `String(JSON)` when the destination supports that subtype but lacks native list fields.

### Nondefault CRS in OGC API Features

*Source: `gdal-3.10.2-past-releases-part-001`.*

The OAPIF driver implements the OGC API Features Part 2 CRS extension. Set `CRS` to select the active CRS or `PREFERRED_CRS` to express a preference when connecting to a service that advertises alternate CRSs.

### OAPIF collection item counts

*Source: `3.11.1`.*

The OAPIF driver recognizes `itemCount` in collection descriptions, so it can use a count published with the collection.

### OGC API Features date filtering

*Source: `gdal-3.11.0-past-releases-part-001`.*

GDAL 3.10 adds the `DATETIME` open option to the `OAPIF` driver. Pass `-oo DATETIME=2024-01-01T00:00:00Z/2024-02-01T00:00:00Z` to send a temporal filter to the service.

### OGC API Features schema inference

*Source: `gdal-3.10.2-past-releases-part-003`.*

The GDAL 3.1 `OAPIF` driver, previously `WFS3`, can infer the layer definition from a service's XML or JSON schema. Pass `-oo IGNORE_SCHEMA=YES` to skip the advertised schema.

### OGC API Features server filters

*Source: `gdal-3.10.2-past-releases-part-003`.*

GDAL 3.1 recognizes `rel=queryables` and supports `cql-text` and `filter-lang=json-filter-expr` for service-side filtering. It also retains query parameters supplied in the connection URL.

## CAD, MapInfo and tabular data

### Binary DXF input

*Source: `3.12.0`.*

The DXF driver reads binary DXF. To get an ASCII copy, run `ogr2ogr out_ascii.dxf in_binary.dxf`, which uses the driver's direct translation path.

### Boolean fields and UTF-8 in MapInfo

*Source: `gdal-3.11.1-past-releases-part-001`.*

The MapInfo driver gains UTF-8 encoding and maps its logical fields to and from OGR integer fields with the `OFSTBoolean` subtype in GDAL 3.10. Use that subtype when defining a Boolean output field.

### Closed DXF lines as polygons

*Source: `gdal-3.10.3-past-releases-part-001`.*

Set `DXF_CLOSED_LINE_AS_POLYGON=YES` to read closed DXF polylines as polygons, as in `ogrinfo --config DXF_CLOSED_LINE_AS_POLYGON YES -al drawing.dxf`.

### CSV directories with projection sidecars

*Source: `3.11.4`.*

The CSV driver can open a directory as a vector dataset when it contains both `.csv` files and `.prj` sidecars.

### CSV geometry creation options

*Source: `3.13.1`.*

For CSV output, `ogr2ogr` and `gdal vector convert` forward the layer creation option `GEOMETRY=AS_WKT` to dataset creation as well.

```sh
ogr2ogr -f CSV -lco GEOMETRY=AS_WKT output.csv input.gpkg
```

### CSV integers above 2^53

*Source: `3.10.3`.*

When a CSV field is read as `Integer64`, the driver preserves integer values above 2^53 within the signed 64-bit range.

### CSV separator detection

*Source: `gdal-3.10.2-past-releases-part-001`.*

When opening CSV files, the driver selects the separator with the most occurrences in auto mode. Override detection with an open option such as `ogrinfo -oo SEPARATOR=PIPE input.csv`. The available values are `AUTO`, `COMMA`, `SEMICOLON`, `TAB`, `SPACE`, and `PIPE`.

### CSV separators and headers

*Source: `3.12.0`.*

The CSV layer creation options include `SEPARATOR=PIPE` for pipe-delimited files and `HEADER=NO` to omit the header row.

```sh
ogr2ogr -f CSV -lco SEPARATOR=PIPE -lco HEADER=NO output.csv input.gpkg
```

### Decimal commas in CSV coordinates

*Source: `gdal-3.13.0-past-releases-part-002`.*

In GDAL 3.6.1, the CSV driver accepts decimal commas in coordinate fields selected with `X_POSSIBLE_NAMES`, `Y_POSSIBLE_NAMES`, or `Z_POSSIBLE_NAMES`. Quote those values when the file itself uses comma as its field separator.

### Deleted DBF columns in MapInfo tables

*Source: `3.10.1`.*

The MapInfo driver accepts a `.tab` table whose backing `.dbf` contains deleted columns.

### DWG block attributes as fields

*Source: `gdal-3.11.2-past-releases-part-002`.*

GDAL 3.5 exposes DWG block attributes as feature fields in the entities layer. Use `ogrinfo --config DWG_ALL_ATTRIBUTES YES drawing.dwg` to request all attributes.

### DXF color, transparency, and hatch styles

*Source: `gdal-3.12.0-past-releases-part-001`.*

GDAL 3.12.0 reads DXF transparency from group code 440 and writes transparency and true color with codes 440 and 420. HATCH styles can round-trip background color (`bc`), brush ID (`id`), angle (`a`), and scale (`s`).

### DXF curve interpolation gap

*Source: `gdal-3.10.2-past-releases-part-003`.*

Set `OGR_ARC_MAX_GAP` to cap the separation between consecutive interpolated points when reading DXF curves. For example, run `ogrinfo --config OGR_ARC_MAX_GAP 0.5 drawing.dxf`.

### DXF drawing units

*Source: `gdal-3.11.5-past-releases-part-001`.*

GDAL 3.11 lets the DXF writer set the `$INSUNITS` and `$MEASUREMENT` header variables through dataset creation options. Run `ogrinfo --format DXF` to see the accepted values.

### DXF input encoding

*Source: `3.11.5`.*

The DXF driver honors the `ENCODING` open option when reading a drawing. For example, run `ogrinfo -oo ENCODING=CP1252 drawing.dxf`.

### Field-name laundering in MapInfo output

*Source: `gdal-3.13.2-past-releases-part-001`.*

GDAL 3.10 relaxes MapInfo field-name laundering for non-neutral character sets and adds the `STRICT_FIELDS_NAME_LAUNDERING` creation option. Set `-lco STRICT_FIELDS_NAME_LAUNDERING=YES` when downstream software expects strictly laundered names.

### MapInfo coordinate-system bounds

*Source: `gdal-3.13.0-past-releases-part-001`.*

The MapInfo driver in GDAL 3.13.0 exposes the bounds declared by `CoordSys` in the `BOUNDS` metadata item.

### MapInfo numeric field overflow

*Source: `gdal-3.10.2-past-releases-part-003`.*

GDAL 3.1 reports an error when a numeric value cannot fit its MapInfo `.dat` field formatting. Give numeric fields enough width for the values being exported.

### MapInfo pen width units

*Source: `3.11.5`.*

The MapInfo `.tab` driver distinguishes pen widths in pixels (`px`) and points (`pt`) and supports fractional point widths such as `0.5pt`.

### Numeric field quoting in CSV

*Source: `gdal-3.11.5-past-releases-part-001`.*

In GDAL 3.8.4, numeric fields are written without quotes even with the layer creation option `STRING_QUOTING=ALWAYS`.

### ODS headers with a short first data row

*Source: `3.12.2`.*

The ODS driver reads field names from the full header row even if the first data row has fewer columns.

### Short line geometries in MapInfo MIF

*Source: `3.12.2`.*

The MapInfo MIF reader accepts line strings and multilinestrings with zero or one point.

### Special numeric values and malformed quoting in CSV

*Source: `gdal-3.11.4-past-releases-part-001`.*

The CSV driver in GDAL 3.10 accepts `inf`, `-inf`, and `nan` as numeric values. GDAL 3.11 reports an error on unbalanced double quotes.

### Spreadsheet header and field type inference

*Source: `gdal-3.12.1-past-releases-part-002`.*

The GDAL 3.8 XLSX and ODS readers expose `HEADERS` and `FIELD_TYPES` as open options. Use them to control first-row header detection and field type inference when importing spreadsheets.

### Text encoding in DGN

*Source: `gdal-3.11.4-past-releases-part-001`.*

The DGN driver in GDAL 3.10 accepts `ENCODING` on both open and creation. For example, read a legacy drawing with `ogrinfo -oo ENCODING=CP1252 -al drawing.dgn`.

### Whole-file CSV type detection

*Source: `gdal-3.10.2-past-releases-part-002`.*

Set `AUTODETECT_SIZE_LIMIT=0` with `AUTODETECT_TYPE=YES` to scan the entire CSV for type detection. With GDAL 3.6 this applies beyond 2 GB for non-streaming input.

### WIPEOUT entities in DXF

*Source: `gdal-3.11.4-past-releases-part-001`.*

The DXF reader in GDAL 3.11 can read `WIPEOUT` entities. The writer also accepts MultiPoint geometries.

### Zero row or column counts in DXF inserts

*Source: `3.10.2`.*

The DXF driver treats a row or column count of zero in an `INSERT` entity as one for that dimension.

## Vector tiles and other formats

### Complex OSM multipolygons

*Source: `3.12.2`.*

The OSM driver again reads complex multipolygons that regressed in 3.11.5.

### Default MVT limits emit warnings

*Source: `3.10.1`.*

The MVT writer warns when a tile reaches the size or feature-count limit if the corresponding `MAX_SIZE` or `MAX_FEATURES` option was left at its default.

### Editing FlatGeobuf datasets

*Source: `gdal-3.12.0-past-releases-part-003`.*

GDAL 3.3 adds update support for FlatGeobuf. In Python, open an existing file for editing with `gdal.OpenEx("roads.fgb", gdal.OF_VECTOR | gdal.OF_UPDATE)`.

### Empty output in unindexed FlatGeobuf

*Source: `3.10.1`.*

With `SPATIAL_INDEX=NO`, the FlatGeobuf writer can create a file containing zero features and writes empty geometries as null. In `ogr2ogr`, request this mode with `-lco SPATIAL_INDEX=NO`.

### Filename-compatible MiraMon layer names

*Source: `3.12.4`.*

On the MiraMon vector driver, `CreateLayer()` adjusts layer names to make them usable as filenames.

### Filtered deletes through NGW

*Source: `gdal-3.11.3-past-releases-part-001`.*

The NGW driver in GDAL 3.11 accepts a `WHERE` clause in SQL `DELETE` statements, so an application can restrict a deletion to matching features.

### FITS binary tables as vector layers

*Source: `gdal-3.11.0-past-releases-part-002`.*

GDAL 3.2 reads FITS binary tables as OGR layers, and GDAL 3.3 adds table creation and updates. Inspect tables with `ogrinfo observations.fits` or write a table with `ogr2ogr -f FITS output.fits catalog.csv`.

### GPX creator attribute

*Source: `gdal-3.11.4-past-releases-part-001`.*

Set the GPX document's creator at dataset creation with `ogr2ogr -f GPX -dsco CREATOR=SurveyApp tracks.gpx tracks.gpkg` in GDAL 3.8.

### Layer metadata in FlatGeobuf

*Source: `gdal-3.11.4-past-releases-part-001`.*

The FlatGeobuf driver in GDAL 3.9 reads and writes layer titles, descriptions, and metadata.

### Line endings in PDS4 tables

*Source: `gdal-3.12.1-past-releases-part-003`.*

GDAL 3.4 lets the PDS4 writer choose `CRLF` or `LF` for delimited and character tables. For a table using the default table type, run `ogr2ogr -f PDS4 -lco LINE_ENDING=LF product.xml input.csv`.

### MiraMon vector metadata and Z bounds

*Source: `3.10.3`.*

The MiraMon vector writer records the VRS in the metadata file and writes corrected `zMin` and `zMax` values in the header.

### Multiple MVT tiles at zoom level zero

*Source: `3.10.2`.*

The MVT writer can generate tilesets with more than one tile at zoom level 0.

### Multipolygons in VFK building data

*Source: `gdal-3.13.3-download-part-001`.*

The GDAL 3.13 VFK driver can expose MultiPolygon geometries in the `BUD` block. Accept multipart geometry when processing buildings from that layer.

### Output paths for PDS4 vector tables

*Source: `gdal-3.12.0-past-releases-part-001`.*

The GDAL 3.12.0 PDS4 writer puts a product's vector table files alongside the `.xml` label and prefixes their names with the label's base name.

### Padded MVT input

*Source: `3.11.5`.*

The MVT driver can read files with zero-byte padding.

### PDS4 subdatasets and vector tables

*Source: `gdal-3.10.2-past-releases-part-003`.*

GDAL 3.0 adds PDS4 raster subdataset creation and band-unit access. It also reads and writes PDS4 tables as vector layers.

### PMTiles on Source Cooperative

*Source: `3.13.2`.*

The PMTiles driver can read the OpenStreetMap v4 archive at `/vsis3/us-west-2.opendata.source.coop/protomaps/openstreetmap/v4.pmtiles`.

### Public transit feeds as vector layers

*Source: `gdal-3.12.1-past-releases-part-002`.*

The read-only `GTFS` driver in GDAL 3.7 exposes General Transit Feed Specification feeds as vector datasets.

### Reading and writing PMTiles archives

*Source: `gdal-3.11.0-past-releases-part-001`.*

GDAL 3.8 adds read and write support for PMTiles v3 archives containing MVT vector tiles. Create an archive with `ogr2ogr -f PMTiles roads.pmtiles roads.gpkg`.

### Reading osmconf.ini with standard INI parsers

*Source: `gdal-3.12.4-past-releases-part-001`.*

GDAL 3.10.0 adds a `[general]` section to `osmconf.ini`. This lets standard INI parsers such as Python's `configparser` read the global settings.

### S-57 list attributes

*Source: `gdal-3.10.2-past-releases-part-002`.*

GDAL 3.2 exposes list attributes declared in S-57 dictionaries as `StringList` fields. Open with `-oo LIST_AS_STRINGLIST=OFF` to restore the older field representation.

### S-57 text recoding defaults

*Source: `gdal-3.11.1-past-releases-part-002`.*

GDAL 3.4.1 and 3.5 enable UTF-8 recoding by default in the S-57 driver. Use `ogrinfo -oo RECODE_BY_DSSI=NO chart.000` to disable recoding.

### Sequencing S-57 chart updates

*Source: `gdal-3.13.0-past-releases-part-003`.*

GDAL 3.5 applies an S-57 update only when its `UPDT` is one greater than that of the previous update or its `EDTN` is zero. Keep the numbered updates together when opening a chart that depends on changes in earlier files.

### Tile coordinates on MVT features

*Source: `gdal-3.13.2-past-releases-part-001`.*

The GDAL 3.13 MVT reader exposes tile coordinates as feature fields. Inspect the layer schema before selecting fields if you need to retain the source tile coordinates in an export.

### TileDB geometry column storage

*Source: `gdal-3.11.4-past-releases-part-001`.*

When built with TileDB 2.21 or newer, the GDAL 3.10 TileDB vector driver creates geometry columns with the `GEOM_WKB` type.

### TileDB vertical tile extent

*Source: `gdal-3.11.2-past-releases-part-002`.*

GDAL 3.7.1 adds the TileDB vector layer creation option `TILE_Z_EXTENT`. Pass `-lco TILE_Z_EXTENT=100` to `ogr2ogr` when creating a 3D TileDB layer with a Z tile extent of 100 coordinate units.

### Web maps and basemaps through NGW

*Source: `gdal-3.11.3-past-releases-part-001`.*

In GDAL 3.11, the NGW driver supports opening web maps and basemap layers as TMS sources.

## Vector SQL, geometry and feature operations

### Attributes in geometry check output

*Source: `3.12.1`.*

Use `gdal vector check-geometry --include-field` to carry an input attribute into the diagnostic output.

```sh
gdal vector check-geometry --include-field=parcel_id parcels.gpkg errors.gpkg
```

### BAG tracking lists as vector data

*Source: `gdal-3.11.0-past-releases-part-002`.*

Starting in GDAL 3.2, the BAG driver exposes a product's tracking list through OGR. Run `ogrinfo survey.bag` to inspect it.

### Bounding-box SQL filters without a spatial index

*Source: `gdal-3.12.0-past-releases-part-002`.*

GDAL 3.7 adds `ST_EnvIntersects()` to GeoPackage SQL for testing whether a geometry envelope intersects a query rectangle, including on tables without a spatial index.

### Case-insensitive LIKE in legacy OGR SQL

*Source: `migration-guide`.*

Set `OGR_SQL_LIKE_AS_ILIKE=YES` in GDAL 3.1 to preserve case-insensitive matching in existing `LIKE` queries. Use `ILIKE` to request case-insensitive matching in an individual expression.

### Case-sensitive OGR SQL patterns

*Source: `gdal-3.10.2-past-releases-part-003`.*

OGR SQL `LIKE` becomes case-sensitive in GDAL 3.1. A filter such as `name LIKE 'Main%'` selects `Main Street` and excludes `main street`.

### Clearing feature IDs before a vector write

*Source: `gdal-3.12.0-past-releases-part-001`.*

GDAL 3.12.0 adds `gdal vector edit --unset-fid`. Use it before a write step when the destination should assign its own feature IDs.

```sh
gdal vector pipeline read input.gpkg '!' edit --unset-fid '!' write output.gpkg
```

### Clipping curve layers

*Source: `3.13.2`.*

`gdal vector clip` accepts input layers with curve geometry types.

### Closed polygon rings after polar reprojection

*Source: `3.12.4`.*

`OGRGeometryFactory::transformWithOptions()` closes polygon rings created during polar reprojection, as required for compatibility with GEOS 3.15.

### Compact Z and ZM WKT tokens

*Source: `gdal-3.11.4-past-releases-part-001`.*

From GDAL 3.9.2, OGR accepts WKT point type tokens written as `PointZ` and `PointZM`, such as `ogr.CreateGeometryFromWkt("PointZM (1 2 3 4)")`.

### Concatenating more than 1,000 vector files

*Source: `3.11.4`.*

`gdal vector concat` accepts more than 1,000 input files in one invocation.

### Converting vector timestamps to a target timezone

*Source: `gdal-3.11.0-past-releases-part-001`.*

GDAL 3.7 adds `ogr2ogr -dateTimeTo` to convert date-time attributes during translation. For example, use `ogr2ogr -dateTimeTo UTC utc.gpkg observations.gpkg` to normalize timestamps.

### Copying vector relationships

*Source: `gdal-3.11.0-past-releases-part-001`.*

In GDAL 3.11, `ogr2ogr` transfers dataset relationships to the destination when possible. For example, a conversion that copies related tables between compatible datasets can carry their relationship definitions along with the layers.

### Date lists in OGR SQL filters

*Source: `gdal-3.11.2-past-releases-part-002`.*

GDAL 3.4 supports ISO 8601 date literals in `IN` expressions in the OGR SQL dialect. For example, filter a date field with `WHERE inspected_on IN ('2024-01-01', '2024-02-01')`.

### Declared geometry types in vector output

*Source: `gdal-3.13.0-past-releases-part-001`.*

In GDAL 3.13.0, `gdal vector buffer` declares a `MultiPolygon` geometry field and `gdal vector check-geometry` declares a `MultiPoint` output layer.

### Directory-backed vector layers

*Source: `3.13.0`.*

Check `GDAL_DCAP_MULTIPLE_VECTOR_LAYERS_IN_DIRECTORY` to discover support for multiple vector layers in a directory dataset. Shapefile, MapInfo, CSV, FlatGeobuf, and MiraMon vector advertise the capability.

### Discovering and editing table relationships

*Source: `gdal-3.10.2-past-releases-part-002`.*

GDAL 3.6 exposes table relationships through `Dataset.GetRelationshipNames()` and `Dataset.GetRelationship(name)` in drivers including OpenFileGDB, PGeo, and GeoPackage. OpenFileGDB also supports creating, updating, and deleting relationships through the dataset API.

### Discovering field domains in datasets and drivers

*Source: `gdal-3.13.0-past-releases-part-003`.*

GDAL 3.5 adds `ds.GetFieldDomainNames()` for enumerating the domains in OpenFileGDB, FileGDB, and GeoPackage datasets. Query the driver metadata items `DCAP_FIELD_DOMAINS` and `DMD_CREATION_FIELD_DOMAIN_TYPES` to discover field-domain support and the domain types the driver can create.

### Discovering supported vector SQL dialects

*Source: `gdal-3.13.0-past-releases-part-002`.*

In GDAL 3.6, query a driver's `GDAL_DMD_SUPPORTED_SQL_DIALECTS` metadata item to discover its advertised dialects before choosing one for `ExecuteSQL()`.

### Ellipsoidal measurements in vector SQL

*Source: `gdal-3.10.2-past-releases-part-001`.*

For data in a geographic CRS, use `ST_Area(geom, 1)` in the SQLite dialect for ellipsoidal area. The SQLite and GeoPackage SQL paths also accept `ST_Length(geom, 1)` for ellipsoidal length in 3.10.

### Enumerating geometry types in mixed layers

*Source: `gdal-3.12.0-past-releases-part-002`.*

GDAL 3.6 adds `OGRLayer::GetGeometryTypes()` to inspect the geometry types present in a layer’s features. Use it when `GetGeomType()` reports `wkbUnknown` and the actual types matter to the caller.

### Filtering out invalid input geometries

*Source: `gdal-3.11.4-past-releases-part-001`.*

Use `ogr2ogr -skipinvalid clean.gpkg input.gpkg` in GDAL 3.10 to omit features with invalid Simple Features geometries. An invalid WKT geometry supplied to `-clipsrc` or `-clipdst` is an error.

### Filters in vector limit

*Source: `3.13.2`.*

`gdal vector limit` honors feature filters when selecting the limited result set.

### Fractional seconds in OGR date parsing

*Source: `3.11.2`.*

`OGRParseDate()` parses a seconds value of `59.999999` as `59.999`, keeping it within the same minute.

### Geometry field definition changes

*Source: `gdal-3.10.2-past-releases-part-002`.*

In GDAL 3.6, use `OGRLayer::AlterGeomFieldDefn()` or `OGR_L_AlterGeomFieldDefn()` to change geometry field definitions. Check `GDAL_DMD_ALTER_GEOM_FIELD_DEFN_FLAGS` for the changes the driver advertises.

### Geometry types in OGR VRT source regions

*Source: `3.10.1`.*

`<SrcRegion>` under `<OGRVRTLayer>` accepts any geometry type supported by `SetSpatialFilter()`, such as `<SrcRegion>LINESTRING (0 0, 10 10)</SrcRegion>`. The `clip` attribute again clips features to the region.

### Geometry validity and hulls

*Source: `3.13.0`.*

Pass a `std::string*` to `OGRGeometry::IsValid()` to retrieve the invalidity reason, or use `OGR_G_GetInvalidityReason()` in C or its SWIG binding. `OGRGeometry::ConcaveHullByPolygons()` is also available in C and SWIG.

### Hidden feature styles in OGRSQL

*Source: `gdal-3.10.2-past-releases-part-001`.*

Use `OGR_STYLE HIDDEN` to assign a feature style while omitting its text from the output fields. For example, `SELECT id, 'PEN(c:#ff0000)' AS OGR_STYLE HIDDEN FROM roads` styles each result feature.

### Identifier laundering on vector export

*Source: `gdal-3.11.1-past-releases-part-001`.*

GDAL 3.9 adds `LAUNDER=YES` for opting into GeoPackage layer and field name normalization, as in `ogr2ogr -lco LAUNDER=YES output.gpkg input.shp`. PostgreSQL and PGDump add `LAUNDER_ASCII=YES` for ASCII name laundering.

### In-memory vector datasets

*Source: `3.11.0`.*

`Memory` is a deprecated alias for `MEM`, which now supports vector, raster, and multidimensional datasets. In Python, create an in-memory vector dataset with `gdal.GetDriverByName("MEM").CreateVector("")`.

### In-memory vector relationships

*Source: `gdal-3.13.0-past-releases-part-001`.*

The MEM driver in GDAL 3.13.0 supports adding, updating, and deleting dataset relationships. The bindings expose the corresponding dataset capability constants `ODsCAddRelationship`, `ODsCUpdateRelationship`, and `ODsCDeleteRelationship`.

### Inspecting private vector layers

*Source: `gdal-3.11.2-past-releases-part-002`.*

GDAL 3.4 adds `GDALDataset::IsLayerPrivate()` to identify private layers by index. Use `ogrinfo -oo LIST_ALL_TABLES=YES data.gdb` to include internal tables in OpenFileGDB. The ODBC and PGeo drivers also accept `LIST_ALL_TABLES`.

### Inspecting three-dimensional vector bounds

*Source: `gdal-3.11.1-past-releases-part-001`.*

GDAL 3.9 exposes 3D layer bounds through `OGRLayer::GetExtent3D()`. Run `ogrinfo -al -so -extent3D buildings.gpkg` to inspect the Z range along with the horizontal bounds.

### Interleaved writes to vector tile layers

*Source: `gdal-3.13.0-past-releases-part-001`.*

GDAL 3.13.0 lets callers discover support for interleaving feature writes across layers in MVT, PMTiles, and MBTiles by testing the output dataset's `ODsCRandomLayerWrite` capability.

### Invalid clipping geometry after reprojection

*Source: `gdal-3.13.0-past-releases-part-001`.*

In GDAL 3.13.0, `gdal vector clip` fails if the clipping geometry becomes invalid during reprojection.

### Keeping geometry while dropping all attributes

*Source: `gdal-3.11.3-past-releases-part-001`.*

From GDAL 3.7.3, pass `-select ''` to `ogr2ogr` or `selectFields=[]` to `gdal.VectorTranslate()` to copy features with no source attribute fields. For example, run `ogr2ogr -select '' geometry.gpkg source.gpkg`.

### Layer metadata on copies

*Source: `gdal-3.11.2-past-releases-part-002`.*

From GDAL 3.7, `CopyLayer()` copies source layer metadata by default. To suppress that copy, call `dst.CopyLayer(src_layer, "parcels", ["COPY_MD=NO"])`.

### Leap seconds in date parsing

*Source: `3.11.5`.*

`OGRParseDate()` accepts timestamps with a leap second, such as `2016-12-31T23:59:60Z`.

### Linearizing and promoting vector geometries

*Source: `gdal-3.10.2-past-releases-part-003`.*

GDAL 3.1 lets one `ogr2ogr` run linearize curves and promote single geometries to multi-geometries. Use `ogr2ogr linear.gpkg source.gpkg -nlt CONVERT_TO_LINEAR -nlt PROMOTE_TO_MULTI`.

### Literal backslashes in OGR SQL

*Source: `gdal-3.11.2-past-releases-part-001`.*

From GDAL 3.9.2, OGR SQL treats a backslash inside a single-quoted string as an ordinary character. Use `WHERE path = 'C:\data\roads.shp'` to match that path with the backslashes as written.

### Lower-dimensional results of vector clipping

*Source: `gdal-3.11.1-past-releases-part-002`.*

In GDAL 3.6.1, `ogr2ogr -clipsrc` and `-clipdst` discard intersections whose dimension is lower than the target layer's geometry type. A polygon that only touches the clip polygon along an edge is dropped when writing to a polygon layer.

### Mapbox Vector Tile configuration files

*Source: `gdal-3.11.2-past-releases-part-003`.*

Since GDAL 3.1, the MVT dataset creation option `CONF` accepts a file path for the layer configuration. For example, pass `-dsco CONF=layers.json` to `ogr2ogr -f MVT` when creating a tileset.

### Measured geometries exported to GEOS

*Source: `gdal-3.12.0-past-releases-part-001`.*

From GDAL 3.8.0, `exportToGEOS()` preserves the M coordinate when built with GEOS 3.12 or later.

### Multipart features after vector clipping

*Source: `gdal-3.12.0-past-releases-part-001`.*

In GDAL 3.12.0, `gdal vector clip` keeps the clipped parts together when the input feature is multipart.

### Multipart output from structure-based geometry repair

*Source: `gdal-3.11.5-past-releases-part-001`.*

Starting in GDAL 3.10, `geom.MakeValid(["METHOD=STRUCTURE"])` preserves the multipolygon type when the repair yields a single polygon from a multipolygon input.

### Multipart output when wrapping the dateline

*Source: `gdal-3.11.5-past-releases-part-001`.*

In GDAL 3.10, `OGRGeometryFactory::transformWithOptions()` with `WRAPDATELINE=YES` returns a multipolygon for a multipolygon input, including when the result contains just one polygon.

### Multipolygon source regions in the OGR VRT schema

*Source: `3.11.1`.*

The `ogrvrt.xsd` schema accepts `MULTIPOLYGON` geometry in `<SrcRegion>`, so OGR VRTs with these regions pass schema validation.

### Multipolygons built from edges

*Source: `3.11.5`.*

`OGRBuildPolygonFromEdges()` can return a `MULTIPOLYGON` when the edges form multiple polygons. Code consuming the result needs to handle both `POLYGON` and `MULTIPOLYGON`, including for geometries read from DXF `HATCH` entities.

### NULLs in OGR SQL filters

*Source: `migration-guide`.*

In GDAL 3.10, `NOT IN` and `NOT LIKE` propagate NULL, so a `WHERE` filter using either predicate excludes rows where the tested field is NULL. To preserve the previous selection, use `WHERE foo IS NULL OR foo NOT IN ('bar')` or `WHERE foo IS NULL OR foo NOT LIKE 'bar'`.

### OGRSQL wildcard exclusions

*Source: `gdal-3.10.2-past-releases-part-001`.*

Use `SELECT * EXCLUDE (internal_id, source_path) FROM parcels` to keep all other fields without enumerating the schema.

### Planar perimeter of polygons

*Source: `gdal-3.11.2-past-releases-part-001`.*

In GDAL 3.10, `OGR_G_GetLength()` accepts surfaces. The returned perimeter includes both the exterior and interior rings.

### Polygon coverage operations

*Source: `3.12.0`.*

Use `gdal vector check-coverage` to check a polygon coverage, `clean-coverage` to repair it, and `simplify-coverage` to simplify shared boundaries consistently across features.

### Recalculating bounds after vector filtering

*Source: `gdal-3.13.2-past-releases-part-001`.*

GDAL 3.13 adds `--update-extent` to `gdal vector filter`. Use `gdal vector filter --where "status = 'active'" --update-extent parcels.gpkg active.gpkg` to calculate the extent from the retained features.

### Renaming vector layers in place

*Source: `gdal-3.13.0-past-releases-part-003`.*

GDAL 3.5 adds layer renaming to the GeoPackage, PostgreSQL, FileGDB, and Shapefile drivers. On a layer opened for update, call `layer.Rename("roads_2020")`.

### Repairing 3D geometries

*Source: `3.12.1`.*

`gdal vector make-valid` applies repairs to geometries with Z coordinates.

### Replacing a vector SQL result layer

*Source: `gdal-3.12.1-past-releases-part-001`.*

GDAL 3.12.1 fixes `gdal vector sql --overwrite-layer` for writing query results over an existing layer. For example, run `gdal vector sql --overwrite-layer --output-layer=selection --sql="SELECT * FROM parcels" source.gpkg target.gpkg` to replace `selection` in the target GeoPackage.

### Reprojecting polar geometries to geographic coordinates

*Source: `3.11.5`.*

Geometry reprojection from a polar CRS to a geographic CRS is corrected in the vector core and in `gdal vector reproject`.

### Resolving coded field domains during export

*Source: `gdal-3.11.1-past-releases-part-002`.*

GDAL 3.3 can propagate field domains during `ogr2ogr` translation. Inspect a domain with `ogrinfo input.gpkg -fielddomain status_codes`, or use `ogr2ogr -resolveDomains out.gpkg input.gpkg` to include readable descriptions alongside coded values.

### Reversing points in OGR curves

*Source: `gdal-3.12.0-past-releases-part-001`.*

GDAL 3.10.0 adds `OGRCurve::reversePoints()` and deprecates `OGRLinearRing::reverseWindingOrder()`. Call `reversePoints()` on the ring when migrating the older call.

### Rolling back vector schema changes

*Source: `gdal-3.11.1-past-releases-part-001`.*

In GDAL 3.11, rolling back a transaction in the GeoPackage or SQLite driver restores the layer's in-memory field definitions along with the database schema. Inspect the layer definition after `ROLLBACK` to see the restored fields.

### Sampling rasters at vector positions

*Source: `3.13.0`.*

`gdal raster pixel-info` accepts `--position-dataset`, `--layer`, `--include-field`, and `--output` to sample at vector positions and carry selected attributes into the output. Use `--promote-pixel-value-to-z` to put the sampled value in the output geometry's Z coordinate. This command can also run in a pipeline.

### Schema overrides by layer pattern and field type

*Source: `3.12.0`.*

In `OGR_SCHEMA`, use `*` as the layer name to apply a patch across layers. Use `srcType` or `srcSubType` to match fields by their source type or subtype in place of a field name.

### Schema overrides on vector open

*Source: `3.11.0`.*

Use the `OGR_SCHEMA` open option to override the detected schema when opening a dataset through the CSV, GML, or SQLite driver.

### Single and multipart geometry handling on write

*Source: `gdal-3.12.1-past-releases-part-002`.*

GDAL 3.6 exposes `DMD_GEOMETRY_FLAGS` in vector driver metadata. Check its space-separated flags for `EquatesMultiAndSingleLineStringDuringWrite` or `EquatesMultiAndSinglePolygonDuringWrite` before relying on a driver to distinguish the corresponding single and multipart types on output.

### Spatial filters in OGRSQL aggregates

*Source: `3.12.3`.*

OGRSQL applies the spatial filter passed to `ExecuteSQL()` when computing aggregate results such as `COUNT(*)`.

### Statistical aggregates in vector SQL

*Source: `gdal-3.10.2-past-releases-part-001`.*

OGRSQL and the SQLite dialect support `STDDEV_POP()` and `STDDEV_SAMP()`. The SQLite dialect also supports `MEDIAN`, `PERCENTILE`, `PERCENTILE_CONT`, and `MODE`, for example `SELECT MEDIAN(elevation) FROM samples`.

### Strict and lax OGR time parsing

*Source: `gdal-3.11.5-past-releases-part-001`.*

GDAL 3.8 restricts strict `OGRParseDate()` time parsing to `HH:MM:SS` with optional fractional seconds. GDAL 3.8.1 adds `OGRPARSEDATE_OPTION_LAX`, which the GeoPackage reader uses.

### String extrema in OGR SQL

*Source: `gdal-3.12.1-past-releases-part-002`.*

GDAL 3.8 accepts string fields in `MIN()` and `MAX()` in the OGR SQL dialect. For example, run `ogrinfo parcels.gpkg -dialect OGRSQL -sql 'SELECT MIN(name), MAX(name) FROM parcels'`.

### Unique vector fields

*Source: `gdal-3.11.2-past-releases-part-003`.*

GDAL 3.2 adds uniqueness to OGR field definitions. Call `field.SetUnique(True)` before `layer.CreateField(field)` to request the constraint in a supporting driver such as GeoPackage or PostgreSQL.

### Updating selected feature fields

*Source: `gdal-3.11.0-past-releases-part-001`.*

GDAL 3.7 adds `OGRLayer::UpdateFeature()` and `OGR_L_UpdateFeature()`, with initial support in Memory, GeoPackage, MongoDBv3, and PostgreSQL. Pass a feature with its existing FID and the indices to update, as in `layer->UpdateFeature(feature, 1, &fieldIndex, 0, nullptr, false)` for a single attribute.

### Updating vector field comments and aliases

*Source: `gdal-3.11.2-past-releases-part-002`.*

GDAL 3.7 adds `OGRFieldDefn::GetComment()` and `SetComment()`. When calling `OGR_L_AlterFieldDefn()` on a driver that supports the change, pass `ALTER_COMMENT_FLAG` to persist a comment or `ALTER_ALTERNATIVE_NAME_FLAG` to persist an alias.

### Updating vector output

*Source: `3.12.0`.*

`gdal vector convert` can open existing output for update with output open options. Both `gdal vector convert` and the pipeline `write` step accept `--upsert` and `--skip-errors`.

### UTF-8 matching in OGR SQL

*Source: `gdal-3.11.3-past-releases-part-001`.*

GDAL 3.9 supports UTF-8 in OGR SQL `LIKE` and `ILIKE` on layers that advertise `OLCStringsAsUTF8`. For example, use `SELECT * FROM cities WHERE name ILIKE 'münch%'` on a layer with that capability.

### Vector algorithm output

*Source: `3.13.0`.*

Vector algorithms propagate dataset-level field domains, relationships, and metadata. In pipelines, `vector edit` accepts `--output-layer`, `raster as-features` accepts `--layer-name`, and `vector select --output-layer` requires a single matched layer. Use `gdal vector pipeline --no-create-empty-layers` to omit empty output layers.

### Vector conversion failures

*Source: `3.13.0`.*

`ogr2ogr` fails if it cannot create an output field unless error skipping is enabled. Both `ogr2ogr` and `gdal vector convert` warn when the output driver lacks support for curve, Z, or M geometries, unless quiet mode is enabled.

### Vector coordinate precision in conversion

*Source: `gdal-3.10.2-past-releases-part-001`.*

`ogr2ogr` propagates source coordinate precision by default and supports separate XY, Z, and M tolerances. For example, `ogr2ogr -xyRes 0.01 output.gpkg input.gpkg` sets XY resolution in the CRS units. Use `-unsetCoordPrecision` to suppress propagation.

### Vector cursors stay at end of layer

*Source: `gdal-3.11.2-past-releases-part-003`.*

From GDAL 3.2, sequential reads in GeoPackage, SQLite, PCIDSK, MSSQLSpatial, and MySQL stay at end of layer after `GetNextFeature()` returns null. Call `ResetReading()` explicitly to start another pass.

### Vector feature cursors after failed seeks

*Source: `3.12.0`.*

After `OGRLayer::SetNextByIndex()` fails on an invalid index with `OGRERR_NON_EXISTING_FEATURE`, subsequent `GetNextFeature()` calls return null.

### Vector format compatibility

*Source: `3.13.0`.*

The TIGER and UK. NTF drivers are available again, and the ILI2 driver supports INTERLIS 2.4. The Shapefile driver reads long field names and field aliases from `.shp.xml` sidecars. The ESRIJSON open option `HTTP_METHOD=AUTO|GET|POST` controls how it requests a service URL.
