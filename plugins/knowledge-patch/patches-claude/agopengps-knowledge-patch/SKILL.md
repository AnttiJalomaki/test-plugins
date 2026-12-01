---
name: agopengps-knowledge-patch
description: AgOpenGPS
version: "6.8.6"
license: MIT
metadata:
  author: Nevaberry
---


# AgOpenGPS Compatibility and Operations

Use this skill when configuring, operating, debugging, or migrating AgOpenGPS,
its controller hardware, GNSS and correction paths, or related application hosts.
Load the topic reference for detailed settings, hardware variants, and source links.

## Reference index

| Reference | Topics |
| --- | --- |
| [Architecture, profiles, and releases](references/architecture-profiles-and-releases.md) | Windows architecture, release selection, updater, profile conversion and recovery |
| [Autosteer hardware](references/autosteer-hardware.md) | AIO revisions, actuator options, firmware, GNSS, IMU, wiring, disengagement, Smart WAS |
| [Cross-platform hosts](references/cross-platform-hosts.md) | Product lineage, historical builds, AgOpenWeb modes, packages, migration |
| [Desktop operation and networking](references/desktop-operation-and-networking.md) | Installation, geometry, guidance, field loading, diagnostics, Ethernet |
| [Machine and rate control](references/machine-and-rate-control.md) | Section cadence, custom PGNs, Nano machine board, rate boards, ISOBUS |
| [NMEA and application protocol](references/nmea-and-application-protocol.md) | Sentence dispatch, checksums, decoded navigation, serial capture |
| [NTRIP and correction routing](references/ntrip-and-correction-routing.md) | Mountpoints, HTTP modes, outbound GGA, RTCM routing, caster deployment |
| [RTCM base streams and RTKBase](references/rtcm-base-and-rtkbase.md) | Base coordinates, message sets, rates, ambiguity fixing, relay diagnosis, receiver profiles |

## Compatibility changes to check first

- AgOpenGPS dropped x86 builds in 6.7.0; the 6.8.x releases require 64-bit Windows.
  Select an official release tag for deployment.
- The WinForms line entered maintenance in 6.8.2 and continued to receive
  stability and critical fixes. Feature development moved to AgValoniaGPS in
  April 2026; that repository became a read-only archive on 2026-06-27 and
  points to its independent fork AgOpenWeb for ongoing development.
  AgValoniaGPS and AgOpenWeb have separate release numbering; compare within
  the product being deployed.
- From 6.8.2, select vehicle and implement profiles independently and keep
  display preferences in the environment settings. Use the included converter
  for legacy profiles in `Vehicles/`; a tool profile is optional during conversion.
- AgIO 6.8.5 disables RMC dispatch. RMC-only output leaves it without navigation
  updates; configure GGA and VTG for separate position and ground-speed updates.
- AIO pin assignments differ by revision: v2 pins 18 and 19 carry a second CAN
  channel; on v4, pin 18 is the Cytron supply input and pin 19 is unconnected.

## Profiles, recovery, and field handling

- `VehicleProfiles/{name}.xml` holds steering, IMU, GPS, and hardware-brand settings.
- `ToolProfiles/{name}.xml` holds section, tramline, relay, and Arduino Machine settings.
- `Environment/environment.xml` holds display, sound, and window-position settings.
- From 6.8.3, switching profiles saves the current profile first, and the nudge
  increment is set on the tool profile so each implement can use its own step size.
- The updater introduced in 6.8.2 includes rollback handling.
- In 6.8.6, a missing or unreadable AgIO, vehicle, or tool profile at startup
  causes the last known good backup to load.
- AgShare downloads preserve local `Sections.txt`, Flags, Headland, and Contour
  data from 6.8.5. The 6.8.6 release corrects an east–west coordinate shear that
  could skew field geometry downloaded through AgShare Cloud Load.
- The 6.8.6 release handles malformed `Sections.txt` during field loading without
  crashing and corrects section coverage painting with the ISOBUS Task Controller active.
- Once a live GPS fix arrives, 6.8.6 ignores stray simulator coordinates that
  could otherwise overwrite the live position, cause jumps, and disengage autosteer.

## Guidance and desktop setup

- Easy Drive, introduced in 6.8.4, provides temporary guidance without opening
  a field, using a rigid single-section tool with field-dependent features disabled.
  It saves no session data to disk and restores the original vehicle and tool settings on exit.
- Track import, boundary creation from tracks, and headland detection are supported
  from 6.8.0. Track import improves in 6.8.2; track copying is redesigned for touch in 6.8.4.
