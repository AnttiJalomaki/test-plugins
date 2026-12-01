# Message catalog

## Dispatch and stream inventories

### OEM7 native log IDs

Dispatch OEM7 binary records by the native log ID in the receiver header and RTCM frames by the message type in the RTCM payload. For example, `RTCM1004` has native log ID `770` and RTCM type `1004`.

- Legacy observations `1001`–`1004` use native IDs `772`, `774`, `776`, and `770`. Types `1009`–`1012` use `885`, `887`, `889`, and `891`.
- For MSM subtype `n` from 1 to 7, add `n - 1` to the native MSM1 log ID. The documented starting IDs are GPS `1472`, GLONASS `1479`, Galileo `1486`, QZSS `1648`, and BeiDou `1592`.
- Station types `1005`, `1006`, `1007`, `1008`, and `1033` use native IDs `765`, `768`, `852`, `854`, and `1097`. Type `1230` uses `1655`.

### Message inventories and repeat intervals

RTCM `1013` advertises which message types the stream sends, their repeat intervals, and the current leap-second count. In an NTRIP `STR` format-details field such as `1004(1),1005(10),1012(1)`, the optional parenthesized values are repeat intervals in seconds.

## Network corrections

### Network RTK auxiliary data and corrections

`1014` gives the network station count and auxiliary station positions relative to the master. For auxiliary-station carrier-phase differences, the ionospheric, geometric, and combined forms are `1015`, `1016`, and `1017` for GPS and `1037`, `1038`, and `1039` for GLONASS.

For per-satellite network interpolation residuals, dispatch `1030` for GPS, `1031` for GLONASS, `1303` for BeiDou, and `1304` for Galileo. The FKP area-gradient messages are `1034` for GPS and `1035` for GLONASS.

## Coordinates, transformations, and text

### Physical station position and coordinate reference systems

Use `1032` for the physical station’s ECEF antenna position. The datum field in `1005` and `1006` is undefined, so use `1300` when the service advertises its named CRS and links it to transformations. Type `1301` carries a time-dependent 15-parameter Helmert transformation between named plate-fixed frames, and `1302` supplies references to external CRS records.

### Coordinate transformation and projection types

Dispatch `1021` for Helmert or abridged Molodensky transformation parameters and `1022` for Molodensky–Badekas parameters. Grid residuals use `1023` for ellipsoidal grids and `1024` for plane grids. Projection parameters use `1026` for two-standard-parallel Lambert Conformal Conic, `1027` for Oblique Mercator, and `1025` for the general projection form.

### Unicode text messages

Decode `1029` as short human-readable UTF-8 text with a capacity of about 128 characters.

## Reserved and proprietary assignments

### Reserved and experimental message types

In the 10403.4 catalog, MSM decades `1070`–`1139` reserve suffixes 0, 8, and 9, and `1140`–`1229` is reserved for future MSM assignments. The catalog also leaves `1018`, `1028`, `1036`, and `1043` without active standard payload definitions. Treat `1`–`100` as temporary experimental assignments and use the assignee’s payload definition for proprietary types `4001`–`4095`.
