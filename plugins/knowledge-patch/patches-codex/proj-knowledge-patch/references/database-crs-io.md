# Database, CRS Identification, and Serialization

## Authority database content

### Authority database editions and rollback

| Attribution | Bundled database content |
| --- | --- |
| 9.6.0 | The bundled database uses EPSG 12.004 and includes deprecated ESRI names to improve import of older ESRI WKT. It also includes some EPSG engineering datums and CRSs. |
| 9.6.1 | The bundled database uses EPSG 12.012 and ESRI definitions from ArcGIS Pro 3.5. |
| 9.6.2 | The bundled authority database uses EPSG 12.013. |
| 9.7.0 | The bundled authority database uses EPSG 12.022. |
| 9.7.1 | The bundled authority database uses EPSG 12.029. |
| 9.8.0 | The bundled database uses EPSG 12.049 and ESRI records from ArcGIS Pro 3.6. It includes ESRI aliases for geodetic datums and geodetic CRSs even when their names match the EPSG names. |
| 9.8.1 | PROJ rolls back the EPSG content of its bundled database from 12.049 to 12.029 to address transformation regressions between ETRS89 and national CRSs based on other datums in Austria, Belgium, Catalonia, the Netherlands, Romania, and Serbia. The EPSG datum and CRS records introduced in 9.8.0, mostly for national realizations of ETRS89, are unavailable in 9.8.1. |
| 2026-09-osgeo-proj-release-notes | The bundled authority database uses EPSG 13.102. |

## Database schema, records, and access

### Authority database schema (9.6.0)

The database adds `engineering_datum` and `engineering_crs` tables and an optional `step_direction` column in `concatenated_operation_step`.

### ESRI record deprecation (9.6.2)

The bundled database restores the deprecated status of deprecated ESRI records. Authority queries that exclude deprecated records now omit those entries.

### Legacy EPSG aliases (9.7.0)

The bundled database restores previously removed EPSG `alias_name` entries to recognize older names in WKT input.

### Auxiliary database entries (9.6.1)

PROJ fixes duplicate entries that could occur when using an auxiliary database.

### IAU2015 polar coordinate system codes (9.7.0)

The IAU2015 North Polar and South Polar CRS records use corrected coordinate system codes.

### Database paths as URIs

Starting in PROJ 9.3.1, PROJ can open `proj.db` through a URI as well as a filesystem path.

## Regional and vertical database resources

### Regional and vertical transformation coverage (9.6.0)

The database includes EGM2008 grid transformations for WGS 84 realizations. Finnish NKG transformations now support EUREF-FIN.

### Dutch grid references (9.7.0)

The bundled database references `nl_nsgi_nllat2018.tif` and `nl_nsgi_bongeo2004.tif` for grid-based transformations.

### Czechia coordinate transformations (9.7.1)

The bundled database enables the coordinate transformations defined in `transformations_czechia.sql`.

### Canadian vertical references (9.8.0)

PROJ supports Canadian MTM references with CGVD2013 and UTM references with CGVD28 for epochs 1997, 2002, and 2010.

## Name lookup and CRS identification

### CRS and other object name lookup (9.6.0)

`createObjectsFromName()` now tolerates `N` or `S` in place of `North` or `South`, and can match names with a missing zone or height.

### Projected CRS identification with legacy ESRI names (9.6.2)

`ProjectedCRS::identify()` recognizes more projected CRSs whose older ESRI names use `_IntlFeet`.

### Ellipsoid matching for projected CRS identification (9.8.0)

`ProjectedCRS::identify()` excludes candidates whose ellipsoid differs substantially from the input ellipsoid.

### Older EPSG WKT and ETRS89 national datums (9.8.0)

CRS identification handles WKT from older EPSG releases when the installed EPSG database includes the newer ETRS89 national datums.

### NTF (Paris) bound CRS identification (9.7.1)

When identifying a CRS based on NTF (Paris), `BoundCRS::identify()` avoids constructing an invalid bound CRS that could cause a later crash.

### Legacy ESRI WKT datum name (proj-9.6.2-tagged-news)

PROJ 9.6.2 corrects handling of the ESRI WKT datum name `D_Unknown_based_on_WGS_84_ellipsoid` in CRS definitions.

## Derived CRS handling and registration

### Derived projected CRS handling (proj-9.8.0-tagged-news)

PROJ 9.8.0 improves handling of derived projected CRSs (`DerivedProjectedCRS`, #4667).

### WKT import and export for derived CRSs (proj-9.7.0-tagged-news)

PROJ 9.7.0 fixes WKT import and export for derived geodetic and derived geographic CRSs.

### Derived projected CRS registration (2026-09-osgeo-proj-release-notes)

PROJ supports registering derived projected CRS definitions (`DerivedProjectedCRS`).

## WKT and PROJJSON import and export

### WKT2 defining transformations (9.7.0)

The WKT2 parser accepts `DEFININGTRANSFORMATION` and ignores the transformation it specifies.

### WKT1 export of spherical Mercator (9.7.0)

PROJ can export Mercator (Spherical) on a sphere as `Mercator_1SP` in WKT1.

### WKT1 import of Geoid 2012A (9.8.0)

The WKT1 importer recognizes vertical CRS definitions named `Geoid 2012A` in `VERT_CS`.

### Datum ensembles with zero members (9.7.1)

WKT and PROJJSON imports accept datum ensembles with zero members.

### Consistent WKT2 export after import (2026-09-osgeo-proj-release-notes)

PROJ produces the same WKT2 for a CRS whether it was imported from a PROJ.4 string or from WKT1.

## PROJJSON fields and coordinate metadata

### Projected CRS output in PROJJSON (9.6.0)

When exporting a projected CRS, PROJJSON now includes `base_crs.type` with the value `GeographicCRS` or `GeodeticCRS`.

### Coordinate metadata in WKT and PROJJSON

PROJ 9.2.0 supports ISO 19111 coordinate metadata in WKT2:2019 through `COORDINATEMETADATA[…]` and in PROJJSON 0.6. Coordinate metadata associates the coordinate epoch with its CRS.

### Optional PROJJSON identifier fields

PROJ 8.2.0 accepts `version`, `authority_citation`, and `uri` in PROJJSON `id` objects for parity with WKT2:2019.

### Geoid interpolation CRS in PROJJSON

Starting in PROJ 6.3.0, a PROJJSON `geoid_model` can carry an `interpolation_crs` field that PROJ preserves on import and export.

## CRS identifiers and coordinate system units

### Compound CRS identifiers across authorities

Starting in PROJ 8.1.0, CRS input can combine components from different authorities, as in `ESRI:103668+EPSG:5703`.

### Longitude-first NAD27 and NAD83

PROJ 7.2.0 adds `OGC:CRS27` for NAD27 and `OGC:CRS83` for NAD83, both with longitude followed by latitude.

### Cartesian coordinate system units (2026-09-osgeo-proj-release-notes)

By default, the C++ `CartesianCS::create()` checks that all axes use the same unit.
