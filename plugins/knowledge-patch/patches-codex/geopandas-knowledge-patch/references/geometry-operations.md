# Geometry Operations

## Explicit alignment in geometry operations

Source: `changelog` (since GeoPandas 1.0).

Binary geometry methods default to `align=None`, which aligns by index and warns
if the indices differ. Pass `align=True` to align without the warning, as in
`left.intersection(right, align=True)`. For per-row Series arguments such as buffer
distances, match the geometry index before calling the method to avoid a
`ValueError`.

## Buffer segment count

Source: `2026-09-geopandas-release-notes`.

The `resolution` keyword to `buffer` is deprecated. Use
`gdf.geometry.buffer(10, quad_segs=8)` to set the number of segments per quarter
circle.

## Collective Delaunay triangulation

Source: `changelog` (since GeoPandas 1.0).

GeoPandas' `delaunay_triangles()` triangulates all input geometries together. Use
`shapely.delaunay_triangles(gdf.geometry)` to triangulate each row separately.

## Geometry repair options

Source: `changelog` (GeoPandas 1.1).

`make_valid(method=..., keep_collapsed=...)` exposes the repair algorithm and
treatment of collapsed components. For example,
`gdf.geometry.make_valid(method="linework", keep_collapsed=True)` selects linework
repair and retains collapsed components.

## Validating polygonal coverages

Source: `1.1.0`.

Use `is_valid_coverage()` on a GeoSeries or GeoDataFrame to check the polygons as a
coverage. Use `invalid_coverage_edges()` to locate edges that make the coverage
invalid.

## Disjoint-subset unions

Source: `1.1.0-update-2`.

Pass `method="disjoint_subset"` to process non-intersecting subsets separately
during a union. In `dissolve`, the algorithm applies within each group.

```python
merged = gdf.geometry.union_all(method="disjoint_subset")
dissolved = gdf.dissolve("region", method="disjoint_subset")
```

## Precision grids in binary operations

Source: `2026-09-geopandas-release-notes`.

Pass `grid_size` to `union`, `difference`, `symmetric_difference`, or `intersection`
to snap coordinates to a precision grid during the operation. For example, use
`left.intersection(right, grid_size=0.01)`.

## Square and hexagonal grids

Source: `2026-09-geopandas-release-notes`.

`geopandas.make_grid` and `GeoSeries.make_grid` generate square or hexagonal grids
that cover the input geometry.

## Boolean spatial-index queries

Source: `1.1.0`.

`SpatialIndex.query` can return boolean match arrays with `output_format="dense"`
or `output_format="sparse"`. Sparse output requires SciPy.

```python
import geopandas as gpd

points = gpd.GeoSeries.from_wkt(["POINT (0 0)", "POINT (1 1)"])
matches = points.sindex.query(points, output_format="sparse")
```

## M coordinates

Source: `1.1.0`.

Use `has_m` to detect measured geometries and `m` to read the measure from points.
To include measures when extracting coordinates, call
`gdf.geometry.get_coordinates(include_m=True)`.

## Input row order after clipping

Source: `changelog` (since GeoPandas 1.0).

`sort=True` preserves input row order when clipping. Use
`gdf.clip(mask, sort=True)` when downstream code depends on that order.

## Spatial sorting of geometries

Source: `changelog` (since GeoPandas 0.13).

`gdf.sort_values("geometry")` orders geometries spatially along a Hilbert curve.
Use `gdf.geometry.hilbert_distance()` to obtain the sort keys directly.

## Clearing CRS metadata

Source: `changelog` (since GeoPandas 1.0).

`gdf.geometry.set_crs(None, allow_override=True)` returns a GeoSeries with its CRS
cleared and its coordinates intact.
