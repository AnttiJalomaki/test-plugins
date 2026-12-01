# Projections and Geodesy

## Projection methods and parameters

### Peirce Quincuncial shape parameter

PROJ 9.0.0 replaces the projection's `+type` shape parameter from 8.2.1 with `+shape`. For example, use `+proj=peirce_q +shape=diamond`.

### Airocean

(9.6.0) PROJ now supports the Airocean projection, formerly called Dymaxion.

### Spilhaus

(9.6.0) PROJ now supports the Spilhaus projection and can export `WGS_1984_Spilhaus_Ocean_Map_in_Square` (ESRI:54099) as a PROJ string.

```sh
projinfo -o PROJ ESRI:54099
```

### ISEA inverse

PROJ 9.5.0 adds an inverse for the Icosahedral Snyder Equal-Area projection (`+proj=isea`).

### Modified Krovak

PROJ 9.4.0 adds the `+proj=mod_krovak` projection method for the Czech S-JTSK/05 coordinate reference system.

### Ellipsoidal Equidistant Cylindrical

(9.8.0) PROJ supports the ellipsoidal Equidistant Cylindrical projection method (EPSG method 1028).

### Transverse Mercator Zoned Grid System

(2026-09-osgeo-proj-release-notes) PROJ supports the Transverse Mercator Zoned Grid System for `EPSG:32600` and `EPSG:32700`.

```sh
projinfo EPSG:32600
```

### DSEA on an icosahedron net

(2026-09-osgeo-proj-release-notes) IVEA supports projecting DSEA onto an unfolded icosahedron net.

### South-oriented Transverse Mercator recognition

(9.6.1) PROJ recognizes a south-oriented Transverse Mercator definition encoded as a regular Transverse Mercator with `Scale_Factor=-1`.

## Projection calculations and corrected results

### Exact inversion of authalic latitude

(9.7.0) Inverse projection now converts authalic latitude to geographic latitude exactly for `+proj=aea`, `+proj=cea`, `+proj=laea`, `+proj=eqearth`, `+proj=healpix`, and `+proj=rhealpix`. Inverse results can differ from earlier versions.

### Inverse Cassini-Soldner at false offsets

(9.6.0) Inverse `+proj=cass` now converges on inputs where the easting equals the false easting or the northing equals the false northing.

### Wagner VI parameters

(9.6.1) PROJ corrects the Wagner VI projection parameters, which can affect projected coordinates.

### Spherical Transverse Mercator at the origin latitude

(9.8.0) The spherical Transverse Mercator projection is numerically stable when the input latitude equals the latitude of origin (`lat=lat_0`).

### Projection factors from CRS objects

`proj_factors()` accepts projected CRS objects starting in PROJ 8.2.0. PROJ 9.3.0 extends this to projected CRSs with non-metre units or northing/easting axis order, and 9.3.1 fixes its use with a compound CRS whose horizontal component is a projected CRS.

## Grid shifts and parametric conversions

### Vertical grid interpolation and hydroid bands

(9.6.0) The EPSG method “Vertical Offset by Grid Interpolation (asc)” now maps to `+proj=vgridshift`.

PROJ 9.2.1 accepts the band description `hydroid_height` in grids used by `vgridshift` and `gridshift`.

### Grid shifts in projected CRSs

Starting in PROJ 9.4.0, `+proj=gridshift` accepts grids referenced in a projected CRS and supports `easting_offset` and `northing_offset` corrections. PROJ 9.5.0 enables use of those projected grids with `PROJ_NETWORK=ON`.

### TIN interpolation, input formats, and coverage

(9.6.0) PROJ now supports the EPSG methods “Cartesian Grid Offsets by TIN Interpolation (JSON)” and “Vertical Offset by TIN Interpolation (JSON)”.

(2026-09-osgeo-proj-release-notes) In PROJ 9.9.0, `tinshift` accepts triangulated irregular networks (TINs) stored in GeoPackage files.

Starting in PROJ 8.2.0, `tinshift` offers a fallback that uses the closest triangle for points outside all triangles. In 9.2.1 the maximum size for a TIN JSON file increases to 100 MB. [TIN shift reference](https://proj.org/en/stable/operations/transformations/tinshift.html#tinshift)

### Cartesian Grid Offsets

PROJ 9.5.0 supports the EPSG Cartesian Grid Offsets operation method (EPSG:9656) and imports the corresponding operation records.

### Seismic bin grids

(2026-09-osgeo-proj-release-notes) PROJ supports the seismic bin grid operation methods `EPSG:9666` and `EPSG:1049`.

### Linear 3D affine conversions

(2026-09-osgeo-proj-release-notes) Use `proj_create_linear_3D_affine_parametric_conversion()` to construct a linear 3D affine parametric conversion.

### Built-in null grid and NTv2 units

PROJ 7.0.0 handles the `null` grid internally, so definitions such as `+nadgrids=@null` no longer need a bundled grid file.

Starting in PROJ 7.0.0, an NTv2 grid must declare `GS_TYPE=SECONDS`.

## Geodesics and Helmert parameters

### Direct and inverse geodesic calculations

(9.7.0) `proj_geod_direct()` computes a geodesic destination using a `PJ` transformation object.

(9.7.0) Inverse geodesic calculations support points on the same meridian of a prolate ellipsoid.

### Full-matrix coordinate frame rotations

(9.6.0) PROJ now supports the EPSG methods “Coordinate Frame rotation full matrix (geocen)” and “Coordinate Frame rotation full matrix (geog2D)”.

### Convention for 2D Helmert operations

Starting in PROJ 7.1.1, 2D Helmert operations can omit `+convention`.

### ITRF transformation resource files

(9.6.0) The `ITRF2014` file corrects an ITRF97 parameter, which can change results for transformations using that entry.

PROJ 9.5.0 supplies the `ITRF2020` resource file with transformation parameters from ITRF2020 to other ITRF realizations and with ITRF2020 plate motion models.
