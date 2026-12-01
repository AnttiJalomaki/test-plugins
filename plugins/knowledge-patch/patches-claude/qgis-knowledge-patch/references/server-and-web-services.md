# Server and web services

## Server paths, cache, and layer recovery

### OGC API Features server root (4.0)

The default OGC API Features root moves from `/wfs3` to `/ogcapi`. Set `QGIS_SERVER_API_WFS3_ROOT_PATH=/wfs3` to keep the previous path.

### QGIS Server project cache size (3.44)

Set `QGIS_SERVER_PROJECT_CACHE_SIZE` in the server process environment to configure the project cache's maximum cost.

```sh
export QGIS_SERVER_PROJECT_CACHE_SIZE=100
```

### Retrying invalid QGIS Server layers (4.0)

If the server is configured to ignore bad layers, set `QGIS_SERVER_RETRY_BAD_LAYERS=true` to check invalid project layers on each request and resume serving them when their data sources recover.

## WMS time dimensions and defaults

### Year-only WMS time values (3.42)

The WMS-T provider accepts year-only time values such as `2025` for the `YYYY` format.

### WMS-T group time dimensions (3.44)

Enable time dimension computation in a layer group's WMS properties to expose time values and ISO 8601 ranges derived recursively from its child layers. To propagate times through nested groups, enable computation on each group in the chain.

### WMS group time defaults (2026-11-qgis-release-notes)

Set a layer group's **Time** default to its minimum, maximum, or a reference value to handle `GetMap` requests that omit `TIME`. QGIS advertises that value as the `default` attribute on the `GetCapabilities` dimension, and **All values** uses the full time range.

## WMS metadata, image formats, and highlights

### WMS metadata on layer-tree groups (3.44)

Set keywords, data URL and format, attribution title and URL, metadata URLs, and legend URL and format in the group's server properties. QGIS advertises these in `GetCapabilities` and generates a legend URL by default.

### Remembered WMS image formats (4.0)

QGIS stores both the image formats advertised by a WMS and the preferred format for the individual connection.

### WMS highlight label frames (4.2)

Set highlight label frame background, outline color, size, and width in WMS requests, with a `MAP0:` prefix to scope the options to map 0. For example, append these parameters for a red background and a blue outline.

```text
&MAP0:HIGHLIGHT_LABELFRAMEBACKGROUNDCOLOR=%23FF0000&MAP0:HIGHLIGHT_LABELFRAMEOUTLINECOLOR=%230000FF&MAP0:HIGHLIGHT_LABELFRAMESIZE=5&MAP0:HIGHLIGHT_LABELFRAMEOUTLINEWIDTH=2
```

## GetFeatureInfo responses

### Attribute form settings in GetFeatureInfo (3.42)

QGIS Server applies **Use attribute form settings in GetFeatureInfo response** to GML output. JSON and GML GetFeatureInfo responses include the display name.

### Map tips as the HTML GetFeatureInfo response (4.0)

Enable the project's HTML GetFeatureInfo map-tip-only mode to return just the map tip for HTML responses, equivalent to the WMS request parameter `WITH_MAPTIP=HTML_FI_ONLY_MAPTIP`.

### Mesh GetFeatureInfo responses (4.0)

QGIS Server can return WMS `GetFeatureInfo` responses for mesh layers.

## WFS and OGC API Features clients

### WFS and OGC API Features geometry column names (3.42)

The WFS and OGC API Features providers expose the geometry column name through `geometryColumnName()`.

### WFS feature mode (3.44)

Set the WFS connection's `featureMode` in the UI or URI. The URI fragment `featureMode='SimpleFeatures'` requests simplified features, `ComplexFeatures` disables simplification, and the default mode follows the server configuration.

### WFS POST requests (3.44)

Choose HTTP POST in the settings for an individual WFS connection when the service expects POST. The default method is GET.

### OGC API Features format selection (4.0)

Choose a server-advertised format in the connection dialog or set `outputFormat` in the connection URI, with `lastFeatureFormatEncoding` carrying the last choice into new connections. GML supports optional `rel=describedby` schemas and `rel=enclosure` bulk-download links, and **Feature mode** selects the QGIS simple schema parser or GDAL GMLAS.

### Curves from OGC API Features (4.2)

The OGC API Features provider can read curved geometries.

## OGC API Features server formats, schemas, and CRS

### FlatGeobuf from OGC API Features (4.2)

QGIS Server can return OGC API Features results in FlatGeobuf.

### OGC API Features JSON profiles and time (2026-11-qgis-release-notes)

QGIS Server exposes **RFC7946**, **JSON-FG**, and **JSON-FG-PLUS** profiles through OGC API Features and exposes feature time information.

### OGC API Features schemas and references (2026-11-qgis-release-notes)

Feature schemas include `x-ogc-role`, `format`, and `type` for supported widgets. `RelationReference` and `ValueRelation` fields can expose references with profiles, and enumerations and `ValueMap` fields can expose code lists.

### OGC API Features CRS and extra geometries (2026-11-qgis-release-notes)

QGIS Server supports CRS selection in requests and responses and advertises `storageCrs` and `storageCrsCoordinateEpoch` when available. Additional PostgreSQL geometry columns are returned as WKT transformed to the requested CRS.
