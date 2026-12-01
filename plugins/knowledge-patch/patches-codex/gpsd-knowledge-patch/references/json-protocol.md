# JSON Protocol

## Socket framing and size limits

Start a US-ASCII request line with `?` and keep it to 80 characters before the newline. A line such as `?VERSION;DEVICES;` can contain several commands, and responses are framed at CRLF with a default limit of 10,240 characters including CRLF, so handle overlong reports as potentially invalid JSON.

Omit optional properties whose values would otherwise be `null`. GPSD's JSON parser uses fixed maximum lengths for arrays.

## Partial TPV reports and fix status

Only `class` and `mode` are guaranteed, and a single measurement epoch can produce several TPVs as receiver data arrives. The optional `status` qualifies the fix indicated by `mode`, with codes 2 for DGPS, 3 for RTK fixed, 4 for RTK float, 5 for dead reckoning, 6 for GNSS plus dead reckoning, 7 for surveyed time, 8 for simulation and 9 for P(Y).

## Trusting TPV time

A timestamp can be present before the receiver has a fix. Wait for three consecutive 3D fixes before trusting `time` as UTC, and allow for a seconds-scale error until the receiver knows the leap-second offset, which TPV can expose as `leapseconds`.

## TPV altitude references

Use `altHAE` for ellipsoid height and `altMSL` for mean sea level in meters because the deprecated `alt` is undefined. Calculate `altMSL = altHAE - geoidSep` when needed, allowing for errors as large as 12 m in the interpolated EGM2008 separation gpsd supplies when the receiver omits it.

## TPV error confidence

`eph` is a horizontal position estimate in meters and `sep` is the spherical 3D estimate in meters. Treat these and the other `ep*` estimates as relative quality indicators because their confidence varies by receiver and gpsd can fill in missing estimates from the sky view.

## TPV coordinate and heading fields

`ecefx`, `ecefy`, `ecefz` and `ecefpAcc` are in meters, while `ecefvx`, `ecefvy`, `ecefvz` and `ecefvAcc` are in meters per second. The relative vector uses `relN`, `relE` and `relD` in meters, and `magtrack` uses magnetic north with west-positive `magvar` in degrees.

## TPV receiver diagnostics

`clockbias` is the receiver clock offset from UTC in nanoseconds and `clockdrift` is in nanoseconds per second. `jam` runs from 0 to 255 with `-1` for unset, `ant` uses 2 for short and 3 for open, and `antPwr` uses 0 for unknown, 1 for off and 2 for on.

## TPV marine measurements

`wanglem`, `wangler` and `wanglet` are magnetic, relative and true wind angles in degrees. `wspeedr` and `wspeedt` are relative and true wind speeds in meters per second, `wtemp` is water temperature in degrees Celsius, and `depth` is in meters.

## Sparse SKY reports and DOP

A `SKY` can contain only `class`. GPSD preserves receiver-supplied DOP and tries to fill missing components from the sky view, so an error estimate in meters can be available even when its corresponding dimensionless DOP is absent.

## SKY satellite and signal identity

Prefer the `gnssid` and constellation-local `svid` pair when present because the legacy `PRN` mapping varies by receiver. Include `sigid` when tracking individual signals, since one satellite can have several entries with different measurements and `nSat` counts entries in the `satellites` array.

## SKY tracking data

`health` uses 0 for unknown, 1 for OK and 2 for unhealthy, and GLONASS `freqid` is the frequency slot plus 7. SKY can also report `pr` and `prRes` in meters, `prRate` in meters per second and `qual`, with 4 for code lock and time sync and 5–7 for code and carrier lock with time sync.

## GST uncertainty units

In `GST`, `major` and `minor` are error-ellipse axis standard deviations and `lat`, `lon` and `alt` are position standard deviations, all in meters, with the major-axis bearing `orient` in degrees from true north. Optional `ve`, `vn` and `vu` are east, north and up velocity standard deviations in meters per second.

## ATT and IMU timing

`ATT` is aligned to the GNSS epoch, while `IMU` uses the same fields and is emitted as soon as possible. Both can interleave and IMU time tags can be arbitrary or out of order, so preserve `timeTag` as a device-supplied string.

## Attitude units and status

`heading` is true and `mheading` is magnetic, `rot` is in degrees per minute, and `gyro_x`, `gyro_y` and `gyro_z` are in degrees per second. Acceleration axes use meters per second squared, and sensor status strings such as `mag_st` and `pitch_st` are device-specific.

## TOFF and PPS timestamp pairs

In both reports, `real_sec` and `real_nsec` are the source time, and `clock_sec` and `clock_nsec` are the host time at receipt of the first cycle timing message for `TOFF` or at the pulse edge for `PPS`. `PPS` can also carry NTP-style `precision`, the shared-memory key `shm` and quantization error `qErr` in picoseconds.

From 3.24, `TOFF` can include the shared-memory key as `shm` and the timing precision as `precision`.

## GPS-disciplined oscillator state

`OSC` distinguishes a running oscillator, reception of a reference pulse and active disciplining through `running`, `reference` and `disciplined`. Its `delta` measures the time between the oscillator output PPS and its most recent GPS input pulse in nanoseconds.

## Relayed protocol metadata

`VERSION`, `DEVICES` and `WATCH` can carry the upstream daemon URL in `remote` when gpsd relays data from another daemon. An empty `remote` identifies the local daemon.

