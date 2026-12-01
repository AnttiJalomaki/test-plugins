# Geometry operations

## Explicit alignment in geometry operations

Since 1.0, binary geometry methods default to `align=None`, which aligns by index
and warns if the indices differ. Pass `align=True` to align without the warning,
as in `left.intersection(right, align=True)`. For per-row Series arguments such
as buffer distances, match the geometry index before calling the method to avoid
a `ValueError`.

## Buffer segment count

The `resolution` keyword to `buffer` is deprecated. Use
`gdf.geometry.buffer(10, quad_segs=8)` to set the number of segments per quarter
circle (`2026-09-geopandas-release-notes`).

## Precision grids in binary operations

Pass `grid_size` to `union`, `difference`, `symmetric_difference`, or
`intersection` to snap coordinates to a precision grid during the operation.
For example, use `left.intersection(right, grid_size=0.01)`
(`2026-09-geopandas-release-notes`).

## Disjoint-subset unions

Pass `method="disjoint_subset"` to process non-intersecting subsets separately
during a union. In `dissolve`, the algorithm applies within each group
(1.1.0-update-2).

```python
merged = gdf.geometry.union_all(method="disjoint_subset")
dissolved = gdf.dissolve("region", method="disjoint_subset")
```

## Validating polygonal coverages

Use `is_valid_coverage()` on a GeoSeries or GeoDataFrame to check the polygons
as a coverage. Use `invalid_coverage_edges()` to locate edges that make the
coverage invalid (1.1.0).

## Geometry repair options

GeoPandas 1.1 exposes the repair algorithm and treatment of collapsed components
through `make_valid(method=..., keep_collapsed=...)`. For example,
`gdf.geometry.make_valid(method="linework", keep_collapsed=True)` selects
linework repair and retains collapsed components.

## Collective Delaunay triangulation

Since 1.0, GeoPandas' `delaunay_triangles()` triangulates all input geometries
together. Use `shapely.delaunay_triangles(gdf.geometry)` to triangulate each row
separately.

## Boolean spatial-index queries

`SpatialIndex.query` can return boolean match arrays with `output_format="dense"`
or `output_format="sparse"`. Sparse output requires SciPy (1.1.0).

```python
import geopandas as gpd

points = gpd.GeoSeries.from_wkt(["POINT (0 0)", "POINT (1 1)"])
matches = points.sindex.query(points, output_format="sparse")
```

## M coordinates

Use `has_m` to detect measured geometries and `m` to read the measure from
points. To include measures when extracting coordinates, call
`gdf.geometry.get_coordinates(include_m=True)` (1.1.0).

## Clearing CRS metadata

Since 1.0, `gdf.geometry.set_crs(None, allow_override=True)` returns a GeoSeries
with its CRS cleared and its coordinates intact.

## Spatial sorting of geometries

Since 0.13, `gdf.sort_values("geometry")` orders geometries spatially along a
Hilbert curve. Use `gdf.geometry.hilbert_distance()` to obtain the sort keys
directly.

## Square and hexagonal grids

`geopandas.make_grid` and `GeoSeries.make_grid` generate square or hexagonal grids
that cover the input geometry (`2026-09-geopandas-release-notes`).

## Removed seed keyword

`sample_points` has removed the `seed` keyword. Pass the seed using `rng`
(`2026-09-geopandas-release-notes`).

## Per-geometry sample sizes with pointpats

`GeoSeries.sample_points` accepts a list-like `size` with pointpats methods.
Supply one count per input geometry. For a two-geometry series and a pointpats
sampler name in `method`, pass the counts as follows (1.1.3):

```python
points = geometries.sample_points(size=[3, 5], method=method)
```

## Reproducible pointpats sampling

Pass `rng` to `GeoSeries.sample_points` to fix the random state when using a
pointpats method (1.1.3).

```python
points = geometries.sample_points(size=5, method=method, rng=42)
```

## Sampled point order

The x-coordinate order of points in each `MultiPoint` returned by
`GeoSeries.sample_points()` is unspecified. Sort the points explicitly if your
code requires ascending x-coordinates (1.1.4).

## Sampling zero-area polygons

`GeoSeries.sample_points()` returns an empty `MultiPoint` for zero-area polygons
such as collapsed rings, avoiding a stalled sampling call
(`2026-09-geopandas-release-notes`).
