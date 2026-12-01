# Sentences and Navigation Semantics

## Active legs, waypoints, and routes

### Fixed leg bearing in `BOD`

`BOD` gives the fixed true and magnetic bearings for the active leg, followed by destination ID and origin ID. A receiver can also send it with an empty origin ID in GOTO mode, using the bearing at the moment GOTO was activated.

```text
$GPBOD,097.0,T,103.2,M,POINTB,POINTA*4A
```

### Great-circle waypoint data in `BWC`

`BWC` reports the UTC time, waypoint coordinates, true (`T`) and magnetic (`M`) bearings from the current position, distance in nautical miles (`N`), and waypoint ID.

```text
$GPBWC,220516,5130.02,N,00046.34,W,213.8,T,218.0,M,0004.6,N,EGLM*21
```

### Closing velocity and arrival in `RMB`

With an active destination, put waypoint closing velocity in payload field 12 as `SOG × cos(COG − bearing)` in knots, using a common angular reference for COG and bearing. Field 13 signals arrival separately from the receiver status in field 1, so `A` in field 1 and `V` in field 13 mean valid data before arrival.

```text
$GPRMB,A,0.66,L,003,004,4917.24,N,12309.57,W,001.3,052.5,000.5,V*20
```

### Route fragments in `RTE`

`RTE` starts with total sentence count, one-based sentence number, mode (`c` for the complete list), and route ID, followed by waypoint IDs. In working mode `w`, the OpenCPN manual includes the departed waypoint before the destination, while the APRS sentence reference starts at the destination.

```text
$GPRTE,2,1,c,R1,POINTA*76
$GPRTE,2,2,c,R1,POINTB*76
```

### Active-route waypoint cycle with `R00`

In the legacy route stream, one `WPL` reports each waypoint’s coordinates and ID in order, one waypoint per data group. The next group carries one nonstandard `R00` listing the active route’s waypoint IDs, after which the cycle repeats.

```text
$GPWPL,4917.16,N,12310.64,W,003*65
$GPWPL,4917.24,N,12309.57,W,004*6B
$GPR00,003,004*42
```

### Waypoint order in `BWW` and `WNC`

Read destination ID followed by origin ID in fields 5 and 6. The preceding fields carry true and magnetic bearings in `BWW`, or distance in nautical miles and kilometres in `WNC`.

```text
$IIBWW,97.0,T,103.2,M,DEST,ORIGIN*77
$IIWNC,1.0,N,1.852,K,DEST,ORIGIN*42
```

### Waypoint duration in `ZFO` and `ZTG`

After UTC, `ZFO` carries elapsed time from the origin waypoint and that waypoint’s ID. `ZTG` carries time remaining to the destination and the destination ID. Both durations use `hhmmss.ss`.

```text
$IIZFO,120000.00,010000.00,ORIGIN*69
$IIZTG,120000.00,003000.00,DEST*63
```

## Steering and cross-track error

### Steering references in `APB`

`APB` field 8 is the origin-to-destination bearing, field 11 is the present-position bearing to the destination, and field 13 is the heading to steer, each with its own following `M` or `T` reference field. Some autopilots interpret field 8 as the present-position bearing, which can produce incorrect steering when the boat is off course.

### Warning flags in `XTE`

`XTE` begins with the general warning flag (`V` for warning) and the Loran-C cycle-lock flag, which GPS leaves unused. The remaining fields in the legacy layout give the error magnitude, direction to steer (`L` or `R`), and distance unit (`N` for nautical miles).

```text
$GPXTE,A,A,4.07,L,N*6D
```

### Dead-reckoning cross-track error in `XTR`

`XTR` carries error magnitude, `L` or `R` for the direction to steer, and `N` for nautical miles. Prefer measured `XTE` when it is available.

## Source identification and legacy position data

### Source selection with `STN`

`STN` identifies the source of the immediately following sentence in a merged feed, such as a dual-frequency sounder. Its ID is two digits from `00` through `99`.

