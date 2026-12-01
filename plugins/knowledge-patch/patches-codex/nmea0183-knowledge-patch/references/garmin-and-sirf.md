# Garmin and SiRF Extensions

## PGRM input framing, acquisition, and settings

### Partial updates and queries for `PGRM` inputs

End each command with `\r\n`. Configuration inputs leave a setting untouched when its field is empty and accept a shortened sentence ending after the last supplied field. The checksum is optional in this input profile, and any supplied checksum uses uppercase hexadecimal.

```text
$PGRMC,A\r\n
```

### `PGRMI` acquisition and configuration echoes

`PGRMI` restarts satellite acquisition using the supplied latitude (`ddmm.mmm`), N/S, longitude (`dddmm.mmm`), E/W, UTC date (`ddmmyy`), and UTC time (`hhmmss`), with leading coordinate zeros retained. Field 7 takes `A` for Auto Locate or `R` for reset. Query current defaults with `PGRMIE` (which omits the receiver command), `PGRMCE`, or `PGRMC1E`. Successful updates echo the input, errors echo current defaults, and `PGRMC` and `PGRMC1` settings persist across power cycles.

```text
$PGRMI,,,,,,,R*3F
$PGRMIE*04
$PGRMCE*0E
$PGRMC1E*3F
```

### Legacy `PGRMC` custom datum and port settings

Fields 1–3 are fix mode (`A`), altitude above mean sea level in metres, and datum index. For custom index `96`, fields 4–8 give semi-major axis (6,360,000–6,380,000 m), inverse flattening (285–310), and X/Y/Z offsets (±5,000 m each). Leave those five fields empty for a preset datum. Fields 9–12 select differential mode (`A` automatic or `D` differential only), baud (`1`–`4` for 1200, 2400, 4800, and 9600), filtering (`2` for none), and PPS (`1` off or `2` at 1 Hz).

```text
$PGRMC,A,0,96,6378137.000,298.257223563,0,0,0,A,3,2,2*78
```

### Revision C `PGRMC` settings

Field 1 also accepts `2` for 2D with host-supplied altitude or `3` for 3D. Field 2 allows −1500 to 10000 m, datum `100` selects WGS 84 on the documented receiver, and field 10 adds baud codes `5`, `6`, and `7` for 19200/300/600. Field 11 takes `0` for no velocity filter, `1` for automatic, or `2`–`255` for a time constant in seconds. Leave fields 12–13 empty and put the dead-reckoning validity interval (1–30 s) in field 14. Baud changes on the next power cycle or external reset. Other accepted changes apply on receipt.

```text
$PGRMC,2,12.0,100,,,,,,A,5,10,,,5*15
```

### `PGRMC1` output and power settings

Field 1 sets the output period (1–900 s). Fields 2, 3, 7, 10, 11, and 12 use `1` off or `2` on for binary-phase data, stopped-position averaging, the NMEA 2.30 mode indicator, adaptive transmission, auto power-off, and power-on with an external charger, respectively. Leave the unused fields 4–6 empty, choose `W` for WAAS only or `N` for DGPS off in field 8, and choose `P` for power save or `N` for normal in field 9. Binary-phase changes take effect after reset or power cycle. Other changes apply immediately.

```text
$PGRMC1,2,1,2,,,,2,W,N,2,1,1*52
```

### Returning from binary-phase output to NMEA

Send the raw bytes `10 0A 02 26 00 CE 10 03` to switch temporarily to NMEA. Then send `$PGRMC1,,1*4B` with `\r\n` and reset the receiver to apply the setting.

## PGRM output selection, waypoint updates, and timing

### `PGRMO` output selection, factory settings, and port switching

Supply the full five-character sentence identifier and mode `0` to disable it or `1` to enable it. Mode `2` disables all outputs and mode `3` enables every output except `GPALM`. For example, `$PGRMO,GPGSV,1*23` enables `GPGSV`.

Mode `4` restores the factory output selection and accepts an empty target. Enabling `GPALM` sends the entire stored almanac while suspending the other sentences. Mode `G` switches the port to the receiver's data-transfer protocol until the next power cycle.

```text
$PGRMO,,4*73
$PGRMO,GPALM,1*21
$PGRMO,,G*00
```

### `PGRMW` waypoint updates

On units that support it, `PGRMW` updates altitude in metres, a device-specific hexadecimal symbol number up to `FFFF`, and the comment for an existing waypoint. Supply its exact identifier and expect the unit to truncate comments to its supported length.

```text
$PGRMW,WP01,28.5,0000,Dock*6B
```

### `PGRM` record timing and PPS

