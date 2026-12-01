# Projections and Grid References

## Transverse Mercator algorithms and implementation

### PROJ transverse Mercator algorithm selection

Both `+proj=tmerc` and `+proj=utm` accept `+algo=auto|evenden_snyder|poder_engsager` from PROJ 7.1. The default `poder_engsager` gives full double-precision accuracy within 3,900 km of the central meridian and error below 0.1 mm within 7,000 km, while `auto` uses a per-coordinate heuristic to select Evenden–Snyder where its estimated error stays within 0.1 mm on an Earth-sized ellipsoid. The legacy `+approx` flag is available from PROJ 6.0, selects Evenden–Snyder directly, and is mutually exclusive with `+algo`. Evenden–Snyder diverges beyond 3° from the central meridian. [Transverse Mercator options](https://proj.org/en/stable/operations/projections/tmerc.html#parameters) · [Accuracy bounds](https://proj.org/en/stable/operations/projections/tmerc.html#mathematical-definition) · [UTM options](https://proj.org/en/stable/operations/projections/utm.html#parameters)

```sh
echo '174 -44' | proj +proj=utm +zone=59 +south +ellps=WGS84 +algo=auto
```

### PROJ ellipsoid defaults and spherical transverse Mercator

A bare `+proj=tmerc` and a `+proj=utm` with a zone both default to GRS80. For spherical transverse Mercator use `+proj=tmerc +R=6371000`, where `+R` takes precedence over `+ellps`. UTM supports the ellipsoidal form only. [Transverse Mercator parameters](https://proj.org/en/stable/operations/projections/tmerc.html#parameters) · [UTM definition](https://proj.org/en/stable/operations/projections/utm.html)

### Sixth-order Krüger forward and inverse series

Project the conformal latitude on a sphere, then rectify the complex coordinate whose real part is northing. The two sixth-order series use separate coefficient sets and opposite correction signs. The functions take radians and metres with zero false origins. For a nonzero latitude of origin, subtract its projected northing on the central meridian before adding the false northing, and reverse those shifts on input to the inverse. [Transverse Mercator series](https://proj.org/en/stable/operations/projections/tmerc.html#ellipsoidal-form) · [Inverse latitude iteration](https://www.movable-type.co.uk/scripts/latlong-utm-mgrs.html)

```python
from cmath import sin as complex_sin
from math import asinh, atan, atan2, atanh, cos, hypot, sin, sinh, sqrt, tan

def tmerc_setup(a, f, k0):
    e = sqrt(f * (2 - f))
    n = f / (2 - f)
    n2, n3, n4, n5, n6 = (n**j for j in range(2, 7))
    unit = k0 * a / (1 + n) * (1 + n2/4 + n4/64 + n6/256)
    alpha = (
        n/2 - 2*n2/3 + 5*n3/16 + 41*n4/180 - 127*n5/288 + 7891*n6/37800,
        13*n2/48 - 3*n3/5 + 557*n4/1440 + 281*n5/630 - 1983433*n6/1935360,
        61*n3/240 - 103*n4/140 + 15061*n5/26880 + 167603*n6/181440,
        49561*n4/161280 - 179*n5/168 + 6601661*n6/7257600,
        34729*n5/80640 - 3418889*n6/1995840,
        212378941*n6/319334400,
    )
    beta = (
        n/2 - 2*n2/3 + 37*n3/96 - n4/360 - 81*n5/512 + 96199*n6/604800,
        n2/48 + n3/15 - 437*n4/1440 + 46*n5/105 - 1118711*n6/3870720,
        17*n3/480 - 37*n4/840 - 209*n5/4480 + 5569*n6/90720,
        4397*n4/161280 - 11*n5/504 - 830251*n6/7257600,
        4583*n5/161280 - 108847*n6/3991680,
        20648693*n6/638668800,
    )
    return e, unit, alpha, beta

def conformal_tangent(tau, e):
    return sinh(asinh(tau) - e * atanh(e * tau / hypot(1, tau)))

def tmerc_forward(latitude, delta_lon, params):
    e, unit, alpha, _ = params
    tau_prime = conformal_tangent(tan(latitude), e)
    cos_lon = cos(delta_lon)
    z = complex(atan2(tau_prime, cos_lon),
                asinh(sin(delta_lon) / hypot(tau_prime, cos_lon)))
    z += sum(c * complex_sin(2 * j * z) for j, c in enumerate(alpha, 1))
    return unit * z.imag, unit * z.real

def tmerc_inverse(easting, northing, params):
    e, unit, _, beta = params
    z = complex(northing / unit, easting / unit)
    z -= sum(c * complex_sin(2 * j * z) for j, c in enumerate(beta, 1))
    tau_prime = sin(z.real) / hypot(sinh(z.imag), cos(z.real))
    tau = tau_prime
    q = 1 - e*e
    for _ in range(8):
        estimate = conformal_tangent(tau, e)
        step = ((tau_prime - estimate) / hypot(1, estimate)
                * (1 + q*tau*tau) / (q * hypot(1, tau)))
        tau += step
        if abs(step) <= 1e-12:
            return atan(tau), atan2(sinh(z.imag), cos(z.real))
    raise ValueError("Inverse conformal latitude did not converge")
```

## Other PROJ projections and factors

### Ellipsoidal Equidistant Cylindrical

PROJ 9.8.0 adds support for EPSG method 1028, the ellipsoidal Equidistant Cylindrical method. This sets the version floor for CRSs that specify that EPSG method. [9.8.0 release notes](https://proj.org/en/stable/news.html#id9)

### Inverse equal-area projections

PROJ 9.7.0 uses an exact authalic-to-geographic latitude conversion in the inverses of `aea`, `cea`, `laea`, `eqearth`, `healpix`, and `rhealpix`. Expect differences in inverse results when comparing with earlier releases. [9.7.0 release notes](https://proj.org/en/stable/news.html#id45)

### Projection factors from a CRS object

From PROJ 8.2, `proj_factors()` accepts a projected CRS object. Use 9.3 or later for projected CRSs with non-metre units or northing-first axes. [8.2.0](https://proj.org/en/stable/news.html#id474) · [9.3.0](https://proj.org/en/stable/news.html#id249)

## JavaScript UTM and MGRS

### JavaScript UTM zone overrides and range checks

In `geodesy/utm.js`, `toUtm(zoneOverride)` applies the Norway and Svalbard adjustments after selecting the requested zone, and a truthy override enables the constructor's easting and northing checks. The `Utm` constructor checks easting in `[0, 1000000]` metres and northing in `[0, 9328094)` for the north or `(1118414, 10000000]` for the south. Pass `false` as its eighth argument for extended coordinates. [UTM source](https://www.movable-type.co.uk/scripts/latlong-utm-mgrs.html)

```js
import Utm, { LatLon } from 'geodesy/utm.js';

new LatLon(60, 5).toUtm(31).zone; // 32
new Utm(32, 'N', -500000, 0, undefined, null, null, false);
```

### Datum, height, and projection factors in JavaScript UTM and MGRS

`Utm.parse(text, datum)` accepts four whitespace-separated fields and attaches the supplied datum, which defaults to WGS 84. `toLatLon()` keeps that datum, sets ellipsoidal height to zero, and provides a dimensionless `scale` and `convergence` in degrees clockwise from true north to grid north. In the supplied `mgrs.js`, `Utm.toMgrs()` builds the reference with the default WGS 84 datum even for input on another datum. For a reference on a known non-default datum, supply it as the seventh argument to `new Mgrs(zone, band, column, row, easting, northing, datum)` so that `toUtm()` uses it. [UTM and MGRS source](https://www.movable-type.co.uk/scripts/latlong-utm-mgrs.html)

### MGRS-enabled UTM classes

Import `LatLon` and `Utm` from `geodesy/mgrs.js` for UTM objects with `toMgrs()`. UTM formatting rounds easting and northing to whole metres by default and separates the zone from the hemisphere, while MGRS formatting truncates each axis to the requested grid precision and keeps the zone and band together.

```js
import { LatLon } from 'geodesy/mgrs.js';

const utm = new LatLon(48.8582, 2.2945).toUtm();
const cell = utm.toMgrs().toString(6); // Three digits per axis, a 100 m cell
```

### MGRS parsing and southwest cell corner

`Mgrs.parse()` accepts compact references or four whitespace-separated fields and expects a two-digit zone, including a leading zero for zones 1–9. Validate equal digit counts on both axes because the compact parser silently drops the middle digit from an odd-length suffix. `Mgrs.toUtm()` returns the southwest cell corner. `Mgrs.toString(digits)` accepts total digit counts of 2, 4, 6, 8, or 10 and defaults to 10. [MGRS source](https://www.movable-type.co.uk/scripts/latlong-utm-mgrs.html)

```js
import Mgrs from 'geodesy/mgrs.js';

Mgrs.parse('31UDQ4811').toUtm().toString(); // '31 N 448000 5411000'
```

### MGRS 100 km letters and repeating northings

Index the column alphabet by `(zone - 1) % 3` from `ABCDEFGH`, `JKLMNPQR`, and `STUVWXYZ` and count columns from one. Count rows from zero using `ABCDEFGHJKLMNPQRSTUV` in odd zones and `FGHJKLMNPQRSTUVABCDE` in even zones. To resolve the 2,000 km northing cycle, the supplied decoder projects the latitude band’s lower edge at 3°E in WGS 84, floors that northing to 100 km, and adds 2,000 km blocks to the decoded northing until it reaches the threshold, preserving cells that overlap the lower edge. [MGRS source](https://www.movable-type.co.uk/scripts/latlong-utm-mgrs.html)

## GEOTRANS grid conversion behavior

### GEOTRANS MGRS cell centers

GEOTRANS 3.10 converts a 100 km MGRS grid square to its center, 50 km east and 50 km north of its southwest corner in the underlying grid. Version 3.8 had already adopted the center convention for finer cells. [GEOTRANS 3.10 changes](https://earth-info.nga.mil/index.php?dir=wgs84&action=wgs84#geotrans-wrap)

### GEOTRANS batch UTM zone overrides

GEOTRANS 3.10 honors the UTM zone override in batch conversions. Earlier versions could ignore the override and select a zone automatically. [GEOTRANS 3.10 changes](https://earth-info.nga.mil/index.php?dir=wgs84&action=wgs84#geotrans-wrap)

## Regional grid references

### Hartebeesthoek94 Lo coordinates

Supply Hartebeesthoek94 latitude and longitude in decimal degrees to `GeodeticToSacrs`, which returns the Lo central meridian in degrees followed by westing and southing in metres. In South Africa the helper selects meridian `2 * floor(lon / 2) + 1`, so longitude `28°E` selects `Lo29`, and the inverse takes that meridian with the original axis order.

```csharp
GpsUtils.GeodeticToSacrs(-30.0, 28.0, out int lo, out double westing, out double southing);
GpsUtils.SacrsToGeodetic(lo, westing, southing, out double latitude, out double longitude);
```

### OS grid conversion datum and cell corner

`OsGridRef.parse()` accepts lettered grid references and numeric `easting,northing` pairs in metres. `grid.toLatLon()` returns WGS 84 coordinates of the southwest corner of the grid square by default, and accepts `LatLon.datums.OSGB36` to return the corner on the native datum.

```js
import OsGridRef, { LatLon } from 'geodesy/osgridref.js';

const grid = OsGridRef.parse('SU 387 148');
const wgs84 = grid.toLatLon();
const osgb36 = grid.toLatLon(LatLon.datums.OSGB36);
```
