# Compatibility and pandas interop

## Dependency minimums

GeoPandas 1.1.0 requires Python 3.10, pandas 2.0, NumPy 1.24, and pyproj 3.5
or newer. Minimum tested optional dependency versions are Fiona 1.8.21,
SciPy 1.9, Matplotlib 3.7, mapclassify 2.5, folium 0.12, and SQLAlchemy 2.0.

GeoPandas 1.2 requires Python 3.11, pandas 2.2, NumPy 2.0, pyproj 3.7,
and Shapely 2.1 or newer. Updated minimum tested optional dependency versions
include Matplotlib 3.9, mapclassify 2.7, folium 0.15, and PyArrow 15.0
(`2026-09-geopandas-release-notes`).

## Removed geometry methods

`GeoSeries.select` has been removed. Use `geom_equals_exact` in place of the
removed `geom_almost_equals` (1.1.0).

## Removed use_pygeos option

Remove assignments to `geopandas.options.use_pygeos`, which was already inactive
and has now been removed (`2026-09-geopandas-release-notes`).

## Named Series passed to set_geometry

Since 1.0, `set_geometry(ser)` uses `ser.name` when it is set and retains the old
geometry column if the names differ. To replace the existing active column, use:

```python
gdf.set_geometry(ser.rename(gdf.active_geometry_name))
```

The `GeoDataFrame(..., geometry=ser)` constructor still names the column
`"geometry"`.

## Migrating set_geometry calls that drop the old column

GeoPandas 1.0 deprecates the `drop` argument to `set_geometry`. Omit explicit
`drop=False`. To reproduce `drop=True` when switching to a different existing
geometry column:

```python
old_name = gdf.active_geometry_name
gdf = gdf.set_geometry("alternate").drop(columns=old_name).rename_geometry(old_name)
```

## Selecting columns that exclude the active geometry

Selecting columns that retain a geometry-typed column but omit the active one
returns a GeoDataFrame whose active geometry is unset. Call
`subset.set_geometry("alternate")` before using `subset.geometry` or `subset.crs`.

```python
subset = subset.set_geometry("alternate")
```

## Deleting the last geometry column

`del gdf["geometry"]` converts `gdf` to a pandas `DataFrame` if the deletion
leaves it with no geometry columns (1.1.2).

## Enum labels for geometry columns

The `GeoDataFrame` constructor recognizes an enum member passed as `geometry=`
as an existing column label (1.1.0).

```python
from enum import Enum
import geopandas as gpd

class Column(Enum):
    SHAPE = "shape"

gdf = gpd.GeoDataFrame({Column.SHAPE: gpd.points_from_xy([0], [0])}, geometry=Column.SHAPE)
```

## Single missing geometry in the constructor

The `GeoDataFrame` constructor again accepts `np.nan` as the sole geometry value
(1.1.1).

## Geometry accessor for pandas Series

Import `geopandas.accessors` to register `.geo` on pandas Series and call
GeoSeries methods on a Series holding geometries (1.1.0).

```python
import geopandas as gpd
import geopandas.accessors
import pandas as pd

points = pd.Series(gpd.points_from_xy([0, 1], [0, 1]))
buffers = points.geo.buffer(1)
```

## Named geometry aggregations

Named aggregations in `GroupBy.agg` can target geometry columns. For example,
`gdf.groupby("region").agg(first_geometry=("geometry", "first"))` returns the
first geometry for each region under the name `first_geometry` (1.1.0).

## Geometry dtype and CRS when adding rows with pandas 3.1

With pandas 3.1, assigning column values via `.loc` at a new row index preserves
the geometry column's dtype and CRS (1.1.3).

## CRS in geometry value counts

`GeoSeries.value_counts()` preserves the input GeoSeries CRS on the result
index (1.1.2).

## Exploding multiple attribute columns

`gdf.explode(["tags", "codes"])` uses pandas' multi-column explode behavior when
all selected columns are non-geometry columns
(`2026-09-geopandas-release-notes`).

## Part index dtype on 32-bit platforms

The part index level from `explode(index_parts=True)` and
`get_coordinates(index_parts=True)` now uses `int64` on 32-bit platforms
(`2026-09-geopandas-release-notes`).
