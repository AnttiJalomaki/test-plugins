# Cartesian and Local Coordinates

## Geodetic and ECEF inverses

### Olson's closed-form ECEF inverse

For terrestrial and orbital positions, choose the latitude estimate by testing the squared horizontal fraction of the ECEF radius against `0.3`, then apply Olson's correction to both latitude and height. The inverse takes ECEF metres and returns latitude and longitude in radians and ellipsoidal height in metres.

```python
from math import acos, asin, atan2, hypot, sqrt

def olson_inverse(x, y, z, a=6378137.0, e2=6.6943799901377997e-3):
    w, zp = hypot(x, y), abs(z)
    r = hypot(w, zp)
    if r == 0:
        raise ValueError("geodetic inverse is undefined at Earth's center")
    c2, s2 = (w / r)**2, (zp / r)**2
    a1 = a * e2
    a2, a3 = a1 * a1, a1 * e2 / 2
    u, v = a2 / r, a3 - 2.5 * a2 / r
    if c2 > 0.3:
        s = (zp / r) * (1 + c2 * (a1 + u + s2 * v) / r)
        latitude = asin(s)
        c = sqrt(1 - s * s)
    else:
        c = (w / r) * (1 - s2 * (a1 + a3 - u - c2 * v) / r)
        latitude = acos(c)
        s = sqrt(1 - c * c)
    g = 1 - e2 * s * s
    rg = a / sqrt(g)
    rf = (1 - e2) * rg
    u, v = w - rg * c, zp - rf * s
    f, m = c * u + s * v, c * v - s * u
    correction = m / (rf / g + f)
    latitude += correction
    return (-latitude if z < 0 else latitude), atan2(y, x), f + m * correction / 2
```

### Bowring's κ iteration

With `p = hypot(x, y)`, solve for `κ = p tan(latitude) / z` using Newton's method and an initial value of `1 / (1 - e2)`, where `e2` is the first eccentricity squared. One step is usually sufficient near the ellipsoid, and the same latitude and height recovery works with the algebraic solution below.

```python
from math import atan2, hypot

def bowring_kappa(p, z, a, e2, steps=1):
    q = 1 - e2
    kappa = 1 / q
    for _ in range(steps):
        c = (p**2 + q * (z * kappa)**2)**1.5 / (a * e2)
        kappa = (c + q * z**2 * kappa**3) / (c - p**2)
    return kappa

def latitude_height(p, z, kappa, e2):
    latitude = atan2(z * kappa, p)
    height = (1 / kappa - (1 - e2)) * hypot(p, z * kappa) / e2
    return latitude, height
```

A small-eccentricity alternative starter uses `r = hypot(p, z)` and `κ ≈ 1 + e2*a/r + e2**2 * (a*z*z/(2*r**3) + a*a*p*p/r**4)`.

### Ferrari's algebraic κ solution

On the ordinary Earth-surface and exterior branch, compute the same `κ` from the quartic and pass it to `latitude_height` above.

```python
from math import sqrt

def ferrari_kappa(p, z, a, e2):
    p2 = (p / a)**2
    zeta = (1 - e2) * (z / a)**2
    e4 = e2 * e2
    rho = (p2 + zeta - e4) / 6
    s = e4 * zeta * p2 / (4 * rho**3)
    t = (1 + s + sqrt(s * (s + 2)))**(1 / 3)
    u = rho * (t + 1 + 1 / t)
    v = sqrt(u**2 + e4 * zeta)
    w = e2 * (u + v - zeta) / (2 * v)
    return 1 + e2 * (sqrt(u + v + w**2) + w) / (u + v)
```

### Polar height in the C# inverse

The C# `GpsUtils.EcefToGeodetic` helper returns angles in degrees and computes height as `p / cos(latitude) - N`, where `N` is the prime-vertical radius and the formula fails on the polar axis. For `x = y = 0` and `z ≠ 0`, use latitude `±90°` with the sign of `z`, an arbitrary longitude, and height `abs(z) - b` for ellipsoid semiminor axis `b`.

## Local frames and coordinate conversion libraries

### Vision-RTK2 odometry in a fixed ENU frame

Take the origin’s WGS 84 geodetic latitude and longitude from `FP_A-LLH`, or derive them from the origin’s ECEF position in `FP_A-ODOMETRY`. Reuse the rotation at that origin for every ENU0 sample, and interpret the `FP_A-ODOMETRY` unit quaternion as scalar-first `[w, x, y, z]` and body-to-ECEF.

```text
position_enu0 = R_ecef_to_enu0 @ (position_ecef - origin_ecef)
velocity_enu0 = R_ecef_to_enu0 @ velocity_ecef
R_body_to_enu0 = R_ecef_to_enu0 @ R(quaternion_body_to_ecef)
```

### C++ coordinate conversions with Eigen

`fixposition_gnss_tf` provides conversions to and from ECEF, geodetic LLH, and ENU. [Repository](https://github.com/fixposition/fixposition_gnss_tf)

### Ellipsoidal local NED offsets

In `latlon-nvector-ellipsoidal.js`, `origin.deltaTo(point)` returns a straight-line displacement in the origin's local north-east-down frame. Pass that vector to `origin.destinationPoint()` to recover the point, or construct an offset from metre components with `Ned(north, east, down)`, where positive down points below the local tangent plane.

```js
import LatLon, { Ned } from 'geodesy/latlon-nvector-ellipsoidal.js';

const origin = new LatLon(52.205, 0.119, 30);
const point = origin.destinationPoint(new Ned(100, 25, -5));
const offset = origin.deltaTo(point);
```

### Topocentric conversion and origin

In PROJ 8.0 and later, `+proj=topocentric` maps ECEF metres to east, north, and up in metres (EPSG method 9836), and adding a preceding `+proj=cart` takes geographic input (method 9837). Set the origin using either `+X_0`, `+Y_0`, and `+Z_0` in metres or `+lon_0` and `+lat_0` in degrees with ellipsoidal `+h_0` in metres, which defaults to zero, and set `+ellps` explicitly for WGS 84 because `topocentric` defaults to GRS80. [Topocentric conversion](https://proj.org/en/stable/operations/conversions/topocentric.html#geocentric-to-topocentric-conversion)

```sh
printf '2.12955 53.80939444 73 2020\n' | cct -d 3 +proj=pipeline +ellps=WGS84 \
  +step +proj=cart +step +proj=topocentric +lon_0=5 +lat_0=55 +h_0=200
```
