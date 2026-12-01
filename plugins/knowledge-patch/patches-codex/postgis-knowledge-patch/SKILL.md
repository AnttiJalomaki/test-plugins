---
name: postgis-knowledge-patch
description: PostGIS
version: "3.7.0"
license: MIT
metadata:
  author: Nevaberry
---


# PostGIS knowledge patch

Use this skill when upgrading PostGIS extensions, adapting geometry or raster
SQL, managing topology, loading spatial data, or using the TIGER geocoder.
The references contain version-specific requirements, behavior, and examples.

> [!CAUTION]
> Guidance marked `3.7.0alpha1` is prerelease guidance and may change before stable release.

## Reference index

| Reference | Topics |
| --- | --- |
| [Compatibility and upgrades](references/compatibility-and-upgrades.md) | Runtime requirements, SQL upgrades, packaging, metadata, source and documentation builds, maintenance status |
| [Geometry and processing](references/geometry-and-processing.md) | Changed predicates and result types, coverages, rendering, curves, measures, SFCGAL, geometry input and output |
| [Loaders, CLI, and TIGER](references/loaders-cli-and-tiger.md) | Database commands, spatial loaders, shapefile exports, standalone geocoder installation, address handling |
| [Raster and GDAL](references/raster-and-gdal.md) | Clipping, removed overload, rasterization, remapping, pixel types, map algebra, debugging and cancellation |
| [Topology](references/topology.md) | Identifier signatures, column repair, loading, tolerance, precision, storage, import and build errors |

## Breaking changes and upgrade work

### Upgrade extension SQL

For the upgrade to PostGIS 3.5.0, after installing the new binaries or running
`pg_upgrade`, call `postgis_extensions_upgrade()` once for PostGIS 3.0–3.4.
For PostGIS 2.5 and earlier, use this sequence in each affected database:

```sql
ALTER EXTENSION postgis UPDATE;
SELECT postgis_extensions_upgrade();
SELECT postgis_extensions_upgrade();
```

### Rebuild dependent views

Rebuild views and materialized views using the record overload of `ST_AsGeoJSON`
when upgrading to its new signature. All raster `ST_Clip` overloads were
replaced; rebuild materialized views that call any of them.

### Repair topology columns

The 3.6.0 topology upgrade can corrupt existing `TopoGeometry` columns. After
upgrading `postgis_topology` to 3.6.1, run the repair for registered layers:

```sql
SELECT topology.FixCorruptTopoGeometryColumn(schema_name, table_name, feature_column)
FROM topology.layer;
```

Many topology functions now declare identifier parameters as `bigint` and accept
both `integer` and `bigint`. Update references using their old exact signatures.

### Adjust geometry expectations

`ST_NumGeometries` and `ST_GeometryN` treat TINs and polyhedral surfaces as single
geometries. Use `ST_NumPatches` and `ST_PatchN` to count or extract their faces.
`ST_Length` returns zero for a `CurvePolygon`.

`ST_GeneratePoints` can return a different point set for the same seed.
Regenerate stored point sets or test fixtures that need to match the 3.5.0 output.
`ST_DFullyWithin(A, B, R)` follows `ST_Contains(ST_Buffer(A, R), B)`.

Geometry inequality resolves ambiguity for `<>` and `!=`, but `<>` between two
`TopoGeometry` values is ambiguous. The geometry reference gives the fieldwise
comparison that recovers the previous behavior.

### Removed and renamed interfaces

The optional `WFS_locks` package was removed. The raster overload
`ST_ApproxQuantile(raster, double precision)` was removed because it caused
ambiguous calls; check SQL referring to that exact signature.
Functions from `postgis_sfcgal` use the `CG_` prefix; their old `ST_` names are
deprecated. C code can no longer get geometry or geography typmod bit helpers
from the public `liblwgeom` header.

### Collection aggregate replacement

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

`ST_MemCollect` was removed. Use the `ST_Collect(geom)` aggregate.

### Alpha shape result type

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

`CG_AlphaShape` returns a `MultiPolygon`. Update callers expecting a `Polygon`,
including columns with a polygon-only typmod.

### Topology insertion tolerance

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

Topology-building functions default to `-1` to use the topology's precision.
An explicit tolerance of `0` means zero tolerance. `TopoGeo_AddLinestring` accepts
`max_edges` to limit the number of edges.

### Geometry metadata

