# Release Compatibility and Security

## Source pins and matching installations

### GPSD 3.27.5 API compatibility

Use `release-3.27.5` for the corrected API version 16.1. This release adds an API match check to `cgps`, so deploy it with a matching GPSD installation. [Release tag](https://gitlab.com/gpsd/gpsd/-/tags/release-3.27.5)

### Source tag for the external release

For installs pinned to the published 3.26 series, use `release-3.26.1`, which was tagged for external release on May 17, 2025. The May 12 `release-3.26` tag was described as close to the actual release.

### GPSD 3.25 source pin

Use `release-3.25` when pinning a 3.25 source build. The tagged commit's subject mentions 3.24, while the tag is annotated for external release 3.25. [Release tag](https://gitlab.com/gpsd/gpsd/-/tags/release-3.25)

### GPS week rollover after October 2021

Use GPSD 3.23 or later to avoid the rollover calculation error after October 23, 2021.

### SKY compatibility with older clients

GPSD 3.22 adds `nSat` and `uSat` to SKY JSON. Upgrade old clients alongside the daemon when they need to decode the new SKY reports.

## Deprecations and command migrations

### Lexer FFI deprecation

The `Lexer()` FFI interface was deprecated in October 2025, as recorded in the 3.27 release notes. Check callers of that entry point when updating integrations that use the packet lexer.

### gpsmon deprecation

The 3.26 series officially deprecates `gpsmon`, with a more visible deprecation notice in 3.26.1.

### NTP GPS logger relocation

The 3.26 series moves NTPsec's `ntploggps` into GPSD under the name `gpslogntp`. Update package dependencies and script invocations that used the old command.

### Python packet extension cleanup

On upgrade to 3.21, remove old `packet*.so` extensions from the GPSD Python installation. The package switched to Python code with FFI confined to `packet.py` in that release.

## C API migrations

### C fix status migration

GPSD 3.21 moves `status` from `gps_data_t` to the embedded `gps_fix_t`, so read `session.fix.status`. GPSD 3.23.1 renames `STATUS_NO_FIX`, `STATUS_FIX` and `STATUS_DGPS_FIX` to `STATUS_UNK`, `STATUS_GPS` and `STATUS_DGPS` respectively.

### C timestamps and PPS quantization

GPSD 3.20 migrates timestamps from `timestamp_t` to `timespec_t`, so update clients that store or pass the old time type. GPSD 3.19 adds `gps_data_t.qErr` for the receiver's PPS quantization error.

### C fix field migration

GPSD 3.19 moves `epe` into `gps_fix_t`. In 3.20, read geoid separation from `session.fix.geoid_sep` in place of `session.separation` and use `gps_fix_t.altHAE` or `gps_fix_t.altMSL` in place of its deprecated `altitude` member.

### C satellite measurement validity

GPSD 3.20 changes `satellite_t` elevation and azimuth to `double` and uses `NaN` for unknown elevation, azimuth or signal strength. Test `elevation`, `azimuth` and `ss` with `isfinite()` before using them.

### Public libgps hex helpers

In 3.25 the hex conversion helpers move to `gps.h` as `gps_hexpack()` and `gps_hexdump()`. Update callers using `gpsd_hexpack()` and `gpsd_hexdump()` when building against the new public names.

## Build and receiver compatibility

### Removed receiver and timing build switches

GPSD 3.21 removes the `reconfigure` and `controlsend` build options. Set `gpsd -p` in deployments that previously used `reconfigure=no`.
GPSD 3.20 removes the compile-time `TIMEHINT_ENABLE`, `NTP_ENABLE`, `NTPSHM_ENABLE`, `PPS_ENABLE` and `TIMING_ENABLE` switches. It also replaces `FIXED_PORT_SPEED` and `FIXED_STOP_BITS` with runtime `-s` for speed and `-f` for framing.

### Built-in receiver and correction drivers

Update SCons configurations that still use `ntrip`, `passthrough`, `nmea0183` or `netfeed` switches, since 3.24 removed them and always builds those features. The 3.26 series also always compiles the u-blox and RTCM 2 and 3 drivers and adds RTCM 3.2 support.

### SPARTN v2 build default

GPSD 3.27 introduces initial SPARTN v2 support with the feature disabled by default. Allow for that build choice when deploying a daemon that needs to read SPARTN v2 input.

### Additional receiver protocol support

The 3.26 series adds partial Allystar decoding and minimal Unicore, CASIC and Inertial Sense decoding. It drops Oceanserver IMU support.

### Kernel GNSS hotplug rules

The 3.26 series adds a `gnss` subsystem rule to `gpsd.rules`. Update installed udev rules with the daemon when relying on automatic registration of kernel GNSS devices.

### SCons runtime and Python paths

GPSD 3.21 adds `rundir` for runtime paths and `python_shebang` for the interpreter line in installed Python scripts. It also adds `icondir` and `sharedir` for install paths.

```sh
scons rundir=/run python_shebang=/usr/bin/python3
```

### Wayland and Qt 6

GPSD 3.27 supports Qt 6 builds and allows the `xgps` and `xgpsspeed` graphical clients to run under Wayland.

## Network, timing and protocol changes

### NTRIP 2.0 transport and reconnects

GPSD 3.24 supports NTRIP 2.0 over HTTP and retries `ntrip://` and `tcp://` connections. The published 3.26.1 release also handles chunked NTRIP 2.0 responses.

### Network feeds as time sources

Starting with 3.25, `gpsd://`, `tcp://` and `udp://` inputs can supply NTP time. This allows network inputs to feed time service as well as receiver reports.

### Pulse checks on kernel PPS devices

Since 3.24, `ppscheck` can diagnose a kernel PPS device directly.

```sh
ppscheck /dev/pps0
```

### TOFF timing metadata

From 3.24, `TOFF` can include the shared-memory key as `shm` and the timing precision as `precision`.

### DEVICE read-only flag

The 3.23 JSON `DEVICE` report adds `readonly`, which lets a client detect a read-only receiver connection before requesting a setting change.

### AIS coded values and labels

Since 3.10, AIS JSON emits controlled vocabulary fields as numeric codes and supplies their labels in companion fields ending in `_text`, independently of the `scaled` setting.

## Data and display tools

### Signal identification in gpsrinex and xgps

GPSD 3.27 expands `gpsrinex` support for newer L1, L2 and L5 signal IDs. `xgps` can display signal names for identifying those observations in the sky view.

### GPSD-MIB for SNMP

GPSD 3.25 installs `GPSD-MIB` under `share/mibs/gpsd`. Use `gpssnmp` with the SNMP agent's `pass` or `pass_persist` mode to expose GPSD data through the MIB.

### Offline GPX and depth logging

Starting with 3.25, `gpxlogger -F FILE` (`--filein`) reads GPSD JSON from a file, and `-g` (`--garmin`) enables the GPX depth extension.

```sh
gpxlogger -g -F receiver.json > track.gpx
```

### ubxtool continuous waits

Starting with 3.25, `ubxtool -w 0` waits indefinitely. Give it a finite wait when the caller expects the command to return on its own.

### ubxtool NED output and preset polls

GPSD 3.20 adds `ubxtool -e NED` to enable north, east and down messages. GPSD 3.21 adds the `CONFIG` and `STATUS` poll presets.

```sh
ubxtool -p CONFIG
```

### cgps RTK display

Run `cgps --rtk` on 3.24 or later to display RTK details.

### JSON conversion and navigation tools

GPSD 3.22 ships `gpscsv` for converting GPSD JSON to CSV, `gpsplot` for plotting a live GPSD JSON stream and `gpssubframe` for decoding `SUBFRAME` JSON reports.

### xgps options environment variable

With 3.20 or later, use `XGPSOPTS` to supply options for `xgps` through the environment.

## Hotplug and replay diagnostics

### Hotplug logging and replay cleanup in 3.27.6 development builds

The `3.27.6~dev` notes add `gpsdctl -l` to send diagnostics to stderr in place of syslog. They also report that `gpsfake` cleans up its shared-memory segments after replay.
