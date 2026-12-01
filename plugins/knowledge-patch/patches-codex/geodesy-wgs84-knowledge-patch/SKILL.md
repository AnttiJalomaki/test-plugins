---
name: geodesy-wgs84-knowledge-patch
description: WGS 84
version: null
license: MIT
metadata:
  author: Nevaberry
---


# Geodesy / WGS 84

Load this skill for coordinate conversions, reference-frame and datum transforms,
geodesic calculations, projections, grid references, or vertical heights involving
WGS 84, PROJ, pyproj, GeographicLib, JavaScript geodesy, or GEOTRANS.
Use the topic references for complete formulas, examples, and product conditions.

## Reference index

| Reference | Topics |
| --- | --- |
| [Cartesian and Local Coordinates](references/cartesian-and-local-coordinates.md) | Olson, Bowring, Ferrari, polar height, fixed ENU, NED, topocentric conversion |
| [Ellipsoidal Geodesics](references/ellipsoidal-geodesics.md) | Vincenty formulas, convergence, singularities, JavaScript height and result behavior |
| [Helmert and Datum Transformations](references/helmert-and-datum-transformations.md) | Parameter units, rotation conventions, NGS tables, regional operations, regression shifts |
| [Library-Specific Behavior](references/library-specific-behavior.md) | DMS, spherical paths and polygons, n-vectors, GeographicLib language support, GEOTRANS builds |
| [PROJ Deployment and Compatibility](references/proj-deployment-and-compatibility.md) | Database rollback, WKT parsing, embedded resources, certificates, build requirements, C APIs |
| [PROJ Pipelines and Operation Selection](references/proj-pipelines-and-operations.md) | Pipeline direction, grid order, time, strict selection, compound CRS, deformation |
| [Projections and Grid References](references/projections-and-grid-references.md) | Transverse Mercator series, UTM, MGRS, Lo and OS grids, cell conventions |
| [pyproj CRS and Transformers](references/pyproj-crs-and-transformers.md) | CRS inspection and export, dimensions, operation selection, threading, arrays, bounds |
| [Reference Frames and Datums](references/reference-frames-and-datums.md) | GNSS frames, realizations, epochs, ITRF station products, motion, receiver output |
| [Vertical Datums and Geoids](references/vertical-datums-and-geoids.md) | EGM grids, VDatum, regional height transformations, tidal epochs and levels |

## Compatibility changes and deprecations

- PROJ 9.8.1 restores EPSG 12.029 after 9.8.0 shipped EPSG 12.049.
  Check whether EPSG datum or CRS identifiers introduced in 9.8.0 still resolve;
  the newer national ETRS89 realizations disrupted some transformations.
- PROJ 9.7.0 recognizes and discards WKT2 `DEFININGTRANSFORMATION`.
  Supply an explicit coordinate operation if the workflow depends on it.
- PROJ 5.2 and later reject `+transpose`. Set `+convention` when supplying
  any rotation or rotation rate; negate both when changing conventions.
- PROJ 6.0 removes `+t_obs` from Helmert and deformation steps and adds `+dt`
  for an explicit interval in a deformation step. From 5.2, `deformation`
  uses `+t_epoch` when coordinate time is absent.
- Pyproj 2 ignores the pipeline `radians` argument in `transform()` and
  `itransform()`; pyproj 3 honors it. Migrating calls with `radians=True`
  can therefore change their angular units.
- PROJ 7.0 rejects NTv2 files whose `GS_TYPE` is not `SECONDS`.
  Check grid units before migrating older NTv2 files.
- In PROJ 9.4, include `proj.h` for declarations formerly in
  `proj_experimental.h`, and build with CMake 3.16 or later.
  PROJ 9.6 requires C++17 to build the library.
- Since pyproj 3.7, inspect `crs.is_deprecated` and the candidates from
  `crs.get_non_deprecated()` before choosing a replacement CRS.

## Select and inspect coordinate operations

- In PROJ 9.2, `ONLY_BEST=YES` or `cs2cs --only-best` requests failure when
  the best operation needs an unavailable grid. PROJ 9.2.1 restores older
  fallback behavior when strict selection is disabled and reports
  `PROJ_ERR_COORD_TRANSFM_NO_OPERATION` on strict-selection failure.
- With pyproj 3.5 and PROJ 9.2 or later, pass `only_best=True` to
  `Transformer.from_crs()`. An explicit Boolean overrides
  `PROJ_ONLY_BEST_DEFAULT` or `only_best_default` in `proj.ini`.
