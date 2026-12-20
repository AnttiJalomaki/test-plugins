# Geometry and Processing

## Geometry processing and validation

### Seeded point generation
Version boundary: Changed in 3.5.0

Seeded `ST_GeneratePoints` calls produce a different pseudorandom point sequence. Previously generated seeded points need to be regenerated.

Source: <https://git.osgeo.org/gitea/postgis/postgis/raw/tag/3.5.0/NEWS>

### GEOS 3.13 predicate results
Version boundary: Changed in 3.5.0

With GEOS 3.13, RelateNG treats zero-length `LineString` values as equivalent points and may change relate matrices under the multi-valent endpoint boundary-node rule or for invalid `MultiPolygon` inputs with shared boundaries. Run `ST_MakeValid` on those invalid inputs before calculating the matrix.

Source: <https://git.osgeo.org/gitea/postgis/postgis/raw/tag/3.5.0/NEWS>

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

### Removing small polygon rings and linestrings
Version boundary: Added in 3.5.0

`ST_RemoveSmallParts(geom, minSizeX, minSizeY)` evaluates each exterior and interior ring of a polygon and each linestring independently, including in multi geometries. A part is dropped if it is narrower than a positive `minSizeX` or shorter in height than a positive `minSizeY`, with both thresholds in the geometry's coordinate-system units. The result can be empty.

```sql
SELECT ST_AsText(ST_RemoveSmallParts('LINESTRING(10 10,20 20)'::geometry, 50, 0));
-- LINESTRING EMPTY
```

Source: postgis-st_removesmallparts.md

## Preparing geometries for rendering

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

### Tile envelope clipping
Version boundary: Changed in 3.6.0

`ST_TileEnvelope` clips the returned envelope to the extent of the tile plane.

Source: <https://postgis.net/2025/09/PostGIS-3.6.0/>

## Measuring and inspecting geometries

### CurvePolygon length
Version boundary: Changed in 3.5.0

`ST_Length` now returns `0` for `CurvePolygon` inputs.

Source: <https://git.osgeo.org/gitea/postgis/postgis/raw/tag/3.5.0/NEWS>

### Measure extrema and coordinate spans
Version boundary: Added in 3.7.0

`ST_MMin` and `ST_MMax` return the minimum and maximum M coordinates. `ST_XSize`, `ST_YSize`, `ST_ZSize`, and `ST_MSize` return the spans along their respective axes.

```sql
SELECT ST_MMin(geom), ST_MMax(geom), ST_XSize(geom), ST_MSize(geom)
FROM (VALUES ('LINESTRING ZM (0 0 1 4,3 5 7 9)'::geometry)) AS input(geom);
```

Source: <https://postgis.net/docs/release_notes.html#release_notes_3_7_0>

- [TIN and polyhedral surface patches](../SKILL.md#tin-and-polyhedral-surface-patches)

## Converting geometry formats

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

- [GeoJSON feature IDs and dependent views](../SKILL.md#geojson-feature-ids-and-dependent-views)

## SFCGAL operations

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

- [SFCGAL function name migration](../SKILL.md#sfcgal-function-name-migration)

## Geometry construction and processing in 3.7.0alpha1

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

### SFCGAL alpha shape result
Version boundary: Changed in 3.7.0alpha1

`CG_AlphaShape` now returns a `MultiPolygon`.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

### Maximum distance and longest line within one geometry
Version boundary: Added in 3.7.0alpha1

`ST_MaxDistance` and `ST_LongestLine` both accept a single geometry to measure within it.

```sql
SELECT ST_MaxDistance(geom), ST_LongestLine(geom)
FROM (VALUES ('LINESTRING(0 0,3 4)'::geometry)) AS input(geom);
```

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

### Shared edges in polygon coverages
Version boundary: Added in 3.7.0alpha1

`ST_CoverageEdges` returns the distinct shared edges of a polygonal coverage as a `MultiLineString`.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

### Minimum spanning tree window function
Version boundary: Added in 3.7.0alpha1

`ST_MinimumSpanningTree` computes a minimum spanning tree and is called as a window function with `OVER`.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

### MultiLineString input to ST_MakeLine
Version boundary: Added in 3.7.0alpha1

`ST_MakeLine` accepts `MultiLineString` input.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

### TIN and surface input to ST_Multi
Version boundary: Added in 3.7.0alpha1

`ST_Multi` now supports TINs and surfaces.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

### Smoothing while retaining vertices
Version boundary: Added in 3.7.0alpha1

`ST_CatmullSmoothing` smooths a geometry while retaining its original vertices.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

### Measure interpolation from XYZ inputs
Version boundary: Added in 3.7.0alpha1

`ST_3DInterpolatePoint` interpolates M values from XYZ inputs.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

### Building polygons from curved rings
Version boundary: Added in 3.7.0alpha1

`ST_MakePolygon` accepts curved rings.

```sql
SELECT ST_MakePolygon(
  'CIRCULARSTRING(0 0,2 2,4 0,2 -2,0 0)'::geometry
);
```

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

- [ST_MemCollect aggregate](../SKILL.md#st_memcollect-aggregate)

## Geometry types and output in 3.7.0alpha1

> **Prerelease (`3.7.0alpha1`):** This guidance may change before stable release.

### Duplicate GeoJSON property keys
Version boundary: Changed in 3.7.0alpha1

`ST_AsGeoJSON` warns when it encounters duplicate property keys.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

### NURBS curves
Version boundary: Added in 3.7.0alpha1

PostGIS adds the `NURBSCurve` geometry type for non-uniform rational B-spline curves.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>

### TIN dimensional qualifiers in EWKT
Version boundary: Changed in 3.7.0alpha1

`ST_AsEWKT` preserves the `Z` and `ZM` dimensional qualifiers when serializing TINs.

Source: <https://postgis.net/2026/07/PostGIS-3.7.0alpha1/>
