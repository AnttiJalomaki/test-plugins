---
name: rtcm3-knowledge-patch
description: RTCM 3
version: "10403.4 Amendment 1"
license: MIT
metadata:
  author: Nevaberry
---


# RTCM 3 compatibility guidance

Load this skill when selecting correction messages, configuring station uploads,
dispatching receiver logs, inspecting MSM streams, or converting observations.
Use the references for IGS publication, SSR inputs, receiver compatibility,
and RTCM 2 framing and conversion.

## Reference index

| Reference | Topics |
| --- | --- |
| [Stream design and station messages](references/stream-design-and-station.md) | Reach and legacy profiles, GLONASS biases, OEM7 coordinates and descriptors, repeat intervals |
| [Message catalog](references/message-catalog.md) | Network RTK, coordinate systems, transformations, text, reserved assignments, RTCM SSR IDs |
| [MSM observations](references/msm-observations.md) | Mixed rates, constellation support, decoder views, PFAT, station upload filtering |
| [Ntrip and IGS real-time publication](references/ntrip-and-igs.md) | Station uploads, observation and metadata profiles, mountpoints, relay operation, sourcetables |
| [Receiver and processing-software compatibility](references/receiver-compatibility.md) | OEM7 log IDs, ephemeris scheduling, correction presets, Waypoint, Qinertia, receiver inputs |
| [SSR and observation conversion](references/ssr-and-conversion.md) | IGS SSR dispatch, historical demo5 PPP, mountpoint migration, TLS relay, epoch adjustment, STR2STR |
| [Standards and framing](references/standards-and-framing.md) | Publication identifiers, registries, radio framing, RTCM 2 packing and conversion |

## Migration and compatibility checks

### Historical SSR mountpoints

The 2020 migration replaced `CLK90` and `CLK92` with `SSRC00CNE0`, and `CLK91`
and `CLK93` with `SSRA00CNE0`.

For TLS-only SSR feeds, pull the mountpoint with BNC and publish its raw RTCM3
output on a local TCP port under **Miscellaneous**. Point the RTKNAVI
**Correction** input at that port on `localhost`; check for decoded updates in
**RTCM SSR/(3) Corrections**.

### OEM7 correction presets

OEM 7.09.05 added `RTCM1230` to the `GENERATERTKCORRECTIONS` command's
preconfigured `RTCMV3` message sets. If a custom configuration already logs
`RTCM1230`, check the output for duplicate messages after enabling the preset.

### Legacy and MSM compatibility

Use separate mountpoints for legacy and MSM observations when serving both rover
generations. The caster's PFAT Translate feature can convert between legacy
`1004`/`1012` and MSM in either direction starting with release 2-12.

RTCM 3.3 added SBAS MSM `1101`–`1107`; check those types explicitly on equipment
advertising RTCM 3.2 MSM support. NavIC MSM `1131`–`1137` also requires RTCM 3.3.

### Historical implementation limits

The 2018 demo5 example enabled Phase 1 orbit, clock, and code-bias corrections
for PPP. That build left the feed's Phase 2 phase biases and vertical ionosphere
corrections unused, ran float PPP, and ignored ambiguity-resolution settings.
The example feed omitted Phase 3 regional slant-ionosphere and troposphere
corrections.

The older RTKLIB decoder described in the 2017 discussion supported `-TADJ`
for `RXM-RAW` only. The reported RTCM round trip required a fix to how adjustment
handled invalid carrier-phase observations.

## Select observation and station messages

### Reach and legacy feeds

For Reach-to-Reach output, enable the required antenna reference point message
`1006` at 0.1 Hz and keep GPS MSM4 `1074` at 1 Hz as the recommended minimum
observation message. The full profile also sends GLONASS MSM4 `1084`, Galileo
MSM4 `1094`, BeiDou MSM4 `1124`, and GLONASS code-phase biases `1230` at 1 Hz.

For a Reach base feeding a legacy third-party rover, the documented profile
uses GPS `1004` and GLONASS `1012` at 1 Hz for legacy L1/L2 observations, with
`1008` and `1033` descriptors at 0.1 Hz. The requested NTRIP set for rovers
without MSM4 support also includes `1006` for the base antenna reference point.

For a bandwidth-limited L1-only feed, use extended L1 `1002` for GPS and `1010`
for GLONASS when the rover supports them. The more widely supported `1004` and
`1012` can also carry observations when only L1 is available.

### GLONASS interoperability

For full GLONASS interoperability, include a `1230` code-phase bias for every
GLONASS FDMA signal in the feed, whether its observations are legacy or MSM.
The receiver descriptors in `1033` can help a rover identify a calibration;
`1230` supplies the biases explicitly.

A dual-frequency, dual-constellation base–rover pair was reported to work without
base `1230` output. Before omitting it on a bandwidth-limited link, verify RTK
operation with GLONASS on the intended base–rover pair.

### Mixed-rate MSM and station uploads

On a bandwidth-limited link, send phase-range-only MSM2 at a high rate and
interleave occasional MSM3 for pseudorange or MSM4 for pseudorange and
carrier-to-noise ratio.