```text
$GPSTN,02*70
```

### Legacy Loran-C data in `RMA`

In the documented `GPRMA` layout, fields 6 and 7 are empty. After those slots, read speed over ground in knots, course over ground, and magnetic variation with an `E` or `W` direction.

```text
$GPRMA,A,4916.45,N,12311.12,W,,,0.5,54.7,20.3,E*6C
```

### Legacy Loran-C timing fields

`GLC` starts with group repetition interval in units of 10 µs, master time of arrival in µs, and master status. `LCD` uses the same interval followed by master relative SNR and ECD. Both then carry five time-difference/status pairs. In the `RMA` variant carrying live Loran-C measurements, fields 6 and 7 carry the A and B time differences in µs.

### Transit fix data in `TRF`

`TRF` places UTC fix time and the six-digit day-month-year date before the coordinates. After longitude and its hemisphere come elevation angle, iteration count, Doppler interval count, update distance in nautical miles, and satellite ID.

```text
$GPTRF,160012.71,110304,4916.45,N,12311.12,W,45.0,3,12,0.1,101*41
```

### Legacy four-field `GLL`

Older `GLL` sentences can end immediately after the longitude hemisphere, with both UTC and the validity field absent.

```text
$GPGLL,3751.65,S,14507.36,E*77
```

### NMEA 0183 v2.3 mode field

The trailing mode field was added to `RMC`, `RMB`, `VTG`, and `GLL` and can also appear on `BWC` and `XTE`. Only `A` (autonomous) and `D` (differential) indicate reliable data in this profile, with `E`, `N`, `S`, and an empty field representing estimated, invalid, simulated, and unspecified mode.

```text
$GPGLL,4916.45,N,12311.12,W,225444,A,D*59
```

### Local zone sign in `ZDA`

`ZDA` reports UTC time, day, month, and four-digit year, then the local zone hours and minutes. The OpenCPN manual uses negative offsets east of Greenwich, so the example reads as 16:00:12.71 UTC with a local zone one hour ahead.

```text
$GPZDA,160012.71,11,03,2004,-1,00*7D
```

### Hexadecimal fields in legacy `ALM`

Read the message count, message number, satellite PRN, and GPS week as decimal. Decode the remaining almanac fields as hexadecimal, starting with satellite health and ending with the two clock parameters.

## Water, ground, wind, engine, and radar measurements

### Independent water and ground speeds in `VBW`

The six-field `VBW` layout reports longitudinal and transverse water speed in knots followed by their validity flag, then the matching ground speeds and a separate validity flag. `A` marks the immediately preceding pair valid.

```text
$GPVBW,4.2,0.3,A,4.5,0.1,A*51
```

### Speed signs in `VBW` and `VPW`

Negative longitudinal `VBW` speed means astern and negative transverse speed means toward port, for both water and ground. `VPW` gives speed parallel to the wind in knots and metres per second, with negative values meaning downwind.

### Shaft and engine readings in `RPM`

`RPM` starts with `S` for shaft or `E` for engine, then the source number, revolutions per minute, propeller pitch as a percentage of maximum, and a validity field. Negative pitch means astern. `$IIRPM,S,1,1200,-20,A*6C` reports valid shaft 1 data.

### Independent rudder readings in `RSA`

Fields 1–2 are the starboard or only rudder angle and its validity. Fields 3–4 are the port angle and its validity. A negative angle for the starboard or only sensor indicates a turn to port, as in `$IIRSA,-5.0,A,3.0,V*7C`.

### Radar cursor data in legacy `RSD`

Read cursor range from own ship and cursor bearing clockwise from zero in payload fields 9 and 10. Fields 11 and 12 carry the range scale and range units.

## SafetyNET distress in NMEA 0183 v4.30

### SafetyNET vessel distress with `SMV`

`SMV` carries SafetyNET information about a vessel in distress.
