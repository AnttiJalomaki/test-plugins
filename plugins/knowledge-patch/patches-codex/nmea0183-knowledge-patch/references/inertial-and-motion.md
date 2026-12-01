# Inertial, Attitude, and Motion Output

## sbgECom classes, talkers, and frame sizes

### sbgECom NMEA classes and talkers

Use class `0x02` for standard outputs based on NMEA 0183 v4.1 and class `0x03` for proprietary outputs. Class `0x02` log IDs in decimal are `0` GGA, `1` RMC, `2` ZDA, `3` HDT, `4` GST, `5` VBW, `7` DPT, `8` VTG, `9` ROT, and `10` GSV. Set the output talker per interface. The AHRS/INS ignores the talker on incoming NMEA aiding data.

### sbgECom proprietary frame lengths

Size the input buffer for the configured output, since the documented `PSBGB`, `PHOCT`, `INDYN`, and `PTNL,GGK` frames can exceed 82 characters including terminators.

## Position quality, statistics, and satellite output

### sbgECom INS-derived quality and DOP

The INS maps estimated horizontal position standard deviation to the following codes, so an unaligned INS can report GGA quality `0` even with a receiver RTK fix. INS horizontal DOP is derived from north and east position standard deviations. GNSS-sourced data uses the usual GNSS quality and DOP definitions.

- Above 100 m is invalid (`GGA=0, GGK=0, mode=N, RMC status=V`).
- Below 100 m maps to dead reckoning (`6, 1, E, C`), below 10 m to standalone (`1, 4, A, S`), and below 1.2 m to differential (`2, 2, D, S`).
- Below 0.30 m maps to RTK float (`5, 3, F, S`) and below 0.10 m to RTK fixed (`4, 2, R, S`). The mode applies to both RMC and VTG. RMC navigation statuses `V/C/S` mean invalid, caution, and safe.

### sbgECom position sentence parsing

Allow up to eight fractional minute digits in `GGA` and `RMC` coordinates. The documented `RMC` examples include a frame ending with the position mode and a frame with an additional navigation status field.

```text
$GPRMC,010802.26,A,4852.13326,N,00209.49001,E,0.2,195.49,290512,,,A*67
$GPRMC,,V,,,,,,,,,,N,V*29
```

### sbgECom position statistics in `GST`

`GST` reports the fused position's one-sigma error estimates and error ellipse. Field 2, the pseudorange residual RMS, is always empty.

```text
$GPGST,172814.00,,0.023,0.020,273.62,0.023,0.015,0.031*46
```

### sbgECom `GSV` reassembly

Reassemble fragments by talker and one-based message number. The receiver uses `GP` for GPS and SBAS, `GL` for GLONASS, `GA` for Galileo, `GB` for BeiDou, `GI` for NavIC, and `GQ` for QZSS. An empty C/N₀ means untracked, and `60` dB is also the fallback for a tracked satellite with unknown C/N₀. With no reception the receiver emits this frame.

```text
$GPGSV,1,1,00,,,,*79
```

### `PTNL,GGK` date and ellipsoid height

Log ID `10` puts UTC time and an `mmddyy` date before the degree-and-minute coordinates and hemispheres. After the coordinates read INS quality, satellite count from the latest GNSS fix, horizontal DOP, and ellipsoidal height prefixed with `EHT` and followed by literal `M`.

```text
$PTNL,GGK,161159.00,013020,4854.61758182,N,00210.08881241,E,1,07,8.3,EHT140.509,M*75
```

## Velocity, pressure depth, and heading rate

### sbgECom `VBW` requires both DVL tracks

Feed valid bottom tracking and water tracking from the Doppler velocity log for the INS to populate `VBW` correctly. The filled message has six payload fields, with the two velocity pairs in body axes and positive directions forward and starboard. The empty example has eight blank fields.

### sbgECom `DPT` forwards pressure depth

Supply valid external pressure-sensor data to populate `DPT`. The output copies surface-referenced depth in metres, positive down, with the offset and range scale fields left empty.

```text
$GPDPT,21.393,,*6F
```

### sbgECom heading rate in `ROT`

`ROT` reports the true-heading derivative around the down axis in degrees per minute, positive clockwise. It requires valid roll, pitch, and heading and otherwise emits an empty rate with status `V`.

```text
$GPROT,31.61,A*34
$GPROT,,V*08
```

## Direct IMU, attitude, and motion samples

### `PSBGI` direct IMU samples

Class `0x03` log ID `1` emits UTC, body X/Y/Z angular rates in °/s, and body X/Y/Z accelerations in m/s². These direct measurements retain sensor bias, Earth rotation, and gravity. The published frame uses two fractional second digits and an empty final field, while the field definition lists millisecond precision and ends at Z acceleration.

```text
$PSBGI,003944.74,-0.08,0.07,0.00,-0.02,0.06,-9.72,*42
```

### `PSBGA` attitude and alignment

Log ID `13` emits millisecond UTC and its status, then roll (positive port up), pitch (positive bow up), true heading, their three standard deviations in degrees, solution type, roll/pitch validity, and heading validity. UTC status `i/v/d` means invalid, valid with known leap seconds, or unknown leap seconds, with uppercase marking PPS synchronization. The two attitude flags use lowercase `i` for invalid and `v` for optimal accuracy.

