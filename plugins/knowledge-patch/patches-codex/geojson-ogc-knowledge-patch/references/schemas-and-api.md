# Feature schemas and Web API profiles

## Feature types and homogeneous dimensions

From batch `1.0.0`: under `types-schemas`, a standalone feature needs a string
`featureType`. A collection must declare its shared code or supply a code on
every feature.

For a collection with homogeneous primary geometry dimensions, declare
`geometryDimension` according to this mapping. Use each feature's non-null
`place` and otherwise its `geometry`.

| Dimension | Primary geometry |
| --- | --- |
| `0` | Points |
| `1` | Curves |
| `2` | Surfaces |
| `3` | Solids and prisms |

Batch `1.0` clarifies that mixed or unknown dimensions require omitting
`geometryDimension` to pass Annex B.2. The building-block description mentions
`null`, which the collection schema rejects. Follow omission rather than the
null-or-omit advice in batch `1.0.0`.
[Homogeneous collections](https://docs.ogc.org/is/21-045r1/21-045r1.html#homogeneous-collections) ·
[Collection schema](https://docs.ogc.org/is/21-045r1/21-045r1.html#schema-feature-collection)

## Logical feature schemas

From batch `1.0.0`: at the root, `featureSchema` takes a single schema URI if
all `featureType` values agree or an object mapping feature type codes to
schema URIs. The schemas describe the logical feature model under OGC API
Features Part 5. A `describedby` link can point to a downloadable JSON Schema
for validating the encoded document.

```json
{
  "type": "FeatureCollection",
  "conformsTo": ["http://www.opengis.net/spec/json-fg-1/1.0/conf/core", "http://www.opengis.net/spec/json-fg-1/1.0/conf/types-schemas"],
  "featureType": "Airport",
  "featureSchema": "https://demo.ldproxy.net/zoomstack/collections/airports/schema",
  "geometryDimension": 0,
  "features": []
}
```

## Community extension schemas

From batch `1.0`: copy the affected schemas, give each a community-controlled
`$id` that serves its schema over HTTP GET, and use `$ref` to reuse unchanged
schemas.

For the community-defined geometry below, put the definition in
`$defs.GeodesicString` in your copy of `geometry-object.json`, reference it
from the top-level `oneOf`, and add `GeodesicString` to
`#/$defs/CustomGeometry/properties/type/not/enum` so the custom fallback branch
does not also match it.
[Extensibility](https://docs.ogc.org/is/21-045r1/21-045r1.html#_extensibility) ·
[Annex C example](https://docs.ogc.org/is/21-045r1/21-045r1.html#geometry_type_geodesicstring)

```json
{
  "type": "object",
  "required": ["type", "coordinates"],
  "properties": {
    "type": {"const": "GeodesicString"},
    "coordinates": {"type": "array", "minItems": 2, "items": {"$ref": "#/$defs/position"}}
  }
}
```

## GeoJSON profiles and media type

From batch `1.0.0`: serve JSON-FG as `application/geo+json`. Identify the
profile through `rel="profile"` in a document link or HTTP `Link` header, using
`http://www.opengis.net/def/profile/OGC/0/` followed by the profile name.

The draft media types `application/fg+json` and `application/vnd.ogc.fg+json`
can still be supported for backward compatibility.

| Profile | Requirements |
| --- | --- |
| `rfc7946` | Omits `place` and any JSON-FG conformance URIs. A prior arrangement permits alternate-CRS `geometry`, with optional legacy `crs` metadata. |
| `jsonfg` | Satisfies JSON-FG Core. |
| `jsonfg-plus` | Satisfies Core and provides a non-null `geometry` fallback for every feature with non-null `place`. |

## Web API negotiation and conformance dependency

From batch `1.0.0`: a Web API conforming to the JSON-FG API class supports
`profile` on GeoJSON-producing GET and HEAD operations, with at least
`rfc7946` and `jsonfg` and a recommended default of `rfc7946`.

```http
GET /collections/airports/items?profile=jsonfg HTTP/1.1
Accept: application/geo+json
```

```http
Content-Type: application/geo+json
Link: <http://www.opengis.net/def/profile/OGC/0/jsonfg>; rel="profile"
```

From batch `1.0`: the JSON-FG in Web APIs class
(`http://www.opengis.net/spec/json-fg-1/1.0/conf/api`) depends on the Profile
Query Parameter class in OGC API Features Part 5 and indirectly on the GeoJSON
Profiles class.
[Web API requirements](https://docs.ogc.org/is/21-045r1/21-045r1.html#rc_api)

## Validation tools

From batch `json-fg-source`: the JSON-FG 0.2 implementation list identifies
`ogc-checker` for JSON Schema validation plus additional tests covering
`place`, `time`, polyhedra, prisms, `featureType`, and `featureSchema`. It lists
`val3dity` for polyhedron geometry checks.
[Online validator](https://geonovum.github.io/ogc-checker/) ·
[Validator support](https://github.com/opengeospatial/ogc-feat-geo-json#validators)
