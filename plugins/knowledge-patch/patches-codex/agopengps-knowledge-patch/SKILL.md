---
name: agopengps-knowledge-patch
description: AgOpenGPS
version: "6.8.6"
license: MIT
metadata:
  author: Nevaberry
---


# AgOpenGPS Knowledge Patch

Load this skill for AgOpenGPS installation, profile and field workflows,
AgIO communications, GNSS corrections, autosteer hardware, machine control,
or migration to AgOpenWeb. Use the topic references for complete guidance
and the source links supporting it.

## Reference index

| Reference | Topics |
| --- | --- |
| [Application evolution and profiles](references/application-evolution-and-profiles.md) | Windows deployment, profile conversion and recovery, fields, guidance operations |
| [Autosteer hardware](references/autosteer-hardware.md) | AIO revisions, steering interfaces, firmware, wiring, antennas, IMU, Smart WAS |
| [Cross-platform hosts](references/cross-platform-hosts.md) | Product transition, AgOpenWeb modes and packages, historical AgValoniaGPS builds |
| [Desktop operation and networking](references/desktop-operation-and-networking.md) | Installation, measurements, AgIO diagnostics, monitors, Ethernet subnet |
| [Machine and rate control](references/machine-and-rate-control.md) | Section timing, custom PGNs, Nano and rate-controller boards, ISOBUS |
| [NMEA and application framing](references/nmea-and-application-framing.md) | Sentence dispatch, position and heading, checksum exception, decoded UDP, captures |
| [NTRIP and correction routing](references/ntrip-and-correction-routing.md) | Caster connection, outbound GGA, correction interfaces, caster deployment |
| [RTCM base and receiver profiles](references/rtcm-base-and-receiver-profiles.md) | F9P profiles, survey-in, RTCM messages and rates, RTKBase diagnosis |

## Deployment and compatibility changes

- AgOpenGPS dropped x86 builds in 6.7.0; the 6.8.x releases require
  64-bit Windows.
- The WinForms line entered maintenance in 6.8.2 and continued to receive
  stability and critical fixes. Select an official release tag for deployment.
- AgValoniaGPS is archived and points to its independent fork AgOpenWeb
  for ongoing development. Compare release numbers within the product
  being deployed.
- When moving between WinForms, AgValoniaGPS, and AgOpenWeb, revalidate
  profile conversion, field files, custom PGNs, network ports, GNSS sentences,
  and board firmware. Check WinForms extensions or UI automation against
  the destination codebase.
- AgIO 6.8.5 disables RMC dispatch: RMC-only output leaves it without
  navigation updates. Configure GGA and VTG for separate position and
  ground-speed updates.

## Vehicle, tool, and environment profiles

From 6.8.2 onward, select vehicle and implement profiles independently
and keep display preferences in the environment settings.

| Location | Settings |
| --- | --- |
| `VehicleProfiles/{name}.xml` | Steering, IMU, GPS, hardware brand |
| `ToolProfiles/{name}.xml` | Sections, tramlines, relays, Arduino Machine |
| `Environment/environment.xml` | Display, sound, window positions |

Use the included converter for legacy profiles in `Vehicles/`.
A tool profile is optional during conversion.
From 6.8.3 onward, switching profiles saves the current profile first;
set the nudge increment on the tool profile for an implement-specific step.

When an AgIO, vehicle, or tool profile is missing or unreadable at startup,
6.8.6 loads the last known good backup.
The updater introduced in 6.8.2 includes rollback handling.

## Field and guidance workflows

- Track import, boundary creation from tracks, and headland detection are
  supported in 6.8.0. Track import improves in 6.8.2, and track copying is
  redesigned for touch input in 6.8.4.
- ISOXML field workflows are supported in 6.8.0; use 6.8.3 or later for
  corrected guidance-pattern IDs.
- Cloud field loading arrives in 6.8.3. From 6.8.5 onward, AgShare downloads
  preserve local `Sections.txt`, Flags, Headland, and Contour data.
- AgOpenGPS 6.8.6 corrects the east–west coordinate shear that could skew
  geometry downloaded through AgShare Cloud Load, and handles malformed
  `Sections.txt` data during field loading without crashing.
- Easy Drive, introduced in 6.8.4, provides temporary guidance without an
  open field, using a rigid single-section tool with field-dependent features
  disabled. It saves no session data to disk and restores the original
  vehicle and tool settings on exit.
- In 6.8.5, cancelling a U-turn after it triggers restores the original
  guidance path; Drive In accepts decimal-comma distance values.
- Once a live GPS fix arrives, 6.8.6 ignores stray simulator coordinates
  that could otherwise overwrite the live position, cause jumps, and
  disengage autosteer.

## Desktop setup and communications diagnosis

If Windows blocks the release ZIP, unblock it in Properties before extracting
the full archive to a writable directory. Run `AgOpenGPS.exe` there.
Enter measured wheelbase, hitch length, and antenna offsets, and match
positioning and heading settings to the antenna arrangement. Match implement
hitch geometry, width, and section order to the attachment: incorrect
measurements can shift guidance or coverage even with an RTK-fixed position.

Launch AgIO alone to isolate communications problems:

1. Verify incoming NMEA and live position and fix indicators.
2. If using RTK, check an active NTRIP connection and incoming correction bytes.
3. Verify the selected serial or UDP output and target module status.

The serial monitor displays or logs NMEA and module traffic. Match the port
to module firmware; Teensy modules commonly use `115200` baud and older
Arduino modules `38400`. The UDP monitor filters or logs NTRIP, NMEA,
and UDP traffic for comparison with expected module traffic.

Use an unused Windows Ethernet address on the conventional `192.168.5.0/24`
module subnet with mask `255.255.255.0`, unique module addresses on that
subnet, and UDP enabled in AgIO. Keep other PC adapters off that subnet;
use an Ethernet switch when several modules need connections.

