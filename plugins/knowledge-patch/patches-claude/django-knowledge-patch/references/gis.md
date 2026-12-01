# GIS and Spatial Features

## Spatial input validation

### Spatial lookup input types (5.2.17)

GeoDjango spatial lookups now reject dictionaries and strings that cannot be parsed as a `GEOSGeometry`. Model field assignments accept both input types, so validate untrusted raster inputs before assigning them.

### Geometry collection limits (5.2.17)

WKT allows a maximum `GEOMETRYCOLLECTION` nesting depth of 198, while WKB allows at most 198 `GEOMETRYCOLLECTION` objects in total. Customize the limit with `max_geom_collections` on `GEOSGeometry` or on a form or model `GeometryField`. GeoJSON inputs are exempt.

```python
from django.contrib.gis.geos import GEOSGeometry

geometry = GEOSGeometry("GEOMETRYCOLLECTION (POINT (1 2))", max_geom_collections=32)
```

## Geometry representations and coordinates

### OGR coordinate dimensions (5.1)

Replace assignments to `OGRGeometry.coord_dim` with `set_3d(True)` or `set_3d(False)` and check for Z with `is_3d`. For measured geometries, use `is_measured` and `set_measured()`, and read a point’s measure through `Point.m`.

### Curved OGR geometries (5.2)

`OGRGeometry` supports curved types such as `CircularString` and `CurvePolygon`. Check `geometry.has_curve` and use `get_linear_geometry()` or `get_curve_geometry()` to obtain the corresponding representation.

### SRIDs for WKT and WKB (5.1)

Pass `srid` to `FromWKT()` or `FromWKB()` to set the geometry’s spatial reference, for example `FromWKT(Value("POINT (0 0)"), srid=4326)`. Oracle ignores the argument.

## Backend functions and lookups

### Spatial functions on additional backends (5.1)

`BoundingCircle` works on SpatiaLite 5.1 and later, and `Collect` works on MySQL 8.0.24 and later.

### MySQL spatial lookups (5.2)

MySQL now supports GeoDjango’s `coveredby` and `covers` lookups on geometry fields.

### Spatial queries on MariaDB (6.0)

MariaDB 12.0.1 and later support the `coveredby` and `isvalid` lookups, `Collect` aggregate, and `GeoHash` and `IsValid` database functions.

## GeoIP lookup inputs, results, and databases

### GeoIP2 inputs and results (5.1)

`GeoIP2` accepts `IPv4Address` and `IPv6Address` objects from `ipaddress`. `country()` exposes `continent_code`, `continent_name`, and `is_in_european_union`, while `city()` adds `accuracy_radius` and `region_name` and exposes `metro_code` and `region_code` as aliases for `dma_code` and `region`.

### GeoIP2 database selection (5.1)

When given a directory, `GeoIP2` opens a single database and picks the city database if present. Pass the country database’s file path to the constructor to select it explicitly.

## Map widgets

### Geometry widget base layers (6.0)

Set `BaseGeometryWidget.base_layer` to supply a JavaScript map layer for a custom tile provider. Geometry widget templates now render without inline JavaScript, so update any template overrides to match the new layout.
