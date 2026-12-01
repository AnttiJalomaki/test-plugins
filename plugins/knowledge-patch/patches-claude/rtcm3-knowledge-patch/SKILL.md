---
name: rtcm3-knowledge-patch
description: RTCM 3
version: "10403.4 Amendment 1"
license: MIT
metadata:
  author: Nevaberry
---


# RTCM 3 compatibility guidance

Load this skill when selecting correction messages, configuring station output,
publishing NTRIP streams, dispatching RTCM or receiver-native records, inspecting
MSM, or converting observations and configuring SSR-assisted PPP.

| Reference | Topics |
| --- | --- |
| [Message catalog](references/message-catalog.md) | Native log IDs, inventories, network corrections, coordinates, transformations, text, reserved assignments |
| [MSM observations](references/msm-observations.md) | Mixed rates, constellation support, station-upload profiles, decoder views and PFAT inspection |
| [Ntrip and IGS real-time publication](references/ntrip-and-igs.md) | Uploads, observation and metadata profiles, mountpoint names, relays, sourcetables |
| [Receiver and processing-software compatibility](references/receiver-compatibility.md) | OEM7 output and scheduling, Waypoint GPB conversion, Qinertia import, receiver correction inputs |
| [SSR and observation conversion](references/ssr-and-conversion.md) | SSR dispatch, mountpoint migration, PPP, TLS relay, millisecond epochs, raw observations, STR2STR coordinates |
| [Standards and framing](references/standards-and-framing.md) | Specifications, assignment registries, radio framing, RTCM 2 words, records and conversion |
| [Stream design and station messages](references/stream-design-and-station.md) | Correction presets, Reach profiles, legacy bandwidth, mountpoint compatibility, GLONASS biases |

## Configuration changes to check first

The 2020 migration replaced historical `CLK90` and `CLK92` mountpoints with
`SSRC00CNE0`, and `CLK91` and `CLK93` with `SSRA00CNE0`.

OEM 7.09.05 added `RTCM1230` to the `GENERATERTKCORRECTIONS` command's
preconfigured `RTCMV3` message sets. If a custom configuration already logs
`RTCM1230`, check for duplicate output after enabling the preset.

For PPP discontinuities at a day boundary, enable **DBCorr** in the GUI or set
`pos1-posopt6=on` in the configuration, as described in the February 2026 update.

## Select an observation profile

For Reach-to-Reach corrections, enable required ARP message `1006` at 0.1 Hz.
Keep GPS MSM4 `1074` at 1 Hz as the recommended minimum observation message.
The full profile also sends GLONASS `1084`, Galileo `1094`, BeiDou `1124`,
and GLONASS code-phase biases `1230` at 1 Hz.

For a Reach base feeding a legacy third-party rover, the documented profile
sends GPS `1004` and GLONASS `1012` at 1 Hz, and antenna descriptor and serial
number `1008` plus receiver and antenna descriptors `1033` at 0.1 Hz.
The requested legacy NTRIP set for rovers without MSM4 support also includes
`1006` for the base antenna reference point.

For a bandwidth-limited L1-only feed, use extended L1 `1002` for GPS and `1010`
for GLONASS when supported by the rover. The more widely supported `1004` and
`1012` can carry observations when only L1 is available.

Serve legacy and MSM observations on separate mountpoints when supporting both
rover generations. The caster's PFAT Translate feature can convert between
`1004`/`1012` and MSM in either direction starting with release 2-12.

For mixed-rate MSM on a bandwidth-limited link, send phase-range-only MSM2 at
a high rate and interleave occasional MSM3 for pseudorange or MSM4 for
pseudorange and carrier-to-noise ratio.

RTCM 3.3 added SBAS MSM `1101`–`1107`; check these types explicitly for equipment
advertising RTCM 3.2 MSM support. NavIC MSM `1131`–`1137` requires RTCM 3.3.

## Preserve GLONASS and station-message compatibility

For full GLONASS interoperability, include a `1230` code-phase bias for every
GLONASS FDMA signal carried in either legacy or MSM observations. Descriptors
in `1033` can help a rover identify a calibration; `1230` supplies biases explicitly.

A dual-frequency, dual-constellation base–rover pair reportedly worked with
a base lacking `1230`. Before omitting it on a bandwidth-limited link, verify
RTK operation with GLONASS on the intended base–rover pair.

For OEM7 ARP coordinates in `1005` and `1006`, set phase-center offsets with
`THISANTENNAPCO` or `THISANTENNATYPE`; with offsets unset, both report `FIX`
coordinates. The firmware always writes zero for `1006` antenna height and null
for the `1008` antenna serial number. Its documented station-message pair is
`1006` and `1033`.

When STR2STR generates `1005`, supply base coordinates in its command-line
options. Reported RTKRCV decoding of latitude −90°, longitude 0°, and height
about −6,373,187 m indicated an all-zero ECEF position.

## Dispatch and inspect messages

Dispatch OEM7 binary records using the native receiver-header log ID and RTCM
frames using the RTCM payload's message type. `RTCM1004`, for example, has
native log ID `770` and RTCM type `1004`.

OEM7 `ONTIME` ephemeris output emits one satellite per interval in numerical
order. The corresponding `ASYNC` log with `ONCHANGED` emits each new or updated
ephemeris as soon as available. Both triggers emit the same RTCM message type.

`1013` advertises message types, repeat intervals, and the current leap-second
count. In NTRIP `STR` format details such as `1004(1),1005(10),1012(1)`, optional
parenthesized values are repeat intervals in seconds.

