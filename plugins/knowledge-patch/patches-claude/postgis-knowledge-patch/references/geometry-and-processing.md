# Geometry and Processing

## Comparisons, predicates, and changed results

### Geometry and TopoGeometry inequality (3.5.0)

The explicit geometry inequality operator resolves ambiguity for geometry comparisons using `<>` or `!=`. For two `TopoGeometry` values, `<>` is now ambiguous, so use fieldwise comparisons to recover the previous behavior:

```sql
id(tg1) <> id(tg2)
OR topology_id(tg1) <> topology_id(tg2)
OR layer_id(tg1) <> layer_id(tg2)
OR type(tg1) <> type(tg2)
```

### ST_DFullyWithin predicate (3.5.0)

`ST_DFullyWithin(A, B, R)` now follows `ST_Contains(ST_Buffer(A, R), B)`. Use that containment rule when checking expected results.

### CurvePolygon length (3.5.0)

`ST_Length` now returns zero for a `CurvePolygon`.

### GEOS 3.13 predicate results (3.5.0)

With GEOS 3.13's RelateNG, zero-length `LineString` values are treated as the equivalent points, and the multi-valent endpoint boundary-node rule can produce different relate matrices. Relate matrices can also change for invalid `MultiPolygon` inputs with shared boundaries, so apply `ST_MakeValid` before relating those inputs.

### Seeded point generation (3.5.0)

`ST_GeneratePoints` can return a different point set for the same seed. Regenerate stored point sets or test fixtures that need to match the 3.5.0 output.

### Geohash round trips (3.7.0alpha1)

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

`ST_GeoHash` now round-trips cells decoded by `ST_GeomFromGeoHash`. Check comparisons that rely on hash strings produced by earlier versions.

### Removed collection aggregate (3.7.0alpha1)

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

`ST_MemCollect` was removed. Use the `ST_Collect(geom)` aggregate.

## Polygon coverages and spanning trees

### Cleaning polygon coverages (3.6-new-functions)

`ST_CoverageClean` is a window function that resolves polygon overlaps, closes small gaps, and aligns shared edges. It requires GEOS 3.14 or later. Use `OVER ()` for one coverage or partition the window by coverage ID.

`gapMaximumWidth` defaults to `0` and closes gaps narrower than the supplied width. `snappingDistance` defaults to `-1` for automatic vertex snapping. Set it to `0` to disable snapping. The overlap merge strategy assigns overlap to the neighbor with the longest common border by default (`MERGE_LONGEST_BORDER`). Choose `MERGE_MAX_AREA` for the largest area, `MERGE_MIN_AREA` for the smallest area, or `MERGE_MIN_INDEX` for the smallest input index.

```sql
SELECT id, ST_CoverageClean(geom, 0.25, -1, 'MERGE_MAX_AREA') OVER () AS geom
FROM (VALUES
  (1, 'POLYGON((0 0,2 0,2 2,0 2,0 0))'::geometry),
  (2, 'POLYGON((1 0,4 0,4 2,1 2,1 0))'::geometry)
) AS coverage(id, geom);
```

### Shared polygon coverage edges (3.7.0alpha1)

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

`ST_CoverageEdges` returns the distinct shared edges of a polygonal coverage as a `MultiLineString`.

### Minimum spanning tree (3.7.0alpha1)

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

`ST_MinimumSpanningTree` is a window function. Use it with an `OVER` clause to calculate a minimum spanning tree over the window's input rows.

## Rendering bounds and small parts

### Tile envelope clipping (3.6.0)

`ST_TileEnvelope` now clips its result to the tile plane extent. A positive margin on a tile at the edge of the plane stops at the plane boundary.

### Removing vertices outside a rendering view (3.6-new-functions)

`ST_RemoveIrrelevantPointsForView(geom, bounds, cartesian_hint)` takes `box2d` bounds and removes vertices while preserving rendering inside the rectangle. Available since PostGIS 3.5.0, it processes polygons and line strings, including their multi types. The optional `cartesian_hint` defaults to `false`. Setting it to `true` can remove more vertices, but projecting the result before rendering can introduce artifacts. Polygon results can self-intersect. Use `ST_IsValid` to check them and `ST_MakeValid` if they need repair.

```sql
SELECT ST_RemoveIrrelevantPointsForView(
  'LINESTRING(0 15,10 15,15 15,20 15,40 15)'::geometry,
  ST_MakeEnvelope(12, 12, 18, 18)::box2d,
  true
);
```

### Removing small rings and line strings (3.6-new-functions)

`ST_RemoveSmallParts(geom, minSizeX, minSizeY)` checks the width and height of each polygon ring or line string in the geometry's coordinate units. It removes a part when either dimension is strictly below its positive threshold. A zero or negative threshold disables that dimension's test. Available since PostGIS 3.5.0, it also handles multi geometries of those types. Removing an exterior ring drops its polygon, and removing all parts can yield an empty geometry.

```sql
SELECT ST_RemoveSmallParts(
  'MULTILINESTRING((0 0,10 80),(20 0,80 80))'::geometry,
  50, 50
);
```

## Curves, surfaces, and geometry construction

### Curved geometry accessors (3.5.0)

Use `ST_NumCurves` to count the curves in a compound curve and `ST_CurveN` to retrieve a component curve.

