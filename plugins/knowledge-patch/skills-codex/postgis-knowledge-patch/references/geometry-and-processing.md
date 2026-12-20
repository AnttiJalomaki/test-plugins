# Geometry and processing

## Changes to existing geometry calls

### GeoJSON feature IDs and dependent views
Version boundary: Changed in 3.5.0

The record overload of `ST_AsGeoJSON` can use a column as the GeoJSON feature ID. Views and materialized views that call this overload must be rebuilt to use the new signature.

Source: <https://git.osgeo.org/gitea/postgis/postgis/raw/tag/3.5.0/NEWS>

### Seeded point generation
Version boundary: Changed in 3.5.0

Seeded `ST_GeneratePoints` calls produce a different pseudorandom point sequence. Previously generated seeded points need to be regenerated.

Source: <https://git.osgeo.org/gitea/postgis/postgis/raw/tag/3.5.0/NEWS>

### CurvePolygon length
Version boundary: Changed in 3.5.0

`ST_Length` now returns `0` for `CurvePolygon` inputs.

Source: <https://git.osgeo.org/gitea/postgis/postgis/raw/tag/3.5.0/NEWS>

### GEOS 3.13 predicate results
Version boundary: Changed in 3.5.0

With GEOS 3.13, RelateNG treats zero-length `LineString` values as equivalent points and may change relate matrices under the multi-valent endpoint boundary-node rule or for invalid `MultiPolygon` inputs with shared boundaries. Run `ST_MakeValid` on those invalid inputs before calculating the matrix.

Source: <https://git.osgeo.org/gitea/postgis/postgis/raw/tag/3.5.0/NEWS>

### Tile envelope clipping
Version boundary: Changed in 3.6.0

`ST_TileEnvelope` clips the returned envelope to the extent of the tile plane.

Source: <https://postgis.net/2025/09/PostGIS-3.6.0/>

### TIN and polyhedral surface patches
Version boundary: Changed in 3.6.0

`ST_NumGeometries` and `ST_GeometryN` treat `TIN` and `PolyhedralSurface` values as single geometries. Use `ST_NumPatches` to count their patches and `ST_PatchN` to retrieve a patch.

```sql
SELECT ST_NumPatches(geom), ST_AsText(ST_PatchN(geom, 1))
FROM (VALUES ('TIN(((0 0,1 0,0 1,0 0)))'::geometry)) AS surface(geom);
```

Source: <https://postgis.net/2025/09/PostGIS-3.6.0/>

### ST_MemCollect aggregate

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

Version boundary: Removed in 3.7.0alpha1

The `ST_MemCollect` aggregate is removed.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

### Duplicate GeoJSON property keys

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

Version boundary: Changed in 3.7.0alpha1

`ST_AsGeoJSON` warns when it encounters duplicate property keys.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

## Geometry metadata and type modifiers

### Constraint-based geometry metadata
Version boundary: Changed in 3.6.0

The `geometry_columns` view stops reading table constraints for geometry metadata in 3.6.0. PostGIS 3.6.1 restores constraint parsing.

Source: <https://postgis.net/docs/release_notes.html>

### Public geometry and geography typmod helpers
Version boundary: Removed in 3.7.0

Geometry and geography type modifier bit helpers have moved out of the public `liblwgeom` header.

Source: <https://postgis.net/docs/release_notes.html#release_notes_3_7_0>

### Constraint metadata for geometry in views

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

Version boundary: Changed in 3.7.0alpha1

`geometry_columns` infers constraint metadata for direct geometry columns in views and materialized views.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

### Metadata visibility with column grants
Version boundary: Changed in 3.7.0

PostGIS metadata views use column-level `SELECT` privileges to determine which columns a user can see.

Source: <https://postgis.net/docs/release_notes.html#release_notes_3_7_0>

### Unvalidated SRID constraints in geometry metadata
Version boundary: Changed in 3.7.0

`geometry_columns` can handle SRID check constraints declared `NOT VALID` without raising an error.

Source: <https://postgis.net/docs/release_notes.html#release_notes_3_7_0>

