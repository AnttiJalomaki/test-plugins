# Vertical Datums and Geoids

## EGM2008 definitions, coefficients, and grid formats

### EGM2008 vertical CRS and export

Use `EPSG:3855` for the gravity-related height axis, positive up in metres, with EGM2008 geoid datum `EPSG:1027`. Keep the CRS identifier or WKT when exchanging the definition because the PROJ.4 export `+vunits=m +no_defs +type=crs` drops the datum. [CRS definition](https://epsg.io/3855) · [PROJ.4 export](https://epsg.io/3855.proj4)

### EGM2008 coefficient limits

A coefficient reader for EGM2008 must handle the complete expansion through degree and order 2159, plus terms through degree 2190 with order capped at 2159. [EGM2008 coefficients](https://vdatum.noaa.gov/docs/datums.html#egm2008)

### EGM2008 raster formats

EGM2008 is available on 2.5′ and 1′ grids. The little-endian 1′ WGS 84 tide-free grid has 10,801 rows by 21,600 columns of four-byte IEEE floating-point undulations, and GeographicLib's PGM grids store quantized 16-bit integer samples. [Floating-point grid](https://www.eye4software.com/hydromagic/documentation/manual/utilities/egm2008-geoid/) · [PGM grids](https://en.wikipedia.org/wiki/Earth_Gravitational_Model#EGM2008)

### Regional EGM2008 files for Hydromagic

Decompress `Und_min1x1_egm2008_isw=82_WGS84_TideFree_SE.gz` before opening the grid in `EGM2008Util`. Export up to 2° × 2° using negative coordinates for south and west, save the file under `/ProgramData/Hydromagic/Geoids/`, and add it in Manage Geoids. [EGM2008 utility](https://www.eye4software.com/hydromagic/documentation/manual/utilities/egm2008-geoid/)

### EGM2008 operations for WGS 84 realizations

PROJ 9.6 adds EGM2008 grid operation records for individual WGS 84 realizations, so operation discovery can use the realization specified by the source CRS. [9.6.0 release notes](https://proj.org/en/stable/news.html#id96)

## Legacy global geoid models

### EGM96 grid in VDatum

The documented VDatum transformation between EGM96 height and WGS 84 ellipsoidal height uses a worldwide 15′ geoid-height grid. [EGM96 transformation](https://vdatum.noaa.gov/docs/datums.html#egm1996)

### Legacy EGM84 coefficients and grid

To reproduce heights tied to EGM84, use its normalized geopotential coefficients through degree and order 180 or its worldwide 30′ geoid-height interpolation grid. [EGM84 data](https://earth-info.nga.mil/index.php?dir=wgs84&action=wgs84#egm84-data-apps-wrap)

## Ellipsoidal and regional physical heights

### Ellipsoidal heights in VDatum

VDatum treats a 3D reference frame as the vertical datum for ellipsoidal heights. Its tutorial specifies the GRS 80 ellipsoid for 3D transformations. [Ellipsoidal datums](https://vdatum.noaa.gov/docs/datums.html#ellipsoidal) · [ITRF convention](https://vdatum.noaa.gov/docs/datums.html#itrf)

### NAD83 ellipsoidal height to NAVD 88

Use the applicable regional `GEOIDxx` model for the NAD83-to-NAVD 88 conversion and subtract its undulation from the NAD83 ellipsoidal height. The legacy GEOID06 model covers Alaska only. [Regional geoid models](https://vdatum.noaa.gov/docs/datums.html#geoid)

### NGVD 29 to NAVD 88

Use a location-dependent correction surface to convert NGVD 29 elevations to NAVD 88. The datum difference includes gravity-field variation beyond an offset and tilt, with normal orthometric heights in NGVD 29 and Helmert orthometric heights in NAVD 88. [Datum comparison](https://vdatum.noaa.gov/docs/datums.html#navd88)

### IGLD 85 and NAVD 88 benchmark heights

A benchmark has the same geopotential number in IGLD 85 and NAVD 88, which share the reference at Father's Point, Rimouski. IGLD 85 reports dynamic height and NAVD 88 reports Helmert orthometric height, so preserve the height type when exchanging values. [Great Lakes datum](https://vdatum.noaa.gov/docs/datums.html#igld85)

### Canadian vertical references by epoch

PROJ 9.8.0 adds support for MTM with CGVD2013 and UTM with CGVD28 at epochs 1997, 2002, and 2010. Select the epoch-specific vertical reference that matches the dataset. [9.8.0 release notes](https://proj.org/en/stable/news.html#id9)

## Tidal chart references and epochs

### Tidal references on U.S. charts

U.S. nautical chart depths typically use Mean Lower Low Water (MLLW), and bridge clearances typically use Mean High Water (MHW). Check the reference for each measurement when combining chart data. [Chart datum guidance](https://vdatum.noaa.gov/docs/datums.html#whatdatum)

### Tidal datum epochs

The U.S. National Tidal Datum Epoch is a 19-year observation period identified by its start and end years. For a shorter station record, use simultaneous observations from a control tide station to derive equivalent datum values for that epoch. [Tidal epoch](https://vdatum.noaa.gov/docs/datums.html#tidal) · [Short-record adjustment](https://vdatum.noaa.gov/docs/datums.html#mllw)

### Mean sea, tide, and diurnal levels

Local Mean Sea Level averages hourly water heights over the epoch. Mean Tide Level is `(MHW + MLW) / 2` and Diurnal Tide Level is `(MHHW + MLLW) / 2`. [Local mean sea level](https://vdatum.noaa.gov/docs/datums.html#lmsl) · [Mean tide level](https://vdatum.noaa.gov/docs/datums.html#mtl) · [Diurnal tide level](https://vdatum.noaa.gov/docs/datums.html#dtl)

### Low Water Datum for negligible tides

Where periodic tide is negligible or its mean range is below 0.5 ft, the VDatum tutorial defines Low Water Datum as the observed local Mean Water Level minus 0.5 ft. [Low Water Datum](https://vdatum.noaa.gov/docs/datums.html#lwd)
