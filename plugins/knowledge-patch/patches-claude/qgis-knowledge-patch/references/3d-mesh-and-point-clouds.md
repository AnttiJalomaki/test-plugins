# 3D, mesh, and point clouds

## 3D symbols, models, and materials

### Categorized and rule-based 3D symbology (4.2)

Use categorized or rule-based rendering in a vector layer's **3D Symbology** to assign different 3D symbols by category or rule.

### Creating 3D symbology from 2D symbology (2026-11-qgis-release-notes)

Choose **From 2D Symbology** to replace the current 3D style using a supported single-symbol, categorized, or rule-based 2D renderer. The conversion carries over categories or rules and maps simple symbol properties such as fill color, opacity, and marker size.

### Physically based 3D materials (4.2)

The metal–roughness material accepts textures for base color, metalness, roughness, and ambient occlusion. It supports opacity and optional solid emission with adjustable strength, and accepts data-defined base and emission colors.

### Data-defined 3D texture transforms (4.2)

Set texture scale, rotation, and offset per polygon using data-defined properties on either metal–roughness or textured Phong materials.

### Reusable 3D material presets (4.2)

Save 3D materials in the Style Manager to reuse them across symbols and organize them with tags and favorites.

### Up and forward axes for 3D point models (4.2)

Set the model file's up and forward axes on the 3D point symbol when its convention differs from Z up and Y forward. This lets symbols share rotation and scale settings or expressions across models with different axis conventions.

## Scene lighting and effects

### Skybox environmental lighting (4.2)

A cube-map skybox supplies environmental lighting for physically based materials from its textures. Disable the effect in the scene settings when using a skybox solely as a background.

### 3D color grading and bloom (4.2)

In the 3D map's **Effects** tab, use **Color Grading** to set tone mapping, exposure, and gamma. Enable bloom to make bright surfaces and emissive materials glow.

## Views, cameras, cross sections, and interaction

### 3D cross sections (3.44)

In the 2D map, click the start and end of the section, then a third point to set its thickness. The 3D view clips the scene to that rectangle and moves the camera to view the section from the side.

### Fixed-width 3D cross sections (4.0)

Lock the tolerance to create a cross section with two endpoint clicks, then edit that tolerance or nudge the active section left or right.

### Orthographic 3D views (4.0)

Use the orthographic camera for a parallel view of 3D features, including cross sections. This projection mode is usable again in 4.0.

### 3D globe view (3.44)

Globe view builds its mesh from the project ellipsoid and drapes map layers as 2D textures. It supports the 3D renderers of tiled scene and point cloud layers, and a suitable project CRS can define a globe for another celestial body.

### 3D camera coordinates (4.2)

The camera controls dialog sets a target XYZ in the 3D map CRS, plus pitch, heading, and distance from that target. **Live update** applies edits to the view immediately, and navigating the view always refreshes the dialog values.

### Vertical-axis inversion by navigation mode (4.2)

Set vertical-axis inversion separately for terrain navigation, dragging in walk mode, and captured-mouse walk mode in the global 3D settings. The C++ preference interface uses flags, and existing Python calls remain compatible.

### Vector feature limits in 3D (4.0)

Set **Maximum features per chunk** to control how many vector features a chunk can load as the 3D view subdivides the layer at different zoom levels.

### PyQGIS 3D interaction (4.0)

Subclass `Qgs3DMapTool` for custom 3D canvas interaction, and use `Qgs3DMapCanvas.castRay()` to retrieve ray hits with the consolidated `QgsRay3D` type. The 3D cross-section API also lets Python apply four clipping planes from the view's map coordinates.

## Scene sources and exports

### I3S scene layers (4.0)

Load scene layers from ArcGIS REST through the Browser or Data Source Manager, or open a local `.slpk` in the Scene source tab. The provider renders I3S 1.7 or later in 2D and 3D for `3DObject` and `IntegratedMesh` datasets in geographic global mode or projected local mode.

### 3D Tiles instancing and composite tiles (4.2)

Both 2D and 3D views render 3D Tiles 1.0 composite (`cmpt`) and instanced (`i3dm`) tiles, as well as 3D Tiles 1.1 glTF GPU instancing. Instancing requires unquantized positions and rotations without octahedral encoding, and ignores feature IDs.

### Implicit 3D Tiles subdivision (4.2)

QGIS reads 3D Tiles 1.1 implicit tilesets using quadtree subdivision.

### Terrain in 3D scene exports (4.0)

The 3D scene export dialog controls terrain inclusion independently of whether terrain is drawn in the view. Terrain resolution applies to DTM and online terrain sources.

### STL scene export (4.2)

Export a 3D scene as STL to save its geometry without textures.

## Annotation billboards

### Annotation billboards in 3D (4.0)

