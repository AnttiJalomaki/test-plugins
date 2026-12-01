# Dependency Compatibility

## Dependency minimums

GeoPandas 1.1.0 requires the following versions or newer (source: `1.1.0`).

| Required dependency | Minimum |
| --- | --- |
| Python | 3.10 |
| pandas | 2.0 |
| NumPy | 1.24 |
| pyproj | 3.5 |

The minimum tested versions for optional dependencies in that batch are:

| Optional dependency | Minimum tested |
| --- | --- |
| Fiona | 1.8.21 |
| SciPy | 1.9 |
| Matplotlib | 3.7 |
| mapclassify | 2.5 |
| folium | 0.12 |
| SQLAlchemy | 2.0 |

GeoPandas 1.2 requires the following versions or newer
(source: `2026-09-geopandas-release-notes`).

| Required dependency | Minimum |
| --- | --- |
| Python | 3.11 |
| pandas | 2.2 |
| NumPy | 2.0 |
| pyproj | 3.7 |
| Shapely | 2.1 |

The updated minimum tested versions for optional dependencies include:

| Optional dependency | Minimum tested |
| --- | --- |
| Matplotlib | 3.9 |
| mapclassify | 2.7 |
| folium | 0.15 |
| PyArrow | 15.0 |

## Removed geometry methods

Source: `1.1.0`.

`GeoSeries.select` has been removed. Use `geom_equals_exact` in place of the removed
`geom_almost_equals`.

## Removed use_pygeos option

Source: `2026-09-geopandas-release-notes`.

Remove any assignments to `geopandas.options.use_pygeos`, which was already inactive
and has now been removed.