On 3.6.0, `geometry_columns` stopped deriving metadata from table constraints.
Use a typmod such as `geometry(Point, 4326)` to expose type and SRID on 3.6.0;
3.6.1 restored constraint parsing. Metadata views now account for column-level
`SELECT` grants when deciding which columns to show.

### Standalone geocoder installation

PostGIS 3.6 is the last series to bundle `postgis_tiger_geocoder`; install it
separately with PostGIS 3.7. Standalone geocoder 2025.1 requires PostgreSQL 16 or
later and is expected to work with any supported PostGIS version.
The extension no longer adds `tiger` to the database search path. Add it to the
applicable `search_path` for unqualified calls, or use qualified function names.

Start with `ALTER EXTENSION postgis_tiger_geocoder UPDATE`. If PostgreSQL reports
no update path to 2025.1, or when upgrading from a development version, use:

```sql
ALTER EXTENSION postgis_tiger_geocoder UPDATE TO "ANY";
ALTER EXTENSION postgis_tiger_geocoder UPDATE;
```

### Standalone address standardizer

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

Install `address_standardizer` separately when moving to PostGIS 3.7.

## Frequently used features

### GeoJSON feature identifiers

The record overload of `ST_AsGeoJSON` can promote a column to the feature's
top-level `id`:

```sql
SELECT ST_AsGeoJSON(f, id_column => 'id')
FROM (VALUES (7, 'POINT(1 2)'::geometry)) AS f(id, geom);
```

### Polygon coverage cleaning

`ST_CoverageClean` resolves overlaps, closes small gaps, and aligns shared edges.
It requires GEOS 3.14 or later. Use `OVER ()` for one coverage or partition the
window by coverage ID. `gapMaximumWidth` defaults to `0`; it closes gaps narrower
than the supplied width. `snappingDistance` defaults to `-1` for automatic
snapping; `0` disables snapping.

The default `MERGE_LONGEST_BORDER` assigns overlap to the neighbor with the
longest common border. Alternatives are `MERGE_MAX_AREA`, `MERGE_MIN_AREA`, and
`MERGE_MIN_INDEX` for largest area, smallest area, or smallest input index.

### Rendering reduction

`ST_RemoveIrrelevantPointsForView(geom, bounds, cartesian_hint)` takes `box2d`
bounds. Its optional `cartesian_hint` defaults to `false`; `true` can remove more
vertices, but projecting the result before rendering can introduce artifacts.
Polygon results can self-intersect. Check with `ST_IsValid` and use `ST_MakeValid`
if they need repair.

`ST_RemoveSmallParts(geom, minSizeX, minSizeY)` removes polygon rings or line
strings when either dimension is strictly below its positive threshold, in the
geometry's coordinate units. Zero or negative thresholds disable that dimension's
test. Removing an exterior ring drops its polygon; removing all parts can yield
an empty geometry. Both functions also handle the corresponding multi types.

### Raster operations

Pass `touched => true` to `ST_Clip` to include pixels touched by the clip geometry.
`ST_AsRasterAgg` rasterizes a set of geometries into one raster. `ST_ReclassExact`
maps individual pixel values to new values. `ST_IntersectionFractions` computes
the fraction of each raster cell covered by the intersecting geometry and
requires GEOS 3.14 or later.

Enable GDAL debug messages in PostgreSQL logs with:

```sql
SET postgis.gdal_cpl_debug = on;
```

### Measures and coordinate spans

`ST_MMin` and `ST_MMax` read a geometry's minimum and maximum M values.
`ST_XSize`, `ST_YSize`, `ST_ZSize`, and `ST_MSize` return the span of the
corresponding ordinate.

### Database-wide administration

Use `postgis list-enabled` to list databases with PostGIS and `postgis list-all`
to list all databases. `postgis status` reports across all databases, and
`postgis upgrade` upgrades every database that needs it.

### Raster loader reprojection

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

Use `raster2pgsql -s FROM_SRID:SRID` to reproject from the source to target SRID:

```sh
raster2pgsql -s 3857:4326 input.tif public.imagery
```

### Feature-specific library requirements

GEOS 3.15 or later enables GEOS-backed splitting, `ST_CoverageEdges`, and
`ST_MinimumSpanningTree`. `ST_IsSimpleDetail` requires GEOS 3.16 or later.
The compatibility reference gives the runtime and full-feature requirements
for each documented release.
