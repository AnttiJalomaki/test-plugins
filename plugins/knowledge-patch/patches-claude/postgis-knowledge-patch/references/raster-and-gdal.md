# Raster and GDAL

## Clipping and removed signatures

### Raster clipping and dependent materialized views (3.5.0)

Pass `touched => true` to `ST_Clip` to include pixels touched by the clip geometry. All raster `ST_Clip` overloads were replaced, so rebuild materialized views that call any of them.

```sql
SELECT ST_Clip(
  ST_AddBand(ST_MakeEmptyRaster(2, 1, 0, 1, 1), '8BUI'::text, 1, 0),
  ST_MakeEnvelope(0.9, 0.1, 1.1, 0.9),
  touched => true
);
```

### Removed raster quantile overload (3.6.0)

The `ST_ApproxQuantile(raster, double precision)` overload was removed because it caused ambiguous calls. Check SQL that refers to that exact signature.

## Raster creation and value remapping

### Rasterizing a set of geometries (3.6.0)

`ST_AsRasterAgg` rasterizes a set of geometries into one raster.

### Rasterizing curves (2026-10-postgis-release-notes)

`ST_AsRaster` accepts curved geometry inputs.

### Exact raster value remapping (3.6.0)

Use `ST_ReclassExact` to map individual raster pixel values to new values.

## Coverage fractions and sampling

### Raster intersection fractions (3.6.0)

`ST_IntersectionFractions` computes the fraction of each raster cell covered by the intersecting geometry. It requires GEOS 3.14 or later.

### Raster sampling at pixel boundaries (3.7.0alpha1)

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

`ST_Value` adds boundary-handling options for nearest-neighbor sampling.

## Band types and map algebra

### Half-precision raster bands (3.7.0alpha1)

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

PostGIS raster now supports GDAL's `GDT_Float16` pixel type.

### Raster map algebra (3.7.0alpha1)

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

`ST_MapAlgebra` supports two-argument callbacks and passes callback call data as actual function arguments. An unset `NODATA` value can stay unset in the output.

## Polygonization, cancellation, and debugging

### Polygonizing 32-bit integer rasters (2026-10-postgis-release-notes)

`ST_DumpAsPolygons` preserves distinct 32-bit integer pixel values as separate values when forming polygons.

### Cancelling raster operations (2026-10-postgis-release-notes)

`ST_DumpAsPolygons` honors PostgreSQL interrupts. Long-running raster operations also honor interrupts in GDAL progress callbacks.

### GDAL debugging in PostgreSQL (3.6.0)

Enable `postgis.gdal_cpl_debug` to route GDAL debug messages to the PostgreSQL logs.

```sql
SET postgis.gdal_cpl_debug = on;
```
