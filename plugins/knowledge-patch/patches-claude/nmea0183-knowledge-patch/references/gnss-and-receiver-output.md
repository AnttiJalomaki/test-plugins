# GNSS and Receiver Output

## GNSS definitions in NMEA 0183 v4.30

### GNSS sentence changes since 4.11

NMEA 0183 v4.30 supersedes v4.11 and updates the full GNSS sentence suite for GPS, GLONASS, Galileo, BeiDou (BDS), QZSS, and NavIC (IRNSS). Review existing GNSS decoders against the 4.30 definitions when upgrading.

### GNSS receiver identifiers and signal codes

Version 4.30 adds GNSS receiver talker identifiers and sentence formatters. Use the expanded GNSS Identification Table in 4.30 for signal identification, including the RINEX observation codes.

### GNSS integrity with `GIR`

`GIR` carries enhanced GNSS integrity information for applications that monitor the reliability of the navigation solution.

### High-accuracy positioning with `GRP`

`GRP` is the new sentence for high-accuracy GNSS positioning data.

### Autonomous-platform support with `GGC` and `GCF`

Version 4.30 adds `GGC` and `GCF` to support GNSS integration on autonomous platforms.

### Satellite-based augmentation with `GSN`

`GSN` carries information for satellite-based augmentation systems (SBAS).

### GNSS search and rescue with `RLM`

Version 4.30 improves GNSS search-and-rescue support through the `RLM` sentence.

## Base position and the EBP streaming profile

### `EBP` base-position sentence

`GNEBP` reports the RTK base latitude and longitude in degrees and decimal minutes with separate hemisphere fields and a three-digit longitude degree prefix. The height is above the ellipsoid in metres.

```text
$GNEBP,4807.0380000,N,01131.0000000,E,545.440,M*00
```

### Default output in the `EBP` streaming profile

`GGA` defaults to 5 Hz. `GSA`, `GST`, `GSV`, `RMC`, `VTG`, `ZDA`, and `EBP` default to 1 Hz, with `GSA` and `GSV` cycling through `GP`, `GL`, `GA`, and `GB` and the others using `GN`. Position streaming settings can switch `GN` output to GPS-only `GP`, select sentences, and adjust rates up to the GNSS update rate.

## NMEA-GN-GGA source profiles

### GGA talker migration in 2.102.3

Release 2.102.3 aligned talker IDs with NMEA 0183 v4.11. The legacy `NMEA-GP-GGA_*` profiles can still carry multi-constellation data under `GP`, so that prefix alone does not establish a GPS-only fix.

### GGA source selection

`NMEA-GN-GGA_GNSS1` and `NMEA-GN-GGA_GNSS2` expose individual receivers. `NMEA-GN-GGA_GNSS` requires valid fixes from both, averages their time and position, and takes fix type, satellite count, and DOP from the best receiver. The source suffix is absent from the transmitted sentence, so enable one GGA source per port.

### Fusion GGA quality

`NMEA-GN-GGA_FUSION` uses fusion time and position and takes satellite count and DOP from the best GNSS receiver. It reports that receiver’s fix quality while fusion uses GNSS, `6` during dead reckoning, and `0` when fusion is invalid, including before initialization even if a receiver has a valid fix.

### GGA height and precision in `NMEA-GN-GGA_*`

These profiles report ellipsoidal height and leave both geoid-separation fields empty. Strict output uses two fractional second digits, five fractional minute digits, one height decimal, and satellite counts up to 12. High-precision output uses four, seven, and four decimal places respectively and allows counts up to 99, so a sentence can exceed the standard 82-character limit.

```text
$GNGGA,090411.2001,4724.0179046,N,00827.0219436,E,4,30,99.99,459.4117,M,,,0.4,0000*36
```

### Top-of-second messages for PPS

`NMEA-GN-GGA_GNSS1TOS` emits strict GGA at 1 Hz on the GNSS1 second boundary regardless of the high-precision setting. Use it or the corresponding `NMEA-GN-RMC_GNSS1TOS` or `NMEA-GN-ZDA_GNSS1TOS` with the GNSS1 PPS output.

