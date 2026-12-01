# pandas Integration

## Named Series passed to set_geometry

Source: `changelog` (since GeoPandas 1.0).

`set_geometry(ser)` uses `ser.name` when it is set and retains the old geometry
column if the names differ. To replace the existing active column, use
`gdf.set_geometry(ser.rename(gdf.active_geometry_name))`. The
`GeoDataFrame(..., geometry=ser)` constructor still names the column `"geometry"`.

## Migrating set_geometry calls that drop the old column

Source: `changelog` (GeoPandas 1.0).

The `drop` argument to `set_geometry` is deprecated. Omit explicit `drop=False` and
use the following to reproduce `drop=True` when switching to a different existing
geometry column.

```python
old_name = gdf.active_geometry_name
gdf = gdf.set_geometry("alternate").drop(columns=old_name).rename_geometry(old_name)
```

## Selecting columns that exclude the active geometry

Source: `changelog`.

Selecting columns that retain a geometry-typed column but omit the active one
returns a GeoDataFrame whose active geometry is unset. Call
`subset.set_geometry("alternate")` before using `subset.geometry` or `subset.crs`.

```python
subset = subset.set_geometry("alternate")
```

## Deleting the last geometry column

Source: `1.1.2`.

`del gdf["geometry"]` converts `gdf` to a pandas `DataFrame` if the deletion leaves
it with no geometry columns.

## Single missing geometry in the constructor

Source: `1.1.1`.

The `GeoDataFrame` constructor again accepts `np.nan` as the sole geometry value.

## Enum labels for geometry columns

Source: `1.1.0`.

The `GeoDataFrame` constructor recognizes an enum member passed as `geometry=` as
an existing column label.

```python
from enum import Enum
import geopandas as gpd

class Column(Enum):
    SHAPE = "shape"

gdf = gpd.GeoDataFrame({Column.SHAPE: gpd.points_from_xy([0], [0])}, geometry=Column.SHAPE)
```

## Geometry accessor for pandas Series

Source: `1.1.0`.

Import `geopandas.accessors` to register `.geo` on pandas Series and call GeoSeries
methods on a Series holding geometries.

```python
import geopandas as gpd
import geopandas.accessors
import pandas as pd

points = pd.Series(gpd.points_from_xy([0, 1], [0, 1]))
buffers = points.geo.buffer(1)
```

## Named geometry aggregations

Source: `1.1.0`.

Named aggregations in `GroupBy.agg` can target geometry columns. For example,
`gdf.groupby("region").agg(first_geometry=("geometry", "first"))` returns the first
geometry for each region under the name `first_geometry`.

## CRS in geometry value counts

Source: `1.1.2`.

`GeoSeries.value_counts()` preserves the input GeoSeries CRS on the result index.

## Geometry dtype and CRS when adding rows with pandas 3.1

Source: `1.1.3`.

With pandas 3.1, assigning column values via `.loc` at a new row index preserves the
geometry column's dtype and CRS.

## Right index names in spatial joins

Source: `changelog` (since GeoPandas 1.0).

`sjoin` uses the named right index as the name of the corresponding output column.
For a left spatial join that relies on `"index_right"`, check whether the right
index has a name before looking up that column.

## Exploding multiple attribute columns

Source: `2026-09-geopandas-release-notes`.

`gdf.explode(["tags", "codes"])` uses pandas' multi-column explode behavior when all
selected columns are non-geometry columns.

## Part index dtype on 32-bit platforms

Source: `2026-09-geopandas-release-notes`.

The part index level from `explode(index_parts=True)` and
`get_coordinates(index_parts=True)` now uses `int64` on 32-bit platforms.
