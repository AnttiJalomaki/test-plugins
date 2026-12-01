# Overlays and exploration

## Input row order after clipping

GeoPandas 1.0 adds `sort=True` to preserve input row order when clipping. Use
`gdf.clip(mask, sort=True)` when downstream code depends on that order.

## Right index names in spatial joins

Since 1.0, `sjoin` uses the named right index as the name of the corresponding
output column. For a left spatial join that relies on `"index_right"`, check
whether the right index has a name before looking up that column.

## Shared column names in identity overlays

`overlay(..., how="identity")` again handles matching column names in the two
input GeoDataFrames (1.1.1).

## Geometry type filtering in empty overlays

`geopandas.overlay(left, right, keep_geom_type=True)` handles empty
GeoDataFrames, such as when a filter leaves an input with zero rows (1.1.4).

## Matplotlib collections in static plots

The composition of Matplotlib collections produced by GeoPandas plots has
changed. Check code that edits plot artists through `ax.collections` by position
(`2026-09-geopandas-release-notes`).

## Plotting with pandas Index values

`GeoDataFrame.plot` accepts a pandas `Index` as the values used to color
geometries. For example, `gdf.plot(column=gdf.index)` colors geometries using the
frame's index values (1.1.0).

## Categorical styles and plot legends

Categorical plots accept mappings from categories to colors or other styles,
and categorical colormaps now assign colors to improve contrast. Matplotlib
legends show geometry types and styles, and `ax.legend()` can create a single
legend for a layered map (`2026-09-geopandas-release-notes`).

## Colorbars for classified plots

For continuous data plotted with a classification scheme, use the following
to draw a colorbar (`2026-09-geopandas-release-notes`):

```python
gdf.plot(column="population", scheme="quantiles", legend=True, legend_kwds={"colorbar": True})
```

Classified plots honor `vmin` and `vmax`, and the colorbar shows extensions where
those bounds clip the values.

## CRS units on plot axes

Static plots label axes with units from the CRS. Use
`gdf.plot(add_labels=False)` to turn those labels off
(`2026-09-geopandas-release-notes`).

## Basemaps on static plots

Pass a basemap through the `tiles` keyword to `gdf.plot()`. This requires
contextily (`2026-09-geopandas-release-notes`).

## Greedy polygon coloring

Use `polygons.plot(scheme="greedy")` to assign different colors to adjacent
polygons. This requires mapclassify and libpysal
(`2026-09-geopandas-release-notes`).

## Custom legend labels in explore

`GeoDataFrame.explore()` honors `legend_kwds["labels"]` for categorical and
boolean columns (1.1.4).

```python
gdf.explore(column="is_open", legend_kwds={"labels": ["Closed", "Open"]})
```
