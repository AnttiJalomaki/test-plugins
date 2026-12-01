# Helmert and Datum Transformations

## PROJ scale and rotation conventions

### Planar scale in PROJ

For a planar Helmert step, supply `+theta` in arcseconds, `+x` and `+y` in metres, and `+s` as a dimensionless multiplier. A two-ppm expansion uses `+s=1.000002` in this mode, and the step leaves height untouched. [PROJ 2D Helmert](https://proj.org/en/stable/operations/transformations/helmert.html#d-helmert)

```text
+proj=helmert +x=10 +y=20 +theta=1 +s=1.000002
```

### Rotation conventions in PROJ

Set `+convention` when supplying any of `rx`, `ry`, `rz`, `drx`, `dry`, or `drz`. EPSG methods 1032 and 9607 use `coordinate_frame`, while 1033 and 9606 use `position_vector`. When changing conventions, negate the rotations and rotation rates. PROJ 5.2 and later reject the older `+transpose` option. [PROJ rotation conventions](https://proj.org/en/stable/operations/transformations/helmert.html#cmdoption-arg-convention)

### Exact rotations in PROJ

Add `+exact` to replace the default small-angle matrix with the full trigonometric rotation. For column vectors, the documented product `Rz @ Ry @ Rx` acts on the x axis first, then y, then z. [PROJ 3D Helmert](https://proj.org/en/stable/operations/transformations/helmert.html#equation-rot-exact)

```text
+proj=helmert +convention=position_vector +rx=1 +ry=2 +rz=3 +exact
```

### EPSG full-matrix frame rotations

PROJ 9.6 can instantiate the EPSG methods for Coordinate Frame rotation full matrix in both the geocentric and geographic 2D domains. Check the version when a database operation specifies either of these methods. [9.6.0 release notes](https://proj.org/en/stable/news.html#id96)

## Realization-specific parameters and accuracy

### NGS parameters in PROJ

Use `+convention=coordinate_frame` for the published ITRF and IGS to NAD83 tables, dividing rotations and their rates by 1,000 to convert milliarcseconds to arcseconds and scale and its rate by 1,000 to convert ppb to ppm. For IGS08 to NAD83(2011), set `+t_epoch=1997.0` and pass the coordinate epoch as the fourth field, such as 2005.0 for the archived IGS08 station positions. [NGS IGS08 table](https://www.ngs.noaa.gov/CORS/news/historical_helmert.shtml#igs08nad832011) · [NGS equations](https://www.ngs.noaa.gov/CORS/news/historical_helmert.shtml#equations)

```sh
cct +proj=helmert +convention=coordinate_frame +t_epoch=1997.0     +x=0.99343 +y=-1.90331 +z=-0.52655 +s=0.00171504     +rx=0.02591467 +ry=0.00942645 +rz=0.01159935     +dx=0.00079 +dy=-0.00060 +dz=-0.00134 +ds=-0.00010201     +drx=0.00006667 +dry=-0.00075744 +drz=-0.00005133 <<'EOF'
1110000 -4840000 3980000 2005.0
EOF
```

### Historical CORS realizations and epochs

For IGS08, match the transform to NAD83(2011) for the continental U.S., Alaska, Puerto Rico, and the U.S. Virgin Islands, PA11 for U.S. islands on the Pacific plate, or MA11 for U.S. islands on the Mariana plate. The corresponding historical ITRF2000 targets are CORS96, PACP00, and MARP00. The archived ITRF94-to-CORS94 and ITRF93-to-CORS93 parameter sets are incompatible with HTDP. To change the coordinate epoch, use the station velocity in the frame where you propagate the position, or use an HTDP velocity model. [NGS historical parameters](https://www.ngs.noaa.gov/CORS/news/historical_helmert.shtml)

### ITRF2020 to ITRF2014 parameters

In the ITRF2020-to-ITRF2014 direction, the 2015.0 parameters are translations `(-1.4, -0.9, +1.4) mm` and scale `-0.42 ppb`, with translation rates `(0, -0.1, +0.2) mm/yr` and zero rotations, rotation rates, and scale rate. This example converts ECEF metres at coordinate epoch 2025.0. [Published parameters](https://itrf.ign.fr/en/solutions/itrf2020#transformation-parameters-from-itrf2020-to-itrf2014)

```sh
cct -d 6 +proj=helmert +t_epoch=2015.0 \
  +x=-0.0014 +y=-0.0009 +z=0.0014 +s=-0.00042 \
  +dy=-0.0001 +dz=0.0002 <<'EOF'
1110000 -4840000 3980000 2025.0
EOF
```

### Australian operation accuracy

EPSG:8048 (GDA94 to GDA2020) and EPSG:9690 (WGS 84 to GDA2020) have identical Helmert coefficients, with listed accuracies of 0.01 m and 3 m respectively. Match the operation to the input datum when choosing an accuracy budget. [EPSG:8048](https://epsg.org/transformation_8048/GDA94-to-GDA2020-1.html) · [EPSG:9690](https://epsg.org/transformation_9690/WGS-84-to-GDA2020-3.html)

## Regional and historical datum conversions

### Multiple-regression datum shifts

Evaluate the fitted regional polynomials at `U = K * (latitude - latitude_origin)` and `V = K * (longitude - longitude_origin)`, using the source datum coordinates and the fit's normalization. Within the fit's coverage, sum the fitted terms `c[i,j] * U**i * V**j` through the specified degree (up to nine) separately for latitude, longitude and ellipsoidal height, then add each shift in the corresponding coordinate's units.

### Historical datum transform direction

In `latlon-ellipsoidal-datum.js`, the Helmert parameters in `LatLon.datums` map WGS 84 coordinates into the named datum. Set the point's source datum before calling `convertDatum()` with the target datum, and expect metre-level accuracy at best from these historical transforms.

```js
import LatLon from 'geodesy/latlon-ellipsoidal-datum.js';

const osgb = new LatLon(51.5, -0.1, 0, LatLon.datums.OSGB36);
const wgs84 = osgb.convertDatum(LatLon.datums.WGS84);
```
