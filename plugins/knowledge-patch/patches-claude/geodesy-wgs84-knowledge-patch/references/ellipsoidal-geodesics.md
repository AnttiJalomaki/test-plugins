# Ellipsoidal Geodesics

## Vincenty calculations and convergence

### Shared distance and longitude corrections

Use reduced latitude `U = atan((1 - f) * tan(phi))`, with angles in radians and ellipsoid axes `a` and `b = a * (1 - f)` in the desired distance units. The corrections use `c2 = cos(alpha)**2` for the azimuth at the auxiliary equator and `m = cos(2 * sigma_m)` for the auxiliary arc midpoint. [Formulae](https://en.wikipedia.org/wiki/Vincenty%27s_formulae)

```text
u2 = c2 * (a*a - b*b) / (b*b)
A = 1 + u2/16384 * (4096 + u2*(-768 + u2*(320 - 175*u2)))
B = u2/1024 * (256 + u2*(-128 + u2*(74 - 47*u2)))
delta_sigma = B*sin(sigma) * (m + B/4 * (
    cos(sigma)*(2*m*m - 1) - B/6*m*(4*sin(sigma)**2 - 3)*(4*m*m - 3)))
C = f/16 * c2 * (4 + f*(4 - 3*c2))
delta_lon = (1 - C)*f*sin_alpha * (sigma + C*sin(sigma)*(m + C*cos(sigma)*(2*m*m - 1)))
```

### Inverse iteration

Start with `lambda = L`, where `L = lon2 - lon1`. Update the auxiliary longitude `lambda` until its change is at most `1e-12` radians, then recompute the geometry for the distance and forward bearings. [Inverse formulae](https://en.wikipedia.org/wiki/Vincenty%27s_formulae#Inverse_problem)

```text
x = cos(U2)*sin(lambda)
y = cos(U1)*sin(U2) - sin(U1)*cos(U2)*cos(lambda)
sin_sigma = hypot(x, y)
cos_sigma = sin(U1)*sin(U2) + cos(U1)*cos(U2)*cos(lambda)
sigma = atan2(sin_sigma, cos_sigma)
sin_alpha = cos(U1)*x / sin_sigma
c2 = 1 - sin_alpha**2
m = 0 if c2 == 0 else cos_sigma - 2*sin(U1)*sin(U2)/c2  # equatorial geodesic: c2 == 0
lambda_next = L + delta_lon

distance = b*A*(sigma - delta_sigma)
initial_bearing = atan2(x, y)
final_bearing = atan2(cos(U1)*sin(lambda), cos(U1)*sin(U2)*cos(lambda) - sin(U1)*cos(U2))
```

### Inverse singularities and convergence

Handle `sin_sigma = 0` before dividing. A positive `cos_sigma` indicates coincidence and a negative one indicates antipodes. [Formula notes](https://en.wikipedia.org/wiki/Vincenty%27s_formulae#cite_note-opposite-3)

Cap the iterations even when `abs(lambda)` stays below π. On WGS 84, `(0°, 0°) → (0.5°, 179.5°)` converges slowly to `19,936,288.579 m`, while `(0°, 0°) → (0.5°, 179.7°)` fails to converge with the standard iteration. Use a Karney inverse solver for global coverage. [Antipodal examples](https://en.wikipedia.org/wiki/Vincenty%27s_formulae#Nearly_antipodal_points)

### Direct iteration

For surface distance `s` and initial bearing `alpha1`, start with `sigma = s/(b*A)` and iterate the auxiliary arc length `sigma` to a change of at most `1e-12` radians. Subtract the longitude correction from the auxiliary longitude difference when recovering the destination. [Direct formulae](https://en.wikipedia.org/wiki/Vincenty%27s_formulae#Direct_problem)

```text
sigma1 = atan2(tan(U1), cos(alpha1))
sin_alpha = cos(U1)*sin(alpha1)
c2 = 1 - sin_alpha**2
m = cos(2*sigma1 + sigma)
sigma_next = s/(b*A) + delta_sigma

t = sin(U1)*sin(sigma) - cos(U1)*cos(sigma)*cos(alpha1)
phi2 = atan2(sin(U1)*cos(sigma) + cos(U1)*sin(sigma)*cos(alpha1), (1 - f)*hypot(sin_alpha, t))
lambda = atan2(sin(sigma)*sin(alpha1), cos(U1)*cos(sigma) - sin(U1)*sin(sigma)*cos(alpha1))
lon2 = lon1 + lambda - delta_lon
final_bearing = atan2(sin_alpha, -t)
```

### Vincenty's 1976 coefficient substitution

Substitute these expressions for `A` and `B` in either solution while keeping the same correction formulas. [Coefficient substitution](https://en.wikipedia.org/wiki/Vincenty%27s_formulae#Vincenty%27s_modification)

```text
r = sqrt(1 + u2)
k1 = (r - 1) / (r + 1)
A = (1 + k1*k1/4) / (1 - k1)
B = k1*(1 - 3*k1*k1/8)
```

## JavaScript surface geodesics

### JavaScript ellipsoid and height requirements

`latlon-ellipsoidal-vincenty.js` takes the ellipsoid from the starting point's `datum.ellipsoid` and defaults to WGS 84 when the datum is absent. Supply both inputs in the starting point's datum and set their ellipsoidal height to zero for the surface calculation. The inverse throws `RangeError` if either height is nonzero, and the direct method checks the starting height for nonzero distances. [JavaScript source](https://www.movable-type.co.uk/scripts/latlong-vincenty.html)

```js
import LatLon from 'geodesy/latlon-ellipsoidal-vincenty.js';
import { datums } from 'geodesy/latlon-ellipsoidal-datum.js';

const start = new LatLon(50.065716, -5.713824);
const end = new LatLon(58.644399, -3.068521);
start.datum = datums.OSGB36;
start.distanceTo(end); // 969982.014 m
```

### JavaScript result precision and convergence failures

`distanceTo()` rounds to 0.001 m, and `initialBearingTo()`, `finalBearingTo()`, and `finalBearingOn()` round to seven decimal places in degrees. The three inverse wrappers return `NaN` on `EvalError` and propagate input errors. `intermediatePointTo()` calls the inverse directly and propagates its convergence error. [JavaScript source](https://www.movable-type.co.uk/scripts/latlong-vincenty.html)

### JavaScript bearings for very short baselines and antipodes

The inverse assigns initial and final bearings of `0°` and `180°` when `sin(sigma)**2 < Number.EPSILON` and the computed distance is nonzero. For example, the eastbound baseline from `(0°, 0°)` to `(0°, 0.0000005°)` reports those meridional bearings and a distance of 0.056 m. At coincidence the distance is zero and both bearings are `NaN`. [JavaScript source](https://www.movable-type.co.uk/scripts/latlong-vincenty.html)

### JavaScript zero-distance and interpolation results

`destinationPoint(0, bearing)` returns the original start object and `finalBearingOn(0, bearing)` returns `NaN`. `intermediatePointTo(other, fraction)` returns the start object at fraction 0, the supplied endpoint at fraction 1, and the start when an intermediate fraction has a `NaN` inverse bearing. [JavaScript source](https://www.movable-type.co.uk/scripts/latlong-vincenty.html)

## PROJ direct geodesics

### Direct geodesic C API

PROJ 9.7.0 adds `proj_geod_direct()` for a `PJ` transformation object. Use it for the direct geodesic problem when starting from a point with an azimuth and distance. [C API reference](https://proj.org/en/stable/development/reference/functions.html#c.proj_geod_direct)
