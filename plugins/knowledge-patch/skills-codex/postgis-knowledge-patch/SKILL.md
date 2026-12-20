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

## Breaking changes

- [End of life for PostGIS 3.0 and 3.1](references/compatibility-and-upgrades.md#end-of-life-for-postgis-30-and-31) and [release compatibility](references/compatibility-and-upgrades.md#release-compatibility)
- [GeoJSON feature IDs and dependent views](references/geometry-and-processing.md#geojson-feature-ids-and-dependent-views) and [raster clipping and materialized views](references/raster-and-gdal.md#raster-clipping-and-materialized-views)
- [TopoGeometry repair after upgrade](references/topology.md#repairing-topogeometry-columns-after-upgrade), [comparison changes](references/topology.md#topogeometry-inequality), and [3.7.0alpha1 snapping tolerance](references/topology.md#topology-snapping-tolerance)
- [Standalone TIGER geocoder and address standardizer](references/loaders-cli-and-tiger.md#geocoder-and-address-standardizer-extensions)
- [Removed WFS locks package](references/compatibility-and-upgrades.md#wfs-locks-extra-package), [raster quantile overload](references/raster-and-gdal.md#removed-raster-quantile-overload), [3.7.0alpha1 `ST_MemCollect` aggregate](references/geometry-and-processing.md#st_memcollect-aggregate), and [public typmod helpers](references/geometry-and-processing.md#public-geometry-and-geography-typmod-helpers)

## Deprecations

- [SFCGAL function name migration](references/geometry-and-processing.md#sfcgal-function-name-migration)

## Common workflows

- [Upgrade from PostGIS 2.5 and earlier](references/compatibility-and-upgrades.md#upgrading-from-postgis-25-and-earlier), [check or upgrade databases with the PostGIS CLI](references/loaders-cli-and-tiger.md#database-wide-postgis-commands), and [upgrade the TIGER extension](references/loaders-cli-and-tiger.md#extension-upgrade-fallback).
- [Clean polygon coverages and simplify rendering inputs](references/geometry-and-processing.md#polygon-coverages-and-rendering).
- [Load and export shapefiles](references/loaders-cli-and-tiger.md#shapefile-and-raster-tools) and [load rasters](references/raster-and-gdal.md#loading-rasters).
- [Build and edit topologies](references/topology.md#building-and-editing-topologies).