### GGA for NTRIP casters

`NMEA-GN-GGA_NTRIP` emits strict GGA at 1 Hz using GNSS-synced system time and a position retained for up to 30 seconds, with priority GNSS1, GNSS2, then fusion. Use it to request a virtual reference station. Quality, satellite count, and DOP are synthetic (`1`, `10`, `02.00` with a position and `0`, `0`, `99.99` without one), and correction age and station ID are empty.

### GGA correction metadata

In the `NMEA-GN-GGA_*` family, the ordinary correction-age field measures the approximate time since the last GPS MSM message, and the station ID is in `0000`–`1023`. On receivers with the `NMEATALKER` command, `GPGGA` instead caps reported correction age at 99 seconds and can return alphanumeric station IDs such as `TSTR`.

## Receivers with NMEATALKER and integrated GNSS/INS logs

### `NMEATALKER` changes constellation selection

The factory default `NMEATALKER GP` restricts affected logs to GPS even when the receiver tracks other constellations. Use `AUTO` for multi-constellation output from `GPGLL`, `GPGRS`, `GPGSA`, `GPGST`, `GPGSV`, `GPRMC`, and `GPVTG`. With inertial integration off, a mixed solution uses `GN` except that `GPGSV` emits separate sentences with each constellation’s talker ID. `NMEABEIDOUTALKER` selects `GB` or `BD` for BeiDou.

```text
nmeatalker auto
log gprmc ontime 1
```

### Inertial and fixed talkers under `AUTO`

With inertial integration enabled, affected logs use `IN` except `GPGSA`, `GPGRS`, and `GPHDT` use `GN` and `GPGSV` retains its per-constellation IDs. `GPGGA`, `GPALM`, and `GPZDA` retain `GP`, and `GLMLA` retains `GL`.

### `GPGGA` solution and DOP cadence

On the integrated GNSS/INS receiver, `GPGGA` uses the `BESTPOS` solution, which can include INS. Check the `BESTPOS` position type to identify an INS solution, for which GGA DOP is calculated at 1 Hz even if the sentence is logged faster.

### `GPGGA` and `GPRMC` UTC and datum

These logs can emit UTC before a valid almanac is available, using default parameters while the `TIME` log reports `WARNING`. Use the `TIME` UTC status `VALID` to identify when real almanac parameters are in use. Both position logs use the receiver’s `DATUM` setting.

### `GPGGA` quality codes for SBAS and PPP

`9` represents WAAS/SBAS. For TerraStar-L PPP, `1` means converging and `2` means converged. For TerraStar-C PRO or TerraStar-X PPP, `2` means converging and `5` means converged. Read `BESTPOS` to distinguish these from single-point, differential, and RTK float fixes.

### Extra-precision GGA log

The standard log set follows the NMEA 0183 v3.01 format and exposes `GPGGALONG` for extra-precision fix data and undulation. `NMEAFORMAT` customizes `GPGGA`.

## PTNL receiver serial configuration

### Serial output configured through an application file

For the receiver with the `PTNL,*` sentence set, create an application file with NMEA output settings in Configuration Toolbox and send it to the receiver. Its serial output follows NMEA 0183 v3.01 and includes `PTNL,AVR` for moving-baseline RTK, `PTNL,BPQ` for base position and quality, `PTNL,EVT` for event marks, and `PTNL,PJT` for projection type.

## GNSS compass serial and Ethernet output

### GNSS compass output settings

The v4.10 GNSS compass sends serial output on the auxiliary port and multicasts Ethernet output to `239.192.0.4` whenever connected. Individual sentences can be disabled. `GPHDT` and `GPRMC` default to 8 Hz on both transports and are the only serial defaults. Ethernet also enables `$PASHR`, `$PFEC,GPatt`, and `$PFEC,GPhve` at 1 Hz. `GPHBT` runs more slowly and `TSS1` is disabled by default. The rate ceiling is 50 Hz and the usual minimum is 1 Hz, with exceptions for `GPHBT` and `TSS1`.
