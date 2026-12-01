# Data sources and databases

## SQL queries and Browser imports

### SQL from the layer tree (3.42)

Run **Execute SQL** directly from a supported layer's context menu in the project layer tree.

### Browser SQL history and stored queries (3.44)

Open query history from the Browser's **Execute SQL** action. In its SQL editor, use the stored-query toolbar actions to insert, save, or remove queries stored in the project or local user profile.

### SQL files in database dialogs (3.44)

Use the toolbar in **Execute SQL** or **Update SQL** to save queries as `.sql` text files and load them back into the editor.

### SQL Server query layers (3.44)

Load a SQL Server query as a map layer from the Browser. Use **Update SQL** to change the query for an existing query layer.

### Browser database import dialog (3.44)

Dropping one layer onto a supported Browser destination opens import options for the table name, replacement, primary key, geometry column, CRS, and comment. Use **Import Vector Table…** on the target schema to select a project layer, or drop multiple layers for an immediate import. Oracle uses the legacy import workflow.

### Database import field mapping and filtering (3.44)

Map each destination field to a source expression and choose its name and type, with options to omit or add fields or uppercase or lowercase all field names. Browser imports can filter by extent or expression, and the selected-features-only option is available when the source layer has a selection.

## Database tables and PostgreSQL layers

### Database table management in the Browser (4.0)

Move several selected tables to a different schema in one operation, edit **Table comment** on supported databases, or use **Manage** to create or drop a supported spatial index. Close a table in the current project before renaming it or renaming or deleting its fields from the Browser.

### PostgreSQL single-schema connections (3.44)

Set one schema in a PostgreSQL connection to limit the tables listed in the Browser and the data source selection dialog.

### PostgreSQL layer properties (4.0)

Check a PostgreSQL layer's properties for current-user table privileges, estimated row counts, and spatial index information.

### PostGIS raster style storage (3.42)

Save raster layer styles to the PostGIS database through the PostgreSQL raster provider.

### Hiding PostGIS raster overviews (3.42)

A PostGIS connection can hide raster overview tables from the Browser. It identifies overview tables through the PostGIS `raster_overviews` view.

## Database-stored projects

### PostgreSQL project management in the Browser (3.44)

Rename, delete, duplicate, or move a database-stored QGIS project to another PostgreSQL schema from the Browser.

### Saving and importing PostgreSQL projects (4.0)

From a PostgreSQL schema in the Browser, save the open project or batch import projects from a folder. Batch imports append suffixes such as `_1` on name collisions, and comments on database-stored projects appear in the Browser tooltip.

### PostgreSQL project versioning (4.0)

Enable versioning for projects stored in PostgreSQL to save, load, edit, and restore historical versions through the project version management controls.

## File formats, raster metadata, and field domains

### Compressed GeoPackage export (3.42)

QGIS can export or convert data directly to a compressed GeoPackage using the `.gpkg.zip` suffix.

### GeoPackage field domain maintenance (4.0)

Use the GeoPackage field domain menu to update or delete existing domains with GDAL 3.12 or later.

### Boolean Shapefile fields (3.42)

The Shapefile layer creation dialog accepts Boolean fields.

### Explicit COG raster export (4.0)

Select the Cloud Optimized GeoTIFF optimization and pyramid options in the raster export or save dialog with GDAL 3.13 or later. In Processing outputs that accept GDAL format flags, use `-of COG` to select the COG driver for a `.tif` or `.tiff` destination.

### RPC average-height positioning (3.44)

QGIS uses `HEIGHT_AVERAGE` from rational polynomial coefficient metadata when available to position satellite imagery, including DIMAP/Pleiades Neo products.

### Empty raster attribute table dates (4.2)

QGIS converts empty GDAL DateTime strings in raster attribute tables to NULL. Use a NULL check when filtering for missing timestamps.

### GeoJSON export profiles (2026-11-qgis-release-notes)

GeoJSON export offers **Legacy**, **RFC7946**, **JSON-FG**, and **JSON-FG-PLUS** profiles. Legacy is the default and supports CRSs beyond CRS84, while the JSON-FG profiles support exporting geometries with `M` and `ZM` coordinates.

## STAC, cloud assets, and ArcGIS REST discovery

### STAC catalog search and footprints (3.42)

Search and filter connected STAC catalogs from the Data Source Manager. Search result footprints can be shown or hidden on the map, and the selected item's footprint can be highlighted.

### Cloud-optimized STAC assets (4.2)

STAC connections can open assets in Azure and Google object stores, including supported JPEG2000, TileDB, and point cloud assets. Publish them with a MIME type labeled `cloud-optimized` or a supported asset type declaration.

### Planetary Computer authentication (4.0)

Use the Planetary Computer authentication method on a STAC connection or directly on a GDAL raster or point cloud layer. Open mode signs asset requests with SAS, while Pro GeoCatalogs also require OAuth2, and the layer URI carries the selected `authcfg`.

### Azure SAS tokens in Browser connections (4.2)

Set `AZURE_STORAGE_SAS_TOKEN` in a Browser cloud storage connection to authenticate with an Azure SAS token.

### ArcGIS REST Browser actions (4.2)

For a service exposed through both FeatureServer and MapServer, the Browser shows the feature-service item and offers raster loading in its context menu. Use the map service's context menu to load all layers.

## Connection authentication

### Additional OAuth2 response tokens as headers (3.44)

In an OAuth2 authentication configuration's advanced options, attach extra tokens returned by the token endpoint, such as an OpenID token, as headers on subsequent requests.

### OAuth2 token refresh (4.0)

QGIS automatically refreshes OAuth2 tokens for active connections and clears unused refresh entries as layers are removed.

## SensorThings connections

### SensorThings expansion controls (3.42)

SensorThings can expand to MultiDatastreams. Remove expansions starting at the end of the chain and choose expansion targets other than the base entity type.

### SensorThings geometry choices (3.42)

SensorThings offers geometry for Datastream entities and non-polygon geometry choices for MultiDatastreams.

### SensorThings authentication options (3.42)

SensorThings connections support OAuth2 authentication configurations, and the provider's dedicated basic authentication option has been removed.

### SensorThings 2.0 discovery (4.2)

The Browser and Data Source Manager detect the service version and expose the supported SensorThings 2.0 Sensing, Sampling, and Relations extensions when connecting.

## CRS selection

### Topocentric CRS origin (4.2)

Select a topocentric CRS in the CRS selector to enable the widget for setting the projection's origin.