- `Transformer.from_crs()` and `TransformerGroup()` normally follow database
  authority preferences. `authority="any"` removes those preferences;
  `authority="EPSG"` restricts the search to EPSG operations.
- `TransformerGroup` ranks known-accuracy operations by decreasing overlap,
  then smaller reported accuracy for equal overlap. Unknown accuracy comes last.
- After a transform, inspect `get_last_used_operation()` with pyproj 3.4 and
  PROJ 9.1 or later. Its returned `Transformer` exposes the operation's
  `definition` and `description`.

## Preserve height, time, and grid order

- Since PROJ 9.1, a compound source and 2D target skip the vertical transform.
  Use `--3d` to promote an otherwise 2D target when converting height.
- With PROJ 6 or later, pyproj 3.1's `to_3d()` promotes 2D endpoints when
  ellipsoidal height must be accounted for. The added axis is up in metres.
  Pyproj 3.6's `to_2d()` recovers the horizontal CRS before constructing a
  compound CRS with a separate vertical datum.
- From PROJ 9.5, check `proj_coordoperation_requires_per_coordinate_input_time()`
  and handle `PROJ_ERR_COORD_TRANSFM_MISSING_TIME` when required time is absent.
- For a fourth ordinate in GPS weeks, use
  `+proj=unitconvert +t_in=gps_week +t_out=decimalyear` before a time-dependent
  Helmert step. A subsequent unit conversion can return time to GPS weeks.
- `itransform()` treats triples as `(x, y, z)` by default;
  `time_3rd=True` sends `(x, y, t)`.
- For a vertical grid in another interpolation CRS, save longitude and latitude
  with `push`, shift horizontally before the vertical grid in either direction,
  and restore them with `pop` while retaining the adjusted height.
- In `+nadgrids`, the first covering grid wins, even in overlaps. A leading `@`
  permits a missing file; a final `null` gives a zero shift outside coverage.

## Match reference frames and Helmert parameters

- Aligned WGS 84 and ITRF realizations at the same coordinate epoch have seven
  zero Helmert parameters by design and alignment within 1 cm per Cartesian
  component. Archived WGS 84 realizations have different accuracy and alignment.
- A `BESTUTMA` datum field can report `WGS84` for augmented ITRF2005 or a
  network RTK solution expected in ETRF2000. Confirm the realization with the
  correction provider before choosing a transform.
- In `latlon-ellipsoidal-referenceframe.js`, supply the actual observation epoch
  as a decimal year. `convertReferenceFrame()` evaluates its 14-parameter
  transform at that epoch and carries the epoch into the result.
- EPSG 1032 and 9607 use `coordinate_frame`; 1033 and 9606 use `position_vector`.
  With `+exact`, the column-vector product `Rz @ Ry @ Rx` acts on x, then y, then z.
- Published NGS ITRF/IGS-to-NAD83 parameters use `+convention=coordinate_frame`.
  Divide rotations and their rates by 1,000 for mas to arcseconds, and scale
  and its rate by 1,000 for ppb to ppm.
- Planar Helmert `+s` is a dimensionless multiplier: a two-ppm expansion is
  `+s=1.000002`. `+theta` is in arcseconds, translations are in metres,
  and the planar step leaves height untouched.
- ITRF2020-u2024 has zero Helmert parameters and rates relative to ITRF2020;
  reuse the frame transforms and take station estimates from the update.

## Convert Cartesian and local coordinates

- Olson's inverse takes ECEF metres and returns latitude and longitude in
  radians and ellipsoidal height in metres. It selects the latitude estimate
  using the squared horizontal radius fraction against `0.3`, then corrects
  latitude and height. Earth's center is undefined.
- Bowring's κ iteration starts at `1 / (1 - e2)`; one step is usually enough
  near the ellipsoid. Ferrari's algebraic κ solution is for the ordinary
  Earth-surface and exterior branch and shares the latitude/height recovery.
- `GpsUtils.EcefToGeodetic` returns degrees, but its ordinary height formula
  fails on the polar axis. For `x = y = 0`, `z ≠ 0`, use latitude `±90°`
  with the sign of `z`, arbitrary longitude, and height `abs(z) - b`,
  where `b` is the ellipsoid semiminor axis.
- For Vision-RTK2 ENU0, reuse the origin's rotation for every sample.
  `FP_A-ODOMETRY` uses scalar-first `[w, x, y, z]`, body-to-ECEF quaternions.
  Subtract the origin for position; rotate velocity without that subtraction.
