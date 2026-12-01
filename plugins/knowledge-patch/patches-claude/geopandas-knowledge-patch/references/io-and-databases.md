# I/O and databases

## Selecting file columns with Pyogrio

GeoPandas 1.0 deprecates `include_fields` and `ignore_fields` for the default
Pyogrio engine. Pass the attributes to keep, as in
`geopandas.read_file("roads.gpkg", columns=["road_id"])`.

## Reading a layer without a geometry field

Since 1.0, `geopandas.read_file()` returns a pandas DataFrame for a layer with no
geometry field. Code that expects a geometry column should account for that
return type.

## Missing CRS warnings for file masks

`read_file` warns when a GeoSeries or GeoDataFrame passed as `mask`, the source
dataset, or both lack a CRS (1.1.0).

## Byte-range requests for remote files

`geopandas.read_file(url)` now tries a byte-range request even when the server
omits the header advertising range support (1.1.0-update-2).

## Reading geometry columns from CSV

Since 1.0, pandas can parse a WKT column as geometry directly. Import GeoPandas
to register the dtype, then pass it to `read_csv`.

```python
import geopandas
import pandas as pd

frame = pd.read_csv("points.csv", dtype={"wkt": "geometry"})
```

## Missing WKT and WKB values with pandas 3

`GeoSeries.from_wkt` and `GeoSeries.from_wkb` handle missing entries in inputs
that use pandas 3's `str` dtype (1.1.3).

## Arrow interchange for geometries

GeoPandas 1.0 adds `to_arrow()` and `from_arrow()` to both GeoSeries and
GeoDataFrame for interchange with GeoArrow extension types. For a GeoDataFrame,
the round trip is `geopandas.GeoDataFrame.from_arrow(gdf.to_arrow())`.

## Arrow conversion options

Pass `to_pandas_kwargs` to `GeoDataFrame.from_arrow`, `read_parquet`, or
`read_feather` to control how non-geometry Arrow columns are converted to pandas
(1.1.0).

```python
import geopandas as gpd
import pandas as pd

gdf = gpd.read_parquet("data.parquet", to_pandas_kwargs={"types_mapper": pd.ArrowDtype})
```

### Parquet conversion with list and struct columns

`geopandas.read_parquet` accepts `to_pandas_kwargs` when the Parquet file contains
Arrow list or struct columns (1.1.2).

## GeoParquet schema versions

In GeoPandas 1.0, `to_parquet` and `to_feather` forward `version` to the
underlying Arrow writer. Use
`gdf.to_parquet("data.parquet", schema_version="1.0.0")` to select the geospatial
metadata version explicitly.

## GeoParquet 2.0 support

GeoPandas can read and write files using the **draft** GeoParquet 2.0
specification (`2026-09-geopandas-release-notes`).

## Reading Parquet over HTTP

`geopandas.read_parquet("https://example.org/data.parquet")` supports direct
reads from HTTP and HTTPS URLs (`2026-09-geopandas-release-notes`).

## GeoDataFrame attributes in Parquet

`gdf.to_parquet()` writes the frame's `attrs`, and `geopandas.read_parquet()`
restores them (`2026-09-geopandas-release-notes`).

## Parquet partition detection

`read_parquet` honors `partitioning` when detecting columns. Use
`geopandas.read_parquet(path, partitioning=None)` to disable partition discovery
(`2026-09-geopandas-release-notes`).

## Features without properties

`GeoDataFrame.from_features` accepts features that omit the `properties` field
(1.1.2).

## Empty feature input with a CRS

`geopandas.GeoDataFrame.from_features([], crs="EPSG:4326")` returns an empty
GeoDataFrame with a `geometry` column (`2026-09-geopandas-release-notes`).

## PostGIS CRS authority lookup

Since 1.0, `read_postgis` looks up the SRID's authority in `spatial_ref_sys`.
It falls back to EPSG if the table or the SRID entry is missing.

## PostGIS geometry column names

`GeoDataFrame.to_postgis` fixes SQL injection through the geometry column name,
which matters when writing frames with column names supplied by external input
(1.1.2).

## Missing string values in PostGIS writes

`GeoDataFrame.to_postgis` handles missing values in columns that use pandas 3's
`str` dtype (1.1.3).
