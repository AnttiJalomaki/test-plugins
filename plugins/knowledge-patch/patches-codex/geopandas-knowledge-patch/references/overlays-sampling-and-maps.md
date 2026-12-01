# Overlays, Sampling, and Maps

## Shared column names in identity overlays

Source: `1.1.1`.

`overlay(..., how="identity")` again handles matching column names in the two input
GeoDataFrames.

## Geometry type filtering in empty overlays

Source: `1.1.4`.

`geopandas.overlay(left, right, keep_geom_type=True)` handles empty GeoDataFrames,
such as when a filter leaves an input with zero rows.

## Removed seed keyword

Source: `2026-09-geopandas-release-notes`.

`sample_points` has removed the `seed` keyword. Pass the seed using `rng`.

## Per-geometry sample sizes with pointpats

Source: `1.1.3`.

`GeoSeries.sample_points` accepts a list-like `size` with pointpats methods. Supply
one count per input geometry. For a two-geometry series and a pointpats sampler
name in `method`, pass the counts as follows.

```python
points = geometries.sample_points(size=[3, 5], method=method)
```

## Reproducible pointpats sampling

Source: `1.1.3`.

Pass `rng` to `GeoSeries.sample_points` to fix the random state when using a
pointpats method.

```python
points = geometries.sample_points(size=5, method=method, rng=42)
```

## Sampled point order

Source: `1.1.4`.

The x-coordinate order of points in each `MultiPoint` returned by
`GeoSeries.sample_points()` is unspecified. Sort the points explicitly if your code
requires ascending x-coordinates.

## Sampling zero-area polygons

Source: `2026-09-geopandas-release-notes`.

`GeoSeries.sample_points()` returns an empty `MultiPoint` for zero-area polygons
such as collapsed rings, avoiding a stalled sampling call.

## Matplotlib collections in static plots

Source: `2026-09-geopandas-release-notes`.

The composition of Matplotlib collections produced by GeoPandas plots has changed.
Check code that edits plot artists through `ax.collections` by position.

## Plotting with pandas Index values

Source: `1.1.0`.

`GeoDataFrame.plot` accepts a pandas `Index` as the values used to color geometries.
For example, `gdf.plot(column=gdf.index)` colors geometries using the frame's index
values.

## Categorical styles and plot legends

Source: `2026-09-geopandas-release-notes`.

Categorical plots accept mappings from categories to colors or other styles, and
categorical colormaps now assign colors to improve contrast. Matplotlib legends
show geometry types and styles, and `ax.legend()` can create a single legend for a
layered map.

## Colorbars for classified plots

Source: `2026-09-geopandas-release-notes`.

For continuous data plotted with a classification scheme, use
`gdf.plot(column="population", scheme="quantiles", legend=True, legend_kwds={"colorbar": True})`
to draw a colorbar. Classified plots honor `vmin` and `vmax`, and the colorbar shows
extensions where those bounds clip the values.

## CRS units on plot axes

Source: `2026-09-geopandas-release-notes`.

Static plots label axes with units from the CRS. Use `gdf.plot(add_labels=False)` to
turn those labels off.

## Basemaps on static plots

Source: `2026-09-geopandas-release-notes`.

Pass a basemap through the `tiles` keyword to `gdf.plot()`. This requires contextily.

## Greedy polygon coloring

Source: `2026-09-geopandas-release-notes`.

Use `polygons.plot(scheme="greedy")` to assign different colors to adjacent polygons.
This requires mapclassify and libpysal.

## Custom legend labels in explore

Source: `1.1.4`.

`GeoDataFrame.explore()` honors `legend_kwds["labels"]` for categorical and boolean
columns.

```python
gdf.explore(column="is_open", legend_kwds={"labels": ["Closed", "Open"]})
```
