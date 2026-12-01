# Bounds, Projections, and Geodesy

## Bounds transformations

### Bounds transformation APIs (9.6.0)

`proj_trans_bounds()` now accepts a compound target CRS. Use `proj_trans_bounds_3D()` to transform bounds that include a third coordinate dimension.

### Bounds transformation for the Spilhaus projection (9.6.2)

`proj_trans_bounds()` samples points inside the source bounds to capture extent that boundary sampling can miss. This matters for worldwide bounds transformed from `EPSG:4326` to `ESRI:54099` (Spilhaus).

### Bounds transformation with PROJ pipelines (9.6.2)

`proj_trans_bounds()` can succeed in cases that previously returned an error when given a `PJ*` constructed directly from a PROJ pipeline.

### Bounds across the antimeridian (9.7.0)

`proj_trans_bounds()` again handles longitude and latitude bounds that cross the antimeridian when the target CRS is projected. This corrects a regression in 9.6.2.

## Projection parameters and changed results

### Peirce Quincuncial shape parameter

PROJ 9.0.0 replaces the projection's `+type` shape parameter from 8.2.1 with `+shape`. For example, use `+proj=peirce_q +shape=diamond`.

### Exact inversion of authalic latitude (9.7.0)

Inverse projection now converts authalic latitude to geographic latitude exactly for `+proj=aea`, `+proj=cea`, `+proj=laea`, `+proj=eqearth`, `+proj=healpix`, and `+proj=rhealpix`. Inverse results can differ from earlier versions.

### Inverse Cassini-Soldner at false offsets (9.6.0)

Inverse `+proj=cass` now converges on inputs where the easting equals the false easting or the northing equals the false northing.

### Wagner VI projection parameters (9.6.1)

PROJ corrects the Wagner VI projection parameters, which can affect projected coordinates.

### South-oriented Transverse Mercator (9.6.1)

PROJ recognizes a south-oriented Transverse Mercator definition encoded as a regular Transverse Mercator with `Scale_Factor=-1`.

### Spherical Transverse Mercator at the origin latitude (9.8.0)

The spherical Transverse Mercator projection is numerically stable when the input latitude equals the latitude of origin (`lat=lat_0`).

## Projection methods

### Airocean projection (9.6.0)

PROJ now supports the Airocean projection, formerly called Dymaxion.

### Spilhaus projection (9.6.0)

PROJ now supports the Spilhaus projection and can export `WGS_1984_Spilhaus_Ocean_Map_in_Square` (ESRI:54099) as a PROJ string.

```sh
projinfo -o PROJ ESRI:54099
```

### Ellipsoidal Equidistant Cylindrical (9.8.0)

PROJ supports the ellipsoidal Equidistant Cylindrical projection method (EPSG method 1028).

### Transverse Mercator Zoned Grid System (2026-09-osgeo-proj-release-notes)

PROJ supports the Transverse Mercator Zoned Grid System for `EPSG:32600` and `EPSG:32700`.

```sh
projinfo EPSG:32600
```

### DSEA projection onto an icosahedron net (2026-09-osgeo-proj-release-notes)

IVEA supports projecting DSEA onto an unfolded icosahedron net.

### ISEA inverse

PROJ 9.5.0 adds an inverse for the Icosahedral Snyder Equal-Area projection (`+proj=isea`).

### Modified Krovak

PROJ 9.4.0 adds the `+proj=mod_krovak` projection method for the Czech S-JTSK/05 coordinate reference system.

## Geodesic calculations

### Direct geodesic calculation (9.7.0)

`proj_geod_direct()` computes a geodesic destination using a `PJ` transformation object.

### Meridional geodesics on prolate ellipsoids (9.7.0)

Inverse geodesic calculations support points on the same meridian of a prolate ellipsoid.

## Projection factors

### Projection factors from CRS objects

`proj_factors()` accepts projected CRS objects starting in PROJ 8.2.0. PROJ 9.3.0 extends this to projected CRSs with non-metre units or northing/easting axis order, and 9.3.1 fixes its use with a compound CRS whose horizontal component is a projected CRS.
