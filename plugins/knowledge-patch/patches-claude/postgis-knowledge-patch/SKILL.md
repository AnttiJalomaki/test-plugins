---
name: postgis-knowledge-patch
description: Use for PostGIS compatibility, upgrades, geometry, loaders, TIGER geocoding, raster, and topology changes.
---

# PostGIS Knowledge Patch

## References

- [Compatibility and Upgrades](references/compatibility-and-upgrades.md) · Runtime requirements, maintained releases, builds, and spatial metadata.
- [Geometry and Processing](references/geometry-and-processing.md) · Predicates, polygon coverages, rendering, geometry input and output, and SFCGAL.
- [Loaders, CLI, and Tiger Geocoder](references/loaders-cli-and-tiger.md) · TIGER installation and geocoding, loader options, and shapefile exports.
- [Raster and GDAL](references/raster-and-gdal.md) · Rasterization, polygonization, sampling, map algebra, and GDAL debugging.
- [Topology](references/topology.md) · Topology signatures, domain upgrades, imports, and construction.

## Breaking changes and deprecations

For prerelease changes, see [Topology snapping tolerance](references/topology.md#topology-snapping-tolerance), [Standalone address standardizer](references/loaders-cli-and-tiger.md#standalone-address-standardizer), and [ST_MemCollect aggregate](references/geometry-and-processing.md#st_memcollect-aggregate).

### SFCGAL function name migration
Version boundary: Deprecated in 3.5.0

SFCGAL functions now use the `CG_` prefix, and their previous `ST_` names are deprecated. Use `CG_StraightSkeleton` in place of `ST_StraightSkeleton`.

Source: <https://git.osgeo.org/gitea/postgis/postgis/raw/tag/3.5.0/NEWS>

### WFS locks extra package
Version boundary: Removed in 3.5.0

PostGIS removed the `WFS_locks` extra package.

Source: <https://git.osgeo.org/gitea/postgis/postgis/raw/tag/3.5.0/NEWS>

### TopoGeometry inequality
Version boundary: Changed in 3.5.0

`TopoGeometry <> TopoGeometry` is now ambiguous. To preserve the previous comparison, compare the ID, topology ID, layer ID, and type separately.

```sql
id(tg1) <> id(tg2)
OR topology_id(tg1) <> topology_id(tg2)
OR layer_id(tg1) <> layer_id(tg2)
OR type(tg1) <> type(tg2)
```

Source: <https://git.osgeo.org/gitea/postgis/postgis/raw/tag/3.5.0/NEWS>

### Seeded point generation
Version boundary: Changed in 3.5.0

Seeded `ST_GeneratePoints` calls produce a different pseudorandom point sequence. Previously generated seeded points need to be regenerated.

Source: <https://git.osgeo.org/gitea/postgis/postgis/raw/tag/3.5.0/NEWS>

### GeoJSON feature IDs and dependent views
Version boundary: Changed in 3.5.0

The record overload of `ST_AsGeoJSON` can use a column as the GeoJSON feature ID. Views and materialized views that call this overload must be rebuilt to use the new signature.

Source: <https://git.osgeo.org/gitea/postgis/postgis/raw/tag/3.5.0/NEWS>

### Raster clipping and materialized views
Version boundary: Changed in 3.5.0

All raster `ST_Clip` overloads were replaced, so materialized views that call them must be rebuilt. Use `touched => true` to include pixels touched by the clipping geometry.

```sql
SELECT ST_Clip(rast, geom, touched => true)
FROM clips;
```

Source: <https://git.osgeo.org/gitea/postgis/postgis/raw/tag/3.5.0/NEWS>

### TIN and polyhedral surface patches
Version boundary: Changed in 3.6.0

`ST_NumGeometries` and `ST_GeometryN` treat `TIN` and `PolyhedralSurface` values as single geometries. Use `ST_NumPatches` to count their patches and `ST_PatchN` to retrieve a patch.

```sql
SELECT ST_NumPatches(geom), ST_AsText(ST_PatchN(geom, 1))
FROM (VALUES ('TIN(((0 0,1 0,0 1,0 0)))'::geometry)) AS surface(geom);
```

Source: <https://postgis.net/2025/09/PostGIS-3.6.0/>

### Removed raster quantile overload
Version boundary: Removed in 3.6.0

PostGIS removes `ST_ApproxQuantile(raster, double precision)`, whose calls previously failed because overload resolution was ambiguous.

Source: <https://postgis.net/2025/09/PostGIS-3.6.0/>

## Common upgrade workflows

See also [TIGER geocoder installation and upgrades](references/loaders-cli-and-tiger.md#tiger-geocoder-installation-and-upgrades), [Cleaning polygon coverages](references/geometry-and-processing.md#cleaning-polygon-coverages), and [GDAL debugging in PostgreSQL](references/raster-and-gdal.md#gdal-debugging-in-postgresql).

### Upgrading from PostGIS 2.5 and earlier
Version boundary: Changed in 3.5.0

PostGIS fixes upgrades from 2.x in sandboxed systems. When upgrading from 2.5 or earlier, run the following after installing the new binaries or running `pg_upgrade`.

```sql
ALTER EXTENSION postgis UPDATE;
SELECT postgis_extensions_upgrade();
SELECT postgis_extensions_upgrade();
```

Source: postgis-3.5.0-blog.md

### Database-wide `postgis` commands
Version boundary: Changed in 3.5.0

The new `postgis list-enabled` and `postgis list-all` commands list databases with PostGIS enabled and all databases, respectively. `postgis status` now reports on all databases, and `postgis upgrade` upgrades every database that needs an upgrade.

Source: <https://git.osgeo.org/gitea/postgis/postgis/raw/tag/3.5.0/NEWS>

### Repairing TopoGeometry columns after upgrade
Version boundary: Added in 3.6.1

Upgrading to 3.6.0 can corrupt `TopoGeometry` columns. When upgrading `postgis_topology` to 3.6.1 with existing `TopoGeometry` columns, run the repair after the upgrade.

```sql
SELECT topology.FixCorruptTopoGeometryColumn(schema_name, table_name, feature_column)
FROM topology.layer;
```

Source: <https://postgis.net/2025/11/PostGIS-3.6.1/>
