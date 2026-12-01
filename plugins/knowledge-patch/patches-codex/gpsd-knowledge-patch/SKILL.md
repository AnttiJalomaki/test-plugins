---
name: gpsd-knowledge-patch
description: gpsd
version: "3.27"
license: MIT
metadata:
  author: Nevaberry
---



# GPSD compatibility and integration

Load this skill when updating GPSD installations or clients, interpreting receiver
reports, configuring receivers, capturing or replaying observations, or connecting
GPSD to a time service. The references contain API details, command examples,
receiver-specific conditions, and troubleshooting procedures.

## Reference index

| Reference | Topics |
| --- | --- |
| [Release compatibility and security](references/release-compatibility-and-security.md) | Source pins, API migrations, deprecations, removed build switches, development-build changes |
| [Client programming](references/client-programming.md) | C, C++, Python, socket startup, cached polling, shared memory, D-Bus, endpoints and units |
| [Daemon architecture](references/daemon-architecture.md) | Device activation, driver detection, Unix control socket, read-only access, correction forwarding |
| [Daemon operation](references/daemon-operation.md) | Passive operation, serial settings, network inputs, PPS registration, hotplug, privileges and diagnostics |
| [Data pipeline tools](references/data-pipeline-tools.md) | Packet dumps, capture, UDP forwarding, decoding, replay, RINEX, GPX and JSON conversion |
| [Installation and building](references/installation-and-building.md) | SCons, dependencies, install paths, cross-builds, regression checks, Pi and macOS setup |
| [JSON protocol](references/json-protocol.md) | Framing, sparse reports, units, WATCH, POLL, DEVICE, RTCM, AIS and SUBFRAME |
| [Monitoring and profiling tools](references/monitoring-and-profiling-tools.md) | cgps, gpsmon controls, gpsprof plots and latency, xgps and SNMP |
| [NMEA protocols](references/nmea-protocols.md) | Escapes, fix quality, constellation and signal IDs, sentence layouts, attitude and depth |
| [Precise point positioning](references/precise-point-positioning.md) | Raw receiver setup, static sessions, CSRS-PPP, RTX and GAPS compatibility |
| [Receiver hardware and control](references/receiver-hardware-and-control.md) | gpsctl, framed and verbatim writes, receiver quirks, firmware and PPS wiring |
| [Time service](references/time-service.md) | Kernel PPS, SHM, chrony, ntpd, NTPsec native refclocks, calibration and PTP |
| [Troubleshooting](references/troubleshooting.md) | systemd, udev, tty activation, suspend, SiRF timing, SBAS and reproducible captures |
| [ubxtool](references/ubxtool.md) | Protocol discovery, configuration layers, rates, logging, survey-in, RTCM3 and timepulse |

## Compatibility changes and deprecations

Keep the daemon, libraries, and clients on the same release. When switching from
distro packages to a source build, remove the old daemon, client packages, and
libraries first. Use distro packages or the matching source build for Python;
the `gpsd` package on PyPI is an obsolete third-party client.

For C client migrations, check these interface changes:

- Read fix status from `session.fix.status`. The old constants `STATUS_NO_FIX`,
  `STATUS_FIX`, and `STATUS_DGPS_FIX` became `STATUS_UNK`, `STATUS_GPS`, and
  `STATUS_DGPS`, respectively.
- `epe` moved into `gps_fix_t`. Read geoid separation from
  `session.fix.geoid_sep` instead of `session.separation`, and use
  `gps_fix_t.altHAE` or `gps_fix_t.altMSL` instead of deprecated `altitude`.
- Timestamps migrated from `timestamp_t` to `timespec_t`.
  `gps_data_t.qErr` carries the receiver's PPS quantization error.
- Satellite elevation and azimuth became `double`; unknown elevation, azimuth,
  and signal strength use `NaN`. Check `elevation`, `azimuth`, and `ss` with
  `isfinite()` before use.
- The public hex helpers in `gps.h` are `gps_hexpack()` and `gps_hexdump()`,
  replacing `gpsd_hexpack()` and `gpsd_hexdump()`.

`Lexer()` and `gpsmon` are deprecated. NTPsec's `ntploggps` moved into GPSD as
`gpslogntp`; update package dependencies and script invocations accordingly.
When upgrading to 3.21, remove old `packet*.so` extensions from the GPSD Python
installation; that release switched to Python code with FFI confined to `packet.py`.