- Use 6.8.3 or later for corrected ISOXML guidance-pattern IDs.
- In 6.8.5, cancelling a triggered U-turn restores the original guidance path,
  and Drive In accepts distance values in locales with decimal commas.
- If Windows blocks the release ZIP, unblock it in Properties before extracting
  the full archive to a writable directory; run `AgOpenGPS.exe` there.
- Enter measured wheelbase, hitch length, and antenna offsets; match positioning
  and heading settings to the antennas, and implement geometry, width, and
  section order to the attachment. Incorrect measurements can shift guidance
  or coverage even with an RTK-fixed position.

## Isolating communications problems

1. Launch AgIO on its own. Verify incoming NMEA and live position and fix indicators.
2. If using RTK, check for an active NTRIP connection and incoming correction bytes.
3. Verify the selected serial or UDP output and target module status.

Use the serial monitor to display or log NMEA and module traffic. Match the port
to the firmware: Teensy modules commonly use `115200` baud; older Arduino modules
commonly use `38400`. The UDP monitor filters or logs NTRIP, NMEA, and UDP traffic.

For the wired module network, assign the Windows Ethernet adapter an unused
address on the conventional `192.168.5.0/24` subnet, mask `255.255.255.0`, and give
each module a unique address on that subnet. Enable UDP in AgIO, keep other PC
adapters off that subnet, and use an Ethernet switch for several modules.

## Autosteer hardware and firmware

- The hardware guide recommends AIO v4.5 as the PCB baseline. Match Standard or
  Micro artifacts and record the exact revision, population options, and artifact commit.
- Use Teensy 4.1 for current AIO boards, which depend on its Ethernet hardware and pins.
  For steer-ready CAN, use a dedicated vehicle-specific CAN board and message set.
- DIY electric steering-wheel motors and add-on PWM hydraulic valves commonly use
  AIO 4.x, a Cytron driver, a wheel-angle sensor, and a BNO085. The Keya motorized
  wheel can run without a separate Cytron driver.
- In `Boards`, current AIO firmware and layouts are in `TeensyModules`, older Nano
  steering and machine firmware in `ArduinoModules`, and CAN and receiver projects
  in `CANBUS` and `Ublox F9P`. Identify firmware by path and commit; there is no GitHub release series.
- Use Config-O-Matic for guided Teensy configuration and retain generated options
  with the source commit. For manual setup, use the latest applicable support-folder
  code because screenshot filenames and versions can lag.
- For dual antennas, the guide recommends at least 150 cm separation; physical
  positions and receiver roles must agree with the receiver profile and software settings.
  The dual-antenna setup derives heading and attitude and can operate without a separate IMU.
- For single antennas, the guide recommends BNO085 and lists TM171 as under test.
  Mount BNO085 upright with X or Y along travel, matching software rotation and inversion.
- Fuse the 12 V battery input and limit the 12 V auxiliary output to 1 A. Direct
  Teensy `A12`–`A14` connections are unprotected; check voltage domain and protection.
- AgOpenGPS automatic control has no built-in safety limits. Provide independent physical
  disengagement and verify direction and limits at low energy with the actuator
  unloaded or the wheels safely clear.
- Use Smart WAS to zero the wheel-angle sensor from 6.8.2; 6.8.3 corrects inverted-sensor behavior.

## NMEA and decoded navigation

AgIO 6.8.5 accepts `$GPGGA`/`$GNGGA` for fixes and `$GPVTG`/`$GNVTG` for ground course
and speed. For heading at standstill, use a configured true-heading or attitude
source, such as HDT from a heading system or a suitable dual-receiver or IMU compound sentence.
The reference lists the other active sentences and subtypes.

AgIO 6.8.5 normally validates the NMEA XOR checksum; a sentence beginning with `$KS`
can pass validation when the checksum-length check fails.
AgIO sends decoded navigation to the local application with custom UDP PGN `0xD6`
and can also send it to network modules when the corresponding option is enabled.
A bridge should keep ASCII NMEA input, binary RTCM routed to the receiver, and
decoded `0xD6` output distinct on their respective interfaces.
Compare `zAgIO_SerialMon_log.txt` timestamps with a `0xD6` UDP capture to see whether
a fix or heading update reached both interfaces.

## NTRIP connection and correction routing

- Use **Verify** for caster reachability at the configured host and TCP port, then
  **Get Source Table** to select the mountpoint for the correction stream the rover needs.
- AgIO 6.8.5 sends `GET /<mountpoint>` using its configured HTTP/1.0 or HTTP/1.1 mode,
  with optional HTTP Basic authorization. Test HTTP/1.1 against the intended caster
  for support of any NTRIP v2 features it requires.