For the documented station upload service, send MSM7 `1077`, `1087`, `1097`,
`1117`, `1127`, `1137` for supported constellations, with corresponding MSM4
fallbacks. The service drops SBAS MSM, MSM1–MSM3, and lower-tier duplicates for
the same constellation. It accepts legacy GPS `1004` and GLONASS `1012` from
stations with legacy-only output. See the MSM reference for the MSM4 types and
auxiliary station messages.

## Dispatch and inspect messages

### OEM7 identifiers and ephemerides

Dispatch OEM7 binary records by the native receiver-header log ID and RTCM
frames by the payload's message type. `RTCM1004` has native log ID `770` and
RTCM type `1004`; see the receiver reference for the other mappings.

`ONTIME` emits one satellite's ephemeris per interval and cycles through
satellites in numerical order. Use the corresponding `ASYNC` log with
`ONCHANGED` to emit each new or updated ephemeris as soon as available.
Both triggers emit the same RTCM message type.

### Decoder views and stale messages

In the RTCM3 Decoder, **String List** shows decoded input before PFAT and
**Expanding Tree** shows results in human-readable units. Tooltips describe
active PFAT operations and show `1005`/`1006` ECEF positions as latitude,
longitude, and height.

Yellow is the default highlight; orange marks a filtered message and green
marks a changed type or payload. Gray columns indicate fields absent from the
displayed message, even when filled from the original or another message.

**Remove Stale Messages** is enabled by default and hides a type after more
than 30 seconds without an update. Clear it to retain infrequent types, or
pause the display to suspend stale removal while updates are frozen.

## Publish IGS streams

Target 1 Hz observations with less than two seconds of latency to at least one
broadcaster. Prefer RTCM 3.x via NTRIP to two broadcasters; with one upstream,
use the nearest global or regional broadcaster. Prefer native receiver output.

Prefer MSM7 for each tracked system and use MSM4 or MSM5 when bandwidth is
limited. The IGS table calls for GPS `1004` when `1077` is unavailable and
GLONASS `1012` when `1087` is unavailable. For an MSM feed, include applicable
broadcast ephemerides alongside observations and station metadata.

Use `1005` or preferably `1006` for antenna reference point coordinates, and
`1007` or preferably `1008` for antenna and radome descriptors. Include `1033`
in the applicable profile. Use a 60-second metadata interval and match the
receiver, antenna, radome, and antenna height to the IGS site log. Prefer the
latest IGS solution for the antenna reference point coordinates.

Leave antenna phase-center corrections unapplied to streamed code and phase
observations. For already-corrected observations, the guide describes setting
the antenna type to `NULLANTENNA` in `1007` or `1008`.

Use station mountpoint form `SSSSMRCCCF` and keep the name identical across
broadcasters. Publish the most complete RTCM 3 stream with suffix `0`, such as
`POTS00DEU0`. Product mountpoints use `TTTTXXAAAF`.

Publish `CAS`, `NET`, and `STR` sourcetable records and fill every field.
Make `STR` field 5 exactly match emitted message types and update periods,
consistently across broadcasters. The Ntrip and IGS reference supplies naming
fields, sourcetable examples, NMEA requirements, and upstream provenance.

## Convert observations and configure PPP

### GPB and direct import

Waypoint requires `1013` to extract the GPS week number from legacy or MSM
input. Use legacy GPS `1002`/`1004`, legacy GLONASS `1010`/`1012`, or one of
MSM4–MSM7 per constellation for GPS, GLONASS, Galileo, QZSS, and BeiDou.
Corresponding broadcast ephemerides are recommended for MSM input.

Qinertia directly reads RTCM 3 kinematic rover and static base or correction
data. Its documented observations are MSM4, MSM5, and MSM7 for GPS, GLONASS,
Galileo, QZSS, and BeiDou; its ephemeris inputs are `1019`, `1020`, `1045`, `1046`.

### Millisecond epoch consistency

Legacy observations and MSM, including MSM7, encode epoch time in 1 ms steps.
Before encoding an off-grid receiver epoch, apply the clock shift to pseudorange
in metres and carrier phase in cycles using the speed of light and signal
frequency, respectively, so both observables agree with the rounded time tag.

The sampled `TRK_MEAS` tags were already millisecond-aligned, but that output
lacked the GLONASS inter-channel delay compensation carried by `RXM-RAWX`.
Substituting it to avoid rounding can therefore change GLONASS measurements.

### PPP setup and day boundaries

Supply receiver observations and SSR corrections separately; include broadcast
navigation for post-processing. In the 2018 example, select **PPP-Static**, use
`ngs14.atx`, and match **Satellite Ephemeris/Clock** to the orbit reference point:
**Broadcast+SSR APC** for antenna phase center or **Broadcast+SSR CoM** for
center of mass. The SSR reference includes the APC configuration example.

For PPP day-boundary discontinuities, the February 2026 update describes
enabling **DBCorr** in the GUI or setting `pos1-posopt6=on`.

When STR2STR generates `1005`, supply base coordinates in its command-line
options. The reported RTKRCV position of latitude −90°, longitude 0°, height
about −6,373,187 m indicated an all-zero ECEF position.
