# Data Sources, Databases, and QGIS Server

## Database import, SQL, and table management

### Browser database import dialog (3.44)

Dropping one layer onto a supported Browser destination opens import options for the table name, replacement, primary key, geometry column, CRS, and comment. Use **Import Vector Table…** on the target schema to select a project layer, or drop multiple layers for an immediate import. Oracle uses the legacy import workflow.

### Database import field mapping and filtering (3.44)

Map each destination field to a source expression and choose its name and type, with options to omit or add fields or uppercase or lowercase all field names. Browser imports can filter by extent or expression, and the selected-features-only option is available when the source layer has a selection.

### SQL from the layer tree (3.42)

Run **Execute SQL** directly from a supported layer's context menu in the project layer tree.

### Browser SQL history and stored queries (3.44)

Open query history from the Browser's **Execute SQL** action. In its SQL editor, use the stored-query toolbar actions to insert, save, or remove queries stored in the project or local user profile.

### SQL files in database dialogs (3.44)

Use the toolbar in **Execute SQL** or **Update SQL** to save queries as `.sql` text files and load them back into the editor.

### SQL Server query layers (3.44)

Load a SQL Server query as a map layer from the Browser. Use **Update SQL** to change the query for an existing query layer.

### Database table management in the Browser (4.0)

Move several selected tables to a different schema in one operation, edit **Table comment** on supported databases, or use **Manage** to create or drop a supported spatial index. Close a table in the current project before renaming it or renaming or deleting its fields from the Browser.

### DB Manager moved to a separate plugin (2026-11-qgis-release-notes)

