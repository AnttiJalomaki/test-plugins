# Root objects and temporal data

## Root declarations and validation

From batch `1.0.0`: a root FeatureCollection, Feature, or standalone geometry
must declare `conformsTo` as an array containing
`http://www.opengis.net/spec/json-fg-1/1.0/conf/core`. Nested JSON-FG objects omit
this member. For each class used in the document, add a URI with the same prefix
and the appropriate suffix: `polyhedra`, `prisms`, `circular-arcs`, `measures`, or
`types-schemas`.

A Core document must satisfy the root-object JSON Schema. Readers and writers
can leave validation to conformance testing. The OGC Simple Features Access
Part 1 validity rules also apply to standard geometry types in JSON-FG,
including those embedded as curve components or prism bases.
[Core requirements](https://docs.ogc.org/is/21-045r1/21-045r1.html)

From batch `1.0`: use a JSON Schema Draft 2020-12 validator with the unversioned
root schema ID `https://schemas.opengis.net/json-fg/jsonfg-root-object.json`.
[Annex B](https://docs.ogc.org/is/21-045r1/21-045r1.html#schemas)

## Primary geometry and fallback

From batch `1.0.0`: encode ordinary unmeasured GeoJSON geometries in CRS84 or
CRS84h in `geometry`, with `place` omitted or null. Use `place` for another CRS,
an extended geometry type, or a measured geometry. Set `geometry` to null or a
distinct WGS 84 fallback free of JSON-FG extensions such as `coordRefSys` and
`measures`.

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

Each feature's `geometry` and `place` must have a consistent coordinate
dimension within that geometry. `GeometryCollection` groups standard GeoJSON
geometry types in a shared CRS.

From batch `geojson-rfc`: when height or depth matters, interpret a
two-coordinate position in the GeoJSON fallback as being at local ground or
sea level. [RFC 7946 §4](https://www.rfc-editor.org/rfc/rfc7946.html#section-4)

## Feature time

From batch `1.0.0`: `time` can be absent, null, or an extensible object containing
an RFC 3339 `date`, a `timestamp` in UTC with `Z`, and/or a closed two-element
`interval`. Interval endpoints have matching granularity, the start is at or
before the end, and `".."` denotes an unbounded endpoint.

When members occur together, their values must intersect at their respective
granularities. Clients should prefer `interval` when present.

```json
{"time": {"timestamp": "2014-04-24T10:50:18Z", "interval": ["2014-04-24T10:50:18Z", ".."]}}
```

From batch `1.0`: the `time` schema requires at least one member when the value
is an object. It checks dates and timestamps with patterns, so conformance
tests also need to check calendar validity.
[Annex B](https://docs.ogc.org/is/21-045r1/21-045r1.html#schemas)

## Reader compatibility

From batch `1.0.0`: readers should ignore unknown JSON-FG members and time
encodings and map unknown `place` geometry types to null.

For GeoJSON readers that expose only standard feature members, also include
additional JSON-FG values such as `time`, `place`, `coordRefSys`, `measures`,
and `featureType` in `properties`.

## Polar bounding boxes

From batch `geojson-rfc`: for a full polar cap, set the west and east limits to
`-180` and `180`, with the north limit at `90` or the south limit at `-90`.
A box that touches a pole as a slice keeps its own longitude limits, as in
`[20, 80, 40, 90]` for a slice of the cap `[-180, 80, 180, 90]`.
[RFC 7946 §5.3](https://www.rfc-editor.org/rfc/rfc7946.html#section-5.3)

## Defining members in GeoJSON validation

From batch `geojson-rfc`: reserve `features` for FeatureCollections, `geometry`
and `properties` for Features, and `coordinates` and `geometries` for Geometry
objects. Reject these defining members when they appear directly on a GeoJSON
object of the wrong type.
[RFC 7946 §7.1](https://www.rfc-editor.org/rfc/rfc7946.html#section-7.1)

## Converting geo: URIs

From batch `geojson-rfc`: convert a `geo:` URI to a Point only when its
uncertainty parameter `u` is absent or zero, keeping any altitude as the third
coordinate. For example, `geo:45,10;u=0` maps to
`{"type":"Point","coordinates":[10,45]}`, and converting the Point back yields
`geo:45,10`.
[RFC 7946 §9](https://www.rfc-editor.org/rfc/rfc7946.html#section-9)