In the RTCM3 Decoder, **String List** shows decoded input before PFAT and
**Expanding Tree** shows results in human-readable units. Orange highlights
filtered messages, green marks changed types or payloads, and yellow is the
default. Gray columns indicate fields absent from the displayed message.

**Remove Stale Messages** is enabled by default and hides a message type after
more than 30 seconds without an update. Clear it to retain infrequent types;
pausing the display suspends stale removal while updates are frozen.

## Publish an IGS station stream

Target 1 Hz observations with less than two seconds of latency to at least one
broadcaster. Prefer RTCM 3.x via NTRIP to two broadcasters, and prefer native
receiver output. With one upstream, use the nearest global or regional broadcaster.

Prefer MSM7 for each tracked system, or MSM4/MSM5 when bandwidth is limited.
The IGS table calls for `1004` when `1077` is unavailable and `1012` when
`1087` is unavailable. Include applicable broadcast ephemerides in an MSM feed.

Use `1005` or preferably `1006` for ARP coordinates, `1007` or preferably `1008`
for antenna and radome descriptors, and `1033` in the applicable profile.
Use a 60-second metadata interval. Match receiver, antenna, radome, and antenna
height to the site log; prefer the latest IGS solution for ARP coordinates.

Leave antenna phase-center corrections unapplied to streamed code and phase.
For observations already corrected, the guide describes antenna type
`NULLANTENNA` in `1007` or `1008`.

Use ten-character station names `SSSSMRCCCF`; publish the most complete RTCM 3
stream with suffix `0`, such as `POTS00DEU0`, and keep the name identical across
broadcasters. Product names use `TTTTXXAAAF`, with format digit `0` for RTCM 3
and `1` for IGS SSR; digits `2`–`9` are reserved.

Publish `CAS`, `NET`, and `STR` records and fill every sourcetable field.
Keep `STR` field 5 exactly aligned with emitted message types and update periods
across broadcasters. See the publication reference for field numbering,
NMEA requirements, upstream attribution, and complete example records.

## Apply service and processing-software profiles

For the documented station-upload service, send MSM7 `1077`, `1087`, `1097`,
`1117`, `1127`, `1137` for supported constellations, with corresponding MSM4
types as fallbacks. It drops
SBAS MSM, MSM1–MSM3, and lower-tier duplicates for the same constellation.
It also accepts legacy-only station output `1004` and `1012`. For coordinates,
choose either `1005` or `1006`; it accepts `1033`, and its documented GLONASS
MSM profiles include `1230`. See the MSM reference for the complete profile.

For Waypoint GPB conversion, use legacy GPS `1002`/`1004` and GLONASS
`1010`/`1012`. For MSM input, use one of MSM4–MSM7 per constellation for GPS,
GLONASS, Galileo, QZSS, and BeiDou, with corresponding broadcast ephemerides recommended.
It requires `1013` to extract the GPS week number from legacy or MSM input.

Qinertia directly imports RTCM 3 for kinematic rover and static base station or
correction data. Its documented observations are MSM4, MSM5, and MSM7 for GPS,
GLONASS, Galileo, QZSS, and BeiDou; documented ephemerides are `1019`, `1020`,
`1045`, and `1046`.

## Configure SSR-assisted PPP and preserve observation timing

The 2018 RTKLIB demo5 example enabled Phase 1 orbit, clock, and code-bias
corrections. Its `CLK93` feed also carried Phase 2 phase biases and vertical
ionosphere corrections that the build left unused, and omitted Phase 3 regional
slant-ionosphere and troposphere corrections. That build ran float PPP and
ignored ambiguity-resolution settings.

Supply receiver observations and SSR corrections separately; include a broadcast
navigation file for post-processing. In the 2018 example, use **PPP-Static** and
`ngs14.atx`, matching **Broadcast+SSR APC** or **Broadcast+SSR CoM** to the orbit
reference point. The SSR reference gives the demonstrated APC configuration.

For TLS-only SSR feeds to RTKNAVI, pull with BNC and publish raw RTCM3 on a local
TCP port under **Miscellaneous**. Point **Correction** at that port on `localhost`
and check **RTCM SSR/(3) Corrections** for decoded updates.

Legacy and MSM observations, including MSM7, encode epoch time in 1 ms steps.
Before encoding an off-grid epoch, apply the clock shift to pseudorange in
metres and carrier phase in cycles using the speed of light and signal frequency,
respectively, so both observables agree with the rounded time tag.

The older RTKLIB decoder in the 2017 discussion supported `-TADJ` only for
`RXM-RAW`; the reported RTCM round trip required an invalid-carrier-phase fix.
The sampled `TRK_MEAS` output had millisecond-aligned time tags but lacked the
GLONASS inter-channel delay compensation carried by `RXM-RAWX`.
Substituting that output to avoid rounding can change GLONASS measurements.

## Use the standards and framing reference

Use published CSV registries for proprietary RTCM 3 message assignees and SSR
provider IDs in `DF414`. For radio-brand interoperability, use DGNSS radio-layer
standard `13500.1`; the framing reference links the published worked examples.

For RTCM 2 conversion, decode observations before encoding RTCM 3. Dual-frequency
GPS carrier phase and pseudorange split across Types `18` and `19` can combine in Type
`1003`. Early RTCM 3.0 equipment needs support checks for assignments later than
its original Types `1001`–`1013`.