Enabled sentences form a contiguous burst, normally once per second at the factory setting of 4800 baud, with `PGRMT` sent once per minute when enabled. On units with PPS, associate the burst with the pulse immediately before `GPRMC` or the first enabled sentence if `GPRMC` is absent. The rising edge is within 1 µs of the UTC second after at least four seconds of valid, accurate position.

## PGRM position, altitude, velocity, and diagnostics

### Position error in `PGRME`

`PGRME` reports horizontal error, vertical error, and overall spherical equivalent position error, in that order. Each measurement has its own `M` unit field for metres.

```text
$PGRME,15.0,M,45.0,M,25.0,M*1C
```

### Altitude source in `PGRMZ`

`PGRMZ` reports altitude in feet (`f`) regardless of the display units. The final field is `2` for user-entered altitude or `3` for GPS altitude.

```text
$PGRMZ,93,f,3*21
```

### Revision C `PGRMZ` fix type

In this revision, the field after `f` is the fix type, with `1` for no fix, `2` for 2D, and `3` for 3D. The printed template shows one more placeholder whose meaning is unspecified.

### `PGRMF` fix type, units, and Revision C field ranges

`PGRMF` starts with GPS week and seconds, UTC date and time, and leap seconds. The coordinate fields are followed by `M`/`A` selection mode, fix type (`0` none, `1` 2D, `2` 3D), speed in km/h, true course, and PDOP and TDOP rounded to integers from `0` to `9`.

```text
$PGRMF,921,497260,120598,161229,12,3723.2475,N,12158.3416,W,A,2,0.2,309,2,1*1C
```

The GPS week is reported as `0`–`1023` and seconds of week as `0`–`604799`. Allow speed up to 1051 km/h in this revision.

### `PGRMT` receiver diagnostics

After the product/version field, decode ROM checksum, receiver failure, stored data, real-time clock, oscillator drift, data collection, board temperature in °C, and board configuration. Test flags use `P`/`F` for pass/fail, retention flags use `R`/`L` for retained/lost, and collection is `C` while active and empty otherwise.

### `PGRMV` velocity axis order

Decode the three signed values as true east, true north, and up, in metres per second. `$PGRMV,1.0,2.0,-0.5*77` reports motion to the east and north while descending.

### `PGRMH` aviation and VNAV data

After status (`A` valid or lowercase `v` unusable), read vertical speed, VNAV profile error, vertical speed to the VNAV target, vertical speed to the next waypoint, terrain clearance, desired track, and course of the route leg after the active waypoint. Vertical rates are in feet per minute and positive up, profile error is in feet and positive above the profile, terrain clearance rounds down to the next 100 ft, and both angles are true.

```text
$PGRMH,A,300,-25,400,250,1200,090,105*15
```

### `PGRMB` DGPS beacon status

Read tuning frequency in kHz (`0.0` or 283.5–325.0 in 0.5 kHz steps), bit rate (`0/25/50/100/200`), SNR (`0`–`31`), quality (`0`–`100`), distance in kilometres, literal `K`, receiver status (`0` check wiring, `1` no signal, `2` tuning, `3` receiving, `4` scanning), then fix source (`R` RTCM, `W` WAAS, `N` non-DGPS). The printed template ends there. The field list also defines a DGPS mode (`A` automatic, `W` WAAS only, `R` RTCM only, `N` disabled), so confirm its presence on the target receiver. Units with SiRF chipsets lack this output.

## Beacon requests

### Beacon requests and tuning with `PSLIB`

`PSLIB` normally sends the `J` status and `K` configuration requests together, with the frequency and bit rate fields empty. A tuning update replaces the `J` request once with the frequency in kHz and bit rate, leaving the request type absent in the documented form.

```text
$PSLIB,,,J*22
$PSLIB,,,K*23
$PSLIB,320.0,200*59
```

## PSRF command framing and receiver configuration

### `PSRF` command framing

Send `$PSRF` and a three-digit command ID, all required comma-delimited fields, a two-digit checksum, and `\r\n`. The receiver processes the line after `\r\n` in NMEA mode. From binary mode, use binary message ID `129` to switch to NMEA before sending these commands.

### `PSRF100` serial protocol and `PSRF102` corrections port

`PSRF100` takes protocol (`0` binary, `1` NMEA), baud, data bits, stop bits, and parity (`0` none, `1` odd, `2` even). Binary mode requires 8N1. `PSRF102` takes the serial settings without the protocol selector and configures the RTCM input on Port B where supported. Both save accepted settings to battery-backed memory and restart immediately.

```text
$PSRF100,0,9600,8,1,0*0C
$PSRF102,9600,8,1,0*12
```

### `PSRF101` and `PSRF104` initialization

