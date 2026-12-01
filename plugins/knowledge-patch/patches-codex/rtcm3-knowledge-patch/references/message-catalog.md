# Message catalog

## Network RTK auxiliary data and corrections

`1014` gives the network station count and auxiliary station positions relative to the
master. For auxiliary-station carrier-phase differences, the ionospheric, geometric, and
combined forms are `1015`, `1016`, and `1017` for GPS and `1037`, `1038`, and `1039` for
GLONASS.

For per-satellite network interpolation residuals, dispatch `1030` for GPS, `1031` for
GLONASS, `1303` for BeiDou, and `1304` for Galileo. The FKP area-gradient messages are
`1034` for GPS and `1035` for GLONASS.

## Physical station position and coordinate reference systems

Use `1032` for the physical station’s ECEF antenna position. The datum field in `1005`
and `1006` is undefined, so use `1300` when the service advertises its named CRS and
links it to transformations. Type `1301` carries a time-dependent 15-parameter Helmert
transformation between named plate-fixed frames, and `1302` supplies references to
external CRS records.

## Coordinate transformations, grids, and projections

Dispatch `1021` for Helmert or abridged Molodensky transformation parameters and `1022`
for Molodensky–Badekas parameters. Grid residuals use `1023` for ellipsoidal grids and
`1024` for plane grids. Projection parameters use `1026` for two-standard-parallel
Lambert Conformal Conic, `1027` for Oblique Mercator, and `1025` for the general
projection form.

## Unicode text messages

Decode `1029` as short human-readable UTF-8 text with a capacity of about 128
characters.

## Reserved, experimental, and proprietary assignments

In the 10403.4 catalog, MSM decades `1070`–`1139` reserve suffixes 0, 8, and 9, and
`1140`–`1229` is reserved for future MSM assignments. The catalog also leaves `1018`,
`1028`, `1036`, and `1043` without active standard payload definitions. Treat `1`–`100`
as temporary experimental assignments and use the assignee’s payload definition for
proprietary types `4001`–`4095`.

## Additional RTCM SSR blocks

The linked RTCM catalog lists six-message SSR blocks starting at `1240` for Galileo,
`1246` for QZSS, `1252` for SBAS, and `1258` for BeiDou. In each block the order is
orbit, clock, code bias, combined orbit and clock, user range accuracy, and high-rate
clock.

The same catalog assigns `1264` to ionospheric spherical harmonics and `1265`–`1270` to
satellite phase biases for GPS, GLONASS, Galileo, QZSS, SBAS, and BeiDou in that order.