- PROJ `topocentric`, available from 8.0, takes ECEF metres to ENU metres.
  Precede it with `cart` for geographic input; set `+ellps` explicitly for
  WGS 84 because `topocentric` defaults to GRS80.

## Solve geodesics and handle result edge cases

- For Vincenty's inverse, handle `sin_sigma = 0` before dividing: positive
  `cos_sigma` means coincidence, negative means antipodes. Cap iterations even
  when `abs(lambda)` stays below π. Use a Karney inverse solver for global coverage.
- In `latlon-ellipsoidal-vincenty.js`, supply both inputs in the starting point's
  datum with zero ellipsoidal height for surface calculations. The inverse
  rejects nonzero heights; the direct method checks height for nonzero distance.
- JavaScript inverse wrappers return `NaN` on `EvalError` and propagate input
  errors. `intermediatePointTo()` directly propagates inverse convergence errors.
- Very short nonzero baselines can report bearings `0°` and `180°` when
  `sin(sigma)**2 < Number.EPSILON`. Coincidence has zero distance and `NaN` bearings.
- `destinationPoint(0, bearing)` returns the original start object;
  `finalBearingOn(0, bearing)` returns `NaN`.

## Project coordinates and interpret grid references

- PROJ `tmerc` and `utm` accept `+algo=auto|evenden_snyder|poder_engsager` from
  7.1. The default is `poder_engsager`. `+approx`, available from 6.0, selects
  Evenden–Snyder and cannot be combined with `+algo`; it diverges beyond 3°
  from the central meridian.
- Bare `+proj=tmerc` and `+proj=utm` with a zone default to GRS80. Spherical
  transverse Mercator uses `+proj=tmerc +R=6371000`; `+R` overrides `+ellps`.
  UTM supports only the ellipsoidal form.
- In `geodesy/utm.js`, Norway and Svalbard adjustments run after the requested
  zone is selected by `toUtm(zoneOverride)`.
- `Mgrs.parse()` expects a two-digit zone. Validate equal axis digit counts:
  its compact parser silently drops the middle digit of an odd-length suffix.
- JavaScript `Mgrs.toUtm()` returns the southwest cell corner. GEOTRANS 3.10
  converts 100 km MGRS squares to their centers; 3.8 already did so for finer cells.
- JavaScript `Utm.toMgrs()` uses the default WGS 84 datum even for input on
  another datum. For a known non-default datum, supply it as the seventh
  argument to `new Mgrs(zone, band, column, row, easting, northing, datum)`.

## Preserve vertical definitions and height types

- EGM2008 vertical CRS `EPSG:3855` has a positive-up gravity-related height
  axis in metres and datum `EPSG:1027`. Retain the CRS identifier or WKT:
  its PROJ.4 export drops the datum.
- EGM2008 coefficient readers must handle degree and order 2159 completely,
  plus degrees through 2190 with order capped at 2159.
- Use the applicable regional `GEOIDxx` model for NAD83-to-NAVD 88 and subtract
  its undulation from NAD83 ellipsoidal height. GEOID06 covers Alaska only.
- Use a location-dependent correction surface for NGVD 29-to-NAVD 88; the
  datum difference includes gravity-field variation beyond an offset and tilt.
- IGLD 85 and NAVD 88 share benchmark geopotential numbers but report dynamic
  and Helmert orthometric heights, respectively. Preserve the height type.
- U.S. nautical chart depths typically use MLLW and bridge clearances MHW.
  Check the reference for each measurement when combining chart data.

## Parse points and manage Python objects

- In `geodesy/latlon-spherical.js`, GeoJSON Point coordinates are
  `[longitude, latitude]` and height is discarded. The constructor normalizes
  axes independently, without a longitude rotation when latitude crosses a pole.
- Give `Dms.parse()` separated fields. For locale-matching decimal commas,
  apply `Dms.fromLocale()` separately to each coordinate: it replaces only
  the first decimal separator in its input.
- Pyproj 3.1 makes `CRS` objects safe to share across threads. Create each
  `TransformerGroup` in the thread using its results; its returned
  `Transformer` and `CoordinateOperation` objects are unsafe to share.
- From pyproj 3.2, `transform(..., inplace=True)` can overwrite inputs.
  For NumPy inputs, use writable, C-contiguous `float64` arrays.
- For geographic bounds output in longitude–latitude order and degrees,
  `right < left` indicates an antimeridian crossing. Split into
  `(left, bottom, 180, top)` and `(-180, bottom, right, top)`.