Update SCons configurations that still use removed `ntrip`, `passthrough`,
`nmea0183`, or `netfeed` switches; those features are always built.
The `reconfigure` and `controlsend` build options were removed. Use `gpsd -p`
where deployments previously used `reconfigure=no`.
The compile-time timing switches and fixed-port settings also changed;
the compatibility reference lists the exact removed identifiers and replacements.

## Client reads, watches, and freshness

A socket starts with `VERSION`; `WATCH` returns `DEVICES` and the effective watch
policy. Once the daemon synchronizes with the receiver, a later `DEVICE`
notification can identify the driver before a fix exists. An unrestricted watch
includes devices added by hotplug.

For cached polling, enable watching with `?WATCH={"enable":true};`, omitting
`json:true`, allow the daemon time to collect reports, then send `?POLL;`.
Check timestamps and modes within the cached reports; they can be partially
assembled or a cycle behind.

`gps_stream()` updates an existing watch. `WATCH_ENABLE` alone defaults to JSON.
To select one receiver:

```c
gps_stream(&session, WATCH_ENABLE | WATCH_JSON | WATCH_DEVICE, "/dev/ttyUSB0");
```

`gps_read(&session, NULL, 0)` returns a byte count on success, `0` for no data,
and `-1` on failure. Clear `errno` before reading when distinguishing system
errors from closure or unavailable shared memory. A JSON read may contain a
fragment or several reports; `PACKET_SET` indicates a decoded complete report.
Clear `session.set` before a read when tracking updates, inspect timestamps,
and test floating-point fields with `isfinite()`.

`gps_waiting()` uses microseconds. Allow at least two receiver cycles for its
timeout and service the stream more often than one cycle to avoid backlog and
eventual disconnect. When every AIS message matters, consume individual wire
reports because C reads can merge several AIS reports into session storage.

Python `session.read()` returns `0` while reading succeeds and nonzero at
termination. Inspect `session.data["class"]` for a JSON report's type.
In C++, `gpsmm::read()` returns reused session storage; copy values needed later.
Use socket export for device filtering, activation notifications, raw traffic,
or Python. Shared memory contains the latest snapshot from whichever device reported.

## JSON report interpretation

Requests are US-ASCII lines beginning with `?`, limited to 80 characters before
the newline. Responses use CRLF and have a default limit of 10,240 characters
including CRLF; overlong reports can be invalid JSON. Omit optional properties
whose values would otherwise be `null`.

Only `class` and `mode` are guaranteed in TPV; a measurement epoch can produce
several TPVs. A SKY report can contain only `class`.
Wait for three consecutive 3D fixes before trusting TPV `time` as UTC, and allow
for a seconds-scale error until the receiver knows the leap-second offset.

Use `altHAE` for ellipsoid height and `altMSL` for mean sea level in meters;
deprecated `alt` is undefined. `altMSL = altHAE - geoidSep`, with possible errors
as large as 12 m in gpsd's interpolated EGM2008 separation when the receiver omits it.
Treat `ep*`, `eph`, and `sep` estimates as relative quality indicators because
confidence varies by receiver and missing estimates can come from the sky view.

Prefer `gnssid` plus constellation-local `svid` over legacy `PRN`; include
`sigid` for individual signals. `nSat` counts entries in the satellite array.
Preserve `timeTag` as a device-supplied string because IMU tags can be arbitrary
or out of order. AIS controlled-vocabulary labels use companion `_text` fields,
independently of `scaled`.

## Daemon and receiver configuration

`gpsd -p` suppresses automatic receiver configuration while allowing manual
changes. Use `gpsd -b` for receivers that hang during baud-rate probing.
Ordinary operation can leave receiver settings changed after gpsd exits.

The daemon keeps registered devices closed until selected by a watch, unless
nowait mode opens them immediately. `gpsd -n` starts reference-clock sampling
without a watch client. `-F FILE` creates the Unix control socket needed for
hotplug-only startup with an empty device list.

Use `tcp://host:port` for a remote packet stream, `udp://address:port` for a local
datagram listener, and `gpsd://host[:port[:device]]` to relay upstream GPSD JSON.
NTRIP URIs require a mountpoint. GPSD can forward RTCM corrections to every
active receiver whose driver accepts them.

