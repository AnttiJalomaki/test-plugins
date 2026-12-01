# CRS Formats, Authority Data, and Identification

## Authority database content and schema

### Bundled authority data

(9.6.0) The bundled database uses EPSG 12.004 and includes deprecated ESRI names to improve import of older ESRI WKT. It also includes some EPSG engineering datums and CRSs.

(9.6.1) The bundled database uses EPSG 12.012 and ESRI definitions from ArcGIS Pro 3.5.

(9.6.2) The bundled authority database uses EPSG 12.013.

(9.7.0) The bundled authority database uses EPSG 12.022.

(9.7.1) The bundled authority database uses EPSG 12.029.

(9.8.0) The bundled database uses EPSG 12.049 and ESRI records from ArcGIS Pro 3.6. It includes ESRI aliases for geodetic datums and geodetic CRSs even when their names match the EPSG names.

(2026-09-osgeo-proj-release-notes) The bundled authority database uses EPSG 13.102.

### EPSG rollback and unavailable records

(9.8.1) PROJ rolls back the EPSG content of its bundled database from 12.049 to 12.029 to address transformation regressions between ETRS89 and national CRSs based on other datums in Austria, Belgium, Catalonia, the Netherlands, Romania, and Serbia. The EPSG datum and CRS records introduced in 9.8.0, mostly for national realizations of ETRS89, are unavailable in 9.8.1.

### Engineering objects and concatenated-operation schema

(9.6.0) The database adds `engineering_datum` and `engineering_crs` tables and an optional `step_direction` column in `concatenated_operation_step`.

### Deprecated ESRI records and legacy EPSG aliases

(9.6.2) The bundled database restores the deprecated status of deprecated ESRI records. Authority queries that exclude deprecated records now omit those entries.

(9.7.0) The bundled database restores previously removed EPSG `alias_name` entries to recognize older names in WKT input.

### Auxiliary database duplicates

(9.6.1) PROJ fixes duplicate entries that could occur when using an auxiliary database.

## Regional, vertical, and planetary definitions

### WGS 84 and Finnish grid transformations

(9.6.0) The database includes EGM2008 grid transformations for WGS 84 realizations. Finnish NKG transformations now support EUREF-FIN.

### Dutch grids

(9.7.0) The bundled database references `nl_nsgi_nllat2018.tif` and `nl_nsgi_bongeo2004.tif` for grid-based transformations.

### Czechia transformations

(9.7.1) The bundled database enables the coordinate transformations defined in `transformations_czechia.sql`.

### Canadian vertical references

(9.8.0) PROJ supports Canadian MTM references with CGVD2013 and UTM references with CGVD28 for epochs 1997, 2002, and 2010.

### IAU2015 polar coordinate systems

(9.7.0) The IAU2015 North Polar and South Polar CRS records use corrected coordinate system codes.

### Longitude-first NAD27 and NAD83

PROJ 7.2.0 adds `OGC:CRS27` for NAD27 and `OGC:CRS83` for NAD83, both with longitude followed by latitude.

## WKT and PROJJSON import and export

### Coordinate metadata and epochs

PROJ 9.2.0 supports ISO 19111 coordinate metadata in WKT2:2019 through `COORDINATEMETADATA[…]` and in PROJJSON 0.6. Coordinate metadata associates the coordinate epoch with its CRS.

### WKT2 defining transformations

(9.7.0) The WKT2 parser accepts `DEFININGTRANSFORMATION` and ignores the transformation it specifies.

### WKT2 output consistency

(2026-09-osgeo-proj-release-notes) PROJ produces the same WKT2 for a CRS whether it was imported from a PROJ.4 string or from WKT1.

### Derived geodetic and geographic CRS WKT

(proj-9.7.0-tagged-news) PROJ 9.7.0 fixes WKT import and export for derived geodetic and derived geographic CRSs.

### Derived projected CRSs

(proj-9.8.0-tagged-news) PROJ 9.8.0 improves handling of derived projected CRSs (`DerivedProjectedCRS`, #4667).

(2026-09-osgeo-proj-release-notes) PROJ supports registering derived projected CRS definitions (`DerivedProjectedCRS`).

### WKT1 spherical Mercator export

(9.7.0) PROJ can export Mercator (Spherical) on a sphere as `Mercator_1SP` in WKT1.

### Legacy ESRI WKT datum name

(proj-9.6.2-tagged-news) PROJ 9.6.2 corrects handling of the ESRI WKT datum name `D_Unknown_based_on_WGS_84_ellipsoid` in CRS definitions.

### WKT1 Geoid 2012A

(9.8.0) The WKT1 importer recognizes vertical CRS definitions named `Geoid 2012A` in `VERT_CS`.

### Empty datum ensembles

(9.7.1) WKT and PROJJSON imports accept datum ensembles with zero members.

### Projected CRS base type in PROJJSON

(9.6.0) When exporting a projected CRS, PROJJSON now includes `base_crs.type` with the value `GeographicCRS` or `GeodeticCRS`.

### Optional PROJJSON identifiers and geoid interpolation CRS

PROJ 8.2.0 accepts `version`, `authority_citation`, and `uri` in PROJJSON `id` objects for parity with WKT2:2019.

Starting in PROJ 6.3.0, a PROJJSON `geoid_model` can carry an `interpolation_crs` field that PROJ preserves on import and export.

### Compound identifiers across authorities

Starting in PROJ 8.1.0, CRS input can combine components from different authorities, as in `ESRI:103668+EPSG:5703`.

### Cartesian axis units

(2026-09-osgeo-proj-release-notes) By default, the C++ `CartesianCS::create()` checks that all axes use the same unit.

## CRS identification and name lookup

### Object names and missing components

(9.6.0) `createObjectsFromName()` now tolerates `N` or `S` in place of `North` or `South`, and can match names with a missing zone or height.

### Projected CRS identification

(9.6.2) `ProjectedCRS::identify()` recognizes more projected CRSs whose older ESRI names use `_IntlFeet`.

(9.8.0) `ProjectedCRS::identify()` excludes candidates whose ellipsoid differs substantially from the input ellipsoid.

### Older EPSG WKT and ETRS89 national datums

(9.8.0) CRS identification handles WKT from older EPSG releases when the installed EPSG database includes the newer ETRS89 national datums.

### NTF (Paris) bound CRS identification

(9.7.1) When identifying a CRS based on NTF (Paris), `BoundCRS::identify()` avoids constructing an invalid bound CRS that could cause a later crash.