In an annotation layer's **3D** properties, enable billboard rendering for markers and text, with terrain clamping, vertical offset, and optional callout lines to the ground. Line and rectangle text appear at the center of their geometry and use a separate 3D text format.

### Picture annotations in 3D (2026-11-qgis-release-notes)

Picture annotation items can render as fixed-size or perspective-scaled billboards. Set the billboard size separately from the picture's 2D size.

## Virtual point clouds and overview selection

### Virtual point-cloud overview default (3.42)

When zoomed out in 2D, a virtual point cloud defaults to displaying its overview when available and its extents otherwise. The layer styling controls can show only extents, only the overview, or both.

### COPC conversion when building a VPC (4.0)

In **Build virtual point cloud (VPC)**, enable **Convert input files to COPC format** to make LAS or LAZ inputs fully renderable through the resulting VPC in 2D and 3D. The algorithm warns when unconverted LAS or LAZ inputs are included.

### Switching from VPC overviews to points (4.0)

The 2D and 3D style settings can switch from tile extents or overview points to source points **Later**, at **Normal** zoom, **Earlier**, or **Much earlier**.

### Remote VPC loading and local editing (4.0)

QGIS can open a remotely hosted `.vpc` directly. Editing requires a local VPC and locally stored COPC tiles.

### Multiple virtual point cloud overviews (4.2)

QGIS renders all VPC assets with the `overview` role when zoomed out, regardless of their IDs. Use `overviews()` on `QgsPointCloudLayer` or `QgsVirtualPointCloudProvider` to retrieve the list, and use the optional `--overview-length` argument when building a VPC.

### Compressed virtual point clouds (4.2)

QGIS can open a `.vpz` archive containing a zipped `.vpc` file.

## Point cloud styling and attribute edits

### Per-layer point cloud elevation shading (4.2)

Set elevation shading for each point cloud in its **2D Symbology** so it can be shaded independently of other map layers.

### Point cloud color expressions (4.2)

The renderer's color modifier exposes its base color as `@point_color` and makes the point's attributes available as variables. Arithmetic operates on the RGBA channels, with multiplication accepting the color on either side and other operators requiring it on the left.

```qgis
@point_color * scale_linear(@NumberOfReturns, 0, 8, 0.5, 1)
```

### Point cloud attribute editing in 3D (3.44)

Choose an attribute and its replacement value in a 3D map view, then select points by polygon, paintbrush, or above or below a line. A QGIS expression can limit which selected points receive the new value.

## Point cloud processing

### COPC output from point cloud Processing (3.44)

PDAL Processing algorithms can write Cloud Optimized Point Cloud (COPC) outputs directly.

### M3C2 point cloud comparison (4.0)

Use **Compare point clouds (M3C2)** for signed distances along locally estimated surface normals. It requires a QGIS build with PDAL newer than 2.10.

### Point cloud height above ground (4.0)

**Height above ground** requires ground points with `Classification = 2` and estimates terrain from nearby ground points or a triangulation. It adds `HeightAboveGround` and can also replace the points' Z values with the calculated heights.

### Ground classification in Processing (4.0)

**Classify ground points** uses a Simple Morphological Filter (SMRF) to separate ground returns from features such as vegetation and buildings.

### Point cloud noise filtering (4.0)

Processing provides separate statistical and radius-based filters for identifying and removing point cloud outliers.

### Point cloud alignment in Processing (4.0)

Use **Transform point cloud** to align survey layers through translation, rotation, and scaling.

### Point cloud TIN edge limit (4.0)

In PDAL **Export to raster (TIN)**, set `max-triangle-edge-length` to discard triangles with an edge longer than the threshold. This needs PDAL 2.6.0 or later and wrench 1.2.2 or later.

## Mesh rendering, editing, and export

### Canvas-based mesh color ranges (3.42)

The mesh color-ramp renderer can derive its minimum and maximum from a fixed canvas extent or update them as the active canvas extent changes.

### Delaunay refinement when editing a mesh (3.42)

Enable Delaunay refinement when adding a vertex to a mesh face to let the editor flip edges of nearby triangles that violate the Delaunay condition.

### Mesh dataset-group management (3.42)

A mesh can load groups with the same name from different URIs, with duplicates receiving numbered suffixes such as `_1`. Only groups added separately from the original mesh source can be removed.

### Mesh vertex selection (3.42)

Mesh editing can select all vertices or select only isolated vertices that belong to no face.

### Mesh vertex elevation assignment (3.42)

In **Digitize Mesh Element**, choose **Prefer Mesh, then Z Widget** or **Prefer Mesh, then Terrain** to interpolate Z inside a mesh face and use the selected fallback elsewhere. **Project Terrain** and **Z Widget** always use their named sources, and **Transform Mesh Vertices** can assign project terrain elevations to an existing selection.

### Mesh surface export (3.42)

Use **Mesh: Surface to Polygon** to export a mesh surface as a MultiPolygon.