## SFCGAL operations

### SFCGAL function name migration
Version boundary: Deprecated in 3.5.0

SFCGAL functions now use the `CG_` prefix, and their previous `ST_` names are deprecated. Use `CG_StraightSkeleton` in place of `ST_StraightSkeleton`.

Source: <https://git.osgeo.org/gitea/postgis/postgis/raw/tag/3.5.0/NEWS>

### Straight-skeleton distances in M coordinates
Version boundary: Added in 3.5.0

`CG_StraightSkeleton` accepts an optional argument that stores distance in the result's M coordinates.

Source: <https://git.osgeo.org/gitea/postgis/postgis/raw/tag/3.5.0/NEWS>

### SFCGAL measures
Version boundary: Added in 3.6.0

The SFCGAL extension supports M coordinates with SFCGAL 1.5.0 or later.

Source: <https://postgis.net/2025/09/PostGIS-3.6.0/>

### Three-dimensional alpha wrapping
Version boundary: Added in 3.6.0

The SFCGAL extension adds `CG_3DAlphaWrapping` to compute a three-dimensional alpha wrap.

Source: <https://postgis.net/2025/09/PostGIS-3.6.0/>

### SFCGAL 2 operations
Version boundary: Added in 3.6.0

PostGIS exposes scaling, translation, rotation, 3D buffering and straight-skeleton partitioning operations from SFCGAL 2.

Source: <https://postgis.net/2025/09/PostGIS-3.6.0/>

### SFCGAL alpha shape result

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

Version boundary: Changed in 3.7.0alpha1

`CG_AlphaShape` now returns a `MultiPolygon`.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

## Polygon coverages and rendering

### Cleaning polygon coverages
Version boundary: Added in 3.6.0

`ST_CoverageClean` is a window function requiring GEOS 3.14.0 or later. It adjusts polygons to remove overlaps, close gaps smaller than `gapMaximumWidth` (default `0`), and match shared edges exactly so the result passes `ST_CoverageInvalidEdges` validation.

The default `snappingDistance` of `-1` selects a distance automatically, and `0` disables snapping. The overlap merge strategy assigns overlap to the neighbor with the longest common border (`MERGE_LONGEST_BORDER`, the default), largest area (`MERGE_MAX_AREA`), smallest area (`MERGE_MIN_AREA`), or smallest input index (`MERGE_MIN_INDEX`).

```sql
SELECT ST_CoverageClean(geom, 0.2) OVER () AS geom
FROM (VALUES
  ('POLYGON((0 0,1 0,1 1,0 1,0 0))'::geometry),
  ('POLYGON((1.1 0,2 0,2 1,1.1 1,1.1 0))'::geometry)
) AS parcels(geom);
```

Source: postgis-st-coverage-clean.md

### Removing vertices irrelevant to a rendering view
Version boundary: Added in 3.5.0

`ST_RemoveIrrelevantPointsForView(geom, bounds, cartesian_hint)` takes `box2d` bounds and removes vertices irrelevant to rendering within that box. It evaluates only polygons and linestrings, including their multi variants, and can introduce polygon self-intersections that `ST_IsValid` can detect and `ST_MakeValid` can repair.

The optional `cartesian_hint` defaults to `false`. Setting it to `true` can remove more vertices, but may cause rendering artifacts if the result is projected into a non-Cartesian coordinate system before rendering.

```sql
SELECT ST_RemoveIrrelevantPointsForView(
  'LINESTRING(0 15,10 15,15 15,20 15,30 15)'::geometry,
  ST_MakeEnvelope(12, 12, 18, 18)
);
```

Source: postgis-st_removeirrelevantpointsforview.md

### Removing small polygon rings and linestrings
Version boundary: Added in 3.5.0

`ST_RemoveSmallParts(geom, minSizeX, minSizeY)` evaluates each exterior and interior ring of a polygon and each linestring independently, including in multi geometries. A part is dropped if it is narrower than a positive `minSizeX` or shorter in height than a positive `minSizeY`, with both thresholds in the geometry's coordinate-system units. The result can be empty.

