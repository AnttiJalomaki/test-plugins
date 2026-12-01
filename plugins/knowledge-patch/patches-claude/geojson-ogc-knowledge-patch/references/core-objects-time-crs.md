# Core objects, time, and coordinate reference systems

## Root conformance declarations

From batch `1.0.0`: a root FeatureCollection, Feature, or standalone geometry
must declare `conformsTo` as an array containing
`http://www.opengis.net/spec/json-fg-1/1.0/conf/core`.
Nested JSON-FG objects omit the member.
For every class used in the document, add the URI with the same prefix and
the appropriate suffix: `polyhedra`, `prisms`, `circular-arcs`, `measures`,
or `types-schemas`.

## Validate documents and standard geometries

From batch `1.0.0`: a Core document must satisfy the root-object JSON Schema.
Readers and writers can leave validation to conformance testing.
OGC Simple Features Access Part 1 validity rules also apply to standard
geometry types in JSON-FG, including curve components and prism bases.
See [Core requirements](https://docs.ogc.org/is/21-045r1/21-045r1.html).

From batch `1.0`: use a JSON Schema Draft 2020-12 validator with the unversioned
root schema ID `https://schemas.opengis.net/json-fg/jsonfg-root-object.json`.
The `time` schema requires at least one member when its value is an object.
It checks dates and timestamps with patterns, so conformance tests also need
to check calendar validity.
See [Annex B](https://docs.ogc.org/is/21-045r1/21-045r1.html#schemas).

## Primary geometry and GeoJSON fallback

From batch `1.0.0`: encode ordinary unmeasured GeoJSON geometries in CRS84 or
CRS84h in `geometry`, with `place` omitted or null.
Use `place` for another CRS, an extended geometry type, or a measured geometry.
Set `geometry` to null or a distinct WGS 84 fallback free of JSON-FG extensions
such as `coordRefSys` and `measures`.

```json
{
  "type": "Feature",
  "conformsTo": ["http://www.opengis.net/spec/json-fg-1/1.0/conf/core"],
  "coordRefSys": "http://www.opengis.net/def/crs/EPSG/0/27700",
  "geometry": {"type": "Point", "coordinates": [-6.2580609, 55.6824121]},
  "place": {"type": "Point", "coordinates": [132440.63, 651435.92]},
  "properties": {}
}
```

Each feature's `geometry` and `place` must have a consistent coordinate dimension
within that geometry. `GeometryCollection` groups standard GeoJSON geometry
types in a shared CRS.

## Coordinate system scope and order

From batch `1.0.0`: declare `coordRefSys` only at the root, where it applies to
`place` and JSON-FG geometries in `properties`, including those in a collection.
Follow the declared CRS's axis order.
When there is no declaration, use CRS84 for two spatial coordinates or CRS84h
for three, excluding M from the count.

## CRS references, epochs, and unknown local systems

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

## Feature time

From batch `1.0.0`: `time` can be absent, null, or an extensible object containing
an RFC 3339 `date`, a `timestamp` in UTC with `Z`, and/or a closed two-element
`interval`.
The interval endpoints have matching granularity, the start is at or before
the end, and `".."` denotes an unbounded endpoint.
When members occur together, their values must intersect at their respective
granularities, and clients should prefer `interval` when present.
The object-member and calendar checks are described under validation above.

```json
{"time": {"timestamp": "2014-04-24T10:50:18Z", "interval": ["2014-04-24T10:50:18Z", ".."]}}
```

## Missing elevation in a GeoJSON fallback

From batch `geojson-rfc`: when height or depth matters, interpret a
two-coordinate position in the GeoJSON fallback as being at local ground or
sea level.
See [RFC 7946 §4](https://www.rfc-editor.org/rfc/rfc7946.html#section-4).

## Bounding boxes at the poles

From batch `geojson-rfc`: for a full polar cap, set west and east limits to
`-180` and `180`, with the north limit at `90` or the south limit at `-90`.
A box that touches a pole as a slice keeps its own longitude limits, as in
`[20, 80, 40, 90]` for a slice of the cap `[-180, 80, 180, 90]`.
See [RFC 7946 §5.3](https://www.rfc-editor.org/rfc/rfc7946.html#section-5.3).

## Defining members in GeoJSON validation

From batch `geojson-rfc`: reserve `features` for FeatureCollections,
`geometry` and `properties` for Features, and `coordinates` and `geometries`
for Geometry objects.
Reject these defining members when they appear directly on a GeoJSON object
of the wrong type.
See [RFC 7946 §7.1](https://www.rfc-editor.org/rfc/rfc7946.html#section-7.1).

## Convert a `geo:` URI with uncertainty

From batch `geojson-rfc`: convert a `geo:` URI to a Point only when its
uncertainty parameter `u` is absent or zero, keeping any altitude as the third
coordinate.
For example, `geo:45,10;u=0` maps to
`{"type":"Point","coordinates":[10,45]}`; converting the Point back yields
`geo:45,10`.
See [RFC 7946 §9](https://www.rfc-editor.org/rfc/rfc7946.html#section-9).

## Validation tools

From batch `json-fg-source`: the JSON-FG 0.2 implementation list identifies
`ogc-checker` for JSON Schema validation plus additional tests covering `place`,
`time`, polyhedra, prisms, `featureType`, and `featureSchema`.
It lists `val3dity` for polyhedron geometry checks.

- [Online validator](https://geonovum.github.io/ogc-checker/)
- [Validator support](https://github.com/opengeospatial/ogc-feat-geo-json#validators)
