# Spatial and geometry

## Geometry types and coordinate reference systems

### Core `GEOMETRY` (1.5.0)

`GEOMETRY` is now a core type, with native support in the Postgres scanner and GeoArrow conversion for Arrow import and export. The `spatial` extension provides most geometry operations.

### CRS-aware geometry types (1.5.0)

Declare a CRS as part of the column type, for example `CREATE TABLE points (geom GEOMETRY('OGC:CRS84'));`. Spatial functions enforce matching input CRSs, and loading `spatial` registers the EPSG definitions.

## Axis order migration

### Spatial axis order (1.5.0)

Use `SET geometry_always_xy = true;` for longitude as X and latitude as Y in `ST_Distance_Spheroid`, `ST_Perimeter_Spheroid`, `ST_Area_Spheroid`, `ST_Distance_Sphere`, `ST_DWithin_Spheroid`, and `ST_Transform`. Set it to `false` to keep latitude first in the distance, perimeter, and area functions and use the CRS-defined axis order in `ST_Transform`. Leaving it unset keeps the old behavior and emits a warning.
