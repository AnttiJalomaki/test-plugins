# Receiver and processing-software compatibility

## OEM7 native log IDs

Dispatch OEM7 binary records by the native log ID in the receiver header and RTCM frames
by the message type in the RTCM payload. For example, `RTCM1004` has native log ID `770`
and RTCM type `1004`.

- Legacy observations `1001`–`1004` use native IDs `772`, `774`, `776`, and `770`. Types
  `1009`–`1012` use `885`, `887`, `889`, and `891`.
- For MSM subtype `n` from 1 to 7, add `n - 1` to the native MSM1 log ID. The documented
  starting IDs are GPS `1472`, GLONASS `1479`, Galileo `1486`, QZSS `1648`, and BeiDou
  `1592`.
- Station types `1005`, `1006`, `1007`, `1008`, and `1033` use native IDs `765`, `768`,
  `852`, `854`, and `1097`. Type `1230` uses `1655`.

## OEM7 ephemeris scheduling

The `ONTIME` log emits one satellite’s ephemeris per interval and cycles through
satellites in numerical order. Use the corresponding `ASYNC` log with `ONCHANGED` to
emit each new or updated ephemeris as soon as it is available. Both triggers emit the
same RTCM message type.

```text
LOG RTCM1019 ONTIME 10
LOG RTCM1019ASYNC ONCHANGED
```

The two lines show the periodic and change-driven forms, respectively. For RTCM types
`1019`, `1020`, `1042`, `1044`, `1045`, and `1046`, the native periodic/change-driven ID
pairs are `893/2088`, `895/2089`, `2171/2170`, `2177/2176`, `2173/2172`, and
`2175/2174`, respectively.

## RTCMV3 correction preset and duplicate biases

The OEM 7.09.05 release notes list `RTCM1230` as an addition to the
`GENERATERTKCORRECTIONS` command's preconfigured `RTCMV3` message sets. If a custom
configuration already logs `RTCM1230`, check the output for duplicate messages after
enabling the preset.

## Waypoint RTCM-to-GPB conversion

In Waypoint, use `1002` or `1004` for legacy GPS measurements and `1010` or `1012` for
legacy GLONASS. For MSM input, use one of MSM4–MSM7 per constellation for GPS, GLONASS,
Galileo, QZSS, and BeiDou, with the corresponding broadcast ephemerides recommended.

The converter requires `1013` to extract the GPS week number from either legacy or MSM
input.

In **Static/Kinematic Mode**, **Auto** detects the processing environment and marks the
entire GPB file static or kinematic. **Perform pre-processing checks** scans for
potential data issues and applies corrections after conversion.

## Direct RTCM import in Qinertia

Qinertia reads RTCM 3 directly for kinematic rover data and static base station or
correction data, with MSM4, MSM5, and MSM7 observations for GPS, GLONASS, Galileo, QZSS,
and BeiDou. Its documented ephemeris inputs are `1019`, `1020`, `1045`, and `1046`.

## Receiver correction delivery and input coverage

The receivers covered by the support article accept RTCM through available interfaces
such as Ethernet or USB. Use the built-in NTRIP client to pull corrections when the
receiver has Internet access.

The receiver input list includes MSM1–MSM7 for GPS, GLONASS, Galileo, SBAS, QZSS, and
BeiDou. It also includes legacy observations and station data (`1001`–`1013`, `1033`),
GLONASS biases (`1230`), GPS and GLONASS MAC correction differences (`1015`–`1017`,
`1037`–`1039`), transformations and projections (`1021`–`1027`), text (`1029`), and
broadcast ephemerides (`1019`, `1020`, `1042`, `1044`–`1046`).
