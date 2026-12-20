# Raster and GDAL

## Clipping, rasterization, and polygonization

### Raster clipping and materialized views
Version boundary: Changed in 3.5.0

All raster `ST_Clip` overloads were replaced, so materialized views that call them must be rebuilt. Use `touched => true` to include pixels touched by the clipping geometry.

```sql
SELECT ST_Clip(rast, geom, touched => true)
FROM clips;
```

Source: <https://git.osgeo.org/gitea/postgis/postgis/raw/tag/3.5.0/NEWS>

### Rasterizing a set of geometries
Version boundary: Added in 3.6.0

`ST_AsRasterAgg` aggregates a set of geometries into a raster.

Source: <https://postgis.net/2025/09/PostGIS-3.6.0/>

### Raster intersection fractions
Version boundary: Added in 3.6.0

`ST_IntersectionFractions` computes raster intersection fractions and requires GEOS 3.14.

Source: <https://postgis.net/2025/09/PostGIS-3.6.0/>

### Rasterizing curved geometries
Version boundary: Added in 3.7.0

`ST_AsRaster` accepts curved geometry inputs directly.

Source: <https://postgis.net/docs/release_notes.html#release_notes_3_7_0>

### Canceling raster operations
Version boundary: Changed in 3.7.0

`ST_DumpAsPolygons` and long-running GDAL progress callbacks in PostGIS raster now honor PostgreSQL interrupts.

Source: <https://postgis.net/docs/release_notes.html#release_notes_3_7_0>

### Polygonizing 32-bit integer rasters
Version boundary: Changed in 3.7.0

`ST_DumpAsPolygons` keeps distinct 32-bit integer pixel values separate when forming polygons.

Source: <https://postgis.net/docs/release_notes.html#release_notes_3_7_0>

## Raster statistics

### Removed raster quantile overload
Version boundary: Removed in 3.6.0

PostGIS removes `ST_ApproxQuantile(raster, double precision)`, whose calls previously failed because overload resolution was ambiguous.

Source: <https://postgis.net/2025/09/PostGIS-3.6.0/>

## GDAL requirements and diagnostics

### GDAL minimum for PostGIS Raster
Version boundary: Changed in 3.7.0rc2

The 3.7.0rc2 announcement specifies that `postgis_raster` requires GDAL 3 or later.

Source: <https://postgis.net/news>

### GDAL debugging in PostgreSQL
Version boundary: Added in 3.6.0

Enable `postgis.gdal_cpl_debug` to send GDAL debug messages to the PostgreSQL logs.

```sql
SET postgis.gdal_cpl_debug = on;
```

Source: <https://postgis.net/2025/09/PostGIS-3.6.0/>

## PostGIS 3.7.0alpha1

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

### Float16 raster pixels
Version boundary: Added in 3.7.0alpha1

PostGIS raster supports the GDAL `GDT_Float16` pixel type, including imports.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

### Nearest-neighbor raster boundary options
Version boundary: Added in 3.7.0alpha1

`ST_Value` adds options for handling boundaries in nearest-neighbor raster sampling.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

### Map algebra callback arguments
Version boundary: Added in 3.7.0alpha1

`ST_MapAlgebra` supports callbacks with two arguments and passes callback call data as actual arguments.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

### Map algebra output without NODATA
Version boundary: Changed in 3.7.0alpha1

`ST_MapAlgebra` preserves the absence of a NODATA value in its outputs.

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
