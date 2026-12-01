# Measures, feature types, and schemas

## Measure coordinates and inherited scope

From batch `1.0.0`: the nearest `measures` object on the geometry, feature,
or collection controls whether every position appends M after the spatial axes.
The object requires a Boolean `enabled`; `unit` and `description` are optional
when enabled.
Without a declaration, measures are disabled.
Geometries directly embedded in `base` or `geometries` inherit the parent scope
without their own `measures` member.
For a feature's `place` object, apply the schema restriction below.

## Measure conformance and feature schema restrictions

From batch `1.0.0`: declare `measures` conformance whenever any JSON-FG object
contains a `measures` member, even with `enabled: false`.
A standard GeoJSON geometry type in `place` can use CRS84 or CRS84h only when
that geometry itself has a `measures` member.

Batch `1.0` identifies a conflict: Annex B.3 rejects `measures` inside a feature's
`place` object, while Core 8.4.5 looks for that member on `place` when deciding
whether a standard geometry type can use CRS84 or CRS84h.
For a standard GeoJSON geometry in a feature's `place`, declare `measures` on the feature or collection and use a CRS other than CRS84 or CRS84h. A projected CRS is one option.
This is the encoding guidance used here instead of the batch `1.0.0` example
that places `measures` directly inside a feature's `place`.

- [Feature schema](https://docs.ogc.org/is/21-045r1/21-045r1.html#schema-feature)
- [Core 8.4.5](https://docs.ogc.org/is/21-045r1/21-045r1.html#core_place-geometries)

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

## Feature types

From batch `1.0.0`: under `types-schemas`, a standalone feature needs a string
`featureType`.
A collection must declare its shared code or supply a code on every feature.

## Homogeneous primary geometry dimensions

From batch `1.0.0`: for a collection with homogeneous primary geometry
dimensions, declare `geometryDimension` using these values:

| Value | Primary geometry dimension |
| --- | --- |
| `0` | Points |
| `1` | Curves |
| `2` | Surfaces |
| `3` | Solids and prisms |

Use each feature's non-null `place`, otherwise its `geometry`.

For mixed or unknown dimensions, omit `geometryDimension` to pass Annex B.2
(batch `1.0`). The building-block description mentions null, as does batch
`1.0.0`, but the collection schema rejects it. Omission is the selected guidance.

- [Homogeneous collections](https://docs.ogc.org/is/21-045r1/21-045r1.html#homogeneous-collections)
- [Collection schema](https://docs.ogc.org/is/21-045r1/21-045r1.html#schema-feature-collection)

## Logical feature schemas

From batch `1.0.0`: at the root, `featureSchema` takes a single schema URI if
all `featureType` values agree, or an object mapping feature type codes to
schema URIs.
These schemas describe the logical feature model under OGC API Features Part 5.
A `describedby` link can point to a downloadable JSON Schema for validating
the encoded document.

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

- [Extensibility](https://docs.ogc.org/is/21-045r1/21-045r1.html#_extensibility)
- [Annex C example](https://docs.ogc.org/is/21-045r1/21-045r1.html#geometry_type_geodesicstring)
