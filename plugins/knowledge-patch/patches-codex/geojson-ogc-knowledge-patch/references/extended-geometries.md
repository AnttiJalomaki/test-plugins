# Extended geometries

## Polyhedral solids

From batch `1.0.0`: in a 3D CRS, `Polyhedron.coordinates` is a nonempty array
of watertight MultiPolygon-shaped shells with closed rings and XYZ or XYZM
positions. The exterior shell comes first; any voids are inside it,
nonintersecting, and unnested.

Viewed from outside the solid, exterior faces are counterclockwise and void
faces clockwise. Each entry in `MultiPolyhedron.coordinates` represents a
valid polyhedron whose volume can overlap the other entries.

```json
{
  "type": "Polyhedron",
  "conformsTo": ["http://www.opengis.net/spec/json-fg-1/1.0/conf/core", "http://www.opengis.net/spec/json-fg-1/1.0/conf/polyhedra"],
  "coordRefSys": "http://www.opengis.net/def/crs/OGC/0/Engineering3D",
  "coordinates": [[
    [[[0,0,0], [0,1,0], [1,0,0], [0,0,0]]],
    [[[0,0,0], [1,0,0], [0,0,1], [0,0,0]]],
    [[[0,0,0], [0,0,1], [0,1,0], [0,0,0]]],
    [[[1,0,0], [0,1,0], [0,0,1], [1,0,0]]]
  ]]
}
```

## Prisms and prism aggregates

From batch `1.0.0`: a `Prism` extrudes a valid 2D `base` with XY or XYM
positions up to `upper` from an optional `lower`. Both heights are in the
third axis's valid coordinate range, with `lower` at or below `upper`.

Use a 3D CRS, including an ad hoc horizontal-plus-vertical compound CRS when
needed. Use `MultiPrism` to aggregate prism objects.

```json
{
  "type": "Prism",
  "conformsTo": ["http://www.opengis.net/spec/json-fg-1/1.0/conf/core", "http://www.opengis.net/spec/json-fg-1/1.0/conf/prisms"],
  "coordRefSys": "http://www.opengis.net/def/crs/OGC/0/Engineering3D",
  "base": {"type": "Point", "coordinates": [10, 20]},
  "lower": 0,
  "upper": 25
}
```

From batch `1.0`: `Prism.base` accepts `Point`, `LineString`, `Polygon`, or
their `Multi` forms. A `MultiPrism` stores complete `Prism` objects in its
`prisms` array and keeps any shared metadata on the enclosing object.
[Geometry schema](https://docs.ogc.org/is/21-045r1/21-045r1.html#schema-geometry-object)

```json
{
  "type": "MultiPrism",
  "conformsTo": [
    "http://www.opengis.net/spec/json-fg-1/1.0/conf/core",
    "http://www.opengis.net/spec/json-fg-1/1.0/conf/prisms"
  ],
  "coordRefSys": "http://www.opengis.net/def/crs/OGC/0/Engineering3D",
  "prisms": [
    {"type": "Prism", "base": {"type": "Point", "coordinates": [10, 20]}, "lower": 0, "upper": 25},
    {"type": "Prism", "base": {"type": "Point", "coordinates": [30, 40]}, "lower": 0, "upper": 20}
  ]
}
```

## Circular strings

From batch `1.0.0`: `CircularString.coordinates` has 3, 5, 7, 9, or 11
positions for one to five connected arcs. Each arc passes through three
distinct, noncollinear positions and shares its last position with the next
arc.

XY determines the curve; Z and M are linearly interpolated along it. A full
circle can use five positions with identical first and last positions and
two equal-radius arcs.

## Curve and surface aggregates

From batch `1.0.0`:

| Member | Contents |
| --- | --- |
| `CompoundCurve.geometries` | `LineString` and `CircularString` components joined end-to-end |
| `CurvePolygon.geometries` | Closed `LineString`, `CircularString`, or `CompoundCurve` rings, exterior first |
| `MultiCurve.geometries` | `LineString`, `CircularString`, or `CompoundCurve` objects |
| `MultiSurface.geometries` | `Polygon` or `CurvePolygon` objects |

```json
{
  "type": "CurvePolygon",
  "conformsTo": ["http://www.opengis.net/spec/json-fg-1/1.0/conf/core", "http://www.opengis.net/spec/json-fg-1/1.0/conf/circular-arcs"],
  "geometries": [{"type": "CircularString", "coordinates": [[1,0], [0,1], [-1,0], [0,-1], [1,0]]}]
}
```

## CityJSON and vector conversion

From batch `json-fg-source`: the JSON-FG 0.2 implementation list identifies
the `cityjson2jsonfg` command-line tool for CityJSON conversion with polyhedron
support. It lists partial polyhedron support for GDAL's JSON-FG vector driver
and marks prism support as unavailable for both converters.
[Converter support](https://github.com/opengeospatial/ogc-feat-geo-json#converters)
