# Library-Specific Behavior

## Point parsing and DMS formatting

### Spherical point parsing and normalization

In `geodesy/latlon-spherical.js`, use `LatLon.parse()` for DMS fields, a comma-separated latitude–longitude pair, coordinate objects, or a GeoJSON Point whose coordinates are read as `[longitude, latitude]` with any height discarded. The constructor takes numeric degrees and normalizes the axes independently, so reflecting a latitude beyond a pole does not rotate the longitude by 180°.

```js
import LatLon, { Dms } from 'geodesy/latlon-spherical.js';

LatLon.parse('52°12′18″N, 000°07′08.4″E');
LatLon.parse({ type: 'Point', coordinates: [0.119, 52.205, 30] });
new LatLon(91, 181).toGeoJSON().coordinates; // [-179, 89]
```

### DMS fields and decimal commas

Give `Dms.parse()` separated degree, minute, and second fields because it reads a compact string such as `0033709W` as `-33709` decimal degrees. For decimal-comma input matching the runtime locale, call `Dms.fromLocale()` on each coordinate separately because the helper only replaces the first decimal separator in its input.

```js
Dms.parse('003°37′09″W'); // approximately -3.619167
// In a runtime with a decimal-comma locale:
LatLon.parse(Dms.fromLocale('51°28′40,37″N'), Dms.fromLocale('000°00′05,29″W'));
```

### DMS formatting defaults

The `geodesy` formatters separate DMS fields and hemisphere letters with U+202F, a narrow no-break space. Set `Dms.separator = ''` before formatting to omit the separators, and pass a precision explicitly if the defaults of four decimal places for `'d'`, two for `'dm'`, and zero for `'dms'` are unsuitable.

## Spherical tracks, intersections, rhumb midpoints, and area

### Signed great-circle track distances

`point.crossTrackDistanceTo(start, end)` is negative to the left of the directed great circle and positive to the right. `point.alongTrackDistanceTo(start, end)` measures from the start to the perpendicular projection, with negative values behind the start and values beyond the end possible.

```js
const start = new LatLon(0, 0), end = new LatLon(0, 20);
const point = new LatLon(1, -3);
point.crossTrackDistanceTo(start, end); // approximately -111195 m
point.alongTrackDistanceTo(start, end); // approximately -333585 m
```

### Great-circle crossings of a latitude

`LatLon.crossingParallels(a, b, latitude)` returns `{ lon1, lon2 }` in degrees for the full great circle, including crossings outside the arc between the two supplied points. It returns `null` for coincident points or an unreachable latitude, while asking where the equatorial great circle crosses 0° yields two `NaN` longitudes.

```js
LatLon.crossingParallels(start, new LatLon(20, 20), 10);
// Approximately { lon1: 9.54, lon2: 170.46 }
```

### Bearing-defined great-circle intersections

Check for `null` from `LatLon.intersection(a, bearingA, b, bearingB)` when the bearings make the intersection ambiguous or the two paths coincide. If the starting points coincide, the method returns a new point at their shared coordinates.

### Rhumb midpoint across the antimeridian

The spherical rhumb midpoint averages the latitudes and interpolates longitude using the midpoint’s isometric latitude, with an arithmetic longitude mean on an east–west parallel. Use the signed shortest longitude difference because the supplied `rhumbMidpointTo()` always adds 360° to the first longitude when the span exceeds 180°, which can give different midpoints when the inputs are reversed.

```text
psi(phi) = log(tan(pi/4 + phi/2))
phi_mid = (phi1 + phi2) / 2
delta_lon = wrap_to_pi(lon2 - lon1)  # shortest signed difference, in radians
t = 0.5 if phi1 == phi2 else (psi(phi_mid) - psi(phi1)) / (psi(phi2) - psi(phi1))
lon_mid = wrap_to_pi(lon1 + t * delta_lon)
```

### Spherical polygon area and pole enclosure

`LatLon.areaOf(vertices, radius)` accepts open or closed rings of `LatLon` points and returns unsigned area in squared radius units. It sums each edge’s spherical excess and applies a pole correction when the wrapped course changes sum to about 0°, a test that can misclassify a ring with an edge through a pole.

```text
E = 2 * atan2(tan(delta_lon/2) * (tan(phi1/2) + tan(phi2/2)),
              1 + tan(phi1/2) * tan(phi2/2))
S = sum(E for each edge)  # angles in radians
area = radius^2 * (abs(abs(S) - 2*pi) if pole_enclosed else abs(S))
```

## Spherical n-vector paths and interpolation

### Spherical n-vector path inputs

The `LatLon` exported by `latlon-nvector-spherical.js` accepts either an endpoint or an initial bearing for each path in `intersection()` and for the path in `crossTrackDistanceTo()`. Both values can be used in the same intersection call.

```js
import LatLon from 'geodesy/latlon-nvector-spherical.js';

const crossing = LatLon.intersection(
    new LatLon(0, 0), new LatLon(0, 20),
    new LatLon(-10, 10), 0,
);
```

### Spherical chord interpolation

In `latlon-nvector-spherical.js`, `a.intermediatePointOnChordTo(b, fraction)` measures the fraction along the straight chord and projects the result onto the sphere. Use `a.intermediatePointTo(b, fraction)` for a fraction of the great-circle arc length.

## GeographicLib language support

### GeographicLib triaxial support

The GeographicLib 2.5 documentation lists triaxial ellipsoid coordinate and geodesic computations for the C++ library. The separately versioned Python `geographiclib` 2.1 package implements the geodesic routines, and the language implementations have had separate repositories since GeographicLib 2.0. [Triaxial documentation](https://geographiclib.sourceforge.io/doc/triaxial.html)

## GEOTRANS runtime and build support

### GEOTRANS 3.10 runtime and build support

GEOTRANS 3.10 requires Java 8 or later and recommends 8u392 or later. The supported 64-bit build toolchains are Visual Studio 2022 on Windows 10 and 11, GCC 8.5.0 on RHEL 8, and GCC 11.4.1 on RHEL 9. [GEOTRANS 3.10 requirements](https://earth-info.nga.mil/index.php?dir=wgs84&action=wgs84#geotrans-wrap)