A receiver reconfiguration request through the client socket requires the
requesting client to be its sole subscriber. Confirm returned serial settings:
unsupported settings can leave the old speed in effect.
For daemon-mediated `gpsctl -x` writes, provide the complete packet with framing
and checksum; direct mode supplies driver framing and checksum.

Stop both `gpsd.socket` and `gpsd.service` before a foreground test, since an
active systemd socket can start the daemon again. A registered tty may still be
closed; while a client watches, `sudo lsof /dev/ttyUSB0` checks whether it opened.

## Capture, replay, and observation files

Use `gpspipe -R` alone for byte-exact binary captures intended for later decoding.
`-r` selects received or synthesized NMEA; `-w` selects GPSD JSON.
`gpsfake` loops by default; `-1` replays once and `-P PORT` selects the test
daemon's port. Multiple capture logs can act as separate live devices.
Set `GPSD_SHM_KEY` in the test daemon and clients to isolate their export segment.

RINEX needs pseudorange and carrier-phase measurements from a supporting receiver
and driver. For a receiver implementing `UBX-RXM-RAWX`, set
`UBXOPTS="-P PROTOCOL_VERSION"` to its actual protocol, enable binary output before
disabling NMEA, and verify `UBX-RXM-RAWX` output after enabling raw measurements.

For offline conversion, decode receiver bytes to GPSD JSON before `gpsrinex`:

```sh
gpspipe -R -x 14400 gps.example.org > receiver.ubx
gpsdecode < receiver.ubx > receiver.json
gpsrinex -F receiver.json -i 30 -n 480 -f session.obs
```

For PPP, use gpsd 3.26 or later, confirm a stable 3D fix, and use at least
57,600 baud on serial receivers. A full-day static session is 2,880 epochs at
30-second spacing.
Keep gpsd running between setup and capture on UBX generations 7 and 8 and
GREIS receivers; repeat setup from the beginning if gpsd restarts.
The PPP reference gives each processing service's observation requirements.

## ubxtool configuration and verification

Poll `MON-VER` and use its `PROTVER` extension for `-P`, including the minor
version when present. The default is protocol 10; command-line options override
earlier `UBXOPTS` options. Poll settings after changes because a receiver can ACK
an ignored command or omit the ACK for a valid command.

For configuration items on protocol 27 and newer, distinguish read layers from
write masks. `-g ITEM[,LAYER]` reads layer 0 RAM, 1 battery-backed RAM, 2 flash,
or 7 firmware defaults; omitting the layer requests all four.
`-z ITEM,VALUE,MASK` writes mask 1 RAM, 2 battery-backed RAM, or 4 flash.
Use mask 1 for a test change or 7 for all three writable layers when supported.

```sh
ubxtool -z CFG-NAVSPG-DYNMODEL,2,1
ubxtool -g CFG-NAVSPG-DYNMODEL,0
```

`-x ITEM[,MASK]` deletes stored overrides, by default from battery-backed RAM
and flash. Reset an active RAM value separately by reading firmware-default
layer 7 and writing that value with mask 1.
`CFG-CFG` is deprecated from protocol 23.01; configuration-item receivers should
write storage layers explicitly. `-p RESET` can leave settings in flash.

## PPS and time-service integration

Have chronyd create its SOCK refclock sockets before gpsd starts. For
`/dev/ttyS0`, the names under the configured runtime directory are
`chrony.ttyS0.sock` for PPS and `chrony.clk.ttyS0.sock` for serial-message time.
GPSD tries the matching name under `/tmp` if it cannot open the runtime socket.

GPSD expects a pulse before its time report, with the report burst ending before
the next pulse. Bursts spilling into the next second can mispair timestamps.
Match SHM refclock units to the active `NTPn` channels shown by `ntpshmmon`.
GPSD uses the first accessible pair, normally units 0 and 1 as root or 2 and 3
when unprivileged.
Use one ntpd consumer per unit because its read clears the record's ready flag.

Set chrony SHM `precision` explicitly. Calibrate coarse serial time while it is
`noselect` and the host is synchronized to another source.
Native NTPsec `refclock gpsd` mode 1 requires paired valid in-band time and PPS.
Experimental mode 2 falls back after 120 seconds without valid pairs and returns
to strict mode after 40 seconds of stable PPS.
For PTP through SHM, assign a unit gpsd leaves free and configure the same unit
in the time daemon; the time-service reference includes software and hardware examples.
