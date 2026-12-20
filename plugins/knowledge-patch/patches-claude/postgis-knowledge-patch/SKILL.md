---
name: postgis-knowledge-patch
description: Use for PostGIS upgrades and version-specific behavior in geometry, raster, topology, loaders, and the TIGER geocoder.
---

# PostGIS Knowledge Patch

## References

- [Compatibility and Upgrades](references/compatibility-and-upgrades.md)
- [Geometry and Processing](references/geometry-and-processing.md)
- [Loaders, CLI, and Tiger Geocoder](references/loaders-cli-and-tiger.md)
- [Raster and GDAL](references/raster-and-gdal.md)
- [Topology](references/topology.md)

## Breaking changes and deprecations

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

### Constraint-based geometry metadata
Version boundary: Changed in 3.6.0

The `geometry_columns` view stops reading table constraints for geometry metadata in 3.6.0. PostGIS 3.6.1 restores constraint parsing.

Source: <https://postgis.net/docs/release_notes.html>

### TIN and polyhedral surface patches
Version boundary: Changed in 3.6.0

`ST_NumGeometries` and `ST_GeometryN` treat `TIN` and `PolyhedralSurface` values as single geometries. Use `ST_NumPatches` to count their patches and `ST_PatchN` to retrieve a patch.

```sql
SELECT ST_NumPatches(geom), ST_AsText(ST_PatchN(geom, 1))
FROM (VALUES ('TIN(((0 0,1 0,0 1,0 0)))'::geometry)) AS surface(geom);
```

Source: <https://postgis.net/2025/09/PostGIS-3.6.0/>

### SFCGAL function name migration
Version boundary: Deprecated in 3.5.0

SFCGAL functions now use the `CG_` prefix, and their previous `ST_` names are deprecated. Use `CG_StraightSkeleton` in place of `ST_StraightSkeleton`.

Source: <https://git.osgeo.org/gitea/postgis/postgis/raw/tag/3.5.0/NEWS>

### Standalone TIGER geocoder
Version boundary: Added in 2025.1

`postgis_tiger_geocoder` is now released separately. PostGIS 3.6 is the last series to bundle it, and PostGIS 3.7 ships without it. The standalone release requires PostgreSQL 16 or later and should work with any supported PostGIS version.

Source: <https://postgis.net/2026/06/PostGIS-Tiger-Geocoder-2025.1/>

## Breaking changes in 3.7.0alpha1

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

### Topology snapping tolerance
Version boundary: Changed in 3.7.0alpha1

Topology-building functions now interpret an explicit tolerance of `0` as zero. The new default, `-1`, uses the topology's precision. Change explicit `0` arguments to `-1` where the caller relied on the previous interpretation.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

### Standalone address standardizer
Version boundary: Removed in 3.7.0alpha1

The `address_standardizer` extension is no longer bundled with PostGIS. It moved to the standalone repository at <https://github.com/postgis/address_standardizer>.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

### ST_MemCollect aggregate
Version boundary: Removed in 3.7.0alpha1

The `ST_MemCollect` aggregate is removed.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

## Upgrade workflows

### Upgrading from PostGIS 2.5 and earlier
Version boundary: Changed in 3.5.0

PostGIS fixes upgrades from 2.x in sandboxed systems. When upgrading from 2.5 or earlier, run the following after installing the new binaries or running `pg_upgrade`.

```sql
ALTER EXTENSION postgis UPDATE;
SELECT postgis_extensions_upgrade();
SELECT postgis_extensions_upgrade();
```

Source: postgis-3.5.0-blog.md

### Repairing TopoGeometry columns after upgrade
Version boundary: Added in 3.6.1

Upgrading to 3.6.0 can corrupt `TopoGeometry` columns. When upgrading `postgis_topology` to 3.6.1 with existing `TopoGeometry` columns, run the repair after the upgrade.

```sql
SELECT topology.FixCorruptTopoGeometryColumn(schema_name, table_name, feature_column)
FROM topology.layer;
```

Source: <https://postgis.net/2025/11/PostGIS-3.6.1/>

### Extension upgrade fallback
Version boundary: Changed in 2025.1

Run `ALTER EXTENSION postgis_tiger_geocoder UPDATE;` to upgrade an older release. If PostgreSQL reports no update path to 2025.1, or if you are upgrading from a development version, run both commands in order.

```sql
ALTER EXTENSION postgis_tiger_geocoder UPDATE TO "ANY";
ALTER EXTENSION postgis_tiger_geocoder UPDATE;
```

Source: <https://postgis.net/2026/06/PostGIS-Tiger-Geocoder-2025.1/>

### Database-wide `postgis` commands
Version boundary: Changed in 3.5.0

The new `postgis list-enabled` and `postgis list-all` commands list databases with PostGIS enabled and all databases, respectively. `postgis status` now reports on all databases, and `postgis upgrade` upgrades every database that needs an upgrade.

Source: <https://git.osgeo.org/gitea/postgis/postgis/raw/tag/3.5.0/NEWS>
