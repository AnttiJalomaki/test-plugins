# Release Compatibility and Security

## Source pins and installation compatibility

### Source tag for the external release

For installs pinned to the published 3.26 series, use `release-3.26.1`, which was tagged for external release on May 17, 2025. The May 12 `release-3.26` tag was described as close to the actual release.

### GPSD 3.25 source pin

Use `release-3.25` when pinning a 3.25 source build. The tagged commit's subject mentions 3.24, while the tag is annotated for external release 3.25. [Release tag](https://gitlab.com/gpsd/gpsd/-/tags/release-3.25)

### GPSD 3.27.5 API compatibility

Use `release-3.27.5` for the corrected API version 16.1. This release adds an API match check to `cgps`, so deploy it with a matching GPSD installation. [Release tag](https://gitlab.com/gpsd/gpsd/-/tags/release-3.27.5)

### GPS week rollover after October 2021

Use GPSD 3.23 or later to avoid the rollover calculation error after October 23, 2021.

### SKY compatibility with older clients

GPSD 3.22 adds `nSat` and `uSat` to SKY JSON. Upgrade old clients alongside the daemon when they need to decode the new SKY reports.

## Client interface migrations

### C fix status migration

GPSD 3.21 moves `status` from `gps_data_t` to the embedded `gps_fix_t`, so read `session.fix.status`. GPSD 3.23.1 renames `STATUS_NO_FIX`, `STATUS_FIX` and `STATUS_DGPS_FIX` to `STATUS_UNK`, `STATUS_GPS` and `STATUS_DGPS` respectively.

### C fix field migration

GPSD 3.19 moves `epe` into `gps_fix_t`. In 3.20, read geoid separation from `session.fix.geoid_sep` in place of `session.separation` and use `gps_fix_t.altHAE` or `gps_fix_t.altMSL` in place of its deprecated `altitude` member.

### C timestamps and PPS quantization

GPSD 3.20 migrates timestamps from `timestamp_t` to `timespec_t`, so update clients that store or pass the old time type. GPSD 3.19 adds `gps_data_t.qErr` for the receiver's PPS quantization error.

### C satellite measurement validity

GPSD 3.20 changes `satellite_t` elevation and azimuth to `double` and uses `NaN` for unknown elevation, azimuth or signal strength. Test `elevation`, `azimuth` and `ss` with `isfinite()` before using them.

### Public libgps hex helpers

In 3.25 the hex conversion helpers move to `gps.h` as `gps_hexpack()` and `gps_hexdump()`. Update callers using `gpsd_hexpack()` and `gpsd_hexdump()` when building against the new public names.

### Python packet extension cleanup

On upgrade to 3.21, remove old `packet*.so` extensions from the GPSD Python installation. The package switched to Python code with FFI confined to `packet.py` in that release.

## Deprecated interfaces and renamed commands

### Lexer FFI deprecation

The `Lexer()` FFI interface was deprecated in October 2025, as recorded in the 3.27 release notes. Check callers of that entry point when updating integrations that use the packet lexer.

### gpsmon deprecation

The 3.26 series officially deprecates `gpsmon`, with a more visible deprecation notice in 3.26.1.

### NTP GPS logger relocation

The 3.26 series moves NTPsec's `ntploggps` into GPSD under the name `gpslogntp`. Update package dependencies and script invocations that used the old command.

## Build configuration migrations

### Built-in receiver and correction drivers

Update SCons configurations that still use `ntrip`, `passthrough`, `nmea0183` or `netfeed` switches, since 3.24 removed them and always builds those features. The 3.26 series also always compiles the u-blox and RTCM 2 and 3 drivers and adds RTCM 3.2 support.

### Removed receiver and timing build switches

GPSD 3.21 removes the `reconfigure` and `controlsend` build options. Set `gpsd -p` in deployments that previously used `reconfigure=no`.
GPSD 3.20 removes the compile-time `TIMEHINT_ENABLE`, `NTP_ENABLE`, `NTPSHM_ENABLE`, `PPS_ENABLE` and `TIMING_ENABLE` switches. It also replaces `FIXED_PORT_SPEED` and `FIXED_STOP_BITS` with runtime `-s` for speed and `-f` for framing.

## Development-build operational changes

### Hotplug logging and replay cleanup in 3.27.6 development builds

The `3.27.6~dev` notes add `gpsdctl -l` to send diagnostics to stderr in place of syslog. They also report that `gpsfake` cleans up its shared-memory segments after replay.