### MultiLineString inputs to ST_MakeLine (3.7.0alpha1)

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

`ST_MakeLine` now accepts `MultiLineString` inputs.

### Curved rings in ST_MakePolygon (3.7.0alpha1)

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

`ST_MakePolygon` accepts curved rings.

```sql
SELECT ST_MakePolygon('CIRCULARSTRING(0 0,1 1,2 0,1 -1,0 0)'::geometry);
```

### TIN and polyhedral surface patches (3.6.0)

`ST_NumGeometries` and `ST_GeometryN` now treat TINs and polyhedral surfaces as single geometries. Use `ST_NumPatches` to count their faces and `ST_PatchN` to extract a face.

```sql
SELECT ST_NumPatches(surface), ST_PatchN(surface, 1)
FROM (VALUES ('TIN Z (((0 0 0,1 0 0,0 1 0,0 0 0)))'::geometry)) AS mesh(surface);
```

### Surface inputs to ST_Multi (3.7.0alpha1)

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

`ST_Multi` now supports TINs and polyhedral surfaces.

### NURBS curves (3.7.0alpha1)

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

PostGIS now supports `NURBSCurve` geometries for non-uniform rational B-spline curves.

### Smoothing through input vertices (3.7.0alpha1)

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

`ST_CatmullSmoothing` smooths a geometry while retaining its original vertices.

## Distances, measures, and coordinate spans

### Maximum distance within a geometry (3.7.0alpha1)

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

The one-argument forms of `ST_MaxDistance` and `ST_LongestLine` measure or connect the farthest pair of points within one geometry.

```sql
SELECT ST_MaxDistance(geom), ST_LongestLine(geom)
FROM (VALUES ('MULTIPOINT((0 0),(3 0),(0 4))'::geometry)) AS input(geom);
```

### XYZ-based measure interpolation (3.7.0alpha1)

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

`ST_3DInterpolatePoint` interpolates a measure (M) using XYZ coordinates.

### Measure extrema and coordinate spans (2026-10-postgis-release-notes)

Use `ST_MMin` and `ST_MMax` to read a geometry's minimum and maximum M values. `ST_XSize`, `ST_YSize`, `ST_ZSize`, and `ST_MSize` return the span of the corresponding ordinate.

```sql
SELECT ST_MMin(geom), ST_MMax(geom), ST_MSize(geom)
FROM (VALUES ('LINESTRING M (0 0 2, 3 4 9)'::geometry)) AS input(geom);
```

## GeoJSON, EWKT, GML, and X3D

### GeoJSON feature IDs and dependent views (3.5.0)

The record overload of `ST_AsGeoJSON` can promote a column to the GeoJSON feature's top-level `id`. Rebuild views and materialized views that use this overload when upgrading to the new signature.

```sql
SELECT ST_AsGeoJSON(f, id_column => 'id')
FROM (VALUES (7, 'POINT(1 2)'::geometry)) AS f(id, geom);
```

### Duplicate GeoJSON properties (3.7.0alpha1)

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

`ST_AsGeoJSON` warns when the output would contain duplicate property keys.

### TIN dimensional qualifiers in EWKT (3.7.0alpha1)

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

`ST_AsEWKT` preserves `Z` and `ZM` dimensional qualifiers for TINs.

### Curved GML input (2026-10-postgis-release-notes)

`ST_GeomFromGML` accepts GML `ArcString` elements and curved polygon rings.

### X3D geometry output (2026-10-postgis-release-notes)

`ST_AsX3D` emits `NURBSCURVE` geometries as X3D `NurbsCurve` nodes and linearizes other curve geometries. It also emits valid coordinate nodes for 2D polygons, multi-geometries, and geometry collections.

## SFCGAL names and operations

### SFCGAL function names (3.5.0)

The functions provided by `postgis_sfcgal` now use the `CG_` prefix, and their old `ST_` names are deprecated.

### Measured straight skeletons (3.5.0)

Use `CG_StraightSkeleton` in place of `ST_StraightSkeleton` and pass `true` as the second argument to store distance as the result's M coordinate.

```sql
SELECT CG_StraightSkeleton(
  'POLYGON((0 0,4 0,4 4,0 4,0 0))'::geometry, true
);
```

### SFCGAL polygon partitioning (3.5.0)

`postgis_sfcgal` adds `CG_YMonotonePartition` for y-monotone pieces and `CG_ApproxConvexPartition`, `CG_GreeneApproxConvexPartition`, and `CG_OptimalConvexPartition` for convex pieces.

### SFCGAL visibility and extrusion (3.5.0)

Use `CG_Visibility` for polygon visibility and `CG_ExtrudeStraightSkeleton` for straight-skeleton extrusion.

### SFCGAL measures (3.6.0)

`postgis_sfcgal` supports geometry M coordinates with SFCGAL 1.5 or later.

### Three-dimensional alpha wrapping (3.6.0)

Use `CG_3DAlphaWrapping` to construct a 3D surface enclosing the input geometry.

### SFCGAL 2 operations (3.6.0)

The SFCGAL 2 additions expose scaling, translation, rotation, 3D buffering, and straight-skeleton partitioning through `postgis_sfcgal`.

### Alpha shape result type (3.7.0alpha1)

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

`CG_AlphaShape` now returns a `MultiPolygon`. Update callers that expect a `Polygon`, including columns with a polygon-only typmod.