`PSRF101` takes WGS84 ECEF X/Y/Z in metres, while `PSRF104` takes latitude and longitude in signed decimal degrees and altitude in metres. After the coordinates, supply clock offset in Hz (`0` reuses the saved value or falls back to 96,000), GPS time of week in seconds, GPS week (extended week for `PSRF104`), channel count (`1`–`12`), and reset mode. Mode `2` clears ephemeris for a warm start, `3` also loads supplied initialization data, `4` cold starts, and `8` restores factory defaults. The usual hot-start mode is `1`. The reset table with mode `00` uses `00` for hot start from RAM and `01` for a start with supplied position and time.

```text
$PSRF101,-2686700,-4304200,3851624,96000,497260,921,12,3*2F
$PSRF104,37.3875111,-121.97232,0,96000,237759,1946,12,3*04
```

### `PSRF103` output rate and checksum control

Pass message index, mode (`0` set rate, `1` query once), period (`0` off, at most `255`), and output checksum flag (`0` off, `1` on). Indices `0`–`5` select `GGA`, `GLL`, `GSA`, `GSV`, `RMC`, and `VTG` in order, and `8` selects `ZDA` on supported 1 PPS firmware. Periods count seconds in normal mode and wake cycles in TricklePower mode. The receiver saves settings per message and still requires the input checksum.

```text
$PSRF103,00,01,00,01*25
$PSRF103,00,00,02,01*26
```

### `PSRF105` command diagnostics

Send `$PSRF105,1*3E` to enable rejection diagnostics for inputs such as a bad checksum or an out-of-range parameter. Send `$PSRF105,0*3F` to turn diagnostics off.

### `PSRF106` datum selection

Send `$PSRF106,178*32` to select `TOKYO_MEAN`. The other listed indices are `21` for the default WGS84 and `179`, `180`, and `181` for `TOKYO_JAPAN`, `TOKYO_KOREA`, and `TOKYO_OKINAWA`.

## PSRF ephemeris and power management

### `PSRF110` ephemeris override and `PSRF154` acknowledgment

`PSRF110` takes a literal `0x` followed by eight hexadecimal digits. A high byte of `01` tells the receiver to ignore internal broadcast ephemeris. `PSRF154` returns one field with the acknowledged command ID, which can be `107`, `108`, or `110`.

```text
$PSRF110,0x01000000*42
$PSRF154,110*3B
```

### `PSRF112` extended-ephemeris output

`PSRF112` accepts output ID `140` only, period `6` seconds or `0` to disable, and a final flag of `1` to also poll immediately. `$PSRF112,140,6,1*3B` enables periodic output and requests one immediate copy.

### `PSRF150` TricklePower receive window

`$PSRF150,1*3E` announces that the receiver is awake and ready for input. `$PSRF150,0*3F` closes the receive window.

### `PSRF151` GPS time validity and ephemeris requests

The first field is a bitmask with bit 0 for valid GPS week and bit 1 for valid time of week. Extended GPS week and time of week in seconds follow. The final field is a `0x`-prefixed 32-bit mask with PRN 1 at bit 0 and PRN 32 at bit 31. This sample requests fresh ephemeris for PRNs 1 and 31.

```text
$PSRF151,3,1324,0.1,0x40000001*77
```

### `PSRF152` ephemeris integrity masks

Decode the three `0x`-prefixed 32-bit masks as position validity, clock validity, and satellite health. A set bit flags invalid position, invalid clock, or an unhealthy satellite respectively, with satellite 1 at bit 0 in each field.

```text
$PSRF152,0x10000041,0x10000041,0x10000041*41
```

## PSRF fix, satellite, time, and beacon output

### Fix and satellite limits in the `PSRF` output profile

In this profile, `GGA` quality `6` indicates valid dead reckoning, and values `3`–`5` are unsupported. Expect at most three `GSV` fragments, with up to four satellites per fragment and an empty C/N₀ field for an untracked satellite.

### `ZDA` time relative to PPS in the `PSRF` output profile

The `ZDA` sentence arrives within a few hundred milliseconds after the 1 PPS edge and timestamps that edge. Both local-zone fields are `00`.

### `MSK` tuning and `MSS` beacon status

On the documented `PSRF` receiver, `MSK` takes frequency in kHz, its `A`/`M` selector, bit rate in bits per second, its `A`/`M` selector, and the `MSS` interval in seconds. Automatic selection ignores the corresponding numeric value, and an empty interval suppresses reports. `MSS` gives signal strength and SNR in dB, frequency in kHz, bit rate, and beacon channel. Use the binary protocol to change the DGPS source before returning to NMEA. A separate legacy `MSK` layout uses `A1`/`M1` for frequency and `A2`/`M2` for bit rate, with the numeric fields empty in automatic mode.

```text
$GPMSK,318.0,A,100,M,2*45
$GPMSS,55,27,318.0,100,1*57
```
