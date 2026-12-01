# NMEA Protocols

## NMEA text escapes

In NMEA 3.01, `^HH` represents one Latin-1 character, so the waypoint name below decodes to `Café`. Validate the checksum before decoding the escape, with the caret and both hex digits included in the XOR.

```text
$GPWPL,4917.16,N,12310.64,W,Caf^E9*30
```

## Fix dimension and solution quality

`GSA` fields 1 and 2 give automatic or manual selection (`A` or `M`) and fix dimension (`1` for no fix, `2` for 2D and `3` for 3D). Read `GGA` field 6 independently for solution quality, including `3` for PPS, `4` for fixed RTK, `5` for float RTK, `6` for dead reckoning, `7` for manual input and `8` for simulation.

## FAA mode and navigation status

NMEA 2.3 adds a possibly blank FAA mode at the tail of `GLL`, `RMC` and `VTG`, and NMEA 4.1 adds another navigation-status field after it in `RMC`. Interpret a populated FAA mode before the legacy `A`/`V` flag because the specified mapping gives `A` for modes `A` and `D` and `V` for other modes, including `F` and `R` for float and fixed RTK.

```text
$GNRMC,001031.00,A,4404.13993,N,12118.86023,W,0.146,,100117,,,A,V*01
```

## GNS modes by constellation

`GNS` field 6 has one mode character per constellation, starting with GPS and GLONASS, so `AN` means autonomous GPS and GLONASS unused or without a valid fix. The optional navigation status after the differential station ID uses `S` for safe, `C` for caution, `U` for unsafe and `V` for invalid for navigation.

```text
$GNGNS,120000.00,4404.14,N,12118.86,W,AN,08,1.0,1113.0,-21.3,,,S*2B
```

## NMEA 4.11 system and signal fields

At the end of the data fields, `GSA` can carry a system ID after VDOP, `GSV` can carry one signal ID after the satellite records, and `GRS` can carry both IDs in that order after the twelve residual slots. The system IDs are `1` GPS, `2` GLONASS, `3` Galileo, `4` BeiDou, `5` QZSS and `6` NavIC, and each system has its own signal IDs.

```text
$GPGSA,A,3,08,15,,,,,,,,,,,1.8,1.0,1.5,1*2F
$GPGSV,1,1,02,08,45,120,42,15,12,055,,1*6D
$GPGRS,120000.00,1,-1.8,0.3,,,,,,,,,,,1,1*6A
```

## GSV groups and missing signal strength

Use the transmitted group size and sentence number when assembling `GSV`, since some receivers emit more than three sentences or twelve satellite records. An untracked satellite can still have a record with an empty SNR field.

## Satellite IDs in raw NMEA

A `GLGSV` that uses local GLONASS slots needs `+64` for legacy NMEA IDs, and a mixed `GNGSV` can already contain IDs `65`–`96`. Apply the SBAS offset (`33` + `87` → PRN `120`) only to legacy NMEA IDs, since some receivers already emit PRNs.

## GRS residuals and GBS fault reports

Join `GRS` to `GGA` by UTC time of fix and pair its residual slots with the satellites in the preceding `GSA` in the same order, retaining blank slots. Match `GBS` to `GGA` or `GNS` by UTC time of fix and read fields 2–4 as one-sigma latitude, longitude and altitude errors in meters, followed by the likely failed satellite and fault estimates.

```text
$GPGBS,120000.00,1.2,1.1,2.4,08,0.01,0.2,0.1*53
```

## VTG wire layouts

Dispatch `VTG` by its second data field. The literal `T` selects the unit-tagged form, which can have an empty magnetic course, and the older four-value form puts the magnetic course in field 2.

```text
$GPVTG,220.86,208.22,2.550,4.724*51
$GPVTG,220.86,T,,M,2.550,N,4.724,K,A*34
```

## PASHR attitude layout

Identify the producer before decoding `$PASHR` because incompatible layouts share the tag. In the attitude form below, UTC and heading precede the literal `T`, followed by roll, pitch, heave, standard deviations for roll, pitch and heading, then aiding and IMU status.

```text
$PASHR,085335.000,224.19,T,-01.26,+00.83,+00.00,0.101,0.113,0.267,1,0*06
```

## GPS-disciplined receiver extensions

Some receivers put oscillator state in `GGA` field 6, and `$PJLTS` reports filtered and raw UTC offsets in nanoseconds (fields 1–2), lock status (4) and seconds in holdover (8). `$PJLTV` fields 1–4 carry three velocity components and speed accuracy in cm/s, followed by GPS time of week in seconds, GPS week number and the UTC leap-second offset in seconds.

```text
$PJLTV,12,-3,0,5,345600,2447,18*68
```

## PGRME and PGRMZ units

`$PGRME` fields 1, 3 and 5 give horizontal, vertical and spherical position errors in meters. `$PGRMZ` gives altitude in feet and a fix-dimension code of `1` for no fix, `2` for 2D or `3` for 3D.

```text
$PGRME,15.0,M,45.0,M,25.0,M*1C
$PGRMZ,2282,f,3*21
```

In synthesized `$GPGSA`, an unavailable DOP can appear as `0.0`. The exporter can also emit `$PGRME` when an error estimate is available.

## Depth reference and omitted units

`DPT` field 1 is depth measured from the transducer in meters, and adding the signed offset in field 2 gives the depth from the waterline for a positive offset or below the keel for a negative offset. `DBT` can carry only one of its feet, meters and fathoms values, as in the first example.

```text
$SDDBT,,f,22.5,M,,F*33
$SDDPT,22.5,-1.0,50.0*79
```

## Multiple NMEA talkers on one input

Put different receivers on separate gpsd inputs when their sentences would otherwise share a serial stream. A `TPV` from shared input can combine altitude from one receiver's `GGA` with latitude and longitude from another receiver's `RMC` or `GLL`.
