# Receiver and processing-software compatibility

## OEM7 station output and ephemeris scheduling

### OEM7 antenna coordinates and descriptors

Use `THISANTENNAPCO` or `THISANTENNATYPE` to set phase-center offsets for the ARP coordinates in `1005` and `1006`. With offsets unset, both messages report the coordinates set by `FIX`.

The firmware always writes zero for the `1006` antenna height and null for the `1008` antenna serial number. It fills in the receiver type and firmware version in `1033` automatically. The documented OEM7 station-message pair is `1006` and `1033`.

### OEM7 ephemeris scheduling

The `ONTIME` log emits one satellite’s ephemeris per interval and cycles through satellites in numerical order. Use the corresponding `ASYNC` log with `ONCHANGED` to emit each new or updated ephemeris as soon as it is available. Both triggers emit the same RTCM message type.

```text
LOG RTCM1019 ONTIME 10
LOG RTCM1019ASYNC ONCHANGED
```

The two lines show the periodic and change-driven forms, respectively. For RTCM types `1019`, `1020`, `1042`, `1044`, `1045`, and `1046`, the native periodic/change-driven ID pairs are `893/2088`, `895/2089`, `2171/2170`, `2177/2176`, `2173/2172`, and `2175/2174`, respectively.

## Waypoint GPB conversion

### RTCM observations for GPB conversion

In Waypoint, use `1002` or `1004` for legacy GPS measurements and `1010` or `1012` for legacy GLONASS. For MSM input, use one of MSM4–MSM7 per constellation for GPS, GLONASS, Galileo, QZSS, and BeiDou, with the corresponding broadcast ephemerides recommended. (RTCM converter reference; source: `sources/rtcm3-novatel-rtcm-version3.md`)

### GPS week number in GPB conversion

The converter requires `1013` to extract the GPS week number from either legacy or MSM input. (RTCM converter reference; source: `sources/rtcm3-novatel-rtcm-version3.md`)

### GPB conversion options

In **Static/Kinematic Mode**, **Auto** detects the processing environment and marks the entire GPB file static or kinematic. **Perform pre-processing checks** scans for potential data issues and applies corrections after conversion. (RTCM converter options; source: `sources/rtcm3-novatel-rtcm-version3.md`)

## Qinertia import

### Direct RTCM import in Qinertia

Qinertia reads RTCM 3 directly for kinematic rover data and static base station or correction data, with MSM4, MSM5, and MSM7 observations for GPS, GLONASS, Galileo, QZSS, and BeiDou. Its documented ephemeris inputs are `1019`, `1020`, `1045`, and `1046`. (RTCM import reference; source: `sources/rtcm3-sbg-rtcm-reference.md`)

## Receivers covered by the correction-input support article

### Receiver correction delivery

The receivers covered by the support article accept RTCM through available interfaces such as Ethernet or USB. Use the built-in NTRIP client to pull corrections when the receiver has Internet access. (Receiver input reference; source: `sources/rtcm3-septentrio-rtcm3.md`)

### Receiver correction message coverage

The receiver input list includes MSM1–MSM7 for GPS, GLONASS, Galileo, SBAS, QZSS, and BeiDou. It also includes legacy observations and station data (`1001`–`1013`, `1033`), GLONASS biases (`1230`), GPS and GLONASS MAC correction differences (`1015`–`1017`, `1037`–`1039`), transformations and projections (`1021`–`1027`), text (`1029`), and broadcast ephemerides (`1019`, `1020`, `1042`, `1044`–`1046`). (Receiver message reference; source: `sources/rtcm3-septentrio-rtcm3.md`)
