# Vector and database workflows

## Contents

- [SQL, schemas, fields, and feature access](#sql-schemas-fields-and-feature-access)
- [Geometry processing and conversion](#geometry-processing-and-conversion)
- [Arrow, Parquet, and ADBC](#arrow-parquet-and-adbc)
- [GeoPackage and SQLite](#geopackage-and-sqlite)
- [PostgreSQL and PostGIS](#postgresql-and-postgis)
- [File and personal geodatabases](#file-and-personal-geodatabases)
- [JSON, GeoJSON, and JSON-FG](#json-geojson-and-json-fg)
- [GML, GMLAS, NAS, and AIXM](#gml-gmlas-nas-and-aixm)
- [CSV and spreadsheets](#csv-and-spreadsheets)
- [Shapefile, FlatGeobuf, and OGR VRT](#shapefile-flatgeobuf-and-ogr-vrt)
- [CAD, MapInfo, and MiraMon](#cad-mapinfo-and-miramon)
- [Vector tiles, KML, MapML, and OSM](#vector-tiles-kml-mapml-and-osm)
- [Web services and other vector drivers](#web-services-and-other-vector-drivers)

## SQL, schemas, fields, and feature access

### Boolean strings in OGR fields

When setting a Boolean field through the string overload of `OGRFeature::SetField()` in GDAL 3.7, `0`, `false`, `off`, and `no` map to false, while `1`, `true`, `on`, and `yes` map to true.

### Bounding-box SQL filters without a spatial index

GDAL 3.7 adds `ST_EnvIntersects()` to GeoPackage SQL for testing whether a geometry envelope intersects a query rectangle, including on tables without a spatial index.

### Date lists in OGR SQL filters

GDAL 3.4 supports ISO 8601 date literals in `IN` expressions in the OGR SQL dialect. For example, filter a date field with `WHERE inspected_on IN ('2024-01-01', '2024-02-01')`.

### Full list values from OGR string access

GDAL 3.2 removes the 80-character limit from `OGRFeature::GetFieldAsString()` when formatting string, integer, or real lists. Callers can use the full formatted value when serializing these fields.

### In-memory vector relationships

The MEM driver in GDAL 3.13.0 supports adding, updating, and deleting dataset relationships. The bindings expose the corresponding dataset capability constants `ODsCAddRelationship`, `ODsCUpdateRelationship`, and `ODsCDeleteRelationship`.

### Layer metadata on copies

From GDAL 3.7, `CopyLayer()` copies source layer metadata by default. To suppress that copy, call `dst.CopyLayer(src_layer, "parcels", ["COPY_MD=NO"])`.

### List fields in formats with JSON but no lists

With GDAL 3.6.4, `ogr2ogr` automatically converts list fields to `String(JSON)` when the destination supports that subtype but lacks native list fields.

### Literal backslashes in OGR SQL

From GDAL 3.9.2, OGR SQL treats a backslash inside a single-quoted string as an ordinary character. Use `WHERE path = 'C:\data\roads.shp'` to match that path with the backslashes as written.

### Preserving GlobalIDs on feature updates

From GDAL 3.7.1, OpenFileGDB can update a record without regenerating its existing `GlobalID`. Keep that field intact on a feature passed to `SetFeature()` when external records reference its identifier.

### Preserving leading zeroes in value type detection

In GDAL 3.9.3, `CPLGetValueType()` classifies values such as `01` as strings, preserving their leading zeroes when callers use the detected type to parse the value.

### Schema overrides by layer pattern and field type (3.12.0)

In `OGR_SCHEMA`, use `*` as the layer name to apply a patch across layers. Use `srcType` or `srcSubType` to match fields by their source type or subtype in place of a field name.

### Schema overrides on vector open (3.11.0)

Use the `OGR_SCHEMA` open option to override the detected schema when opening a dataset through the CSV, GML, or SQLite driver.

### Spatial filters in OGRSQL aggregates (3.12.3)

OGRSQL applies the spatial filter passed to `ExecuteSQL()` when computing aggregate results such as `COUNT(*)`.

### String extrema in OGR SQL

GDAL 3.8 accepts string fields in `MIN()` and `MAX()` in the OGR SQL dialect. For example, run `ogrinfo parcels.gpkg -dialect OGRSQL -sql 'SELECT MIN(name), MAX(name) FROM parcels'`.

### Updating vector field comments and aliases

GDAL 3.7 adds `OGRFieldDefn::GetComment()` and `SetComment()`. When calling `OGR_L_AlterFieldDefn()` on a driver that supports the change, pass `ALTER_COMMENT_FLAG` to persist a comment or `ALTER_ALTERNATIVE_NAME_FLAG` to persist an alias.

## Geometry processing and conversion

### Polygon coverage operations (3.12.0)

Use `gdal vector check-coverage` to check a polygon coverage, `clean-coverage` to repair it, and `simplify-coverage` to simplify shared boundaries consistently across features.

## Arrow, Parquet, and ADBC

### ADBC vector sources (3.11.0)

The read-only Arrow Database Connectivity driver can open DuckDB and Parquet datasets when `libduckdb` is installed.

### Arrow access to VSI filesystems

GDAL 3.10 adds an Arrow filesystem adapter when built with libarrow 16 or newer. It lets Arrow-backed operations use paths managed by GDAL VSI, including object storage paths.

### Arrow and Parquet lists as JSON strings (3.12.1)

Pass the `LISTS_AS_STRING_JSON=YES` open option to expose list columns as JSON strings in the Arrow and Parquet drivers.

```sh
ogrinfo -al -so -oo LISTS_AS_STRING_JSON=YES data.parquet
```

### Arrow cursor position

`GetArrowStream()` starts at the layer's current read position and resets reading at the end. Call `SetNextByIndex()` before getting the stream to start at a chosen feature.

### Arrow field types and GeoParquet output (3.13.0)

OGR accepts Arrow string-view fields in `CreateFieldFromArrow()` and `WriteArrowBatch()`. The Arrow and Parquet drivers support the Timestamp With Offset extension and the layer creation option `TIMESTAMP_WITH_OFFSET`. GeoParquet uses the layer creation option `COVERING_BBOX_NAME` to name its covering bounding box column.

### Arrow validity buffers for arrays with no nulls (3.12.4)

OGR Arrow arrays with `null_count == 0` now have validity buffers that conform to the Arrow C Data Interface specification.

### Attribute projection and filtering in Parquet Dataset mode

GDAL 3.10 implements `SetIgnoredFields()` and `SetAttributeFilter()` for Parquet layers opened in Dataset mode, including multifile datasets. Apply the projection and filter on the layer before iterating its features.

### BigQuery through ADBC (3.12.0)

GDAL's ADBC vector driver can open BigQuery data when the BigQuery ADBC driver is installed.

### Date-time strings in Arrow streams (3.11.0)

Pass `DATETIME_AS_STRING=YES` to `OGRLayer::GetArrowStream()` to request date-time strings. `ogr2ogr` uses this option on the Arrow path from GeoPackage and FlatGeobuf to preserve the source time zone.

### DuckDB 1.5 through ADBC (3.12.3)

The ADBC vector driver supports DuckDB 1.5.

### DuckDB without an ADBC driver manager

In GDAL 3.12.0 the ADBC driver can load DuckDB directly in builds where `OGR_ADBC_HAS_DRIVER_MANAGER` is disabled.

### Feather CRS without dataset-level geo metadata

The GDAL 3.12.0 Arrow/Feather driver can recover a geometry column's CRS from the `geoarrow.wkb` extension even when the file has no `geo` metadata.

### Filters on Hive-partitioned Parquet (3.12.2)

The Parquet driver applies filters correctly to Hive-partitioned datasets.

### Flushing Arrow and Parquet output (3.11.4)

Arrow and Parquet output datasets flush on `Close()`. Deleting the dataset also flushes the output because its destructor calls `Close()`.

### GeoArrow geometry metadata

GDAL 3.8 lets callers request GeoArrow geometry metadata on a layer's Arrow stream. In Python, use `layer.GetArrowStream(options=["GEOMETRY_METADATA_ENCODING=GEOARROW"])`.

### GeoArrow Parquet without GeoParquet metadata (3.12.2)

The Parquet driver can open GeoArrow-encoded files without GeoParquet metadata without conflicting with the `geoarrow.pyarrow` module.

### GeoParquet 1.1 spatial filtering

The Parquet driver reads and writes GeoParquet 1.1 `covering.bbox` struct columns for spatial filtering. Use `ogr2ogr -f Parquet -lco SORT_BY_BBOX=YES output.parquet input.gpkg` to spatially sort features at creation.

### GeoParquet version on output

From GDAL 3.9.1, the Parquet driver writes `1.1.0` in the GeoParquet version metadata.

### Ignoring Parquet fields with nested lists (3.12.1)

`SetIgnoredFields()` works on Parquet files with fields containing lists of structures.

### Implicit CRS in GeoParquet 1.1

With libarrow 21 or newer, the GDAL 3.13.0 Parquet driver recognizes the implicit CRS of GeoParquet 1.1 files that declare the `geoarrow.wkb` extension.

### Missing DuckDB databases through ADBC (3.11.5)

The ADBC driver reports an error when asked to open a nonexistent DuckDB database.

### Parquet `LargeList` fields (3.12.4)

The Parquet driver can read columns represented as Arrow `LargeList` values.

### Parquet column names at different nesting levels (3.13.1)

Parquet's `SetIgnoredFields()` works when a top-level column and a nested column share a name.

### Parquet dataset creation option metadata (3.13.1)

The Parquet driver exposes an explicit empty dataset creation option list in `GDAL_DMD_CREATIONOPTIONLIST`.

### Parquet Dataset mode for one file

In GDAL 3.9.0, use `ogrinfo -al -so 'PARQUET:tiles.parquet'` to open a single file through the Parquet Dataset API.

### Parquet updates and native geometry (3.12.0)

The Parquet driver supports opening datasets for update and adds the `COMPRESSION_LEVEL` layer creation option. With libarrow 21 or later it can read and write the Parquet `GEOMETRY` type.

### Partitioned Parquet in public blob containers (3.10.1)

The Parquet driver can read partitioned datasets in public Azure Blob Storage containers through the `/vsicurl/` filesystem.

### Plain Parquet with a geometry column

Use `GEOM_POSSIBLE_NAMES` and `CRS` to open a Parquet file whose geometry column and CRS are missing from GeoParquet dataset metadata. For example, use `ogrinfo -al -so -oo GEOM_POSSIBLE_NAMES=geom -oo CRS=EPSG:4326 data.parquet` for a file with WKB in the `geom` column.

### Rejecting lossy Arrow field conversions

`WriteArrowBatch()` accepts conversions among 32-bit integer, 64-bit integer, and real fields. Pass `IF_FIELD_NOT_PRESERVED=ERROR` to report lossy conversions as errors.

### Reprojection on the Arrow path (3.10.1)

`GetArrowStream()` on a warped layer returns reprojected geometry. The optimized `ogr2ogr -t_srs` path to Parquet works with GeoPackage, FlatGeobuf, and Parquet sources, and the Arrow path supports explicit `-ct` transformations.

### Spatial filters on Arrow streams

From GDAL 3.8, the FlatGeobuf, GeoPackage, and TileDB drivers apply the full geometry intersection when reading Arrow batches with a spatial filter. Set the filter on the layer before requesting its Arrow stream.

### StringView and BinaryView columns in Arrow

In GDAL 3.10, support for reading `StringView` and `BinaryView` columns is specific to the Arrow driver.

### Timezone metadata in Arrow streams

The generic OGR Arrow stream in GDAL 3.8 accepts the `TIMEZONE` option. For example, use `layer.GetArrowStream(options=["TIMEZONE=UTC"])` to request UTC timestamp metadata.

### Writing Arrow JSON extension fields

GDAL 3.10 adds write support for the `arrow.json` extension type in the Arrow and Parquet drivers and in generic Arrow writes.

## GeoPackage and SQLite

### Assigning an SRID in GeoPackage SQL

GDAL 3.7 exposes `SetSRID()` in the GeoPackage SQL dialect. Use `SELECT SetSRID(geom, 4326) FROM parcels` to label geometries whose coordinates are already in EPSG:4326.

### Column changes through GeoPackage SQL

In GDAL 3.5, the GeoPackage driver handles `ALTER TABLE ... RENAME COLUMN` and `ALTER TABLE ... DROP COLUMN` through its layer schema operations. For example, on an update-open GeoPackage, call `ds.ExecuteSQL("ALTER TABLE roads RENAME COLUMN old_name TO road_name")`.

### Computed geometry columns in GeoPackage views

GDAL 3.7.1 recognizes view geometries computed with SpatiaLite SQL functions and defines the `gdal_spatialite_computed_geom_column` extension for those columns.

### Copying vector datasets to GeoPackage (3.10.1)

The GeoPackage driver's `CreateCopy()` accepts vector datasets, such as a source opened with `gdal.OpenEx("roads.fgb", gdal.OF_VECTOR)`.

### Creating GeoPackage 1.4 spatial indexes

GDAL 3.7.1 introduces the GeoPackage 1.4 RTree triggers. Select that version explicitly with `ogr2ogr -f GPKG -dsco VERSION=1.4 output.gpkg input.geojson`.

### Discarding excess GeoPackage coordinate bits

GDAL 3.9 can zero least-significant coordinate bits when a geometry field has declared precision. For example, run `ogr2ogr -f GPKG -xyRes 0.01 -lco DISCARD_COORD_LSB=YES parcels.gpkg source.gpkg` to store coordinates at the requested precision and improve compressibility.

### Editing GeoPackage views through triggers

GDAL 3.8.1 fixes `SetFeature()`, `UpdateFeature()`, and `DeleteFeature()` on GeoPackage views with `INSTEAD OF` triggers. The triggers can apply edits made through the view layer to the underlying tables.

### Generated columns in GeoPackage

The GDAL 3.6.1 GeoPackage driver supports reading tables with SQLite generated columns.

### Geometry repair in the SQLite dialect

GDAL 3.1 supplies `ST_MakeValid()` through OGR when SpatiaLite does not expose it, with GEOS 3.8 or later required for the OGR repair. For example, run `ogrinfo roads.gpkg -dialect SQLite -sql 'SELECT ST_MakeValid(geom) FROM roads'`.

### GeoPackage coordinate epoch extension

A GeoPackage that adds `epoch` to `gpkg_spatial_ref_sys` must declare the `gpkg_crs_wkt_1_1` extension. GDAL 3.4.2 updates its writer to use that extension.

### GeoPackage creation version (3.11.0)

New GeoPackages default to version 1.4. Set an explicit creation version when the output needs to work with software that requires an older GeoPackage version.

### GeoPackage date-time offsets

The GDAL 3.2 GeoPackage creation option `DATETIME_FORMAT` defaults to `WITH_TZ`, which preserves time-zone offsets. Use `ogr2ogr -dsco DATETIME_FORMAT=UTC output.gpkg input.gpkg` to normalize date-times to UTC.

### GeoPackage field domain changes (3.12.0)

Use `UpdateFieldDomain()` and `DeleteFieldDomain()` to modify or remove a field domain in an existing GeoPackage.

### GeoPackage foreign-key checks

The default for `OGR_GPKG_FOREIGN_KEY_CHECK` changes to `NO` in GDAL 3.1. Set `OGR_GPKG_FOREIGN_KEY_CHECK=YES` when a workflow requires the driver to check foreign keys.

### GeoPackage relationship mapping tables

When `AddRelationship()` creates a GeoPackage mapping table in GDAL 3.13.0, the table is immediately available as an OGR layer on the open dataset.

### GeoPackage spatial reference IDs

GDAL 3.9 maps a null CRS to GeoPackage `srs_id=99999`. Use the `SRID` layer creation option to request a specific spatial reference ID.

### GeoPackage SQL fallback for CRS lookup

In GDAL 3.2, GeoPackage `ST_Transform()` tries an SRID as an EPSG code when it has no matching row in `gpkg_spatial_ref_sys`. For example, `SELECT ST_Transform(geom, 3857) FROM parcels` can target EPSG:3857 even if that SRID is absent from the table.

### GeoPackage system metadata tables at creation

GDAL 3.8 lets a writer request the GeoPackage system metadata tables at dataset creation. Use `ogr2ogr -f GPKG -dsco METADATA_TABLES=YES output.gpkg input.shp` when a downstream consumer expects those tables to exist.

### GeoPackage timestamp precision

Control the precision of date-time strings written to GeoPackage with the `DATETIME_PRECISION` layer creation option. For example, `ogr2ogr -lco DATETIME_PRECISION=SECOND output.gpkg input.gpkg` writes timestamps at second precision.

### GeoPackage version and nonspatial tables

GDAL 3.3 adds support for GeoPackage 1.3 while retaining 1.2 as the creation default. Use `ogr2ogr -dsco VERSION=1.3 output.gpkg input.gpkg` to select 1.3. The driver also drops creation support for legacy `data_type='aspatial'` tables.

### GeoPackage WKT extension on creation

GDAL 3.8 adds the `CRS_WKT_EXTENSION` dataset creation option. Run `ogr2ogr -f GPKG -dsco CRS_WKT_EXTENSION=YES parcels.gpkg source.shp` to force creation of the `definition_12_063` column.

### GeoPackage Z and M flags

The GDAL 3.9 GeoPackage writer updates the `z` and `m` flags in `gpkg_geometry_columns` when features with Z or M coordinates occur in a layer declared as 2D.

### Indexed feature reads in GeoPackage (3.10.3)

On a GeoPackage layer, call `GetNextFeature()` directly after `SetNextByIndex()`. The sequence works without calling `GetLayerDefn()` first.

### Loading SQLite extensions

The SQLite driver in GDAL 3.5 can load an extension specified by `OGR_SQLITE_LOAD_EXTENSIONS`. For example, run `ogrinfo --config OGR_SQLITE_LOAD_EXTENSIONS /path/to/extension.so input.sqlite`.

### Milliseconds in GeoPackage date-times

GDAL 3.3 always writes a milliseconds component in GeoPackage `DATETIME` fields, including when it is zero. Code that compares the stored text needs to account for the fractional seconds.

### Named feature IDs in the SQLite dialect

From GDAL 3.8, the SQLite dialect accepts a layer's declared FID column name as an alias for `ROWID`. For example, use `WHERE OBJECTID = 42` when the layer's FID column is named `OBJECTID`.

### NULL operands in SQLite REGEXP (3.11.4)

The SQLite driver's `REGEXP` returns `NULL` when either operand is `NULL`, matching SQLite's regular-expression extension.

### Read-only GeoPackage without locking

For a read-only GeoPackage open that must avoid SQLite file locks, use `ogrinfo -oo NOLOCK=YES input.gpkg`. GDAL 3.6.1 fixes that option for GeoPackages inside ZIP archives.

### Rebuilding affected GeoPackage spatial indexes

GDAL 3.6.0 can corrupt the spatial index when creating a GeoPackage layer with at least 100,000 features. Upgrade to 3.6.1 or later and regenerate an affected vector-only file with `ogr2ogr repaired.gpkg affected.gpkg`. If still generating files with 3.6.0, set `OGR_GPKG_ALLOW_THREADED_RTREE=NO` before creation.

### Repeated names in GeoPackage column metadata

GeoPackages created with GDAL 3.6.4 can have multiple rows with the same `name` in `gpkg_data_columns`. Use `table_name` and `column_name` together to identify a row.

### Sampling raster values from SQLite SQL

GDAL 3.7 exposes `gdal_get_pixel_value()` in the SQLite and GeoPackage drivers for querying raster samples from SQL. In 3.10, `gdal_get_pixel_value()` and `gdal_get_layer_pixel_value()` also accept an interpolation method.

### Secure deletion in GeoPackage and SQLite

In GDAL 3.10, the GeoPackage and SQLite drivers enable SQLite's `PRAGMA secure_delete=1` by default, so SQLite overwrites deleted row content in database pages.

### Spatial feature counts in GeoPackage

GDAL 3.8 makes GeoPackage `GetFeatureCount()` apply the full geometry intersection when a spatial filter is active. Features whose envelopes intersect the filter but whose geometries miss it are excluded from the count.

### Spatially filtered counts after GeoPackage inserts (3.12.3)

`GetFeatureCount()` with a spatial filter accounts for features inserted earlier in the current GeoPackage transaction.

### SQLite 3.49.1 with double-quoted strings disabled (3.10.3)

The OGR SQLite SQL dialect and the GeoPackage driver work with SQLite 3.49.1 built with `SQLITE_DQS=0`.

### SQLite spatial SQL (3.13.0)

The GeoPackage and SQLite SQL paths support `ST_Hilbert()` and reject multiple statements in a single execution. The SQLite dialect recognizes a `geom` or `geometry` result column as geometry when its first row is NULL.

### SQLite STRICT tables

Create a STRICT table with `ogr2ogr -f SQLite -lco STRICT=YES output.sqlite input.gpkg`. The option is available in GDAL 3.5 and requires SQLite 3.37 or newer.

### SQLite tables without rowids

Starting in GDAL 3.4, the SQLite vector driver can read tables declared `WITHOUT ROWID`.

### SQLite transaction and startup controls (3.11.0)

The SQLite driver supports `SAVEPOINT`. SQLite and GeoPackage run `PRELUDE_STATEMENTS` after driver initialization, including the loading of SpatiaLite.

### Zero feature IDs in GeoPackage

From GDAL 3.9, GeoPackage accepts an explicitly assigned feature ID of zero when creating a feature. In Python, call `feature.SetFID(0)` before `layer.CreateFeature(feature)`.

### Zipped GeoPackages

GDAL 3.7 reads and creates `.gpkg.zip` files directly. For example, use `ogr2ogr -f GPKG parcels.gpkg.zip parcels.shp` to create the archive and `ogrinfo parcels.gpkg.zip` to open it.

## PostgreSQL and PostGIS

### Conflict handling in PostgreSQL dumps

GDAL 3.12.0 adds `SKIP_CONFLICTS` to the PGDump driver. Use `ogr2ogr -f PGDump -lco SKIP_CONFLICTS=YES output.sql parcels.gpkg` to generate a dump whose inserts can skip conflicts.

### PostGIS extension in a separate schema

The GDAL 3.1 PostgreSQL vector driver supports installations where the PostGIS extension lives in a schema other than `public`.

### PostGIS geography in other geographic CRSs

From GDAL 3.4.2, the PostgreSQL driver accepts geographic CRSs other than EPSG:4326 with the layer creation option `GEOM_TYPE=geography`.

### PostGIS spatial filters (3.13.0)

`SetSpatialFilter()` uses full geometry intersection on PostGIS layers. Use the open option `SPATIAL_FILTER_INTERSECTION=LOCAL` or `SPATIAL_FILTER_INTERSECTION=SERVER` to choose where to evaluate it.

### PostgreSQL connection services

The PostgreSQL driver accepts named libpq services in GDAL 3.1. Use `ogrinfo PG:service=roads` for a configured service, or specify the service through the `SERVICE` open option.

### PostgreSQL connection-string quoting

In GDAL 3.2, the PostgreSQL driver applies libpq connection-string parsing rules to the GDAL parameters `schemas`, `active_schemas`, and `tables`. Use libpq quoting for values that contain spaces.

### PostgreSQL driver version floor

The GDAL 3.9 PostgreSQL driver drops support for PostgreSQL versions below 9 and PostGIS versions below 2. Upgrade servers below either version before moving clients to this driver.

### PostgreSQL dumps without a feature ID column

GDAL 3.7 lets the PGDump driver omit the feature ID column with an empty `FID` layer creation option. For example, run `ogr2ogr -f PGDUMP -lco FID= export.sql input.gpkg`. The driver also accepts `GEOM_COLUMN_POSITION` to control placement of the geometry column.

### PostgreSQL inserts that skip conflicts

Set `OGR_PG_SKIP_CONFLICTS=YES` to use `ON CONFLICT DO NOTHING` for PostgreSQL inserts. Use the insert path with `PG_USE_COPY=NO`, as in `ogr2ogr --config OGR_PG_SKIP_CONFLICTS=YES --config PG_USE_COPY=NO -append 'PG:dbname=gis' parcels.gpkg`.

### PostgreSQL layer metadata storage

The PostgreSQL driver stores GDAL layer metadata from multiple domains as XML in `ogr_system_tables.metadata`. Set `OGR_PG_ENABLE_METADATA=NO` to disable this metadata handling for connections that should avoid using the table.

### Restored PostgreSQL string field truncation (3.11.3)

The PostgreSQL driver again truncates string values to the declared field width when writing features. This restores behavior that regressed in GDAL 3.11.1.

### Skipping PostgreSQL views

Use the PostgreSQL open option `SKIP_VIEWS=YES` in place of the old `PG_SKIP_VIEWS` configuration setting, as in `ogrinfo -oo SKIP_VIEWS=YES 'PG:dbname=gis'`.

### UTF-8 identifiers in PostgreSQL outputs (3.11.1)

The PostgreSQL and PGDump drivers preserve character boundaries when truncating UTF-8 identifiers.

### Writing to PostgreSQL tables with generated columns

GDAL 3.2 accounts for generated columns in PostgreSQL 12 and later. The vector driver leaves them out of `INSERT`, `UPDATE`, and `COPY` writes so the server can compute their values.

### XYZM geometries in PostgreSQL dumps

GDAL 3.0 uses ISO WKT for the PGDump driver's `WRITE_EWKT_GEOM=YES` output, allowing geometries with both Z and M coordinates. For example, run `ogr2ogr -f PGDump -lco WRITE_EWKT_GEOM=YES export.sql source.gpkg`.

## File and personal geodatabases

### 64-bit ObjectIDs in OpenFileGDB

GDAL 3.10 adds partial read-only support for File Geodatabase tables with 64-bit ObjectIDs through OpenFileGDB. Workflows that need to edit such tables require a different path.

### Date-time domains in file geodatabases

The GDAL 3.8 OpenFileGDB driver supports date-time field domains. For a field with a declared domain, use `ds.GetFieldDomain(field.GetDomainName())` to retrieve it.

### File geodatabase compaction

The FileGDB driver in GDAL 3.5 supports the `REPACK` SQL command to compact the database. On a dataset opened for update with that driver, call `ds.ExecuteSQL("REPACK")`.

### File geodatabase creation and updates (3.11.0)

The `FileGDB` driver delegates creation and update operations to `OpenFileGDB`. Use the OpenFileGDB layer creation option `CREATE_MULTIPATCH=YES` for compatibility with the FileGDB multipatch writer.

### File geodatabase layer groups

Starting in GDAL 3.4, FileGDB and OpenFileGDB expose the feature-dataset hierarchy through the group API. Start at `ds.GetRootGroup()` and call `GetVectorLayerNames()` and `OpenVectorLayer(name)` on the group that contains the layer.

### Multipart and measured Personal Geodatabase layers

In GDAL 3.4, PGeo promotes line and polygon layers to their multipart types. The layer type also reflects whether the geometries carry M values.

### OpenFileGDB spatial indexes

GDAL 3.2 reads native `.spx` indexes in OpenFileGDB. A spatial filter on an indexed layer can use the existing on-disk index.

### Opening geodatabases stored at a ZIP archive root

With GDAL 3.11.0, use `ogrinfo /vsizip/survey.zip` to open an OpenFileGDB dataset whose geodatabase files are stored directly at the archive root.

### Personal Geodatabase layer definitions and metadata

The PGeo driver in GDAL 3.4 exposes layer definitions and metadata through driver-specific SQL. Run `ogrinfo survey.mdb -sql 'GetLayerDefinition parcels'` or use `GetLayerMetadata parcels` for the metadata.

### Reading file geodatabase field aliases

GDAL 3.2 exposes field aliases as alternative names on OGR field definitions. For example, read `layer.GetLayerDefn().GetFieldDefn(0).GetAlternativeNameRef()` on an OpenFileGDB layer to retrieve the first field's alias.

### Required OpenFileGDB range bounds (3.11.1)

The OpenFileGDB writer requires both a minimum and a maximum when adding a range field domain. Supply both bounds before calling `AddFieldDomain()` on an OpenFileGDB dataset.

### Triangulated surfaces in OpenFileGDB

GDAL 3.11.0 fixes layer creation for 3D triangulated irregular networks in OpenFileGDB. Request `wkbTINZ` as the geometry type when creating the layer.

### UTC date-times in file geodatabases

From GDAL 3.2, FileGDB and OpenFileGDB mark date-time values as UTC when the layer metadata contains `<IsTimeInUTC>true</IsTimeInUTC>`. Code reading an OGR date-time field can then use its time-zone flag.

## JSON, GeoJSON, and JSON-FG

### Additional ESRIJSON field types (3.11.5)

The ESRIJSON driver recognizes `esriFieldTypeDateOnly`, `esriFieldTypeTimeOnly`, `esriFieldTypeBigInteger`, `esriFieldTypeGUID`, and `esriFieldTypeGlobalID` in field declarations.

### Appending to GeoJSON sequences

GDAL 3.6 can append features to an existing GeoJSON sequence. For example, run `ogr2ogr -f GeoJSONSeq -update -append -nln events events.geojsonl new.gpkg` to add features to the `events` layer.

### Bounding boxes in GeoJSON sequences

The GeoJSONSeq writer in GDAL 3.10 accepts the `WRITE_BBOX` layer creation option. Use `ogr2ogr -f GeoJSONSeq -lco WRITE_BBOX=YES features.geojsonl source.gpkg` to include feature bounding boxes in the output.

### Compact GeoJSON output

In GDAL 3.13, the GeoJSON writer emits compact Feature objects, and the GeoJSONSeq writer emits compact output. Exports of the same features can differ in whitespace after an upgrade.

### Coordinate reference systems in TopoJSON

The TopoJSON reader in GDAL 3.11 reads a top-level `crs` member. Check the layer's spatial reference when importing a topology with this member.

### Custom HTTP headers in GeoJSON-like drivers (3.10.1)

Headers supplied via `GDAL_HTTP_HEADERS` are combined with the driver's `Accept` header, preserving content negotiation when callers add request headers.

### Empty polygons in GeoJSON

In GDAL 3.9, the GeoJSON reader interprets `{"type":"Polygon","coordinates":[]}` as `POLYGON EMPTY`. Code that distinguishes null geometry from empty geometry can check the parsed geometry for emptiness.

### Features without geometry in Esri JSON

The GDAL 3.1 ESRIJSON driver accepts a feature with an omitted `geometry` member, so attribute-only records can be read from the same feature collection.

### Field aliases from Esri JSON

GDAL 3.10.0 exposes the `alias` member from an ESRIJSON field definition as its OGR alternative name. Read it with `field_defn.GetAlternativeNameRef()` in Python.

### Forcing GeoJSON reads of JSON-FG

In GDAL 3.9.1, a `featureType` property alone no longer causes ordinary GeoJSON to be identified as JSON-FG. Use `ogrinfo -if GeoJSON data.json` to explicitly read a JSON-FG file through the GeoJSON driver.

### Foreign members on GeoJSON output

GDAL 3.9 lets the GeoJSON writer add custom JSON properties at the collection or feature level. Use `-lco 'FOREIGN_MEMBERS_COLLECTION={"title":"Parcels"}'` for the collection or `FOREIGN_MEMBERS_FEATURE` for each feature.

### Generating missing GeoJSON feature IDs

GDAL 3.1 adds the GeoJSON layer creation option `ID_GENERATE=YES` to generate IDs for features that lack one. For example, run `ogr2ogr -lco ID_GENERATE=YES numbered.geojson input.geojson`.

### GeoJSON date strings

GDAL 3.1 writes GeoJSON date and datetime fields as ISO 8601 strings. Use `ogrinfo -oo DATE_AS_STRING=YES observations.geojson` to retain date, time, and datetime values as strings on input.

### GeoJSON features with geometry first (3.10.3)

The GeoJSON driver recognizes features whose first member is `geometry`.

### GeoJSON foreign members (3.11.0)

Select how the GeoJSON driver handles foreign members with the `FOREIGN_MEMBERS` open option. It accepts `AUTO`, `ALL`, `NONE`, and `STAC`, as in `ogrinfo -oo FOREIGN_MEMBERS=ALL input.geojson`.

### GeoJSON geometry export options (3.12.1)

Geometry JSON export accepts `ALLOW_MEASURE`, `ALLOW_CURVE`, and `COORDINATE_ORDER` to control measures, curves, and coordinate ordering.

```python
from osgeo import ogr

geom = ogr.CreateGeometryFromWkt("POINT ZM (1 2 3 4)")
print(geom.ExportToJson(["ALLOW_MEASURE=YES"]))
```

### GeoJSON with three-dimensional coordinates

In GDAL 3.5, the GeoJSON reader reports EPSG:4979 when it encounters 3D geometry in a file without a CRS. The writer also reprojects a 3D source CRS to EPSG:4979 with `ogr2ogr -f GeoJSON -lco RFC7946=YES out.geojson input.gpkg`.

### GeoJSON writer media types (3.13.1)

The GeoJSON writer recognizes both `application/geo+json` and `application/vnd.geo+json`.

### HTTPS CRS identifiers in JSON-FG

GDAL 3.9.3 accepts `coordRefSys` identifiers beginning with `https://www.opengis.net/def/crs/` in the JSONFG driver. For example, a source can declare `"coordRefSys": "https://www.opengis.net/def/crs/EPSG/0/4326"`.

### JSON-FG curves and measures (3.12.0)

The JSONFG driver implements specification 0.3.0 and reads and writes curve geometries and geometries with M coordinates.

### JSON-looking string fields

GDAL 3.8 adds `AUTODETECT_JSON_STRINGS` to the GeoJSON and GeoJSONSeq writers. Pass `-lco AUTODETECT_JSON_STRINGS=NO` to keep string fields containing JSON text as strings in the output.

## GML, GMLAS, NAS, and AIXM

### AIXM elevated curves in GML (3.10.1)

The GML driver reads AIXM `ElevatedCurve` geometries.

### CityGML 3 shell geometries

The GDAL 3.12.0 GML driver reads CityGML 3 `Shell` geometries.

### CityGML coordinates without a dimension

Starting in GDAL 3.6.2, the GML reader assumes three coordinate dimensions for CityGML when `srsDimension` is absent.

### CityGML schemas without a schema location

Starting in GDAL 3.11, GMLAS maps the CityGML 2.0 namespace URI to the standard OGC schema location when a document omits `schemaLocation`.

### Controlling GML schema sidecars

GDAL 3.2 adds the GML open option `WRITE_GFS=AUTO/YES/NO`. For example, run `ogrinfo -oo WRITE_GFS=NO input.gml` to prevent creation of a `.gfs` schema sidecar.

### Empty GML curves (3.11.1)

The GML geometry parser reads `<gml:Curve><gml:segments/></gml:Curve>` as `LINESTRING EMPTY`.

### Explicit GML coordinate swapping (3.10.1)

The GML driver honors `SWAP_COORDINATES=YES` on geometries with no SRS. For example, run `ogrinfo -oo SWAP_COORDINATES=YES input.gml`.

### Geometry column names in GML (3.12.1)

When features contain several geometry elements and the last element consistently has the same name, the GML reader exposes that name as the geometry column name.

### GML bounding boxes as feature geometry

To use `gml:boundedBy` as feature geometry, opt in with `ogrinfo -oo USE_BBOX=YES parcels.gml`. GDAL 3.7.1 provides this option to restore the pre-3.7 behavior.

### GML circle radii in projected CRSs (3.10.1)

For `gml:CircleByCenterPoint` in a projected CRS, the GML driver interprets the radius using its declared `uom`.

### GML circles as five-point circular strings (3.10.2)

The GML driver reads `gml:CircleByCenterPoint` as a five-point `CIRCULARSTRING`, following ISO/IEC 13249-3:2011.

### GML recovery and XLink options

GDAL 3.12.0 exposes `SKIP_CORRUPTED_FEATURES` and `SKIP_RESOLVE_ELEMS` as GML open options. Use `ogrinfo -oo SKIP_CORRUPTED_FEATURES=YES input.gml` to continue past corrupt features, or `-oo SKIP_RESOLVE_ELEMS=HUGE` to resolve XLinks in a large input.

### GML schema download configuration

Use `GML_DOWNLOAD_SCHEMA` in place of the deprecated `GML_DOWNLOAD_WFS_SCHEMA`. For a single dataset, use the matching `DOWNLOAD_SCHEMA` open option, as in `ogrinfo -oo DOWNLOAD_SCHEMA=NO parcels.gml`.

### GML writer default version

GDAL 3.4 switches the GML writer from GML 2 to GML 3.2 by default. To keep GML 2 output, run `ogr2ogr -f GML -dsco FORMAT=GML2 output.gml input.gpkg`.

### Implicit 3D coordinates in GML (3.12.1)

The GML reader accepts 3D coordinates when `srsName` identifies a 3D CRS and the geometry lacks an explicit `srsDimension="3"`.

### Imported schemas in GML

The GML reader in GDAL 3.10.0 resolves XSD imports when requested with `ogrinfo -oo USE_SCHEMA_IMPORT=YES input.gml`.

### JGD2024 in GML (3.11.4)

The GML driver recognizes the JGD2024 CRS in Japan's Fundamental Geospatial Data (FGD).

### Orientable curves in GML

The GDAL 3.10.0 GML geometry reader accepts `gml:OrientableCurve`.

### Primitive geometry properties in GMLAS

The GDAL 3.8.4 GMLAS driver recognizes schema properties of type `GeometricPrimitivePropertyType` as geometry properties.

### Repeated string-list elements in GMLAS (3.10.3)

When a repeated XML element maps to an OGR `StringList` field, the GMLAS driver reads all its values.

### Spaces in GMLAS schema paths

In GDAL 3.0, the GMLAS `XSD` open option can accept a schema path containing spaces. For example, use `ogrinfo -oo 'XSD=schemas/road network.xsd' GMLAS:roads.gml`.

### Time instants in GML and GMLAS (3.11.5)

Both drivers support schema fields declared as `gml:TimeInstantType`.

### Unqualified NAS update properties (3.12.2)

NAS updates accept property paths without namespace prefixes, for example `lebenszeitintervall/AA_Lebenszeitintervall/endet`.

## CSV and spreadsheets

### CSV directories with projection sidecars (3.11.4)

The CSV driver can open a directory as a vector dataset when it contains both `.csv` files and `.prj` sidecars.

### CSV geometry creation options (3.13.1)

For CSV output, `ogr2ogr` and `gdal vector convert` forward the layer creation option `GEOMETRY=AS_WKT` to dataset creation as well.

```sh
ogr2ogr -f CSV -lco GEOMETRY=AS_WKT output.csv input.gpkg
```

### CSV integers above 2^53 (3.10.3)

When a CSV field is read as `Integer64`, the driver preserves integer values above 2^53 within the signed 64-bit range.

### CSV separator detection

When opening CSV files, the driver selects the separator with the most occurrences in auto mode. Override detection with an open option such as `ogrinfo -oo SEPARATOR=PIPE input.csv`. The available values are `AUTO`, `COMMA`, `SEMICOLON`, `TAB`, `SPACE`, and `PIPE`.

### CSV separators and headers (3.12.0)

The CSV layer creation options include `SEPARATOR=PIPE` for pipe-delimited files and `HEADER=NO` to omit the header row.

```sh
ogr2ogr -f CSV -lco SEPARATOR=PIPE -lco HEADER=NO output.csv input.gpkg
```

### Decimal commas in CSV coordinates

In GDAL 3.6.1, the CSV driver accepts decimal commas in coordinate fields selected with `X_POSSIBLE_NAMES`, `Y_POSSIBLE_NAMES`, or `Z_POSSIBLE_NAMES`. Quote those values when the file itself uses comma as its field separator.

### Numeric field quoting in CSV

In GDAL 3.8.4, numeric fields are written without quotes even with the layer creation option `STRING_QUOTING=ALWAYS`.

### ODS headers with a short first data row (3.12.2)

The ODS driver reads field names from the full header row even if the first data row has fewer columns.

### Special numeric values and malformed quoting in CSV

The CSV driver in GDAL 3.10 accepts `inf`, `-inf`, and `nan` as numeric values. GDAL 3.11 reports an error on unbalanced double quotes.

### Spreadsheet header and field type inference

The GDAL 3.8 XLSX and ODS readers expose `HEADERS` and `FIELD_TYPES` as open options. Use them to control first-row header detection and field type inference when importing spreadsheets.

### Whole-file CSV type detection

Set `AUTODETECT_SIZE_LIMIT=0` with `AUTODETECT_TYPE=YES` to scan the entire CSV for type detection. With GDAL 3.6 this applies beyond 2 GB for non-streaming input.

## Shapefile, FlatGeobuf, and OGR VRT

### Boolean attributes in Shapefiles

The Shapefile driver in GDAL 3.9 reads and writes DBF Logical fields as OGR integer fields with the `OFSTBoolean` subtype.

### Direct access to zipped Shapefiles

GDAL 3.1 supports reading, creating, and updating `.shz` and `.shp.zip` files through the Shapefile driver. For example, use `ogr2ogr -f 'ESRI Shapefile' parcels.shz source.gpkg parcels` to create a compressed dataset.

### Editing FlatGeobuf datasets

GDAL 3.3 adds update support for FlatGeobuf. In Python, open an existing file for editing with `gdal.OpenEx("roads.fgb", gdal.OF_VECTOR | gdal.OF_UPDATE)`.

### Empty output in unindexed FlatGeobuf (3.10.1)

With `SPATIAL_INDEX=NO`, the FlatGeobuf writer can create a file containing zero features and writes empty geometries as null. In `ogr2ogr`, request this mode with `-lco SPATIAL_INDEX=NO`.

### Geometry types in OGR VRT source regions (3.10.1)

`<SrcRegion>` under `<OGRVRTLayer>` accepts any geometry type supported by `SetSpatialFilter()`, such as `<SrcRegion>LINESTRING (0 0, 10 10)</SrcRegion>`. The `clip` attribute again clips features to the region.

### Layer metadata in FlatGeobuf

The FlatGeobuf driver in GDAL 3.9 reads and writes layer titles, descriptions, and metadata.

### Multipolygon source regions in the OGR VRT schema (3.11.1)

The `ogrvrt.xsd` schema accepts `MULTIPOLYGON` geometry in `<SrcRegion>`, so OGR VRTs with these regions pass schema validation.

### Polygon ring winding in Shapefile output

From GDAL 3.7, the Shapefile writer determines the winding of polygon rings from their exterior or interior role in the input OGR geometry. Assign rings to the correct roles before writing, especially for polygons with Z coordinates.

### Shapefile date-time conversion (3.11.0)

`ogr2ogr` writes date-time values to Shapefile as ISO 8601 strings on both the Arrow and feature-by-feature paths.

### Shapefile source encodings

GDAL 3.1 reports the encoding information from `.dbf` and `.cpg` in a layer's `SHAPEFILE` metadata domain. Retrieve it with `layer.GetMetadata("SHAPEFILE")`.

## CAD, MapInfo, and MiraMon

### Binary DXF input (3.12.0)

The DXF driver reads binary DXF. To get an ASCII copy, run `ogr2ogr out_ascii.dxf in_binary.dxf`, which uses the driver's direct translation path.

### Boolean fields and UTF-8 in MapInfo

The MapInfo driver gains UTF-8 encoding and maps its logical fields to and from OGR integer fields with the `OFSTBoolean` subtype in GDAL 3.10. Use that subtype when defining a Boolean output field.

### Closed DXF lines as polygons

Set `DXF_CLOSED_LINE_AS_POLYGON=YES` to read closed DXF polylines as polygons, as in `ogrinfo --config DXF_CLOSED_LINE_AS_POLYGON YES -al drawing.dxf`.

### Deleted DBF columns in MapInfo tables (3.10.1)

The MapInfo driver accepts a `.tab` table whose backing `.dbf` contains deleted columns.

### DWG block attributes as fields

GDAL 3.5 exposes DWG block attributes as feature fields in the entities layer. Use `ogrinfo --config DWG_ALL_ATTRIBUTES YES drawing.dwg` to request all attributes.

### DXF color, transparency, and hatch styles

GDAL 3.12.0 reads DXF transparency from group code 440 and writes transparency and true color with codes 440 and 420. HATCH styles can round-trip background color (`bc`), brush ID (`id`), angle (`a`), and scale (`s`).

### DXF curve interpolation gap

Set `OGR_ARC_MAX_GAP` to cap the separation between consecutive interpolated points when reading DXF curves. For example, run `ogrinfo --config OGR_ARC_MAX_GAP 0.5 drawing.dxf`.

### DXF drawing units

GDAL 3.11 lets the DXF writer set the `$INSUNITS` and `$MEASUREMENT` header variables through dataset creation options. Run `ogrinfo --format DXF` to see the accepted values.

### DXF input encoding (3.11.5)

The DXF driver honors the `ENCODING` open option when reading a drawing. For example, run `ogrinfo -oo ENCODING=CP1252 drawing.dxf`.

### Field-name laundering in MapInfo output

GDAL 3.10 relaxes MapInfo field-name laundering for non-neutral character sets and adds the `STRICT_FIELDS_NAME_LAUNDERING` creation option. Set `-lco STRICT_FIELDS_NAME_LAUNDERING=YES` when downstream software expects strictly laundered names.

### Filename-compatible MiraMon layer names (3.12.4)

On the MiraMon vector driver, `CreateLayer()` adjusts layer names to make them usable as filenames.

### MapInfo coordinate-system bounds

The MapInfo driver in GDAL 3.13.0 exposes the bounds declared by `CoordSys` in the `BOUNDS` metadata item.

### MapInfo numeric field overflow

GDAL 3.1 reports an error when a numeric value cannot fit its MapInfo `.dat` field formatting. Give numeric fields enough width for the values being exported.

### MapInfo pen width units (3.11.5)

The MapInfo `.tab` driver distinguishes pen widths in pixels (`px`) and points (`pt`) and supports fractional point widths such as `0.5pt`.

### MiraMon vector metadata and Z bounds (3.10.3)

The MiraMon vector writer records the VRS in the metadata file and writes corrected `zMin` and `zMax` values in the header.

### Short line geometries in MapInfo MIF (3.12.2)

The MapInfo MIF reader accepts line strings and multilinestrings with zero or one point.

### Text encoding in DGN

The DGN driver in GDAL 3.10 accepts `ENCODING` on both open and creation. For example, read a legacy drawing with `ogrinfo -oo ENCODING=CP1252 -al drawing.dgn`.

### WIPEOUT entities in DXF

The DXF reader in GDAL 3.11 can read `WIPEOUT` entities. The writer also accepts MultiPoint geometries.

### Zero row or column counts in DXF inserts (3.10.2)

The DXF driver treats a row or column count of zero in an `INSERT` entity as one for that dimension.

## Vector tiles, KML, MapML, and OSM

### Canadian MapML tile matrix compatibility

GDAL 3.3 corrects the resolution and scale denominators in `tms_MapML_CBMTILE.json`. The corrected matrix works with the COG driver's `TILING_SCHEME` option, and `gdal2tiles` can no longer use it.

### Complex OSM multipolygons (3.12.2)

The OSM driver again reads complex multipolygons that regressed in 3.11.5.

### Default MVT limits emit warnings (3.10.1)

The MVT writer warns when a tile reaches the size or feature-count limit if the corresponding `MAX_SIZE` or `MAX_FEATURES` option was left at its default.

### Extended-length Windows paths for KMLSuperOverlay (3.11.4)

The `KMLSuperOverlay` driver can create datasets at extended-length paths on Windows.

### Interleaved writes to vector tile layers

GDAL 3.13.0 lets callers discover support for interleaving feature writes across layers in MVT, PMTiles, and MBTiles by testing the output dataset's `ODsCRandomLayerWrite` capability.

### JSON tags in OpenStreetMap imports

Use `ogrinfo -oo TAGS_FORMAT=JSON input.osm.pbf` to get JSON text in `other_tags` and `all_tags`. Set `tags_format=json` in `osmconf.ini` to apply the setting through the import profile.

### KML line breaks in text fields

The GDAL 3.11.0 KML driver preserves line breaks when reassembling multiline text content, so a field value can contain newline characters.

### LIBKML creation field types (3.11.1)

LIBKML advertises `Date`, `Time`, `DateTime`, and `Integer64` for field creation, with `Integer64` mapped to strings. Boolean fields are mapped correctly.

### LIBKML field-name collisions (3.12.2)

When a simple field shares a name with a core KML attribute, LIBKML appends `2` to the simple field's name.

### Mapbox Vector Tile configuration files

Since GDAL 3.1, the MVT dataset creation option `CONF` accepts a file path for the layer configuration. For example, pass `-dsco CONF=layers.json` to `ogr2ogr -f MVT` when creating a tileset.

### MapML custom elements

The GDAL 3.12 MapML driver uses the custom-element forms of MapML tags. Update consumers that select tags by their old element names.

### Multiple MVT tiles at zoom level zero (3.10.2)

The MVT writer can generate tilesets with more than one tile at zoom level 0.

### Naming LIBKML network links

The GDAL 3.10 LIBKML writer takes the `NetworkLink` name from the `NAME` layer creation option. For example, run `ogr2ogr -f LIBKML -lco 'NAME=Road network' roads.kmz roads.gpkg`.

### Padded MVT input (3.11.5)

The MVT driver can read files with zero-byte padding.

### PMTiles on Source Cooperative (3.13.2)

The PMTiles driver can read the OpenStreetMap v4 archive at `/vsis3/us-west-2.opendata.source.coop/protomaps/openstreetmap/v4.pmtiles`.

### Reading and writing PMTiles archives

GDAL 3.8 adds read and write support for PMTiles v3 archives containing MVT vector tiles. Create an archive with `ogr2ogr -f PMTiles roads.pmtiles roads.gpkg`.

### Reading osmconf.ini with standard INI parsers

GDAL 3.10.0 adds a `[general]` section to `osmconf.ini`. This lets standard INI parsers such as Python's `configparser` read the global settings.

### Rectangular overlays in KML

The KMLSuperOverlay driver in GDAL 3.10.0 recognizes a `GroundOverlay` with a `gx:LatLonQuad` that forms a rectangle.

### Root documents in directory KML datasets

When LIBKML reads a directory dataset in GDAL 3.10.0, it omits the root `doc.kml` from the layer listing.

### Tile coordinates on MVT features

The GDAL 3.13 MVT reader exposes tile coordinates as feature fields. Inspect the layer schema before selecting fields if you need to retain the source tile coordinates in an export.

## Web services and other vector drivers

### Elasticsearch layers selected by wildcard

The Elasticsearch driver in GDAL 3.5 accepts a wildcard in `GetLayerByName()` to select matching layers together. For example, use `ds.GetLayerByName("roads-*")` when each region has its own roads index.

### Filtered deletes through NGW

The NGW driver in GDAL 3.11 accepts a `WHERE` clause in SQL `DELETE` statements, so an application can restrict a deletion to matching features.

### Geometry encoding in WFS 2 transactions

The GDAL 3.3 WFS driver sends GML 3 for WFS 2 feature inserts and updates through `CreateFeature()` and `SetFeature()`.

### GeoServer placeholder CRS in WFS (3.12.2)

The WFS driver skips GeoServer's placeholder `EPSG:404000` CRS.

### GPX creator attribute

Set the GPX document's creator at dataset creation with `ogr2ogr -f GPX -dsco CREATOR=SurveyApp tracks.gpx tracks.gpkg` in GDAL 3.8.

### HANA vector columns

The GDAL 3.10 HANA driver supports columns of type `REAL_VECTOR`.

### Initial page size for OGC API Features

GDAL 3.8.1 adds `INITIAL_REQUEST_PAGE_SIZE` to control how many features the OAPIF driver requests on its first page. For example, use `ogrinfo -oo INITIAL_REQUEST_PAGE_SIZE=50 OAPIF:https://example.org/api`.

### MSSQLSpatial metadata in `dbo` (3.10.3)

The MSSQLSpatial driver can create its metadata tables in the `dbo` schema.

### Multipolygons in VFK building data

The GDAL 3.13 VFK driver can expose MultiPolygon geometries in the `BUD` block. Accept multipart geometry when processing buildings from that layer.

### Nondefault CRS in OGC API Features

The OAPIF driver implements the OGC API Features Part 2 CRS extension. Set `CRS` to select the active CRS or `PREFERRED_CRS` to express a preference when connecting to a service that advertises alternate CRSs.

### OAPIF collection item counts (3.11.1)

The OAPIF driver recognizes `itemCount` in collection descriptions, so it can use a count published with the collection.

### OGC API Features date filtering

GDAL 3.10 adds the `DATETIME` open option to the `OAPIF` driver. Pass `-oo DATETIME=2024-01-01T00:00:00Z/2024-02-01T00:00:00Z` to send a temporal filter to the service.

### OGC API Features schema inference

The GDAL 3.1 `OAPIF` driver, previously `WFS3`, can infer the layer definition from a service's XML or JSON schema. Pass `-oo IGNORE_SCHEMA=YES` to skip the advertised schema.

### OGC API Features server filters

GDAL 3.1 recognizes `rel=queryables` and supports `cql-text` and `filter-lang=json-filter-expr` for service-side filtering. It also retains query parameters supplied in the connection URL.

### Oracle timestamps with milliseconds

The OCI driver in GDAL 3.10 uses `TIMESTAMP(3)` and accepts milliseconds in its session date-time formats.

### Public transit feeds as vector layers

The read-only `GTFS` driver in GDAL 3.7 exposes General Transit Feed Specification feeds as vector datasets.

### S-57 list attributes

GDAL 3.2 exposes list attributes declared in S-57 dictionaries as `StringList` fields. Open with `-oo LIST_AS_STRINGLIST=OFF` to restore the older field representation.

### S-57 text recoding defaults

GDAL 3.4.1 and 3.5 enable UTF-8 recoding by default in the S-57 driver. Use `ogrinfo -oo RECODE_BY_DSSI=NO chart.000` to disable recoding.

### Sequencing S-57 chart updates

GDAL 3.5 applies an S-57 update only when its `UPDT` is one greater than that of the previous update or its `EDTN` is zero. Keep the numbered updates together when opening a chart that depends on changes in earlier files.

### SNAP and OpenDRIVE drivers

GDAL 3.10 adds the read-only raster driver `SNAP_TIFF` for Sentinel Application Processing GeoTIFFs. The read-only vector driver `XODR` opens OpenDRIVE road networks and requires libOpenDRIVE at build time.

### TileDB geometry column storage

When built with TileDB 2.21 or newer, the GDAL 3.10 TileDB vector driver creates geometry columns with the `GEOM_WKB` type.

### Time-zone-aware OCI timestamps (3.10.1)

The OCI layer creation option `TIMESTAMP_WITH_TIME_ZONE=YES` selects time-zone-aware timestamp columns for date-time fields. Pass `-lco TIMESTAMP_WITH_TIME_ZONE=YES` when creating an OCI layer with `ogr2ogr`.

### Typed values in WFS transactions (3.12.4)

WFS-T writes `xs:dateTime`, `xs:date`, and `xs:boolean` fields in the appropriate XML Schema formats.

### Vector format compatibility (3.13.0)

The TIGER and UK. NTF drivers are available again, and the ILI2 driver supports INTERLIS 2.4. The Shapefile driver reads long field names and field aliases from `.shp.xml` sidecars. The ESRIJSON open option `HTTP_METHOD=AUTO|GET|POST` controls how it requests a service URL.

### Web maps and basemaps through NGW

In GDAL 3.11, the NGW driver supports opening web maps and basemap layers as TMS sources.

### WFS feature counts with client-side filters (3.10.3)

`GetFeatureCount()` works on a WFS layer with a client-side filter active.

### WFS spatial filters with unrecognized schemas (3.11.5)

The WFS driver forwards a spatial filter to the server even when it cannot interpret the layer's XSD schema.

### Whitespace in ODBC text fields

The GDAL 3.3 ODBC driver preserves the whitespace in text values that it previously trimmed. Apply trimming in the caller if comparisons depend on normalized strings.
