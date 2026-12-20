---
name: postgis-knowledge-patch
description: "PostGIS"
---

# PostGIS knowledge patch

## References

- [Compatibility and upgrades](references/compatibility-and-upgrades.md)
- [Geometry and processing](references/geometry-and-processing.md)
- [Loaders, CLI, and TIGER geocoder](references/loaders-cli-and-tiger.md)
- [Raster and GDAL](references/raster-and-gdal.md)
- [Topology](references/topology.md)

## Breaking changes and deprecations

- Check [PostgreSQL and library requirements](references/compatibility-and-upgrades.md#runtime-compatibility), [PostGIS 3.7 beta and release candidate compatibility](references/compatibility-and-upgrades.md#postgis-37-beta-and-release-candidate-compatibility), and [3.7.0rc2 GDAL requirements](references/raster-and-gdal.md#gdal-minimum-for-postgis-raster).
- Review [GeoJSON feature IDs and dependent views](references/geometry-and-processing.md#geojson-feature-ids-and-dependent-views), [raster clipping and materialized views](references/raster-and-gdal.md#raster-clipping-and-materialized-views), and [constraint-based geometry metadata](references/geometry-and-processing.md#constraint-based-geometry-metadata).
- Compare [TopoGeometry inequality](references/topology.md#topogeometry-inequality) and [3.7.0alpha1 topology snapping tolerance](references/topology.md#topology-snapping-tolerance) with the behavior callers expect.
- Check [seeded point generation](references/geometry-and-processing.md#seeded-point-generation), [CurvePolygon length](references/geometry-and-processing.md#curvepolygon-length), and [TIN and polyhedral surface patches](references/geometry-and-processing.md#tin-and-polyhedral-surface-patches).
- Review the [SFCGAL function name migration](references/geometry-and-processing.md#sfcgal-function-name-migration), [removed raster quantile overload](references/raster-and-gdal.md#removed-raster-quantile-overload), and [3.7.0alpha1 removal of the ST_MemCollect aggregate](references/geometry-and-processing.md#st_memcollect-aggregate).
- Check [extension packaging and documentation builds](references/compatibility-and-upgrades.md#extension-packaging-and-documentation-builds), the [standalone TIGER geocoder](references/loaders-cli-and-tiger.md#standalone-tiger-geocoder), and the [3.7.0alpha1 standalone address standardizer](references/compatibility-and-upgrades.md#standalone-address-standardizer).

## Common workflows

- [Database-wide PostGIS commands](references/loaders-cli-and-tiger.md#database-wide-postgis-commands) and [upgrading from PostGIS 2.5 and earlier](references/compatibility-and-upgrades.md#upgrading-from-postgis-25-and-earlier).
- Find the [TopoGeometry column repair](references/topology.md#repairing-topogeometry-columns-after-upgrade) and the [TIGER extension upgrade fallback](references/loaders-cli-and-tiger.md#extension-upgrade-fallback).
- [Clean a polygon coverage](references/geometry-and-processing.md#cleaning-polygon-coverages) or [remove vertices irrelevant to a rendering view](references/geometry-and-processing.md#removing-vertices-irrelevant-to-a-rendering-view).
- [Clip a raster](references/raster-and-gdal.md#raster-clipping-and-materialized-views), [reproject during loading](references/raster-and-gdal.md#reprojecting-rasters-during-loading), or [enable GDAL debugging](references/raster-and-gdal.md#gdal-debugging-in-postgresql).
