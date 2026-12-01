# MSM observations

## Observation selection and equipment coverage

### Mixed-rate MSM transmission

On a bandwidth-limited link, send phase-range-only MSM2 at a high rate and interleave occasional MSM3 messages for pseudorange or MSM4 messages for pseudorange and carrier-to-noise ratio.

### SBAS MSM in RTCM 3.3

RTCM 3.3 added SBAS MSM types `1101`–`1107`. Check those types explicitly when working with equipment that advertises RTCM 3.2 MSM support.

### BeiDou MSM7 in ReachView Base mode

The July 2016 ReachView Base-mode reference lists BeiDou MSM7 (`1127`) as an output option. (Base-mode reference; source: `sources/rtcm3-emlid-reference-rtcm3.md`)

## Documented station-upload service

### Station upload observation profile

For the documented upload service, send MSM7 (`1077`, `1087`, `1097`, `1117`, `1127`, `1137`) for supported constellations, with the corresponding MSM4 types (`1074`, `1084`, `1094`, `1114`, `1124`, `1134`) as fallbacks. The service drops SBAS MSM, MSM1–MSM3, and lower-tier duplicates for the same constellation. (Upload profile; source: `sources/rtcm3-onocoy-rtcm-messages.md`)

### Legacy and auxiliary messages for station uploads

The same service accepts legacy GPS `1004` and GLONASS `1012` from stations with legacy-only output. When sending station coordinates, choose either `1005` or `1006`, with `1033` accepted for receiver and antenna descriptors and `1230` included in the documented GLONASS MSM profiles.

## Decoder inspection

### MSM decoder coverage in release 2.06

The RTCM3 Decoder in release 2.06 provides table and tree views for MSM3–MSM7 across GPS, GLONASS, Galileo, QZSS, SBAS, and BeiDou, including a third frequency band when present. The release also adds decoding for `1230`, `1003`, `1011`, and ephemeris types `1042`, `1044`, `1045`, and `1046`. (Decoder guide; source: `sources/rtcm3-snip-decoding-msm.md`)

### Inspect PFAT input and output

In the RTCM3 Decoder, use **String List** for decoded input values before PFAT and **Expanding Tree** for the results in human-readable units. Tooltips describe active PFAT operations and show the ECEF position in `1005` and `1006` as latitude, longitude, and height.

### PFAT highlights in the decoder

Yellow is the default highlight, orange marks a filtered message, and green marks a changed message type or payload. Gray columns represent fields absent from the displayed message, even when the viewer fills them from the original message or another message.

### Keep infrequent messages visible in the decoder

**Remove Stale Messages** is enabled by default and hides a message type after more than 30 seconds without an update. Clear it to keep infrequent types visible, or pause the display to suspend stale removal while updates are frozen.