## Autosteer hardware and calibration

AgOpenGPS automatic control has no built-in safety limits. Provide an
independent physical disengagement path. Verify steering direction and limits
at low energy with the actuator unloaded or the wheels safely clear.

- The hardware guide recommends AIO v4.5 as the PCB baseline. Match Standard
  or Micro artifacts and record the exact revision, population options,
  and artifact commit. Use a Teensy 4.1 for current AIO boards, which depend
  on its Ethernet hardware and pins.
- Use a dedicated vehicle-specific CAN board and message set for steer-ready
  CAN. DIY electric steering-wheel motors and add-on PWM hydraulic valves
  commonly use an AIO 4.x, Cytron driver, wheel-angle sensor, and BNO085.
  A Keya motorized wheel can run without a separate Cytron driver.
- AIO v2 pins 18 and 19 carry a second CAN channel; on v4, pin 18 is the
  Cytron supply input and pin 19 is unconnected.
- Fuse the 12 V battery input and limit the 12 V auxiliary output to 1 A.
  Direct Teensy `A12`–`A14` connections are unprotected: check voltage domain
  and protection before connecting vehicle circuits.
- The dual-antenna setup derives heading and attitude and can operate
  without a separate IMU. The guide recommends at least 150 cm separation;
  physical antenna positions and receiver roles must agree with the
  receiver profile and software settings.
- Smart WAS zeros the wheel-angle sensor from 6.8.2 onward; 6.8.3 corrects
  its behavior with an inverted sensor.

## Machine, section, and rate control

Section control changed to a switch-based design in 6.7.0. From 6.8.1 onward,
diagnose switching delays against the fixed 10 Hz section-processing cadence.
AgOpenGPS 6.8.x can represent up to 64 equal-width sections; check the
installed controller's physical output count when mapping sections to relays.

| Custom PGN | Purpose |
| --- | --- |
| `222` | Machine nudge command, added in 6.7.0 |
| `239` | Normal machine and section command exchange |
| `238` | Machine configuration |
| `236` | Relay configuration |
| `235` | Machine or tool dimensions |
| `229` | Extended section control: 64-bit section state and tool-speed values |
| `228` | Rate-control exchange |

Decode machine-control messages using the AgOpenGPS UDP protocol and matching
firmware for framing, offsets, scaling, byte order, and checksums.
From 6.8.2 onward, launch the ISOBUS Task Controller through AgIO; it uses
custom PGNs over the existing UDP channel. Assign each physical output to
a single controller for Task Controller-managed sections. The Task Controller
can report zero sections when no implement is connected. AgOpenGPS 6.8.6 corrects
section coverage painting while the Task Controller is active.

## Navigation sentences and application framing

AgIO 6.8.5 accepts `$GPGGA` or `$GNGGA` for fixes and `$GPVTG` or `$GNVTG`
for ground course and speed. GGA provides latitude, longitude, fix quality,
satellite count, HDOP, altitude, and differential-correction age; VTG provides
true course over ground and speed in km/h.
For heading at standstill, use a configured true-heading or attitude source,
such as HDT from a heading system or a suitable dual-receiver or IMU
compound sentence. The reference lists the other active sentences.

AgIO 6.8.5 normally validates the NMEA XOR checksum; a sentence beginning
with `$KS` can pass when the checksum-length check fails.
Decoded navigation goes to local AgOpenGPS through custom UDP PGN `0xD6`
and can also go to network modules when the corresponding option is enabled.
A bridge should keep ASCII NMEA input, binary RTCM routed to the receiver,
and decoded `0xD6` output distinct on their respective interfaces.

## NTRIP and correction routing

Use **Verify** for caster reachability at the configured host and TCP port,
then **Get Source Table** to select the correction mountpoint.
AgIO 6.8.5 uses `GET /<mountpoint>` with configured HTTP/1.0 or HTTP/1.1 mode
and optional HTTP Basic authorization. Test HTTP/1.1 mode with the intended
caster to confirm support for any NTRIP v2 features it requires.

Periodic GGA uses either a manually entered fixed position or live receiver
position. An interval of `0` disables it; a position-dependent mountpoint may
send no corrections or select unsuitable corrections for missing or stale
reported positions. The RTK page forwards corrections through serial, UDP,
or both; the guide lists UDP port `2233` as the usual All-In-One Teensy
correction destination. **Serial NTRIP** takes RTCM from a selected COM port
for onward routing through the serial or UDP correction outputs.

## Base output and receiver profiles

ZED-F9P starts sending an enabled `1005` only after fixed coordinates are entered or
survey-in meets both minimum duration and 3D position-accuracy thresholds.
If observations arrive without `1005`, check receiver time mode before the
caster. Keep RTCM input off during survey-in. To establish fixed coordinates
from corrections, first run as a corrected rover, then enter its estimated
position in fixed mode.

For the default constellations, enable `1005`, `1074`, `1084`, `1094`,
`1124`, and `1230`. Where bandwidth and rover compatibility permit MSM7,
replace the four observation messages with `1077`, `1087`, `1097`, and
`1127`, respectively. Send all constellation observations at the same rate,
use one MSM class throughout, and keep enabled receiver ports consistent.
The ZED-F9P rover defaults to discarding corrections older than 60 seconds
and falling back to non-RTK; the timeout is configurable.

The F9P guide's configuration workflow uses `460800` baud and requires
saving applied settings to receiver memory. It pairs HPG 1.32 with its
tested single-receiver profile and HPG 1.13 with its tested dual-heading
profile, warning about dual-heading behavior on 1.32. Match the downloaded
profile to its listed board role, receiver hardware, and firmware.
