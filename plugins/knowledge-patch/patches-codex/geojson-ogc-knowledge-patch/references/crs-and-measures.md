# Coordinate reference systems and measures

## Coordinate system scope and order

From batch `1.0.0`: declare `coordRefSys` only at the root. It applies to `place`
and JSON-FG geometries in `properties`, including those in a collection.
Follow the declared CRS's axis order.

When there is no declaration, use CRS84 for two spatial coordinates or CRS84h
for three, excluding M from the count.

## References, epochs, and local systems

From batch `1.0.0`: `coordRefSys` accepts a URI, a `Reference` object with `href`
and an optional decimal-year `epoch` for dynamic coordinates, or an array of
such references for an ad hoc compound CRS.

For a local CRS with an unknown definition, use
`http://www.opengis.net/def/crs/OGC/0/Engineering2D` or
`http://www.opengis.net/def/crs/OGC/0/Engineering3D`.

```json
{
  "coordRefSys": [
    {"type": "Reference", "href": "http://www.opengis.net/def/crs/EPSG/0/4258", "epoch": 2016.47},
    "http://www.opengis.net/def/crs/EPSG/0/7837"
  ]
}
```

## Measure coordinates and inherited scope

From batch `1.0.0`: the nearest `measures` object on the geometry, feature, or
collection controls whether every position appends M after the spatial axes.
It uses a required Boolean `enabled` and optional `unit` and `description`
when enabled. Without a declaration, measures are disabled.

Geometries directly embedded in `base` or `geometries` inherit the parent scope
without their own `measures` member. Feature `place` declarations also have the
schema constraint described below.

Declare `measures` conformance whenever any JSON-FG object contains a
`measures` member, even with `enabled: false`.

## Feature place: reconciling Core and the schema

Batch `1.0.0` states that a standard GeoJSON geometry type in `place` can use
CRS84 or CRS84h only when that geometry itself has a `measures` member. Batch
`1.0` identifies this as the Core 8.4.5 condition, but also reports that Annex
B.3 rejects `measures` inside a feature's `place` object.

For a standard GeoJSON geometry in a feature's `place`, declare `measures` on the feature or collection and use a CRS other than CRS84 or CRS84h. A projected CRS is one option. This schema-backed guidance
from batch `1.0` takes precedence over the batch `1.0.0` example that puts
`measures` inside `place`.
[Feature schema](https://docs.ogc.org/is/21-045r1/21-045r1.html#schema-feature) ·
[Core 8.4.5](https://docs.ogc.org/is/21-045r1/21-045r1.html#core_place-geometries)

```json
{
  "type": "Feature",
  "conformsTo": [
    "http://www.opengis.net/spec/json-fg-1/1.0/conf/core",
    "http://www.opengis.net/spec/json-fg-1/1.0/conf/measures"
  ],
  "coordRefSys": "http://www.opengis.net/def/crs/EPSG/0/27700",
  "measures": {"enabled": true, "unit": "km"},
  "geometry": null,
  "place": {"type": "LineString", "coordinates": [[132440.63, 651435.92, 0], [133440.63, 651435.92, 1]]},
  "properties": {}
}
```