## WATCH raw output and device selection

`?WATCH;` queries the current subscriber policy. Set `raw:1` for original NMEA or AIVDM text and hex-dumped binary GPS packets, with RTCM2 and RTCM3 omitted in that mode, or `raw:2` for verbatim binary. The `device` filter is useful in raw and NMEA modes because their data lacks source tags, and it applies when enabling the watch.

```text
?WATCH={"enable":true,"raw":1,"device":"/dev/ttyUSB0"};
```

## WATCH timing reports

Set `pps:true` to subscribe to `TOFF` on each cycle and `PPS` on valid pulse edges. It defaults to false.

```text
?WATCH={"enable":true,"pps":true};
```

## POLL cache freshness

A `POLL` has its own timestamp, an `active` device count and separate `tpv` and `sky` arrays. Check the timestamps and modes within the cached reports because an NMEA fix can be partially assembled or a cycle behind, and devices that have yet to report a fix can appear with `mode:0`.

## DEVICE discovery fields

A deactivation notification can carry `activated:0`, while an inactive device description can omit `activated`. In `flags`, bits `0x01`, `0x02`, `0x04` and `0x08` record observed GPS, RTCM2, RTCM3 and AIS traffic, and the field can be absent until gpsd identifies packets.

The 3.23 JSON `DEVICE` report adds `readonly`, which lets a client detect a read-only receiver connection before requesting a setting change.

## DEVICE receiver settings

Send a `DEVICE` object to set `bps`, `parity`, `stopbits`, `native` or `cycle`, including `path` when several channels are subscribed. Set `native` to 0 for NMEA or 1 for the driver's alternate mode, and check the read-only `mincycle` for the minimum cycle in seconds when rate switching is supported.

```text
?DEVICE={"path":"/dev/ttyUSB0","bps":9600};
```

A receiver reconfiguration request through the client socket requires the requesting client to be the receiver's sole subscriber.

## DEVICE serial settings replies

Expect `bps`, `parity` and `stopbits` for serial sources and allow them to be absent on TCP/IP feeds. Confirm the returned settings after a change, since unsupported settings can leave the old speed in effect and USB or Bluetooth receivers can hang if the adapter and receiver fail to change speed together.

## DEVICE receiver writes

Use `hexdata` with bare hexadecimal when sending bytes to a receiver through the gpsd client socket. A successful write yields `{"class":"ACK"}` from gpsd.

```text
?DEVICE={"path":"/dev/ttyUSB0","hexdata":"b5620a0400000e34"};
```

## RTCM2 envelope

One `RTCM2` JSON object represents one message, with `type` selecting the payload and `device` naming the source when available. `zcount` is GPS seconds into the hour, `seqnum` wraps after 7, `length` counts words after the header, and `station_health` codes 6 and 7 indicate unmonitored and malfunctioning transmissions respectively.

## RTCM2 decoding coverage

The daemon manual lists full RTCM 2.1 decoding for types 1, 3, 4, 5, 6, 7, 9 and 16, and reports support for 2.3 types 13 and 14. It lists type 31 as both supported and unsupported.

## RTCM2 satellite corrections

Types 1 and 9 put per-satellite corrections in `satellites` with `ident`, `udre`, ephemeris issue `iod`, `prc` in meters and `rrc` in meters per second. When emitted, type 31 uses the GLONASS layout, with `change` for an ephemeris change and `tod` counting 30-second periods from the hour, in place of `iod`.

## RTCM2 reference positions and datums

Type 3 reports ECEF `x`, `y` and `z` in meters, and invalid type 3 or 4 messages can carry only the header. For valid type 4 data, add the optional `dx`, `dy`, `dz` offsets to go from the local datum to the GNSS datum when `dat=0`, and from GNSS to local when `dat=1`.

## RTCM2 satellite and beacon health

In type 5, `health:0` means healthy, `health_en` can override the satellite's own unhealthy status, and `tou` is healthy time remaining in seconds. Type 7 uses the payload `station_id` for the transmitter, with `range` in kilometers and `frequency` in kilohertz, while the header's `station_id` identifies the reference receiver.

## RTCM2 transmitter and time payloads

Type 13 gives ground-transmitter coordinates and range, with `rangeflag` indicating a range different from the type 7 almanac and `status` indicating a type 16 explanatory message. Type 14 carries GPS `week`, `hour` and `leapsecs`.

## RTCM2 null and unknown messages

Type 6 has only the header. For an unknown type, `data` contains hexadecimal strings representing parity-checked and inversion-corrected message words, with only the low 30 bits of each word significant.

## RTCM3 dump limitation

Reserve RTCM3 JSON dumps for diagnostics because gpsd's dumping support is incomplete.

## AIS scaled field types

Use the report's `type` and `scaled` fields to interpret its payload. Scaled coordinates are decimal degrees, vessel speeds are knots and draught is in meters, while scaled rate of turn can be degrees per minute or one of the strings `"nan"`, `"fastright"` and `"fastleft"`.

Since 3.10, AIS JSON emits controlled vocabulary fields as numeric codes and supplies their labels in companion fields ending in `_text`, independently of the `scaled` setting.

## SUBFRAME payload identity

Use `gnssId` and `tSV` together to identify the transmitting satellite, and read the payload from the page-specific nested object according to `scaled`. The optional `TOW17` carries the 17 high bits of the next GPS time of week.