```sql
SELECT ST_AsText(ST_RemoveSmallParts('LINESTRING(10 10,20 20)'::geometry, 50, 0));
-- LINESTRING EMPTY
```

Source: postgis-st_removesmallparts.md

### Shared edges in polygon coverages

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

Version boundary: Added in 3.7.0alpha1

`ST_CoverageEdges` returns the distinct shared edges of a polygonal coverage as a `MultiLineString`.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

## Geometry construction and measurement

### Maximum distance and longest line within one geometry

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

Version boundary: Added in 3.7.0alpha1

`ST_MaxDistance` and `ST_LongestLine` both accept a single geometry to measure within it.

```sql
SELECT ST_MaxDistance(geom), ST_LongestLine(geom)
FROM (VALUES ('LINESTRING(0 0,3 4)'::geometry)) AS input(geom);
```

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

### Minimum spanning tree window function

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

Version boundary: Added in 3.7.0alpha1

`ST_MinimumSpanningTree` computes a minimum spanning tree and is called as a window function with `OVER`.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

### MultiLineString input to ST_MakeLine

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

Version boundary: Added in 3.7.0alpha1

`ST_MakeLine` accepts `MultiLineString` input.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

### TIN and surface input to ST_Multi

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

Version boundary: Added in 3.7.0alpha1

`ST_Multi` now supports TINs and surfaces.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

### Smoothing while retaining vertices

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

Version boundary: Added in 3.7.0alpha1

`ST_CatmullSmoothing` smooths a geometry while retaining its original vertices.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

### Measure interpolation from XYZ inputs

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

Version boundary: Added in 3.7.0alpha1

`ST_3DInterpolatePoint` interpolates M values from XYZ inputs.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

### Building polygons from curved rings

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

Version boundary: Added in 3.7.0alpha1

`ST_MakePolygon` accepts curved rings.

```sql
SELECT ST_MakePolygon(
  'CIRCULARSTRING(0 0,2 2,4 0,2 -2,0 0)'::geometry
);
```

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

### NURBS curves

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

Version boundary: Added in 3.7.0alpha1

PostGIS adds the `NURBSCurve` geometry type for non-uniform rational B-spline curves.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

### Measure extrema and coordinate spans
Version boundary: Added in 3.7.0

`ST_MMin` and `ST_MMax` return the minimum and maximum M coordinates. `ST_XSize`, `ST_YSize`, `ST_ZSize`, and `ST_MSize` return the spans along their respective axes.

```sql
SELECT ST_MMin(geom), ST_MMax(geom), ST_XSize(geom), ST_MSize(geom)
FROM (VALUES ('LINESTRING ZM (0 0 1 4,3 5 7 9)'::geometry)) AS input(geom);
```

Source: <https://postgis.net/docs/release_notes.html#release_notes_3_7_0>

## Geometry formats

### TIN dimensional qualifiers in EWKT

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

Version boundary: Changed in 3.7.0alpha1

`ST_AsEWKT` preserves the `Z` and `ZM` dimensional qualifiers when serializing TINs.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

### Geohash round trips
Version boundary: Changed in 3.7.0

`ST_GeoHash` can recover the original geohash from the geometry returned by `ST_GeomFromGeoHash`.

```sql
SELECT ST_GeoHash(ST_GeomFromGeoHash('9q8yy'));
```

Source: <https://postgis.net/docs/release_notes.html#release_notes_3_7_0>

### Curved GML input
Version boundary: Added in 3.7.0

`ST_GeomFromGML` accepts GML `ArcString` elements and curved polygon rings.

Source: <https://postgis.net/docs/release_notes.html#release_notes_3_7_0>

### X3D geometry output
Version boundary: Changed in 3.7.0

`ST_AsX3D` emits `NURBSCURVE` as an X3D `NurbsCurve` and linearizes other curve geometries. It now emits valid X3D coordinate nodes for 2D polygons, multi-geometries, and geometry collections.

Source: <https://postgis.net/docs/release_notes.html#release_notes_3_7_0>