- Periodic outbound GGA uses a manually entered fixed position or live receiver
  position. Interval `0` disables it; a position-dependent mountpoint may send no
  corrections or select unsuitable corrections if the reported position is missing or stale.
- The RTK page forwards corrections through serial, UDP, or both. For an All-In-One
  Teensy installation, the guide lists UDP port `2233` as the usual correction destination.
  **Serial NTRIP** takes RTCM from a selected COM port for onward serial or UDP routing.
- AgOpen Ntripcaster runs separately from AgIO; its documented listener uses TCP
  port `2101`. Pin a commit or deployment image and verify base-sender compatibility
  with the pinned revision; the README shows legacy `SOURCE` uploads.
- Use AgIO sentence grouping as a first pass and a dedicated RTCM decoder for message-level verification.

## Base messages and receiver profiles

- ZED-F9P sends enabled `1005` only after fixed coordinates are entered or survey-in
  meets both minimum duration and the 3D position-accuracy threshold. If observations
  arrive without `1005`, check receiver time mode before troubleshooting the caster.
- To derive fixed base coordinates from corrections, first run as a corrected rover,
  then enter its estimated position in fixed mode. Keep RTCM input off during survey-in.
- Use `1005` for stationary ZED-F9P base output. A ZED-F9P rover needs MSM4 or MSM7 observations
  plus either `1005` or `1006` before it can attempt to fix ambiguities.
- For default constellations, enable `1005`, `1074`, `1084`, `1094`, `1124`, and `1230`.
  Where bandwidth and rover compatibility permit MSM7, replace the four observation
  messages with `1077`, `1087`, `1097`, and `1127`, respectively.
- Send all constellation observations at the same rate and use one MSM class throughout;
  mixing MSM4 and MSM7 can set the multiple-message bit incorrectly. Keep configuration
  consistent across enabled receiver ports and verify reference and MSM station IDs agree.
- GLONASS ambiguity fixing on the documented ZED-F9P firmware requires `1230` or `1033`;
  without either, GLONASS remains float even when the rest of the solution is fixed.
- The ZED-F9P rover defaults to discarding corrections older than 60 seconds and falling
  back to a non-RTK mode. The timeout is configurable; check age alongside NTRIP state.
- Diagnose RTKBase from the main `str2str` local TCP stream through downstream conversion
  or relay and the caster mountpoint, then verify AgIO forwarding and receiver RTCM reception.
- The F9P guide's profile workflow uses `460800` baud and requires saving to receiver memory.
  It pairs HPG 1.32 with its tested single-receiver profile and HPG 1.13 with its tested
  dual-heading profile, and warns about dual-heading behavior on 1.32. Match profile,
  board role, receiver hardware, and the firmware listed for that profile.

## Sections, rates, and ISOBUS

Section control became switch-based in 6.7.0; from 6.8.1, sections run at a fixed
10 Hz cadence, the rate to use when diagnosing switching delays. AgOpenGPS 6.8.x
can represent up to 64 equal-width sections; check the controller's physical output count.

Custom PGNs are `239` for normal machine/section commands, `238` for machine
configuration, `236` for relay configuration, `235` for machine/tool dimensions,
`229` for extended sections with 64-bit state and tool-speed values, and `228` for
rate control. Machine nudge uses `222` from 6.7.0. Decode with the AgOpenGPS UDP
protocol and matching firmware for framing, offsets, scaling, byte order, and checksums.

Launch the ISOBUS Task Controller through AgIO from 6.8.2; it uses custom PGNs over
the existing UDP channel. Assign each physical output to a single controller for
Task Controller-managed sections. It can report zero sections with no implement connected.

## Host deployment and migration

AgOpenWeb's .NET 10 host serves the HTML/JavaScript guidance UI at
`http://<host>:5174` on the local network in every mode. Choose a bundle for the
execution mode and CPU architecture; bundles include the .NET runtime. Windows
desktop requires WebView2; Linux launcher builds require system WebKitGTK.
Check the selected bundle's README for platform prerequisites. Record the exact
stable tag or nightly artifact because a nightly can report a stable release's internal version.

When moving between WinForms, AgValoniaGPS, and AgOpenWeb, revalidate profile
conversion, field files, custom PGNs, network ports, GNSS sentences, and board firmware.
Check WinForms extensions or UI automation against the destination codebase.
After opening the AgOpenWeb UI, independently verify GNSS input, NTRIP corrections,
hardware UDP traffic, and control outputs.