The solution type is lowercase during alignment and uppercase when aligned. Decode its letter as follows.

- `a` uninitialized, `b` vertical gyro, `c` AHRS.
- `d` inertial only, `e` vehicle constraints, `f` odometer, `g` zero-velocity updates, `h` DVL, `i` GNSS velocity, `j` USBL position.
- `k` unknown GNSS position type, `l` single point, `m` DGPS, `n` SBAS, `o` RTK float, `p` RTK fixed, `q` PPP float, `r` PPP fixed.

```text
$PSBGA,155513.685,V,13.684,-63.139,269.130,0.024,0.006,0.196,p,v,v*74
```

### `PSBGB` motion output

Log ID `4` starts with version `1`, millisecond UTC and its status. It then carries roll/pitch/true heading and their deviations in degrees, separate roll/pitch and heading flags, heave positive down and its fixed 0.050 m deviation and status, compensated body X/Y/Z rates in °/s, and forward/starboard/down velocities in m/s followed by the norm of their standard deviations and velocity status. Roll and its rate are positive port up, pitch and its rate positive bow up, and Z rate positive clockwise.

- UTC `0` is invalid, `1` / `2` is valid with/without PPS, and `3` / `4` has unknown leap seconds with/without PPS.
- Roll/pitch, heading, and velocity use `0` invalid, `1` optimal, and `2` degraded during alignment.
- Heave uses `0` invalid or initializing, `1` velocity-aided, and `2` standalone.

```text
$PSBGB,1,000344.000,0,3.529,-12.821,6.122,0.101,0.098,10.117,0,0,0.004,0.050,2,0.772,0.004,-0.017,1.043,4.476,0.171,866.025,0,*53
```

### `PRDID` compact attitude

Log ID `0` yields pitch, roll, and true heading in degrees. Positive pitch raises the bow and positive roll raises the port side.

```text
$PRDID,-012.39,+002.14,356.91*79
```

## Heave, angle conventions, and lever-arm output

### `PASHR` heave depends on the selected log

Log IDs `2` and `12` both emit `PASHR` with UTC, heading, literal `T`, roll, pitch, heave in metres, and roll/pitch/heading standard deviations in degrees. Use the configured log ID to decode heave. It is positive down for `2` and positive up for `12`. Measurements can be empty, and the final two fields report position (`0` absent, `1` other than fixed-integer RTK, `2` fixed-integer RTK) and IMU status (`0` healthy, `1` error).

```text
$PASHR,123816.80,312.95,T,-000.83,-000.42,-000.01,0.234,0.224,0.298,1,0*09
```

### `PHTRO` angle directions

Log ID `6` emits pitch magnitude in degrees, `M` for bow up or `P` for bow down, roll magnitude in degrees, then `B` for port down or `T` for port up.

```text
$PHTRO,0.03,P,0.22,T*56
```

### `PHLIN` motion directions

Log ID `7` emits signed surge, sway, and heave in metres, positive forward, port, and up respectively.

```text
$PHLIN,0.03,0.22,-0.15*4B
```

### `PHOCT` lever-arm motion

Log ID `8` starts with version `01`, UTC, UTC status (`T` valid, `E` invalid), and a latency field fixed at zero. Next come true heading, roll positive port up, pitch positive bow down, and primary-lever-arm heave positive up, each followed by a status (`T` valid, `E` invalid, `I` initializing). The remaining fields give heave/surge/sway at the selected lever arm in metres (positive up/forward/port), their rates in m/s in the same order, and clockwise-positive heading rate in °/min. The heave status also covers surge, sway, and their speeds.

```text
$PHOCT,01,000201.000,E,00,356.592,E,+000.225,E,+00.039,E,+00.023,T,+00.023,+00.016,+00.003,+00.002,-00.001,+00.000,+0001.96*04
```

### `INDYN` decimal coordinates and Euler rates

Log ID `9` sends signed latitude and longitude in decimal degrees, altitude above mean sea level in metres, true heading, roll positive port up, and pitch positive bow down. Then come heading, roll, and pitch derivatives in °/s, positive as their angles increase, and horizontal speed in m/s positive toward the bow.

```text
$INDYN,48.87949927,1.99962275,0.000,218.714,-0.909,0.291,-0.011,-0.073,-0.024,0.019*6A
```

## Sensor and interface status

### `PHINF` hexadecimal status word

Log ID `5` emits an eight-digit hexadecimal 32-bit mask, with each set bit reporting an active condition.

- Bits 0–2 mark heading, roll, and pitch invalid or converging. Bit 3 marks heave initialization, bit 5 alignment, and bit 7 computation overload.
- Bits 8–10 mark X/Y/Z gyro test failures, bit 11 a gyro out of range, bits 12–14 X/Y/Z accelerometer test failures, and bit 15 a failed or out-of-range sensor.
- Bits 16–18 mark serial RX errors on A/B/C, bit 19 any overloaded serial output, and bits 20–22 overload on A/B/C individually. Bit 27 marks at least one invalid heading, roll, or pitch component.

```text
$PHINF,08030027*7B
```