Install the **DB Manager Community Edition** plugin to use DB Manager in QGIS 4.4. The former built-in entry directs users to the replacement. [Plugin listing](https://plugins.qgis.org/plugins/db_manager_community)

## PostgreSQL and PostGIS

### PostgreSQL single-schema connections (3.44)

Set one schema in a PostgreSQL connection to limit the tables listed in the Browser and the data source selection dialog.

### PostgreSQL layer properties (4.0)

Check a PostgreSQL layer's properties for current-user table privileges, estimated row counts, and spatial index information.

### PostGIS raster style storage (3.42)

Save raster layer styles to the PostGIS database through the PostgreSQL raster provider.

### Hiding PostGIS raster overviews (3.42)

A PostGIS connection can hide raster overview tables from the Browser. It identifies overview tables through the PostGIS `raster_overviews` view.

### PostgreSQL project management in the Browser (3.44)

Rename, delete, duplicate, or move a database-stored QGIS project to another PostgreSQL schema from the Browser.

### Saving and importing PostgreSQL projects (4.0)

From a PostgreSQL schema in the Browser, save the open project or batch import projects from a folder. Batch imports append suffixes such as `_1` on name collisions, and comments on database-stored projects appear in the Browser tooltip.

### PostgreSQL project versioning (4.0)

Enable versioning for projects stored in PostgreSQL to save, load, edit, and restore historical versions through the project version management controls.

## File formats, field domains, and imagery

### Compressed GeoPackage export (3.42)

QGIS can export or convert data directly to a compressed GeoPackage using the `.gpkg.zip` suffix.

### GeoPackage field domain maintenance (4.0)

Use the GeoPackage field domain menu to update or delete existing domains with GDAL 3.12 or later.

### Boolean Shapefile fields (3.42)

The Shapefile layer creation dialog accepts Boolean fields.

### GeoJSON export profiles (2026-11-qgis-release-notes)

GeoJSON export offers **Legacy**, **RFC7946**, **JSON-FG**, and **JSON-FG-PLUS** profiles. Legacy is the default and supports CRSs beyond CRS84, while the JSON-FG profiles support exporting geometries with `M` and `ZM` coordinates.

### RPC average-height positioning (3.44)

QGIS uses `HEIGHT_AVERAGE` from rational polynomial coefficient metadata when available to position satellite imagery, including DIMAP/Pleiades Neo products.

## STAC, cloud storage, and authentication

### STAC catalog search and footprints (3.42)

Search and filter connected STAC catalogs from the Data Source Manager. Search result footprints can be shown or hidden on the map, and the selected item's footprint can be highlighted.

### Cloud-optimized STAC assets (4.2)

STAC connections can open assets in Azure and Google object stores, including supported JPEG2000, TileDB, and point cloud assets. Publish them with a MIME type labeled `cloud-optimized` or a supported asset type declaration.

### Planetary Computer authentication (4.0)

Use the Planetary Computer authentication method on a STAC connection or directly on a GDAL raster or point cloud layer. Open mode signs asset requests with SAS, while Pro GeoCatalogs also require OAuth2, and the layer URI carries the selected `authcfg`.

### Azure SAS tokens in Browser connections (4.2)

Set `AZURE_STORAGE_SAS_TOKEN` in a Browser cloud storage connection to authenticate with an Azure SAS token.

### Additional OAuth2 response tokens as headers (3.44)

In an OAuth2 authentication configuration's advanced options, attach extra tokens returned by the token endpoint, such as an OpenID token, as headers on subsequent requests.

### OAuth2 token refresh (4.0)

QGIS automatically refreshes OAuth2 tokens for active connections and clears unused refresh entries as layers are removed.

## Feature service clients and SensorThings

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

### ArcGIS REST Browser actions (4.2)

For a service exposed through both FeatureServer and MapServer, the Browser shows the feature-service item and offers raster loading in its context menu. Use the map service's context menu to load all layers.

### SensorThings 2.0 discovery (4.2)

The Browser and Data Source Manager detect the service version and expose the supported SensorThings 2.0 Sensing, Sampling, and Relations extensions when connecting.

### SensorThings expansion controls (3.42)

SensorThings can expand to MultiDatastreams. Remove expansions starting at the end of the chain and choose expansion targets other than the base entity type.

### SensorThings geometry choices (3.42)

SensorThings offers geometry for Datastream entities and non-polygon geometry choices for MultiDatastreams.

### SensorThings authentication options (3.42)

SensorThings connections support OAuth2 authentication configurations, and the provider's dedicated basic authentication option has been removed.

## WMS clients and time dimensions

### Year-only WMS time values (3.42)

The WMS-T provider accepts year-only time values such as `2025` for the `YYYY` format.

### Remembered WMS image formats (4.0)

QGIS stores both the image formats advertised by a WMS and the preferred format for the individual connection.

### WMS-T group time dimensions (3.44)

Enable time dimension computation in a layer group's WMS properties to expose time values and ISO 8601 ranges derived recursively from its child layers. To propagate times through nested groups, enable computation on each group in the chain.

### WMS group time defaults (2026-11-qgis-release-notes)

Set a layer group's **Time** default to its minimum, maximum, or a reference value to handle `GetMap` requests that omit `TIME`. QGIS advertises that value as the `default` attribute on the `GetCapabilities` dimension, and **All values** uses the full time range.

## Server configuration and WMS responses

### QGIS Server project cache size (3.44)

Set `QGIS_SERVER_PROJECT_CACHE_SIZE` in the server process environment to configure the project cache's maximum cost.

```sh
export QGIS_SERVER_PROJECT_CACHE_SIZE=100
```

### Retrying invalid QGIS Server layers (4.0)

If the server is configured to ignore bad layers, set `QGIS_SERVER_RETRY_BAD_LAYERS=true` to check invalid project layers on each request and resume serving them when their data sources recover.

### WMS metadata on layer-tree groups (3.44)

Set keywords, data URL and format, attribution title and URL, metadata URLs, and legend URL and format in the group's server properties. QGIS advertises these in `GetCapabilities` and generates a legend URL by default.

### Attribute form settings in GetFeatureInfo (3.42)

QGIS Server applies **Use attribute form settings in GetFeatureInfo response** to GML output. JSON and GML GetFeatureInfo responses include the display name.

### Map tips as the HTML GetFeatureInfo response (4.0)

Enable the project's HTML GetFeatureInfo map-tip-only mode to return just the map tip for HTML responses, equivalent to the WMS request parameter `WITH_MAPTIP=HTML_FI_ONLY_MAPTIP`.

### Mesh GetFeatureInfo responses (4.0)

QGIS Server can return WMS `GetFeatureInfo` responses for mesh layers.

### WMS highlight label frames (4.2)

Set highlight label frame background, outline color, size, and width in WMS requests, with a `MAP0:` prefix to scope the options to map 0. For example, append these parameters for a red background and a blue outline.

```text
&MAP0:HIGHLIGHT_LABELFRAMEBACKGROUNDCOLOR=%23FF0000&MAP0:HIGHLIGHT_LABELFRAMEOUTLINECOLOR=%230000FF&MAP0:HIGHLIGHT_LABELFRAMESIZE=5&MAP0:HIGHLIGHT_LABELFRAMEOUTLINEWIDTH=2
```

## OGC API Features server

### OGC API Features server root (4.0)

The default OGC API Features root moves from `/wfs3` to `/ogcapi`. Set `QGIS_SERVER_API_WFS3_ROOT_PATH=/wfs3` to keep the previous path.

### FlatGeobuf from OGC API Features (4.2)

QGIS Server can return OGC API Features results in FlatGeobuf.

### OGC API Features JSON profiles and time (2026-11-qgis-release-notes)

QGIS Server exposes **RFC7946**, **JSON-FG**, and **JSON-FG-PLUS** profiles through OGC API Features and exposes feature time information.

### OGC API Features schemas and references (2026-11-qgis-release-notes)

Feature schemas include `x-ogc-role`, `format`, and `type` for supported widgets. `RelationReference` and `ValueRelation` fields can expose references with profiles, and enumerations and `ValueMap` fields can expose code lists.

### OGC API Features CRS and extra geometries (2026-11-qgis-release-notes)

QGIS Server supports CRS selection in requests and responses and advertises `storageCrs` and `storageCrsCoordinateEpoch` when available. Additional PostgreSQL geometry columns are returned as WKT transformed to the requested CRS.
