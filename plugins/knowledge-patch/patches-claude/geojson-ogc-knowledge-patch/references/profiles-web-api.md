# Profiles, media types, and Web APIs

## Media type and profile identification

From batch `1.0.0`: serve JSON-FG as `application/geo+json`.
Identify the profile through `rel="profile"` in a document link or HTTP `Link`
header, using `http://www.opengis.net/def/profile/OGC/0/` followed by the profile
name.
The draft media types `application/fg+json` and `application/vnd.ogc.fg+json`
can still be supported for backward compatibility.

## Profile requirements

From batch `1.0.0`:

| Profile | Requirements |
| --- | --- |
| `rfc7946` | Omits `place` and any JSON-FG conformance URIs. A prior arrangement permits alternate-CRS `geometry`, with optional legacy `crs` metadata. |
| `jsonfg` | Satisfies JSON-FG Core. |
| `jsonfg-plus` | Satisfies Core and provides a non-null `geometry` fallback for every feature with non-null `place`. |

## Web API profile negotiation

From batch `1.0.0`: a Web API conforming to the JSON-FG API class supports
`profile` on GeoJSON-producing GET and HEAD operations, with at least `rfc7946`
and `jsonfg` and a recommended default of `rfc7946`.

```http
GET /collections/airports/items?profile=jsonfg HTTP/1.1
Accept: application/geo+json
```

```http
Content-Type: application/geo+json
Link: <http://www.opengis.net/def/profile/OGC/0/jsonfg>; rel="profile"
```

## Web API conformance dependencies

From batch `1.0`: the JSON-FG in Web APIs class,
`http://www.opengis.net/spec/json-fg-1/1.0/conf/api`, depends on the Profile
Query Parameter class in OGC API Features Part 5 and indirectly on the
GeoJSON Profiles class.
See [Web API requirements](https://docs.ogc.org/is/21-045r1/21-045r1.html#rc_api).

## Reader compatibility

From batch `1.0.0`: readers should ignore unknown JSON-FG members and time
encodings, and map unknown `place` geometry types to null.
For GeoJSON readers that expose only standard feature members, also include
additional JSON-FG values such as `time`, `place`, `coordRefSys`, `measures`,
and `featureType` in `properties`.
