# Ntrip and IGS real-time publication

## Station publication

### IGS station uploads

The IGS station guidelines target 1 Hz observations with less than two seconds of latency to at least one broadcaster. Prefer sending RTCM 3.x via NTRIP to two broadcasters. With a single upstream, use the nearest global or regional broadcaster. A station can also serve its stream from its own local caster. Arrange submission with the broadcaster after station acceptance and specify whether the receiver or external software generates the stream. Prefer native receiver output. The global broadcaster supplies the caster address, NTRIP version, TLS requirement, and upload credentials for NTRIP 2.0 and later. (IGS broadcaster and station guidelines; source: `sources/rtcm3-igs-rtcm-broadcasters.md`)

### IGS observation and ephemeris profile

Prefer MSM7 for each tracked system and use MSM4 or MSM5 when bandwidth is limited. The IGS message table calls for legacy GPS `1004` when `1077` is unavailable and GLONASS `1012` when `1087` is unavailable. For an MSM feed, include applicable broadcast ephemerides alongside the observations and station metadata.

- GPS and GLONASS ephemerides use `1019` and `1020`.
- QZSS and Galileo F/NAV ephemerides use `1044` and `1045`.
- RTCM 3.3 adds the listed NavIC, BeiDou, and Galileo I/NAV ephemerides `1041`, `1042`, and `1046`, respectively. NavIC MSM `1131`–`1137` also requires RTCM 3.3.

### IGS antenna coordinates and station metadata

Use `1005` or preferably `1006` for the antenna reference point coordinates, and `1007` or preferably `1008` for the antenna and radome descriptor. Include `1033` receiver and antenna descriptors in the applicable profile. Use a 60-second metadata interval and match the receiver, antenna, radome, and antenna height to the IGS site log. Prefer the latest IGS solution for the antenna reference point coordinates.

Leave antenna phase-center corrections unapplied to the streamed code and phase observations. For observations that already have that correction applied, the guide describes setting the antenna type to `NULLANTENNA` in `1007` or `1008`.

## Mountpoint identity

### IGS station mountpoint names

Use the ten-character `SSSSMRCCCF` form. `SSSS` is the four-character station code, `M` is the marker digit, `R` is the receiver digit, `CCC` is the three-letter ISO country code, and `F` is the format digit. Publish the most complete RTCM 3 stream with suffix `0`, for example `POTS00DEU0`. Keep the mountpoint identical across broadcasters and use it to identify the same feed when switching casters.

### IGS product mountpoint names

Use `TTTTXXAAAF`, where `TTTT` is the four-character stream type, `XX` is the two-digit solution ID, `AAA` is the three-letter agency code, and `F` is `0` for RTCM 3 or `1` for IGS SSR. Format digits `2`–`9` are reserved. For example, `SSRC00DLR1` denotes solution `00` from `DLR` in IGS SSR format, with orbits referred to the satellite center of mass.

- `SSRA` denotes orbits referenced to the satellite antenna phase center and `SSRC` denotes center-of-mass orbits. Both streams can also carry clocks, differential code biases, atmospheric corrections, and fractional cycle biases.
- `DCBS` carries differential code biases only, `IONO` carries ionospheric corrections, `TROP` carries tropospheric corrections, and `BCEP` carries broadcast ephemerides.

## Broadcaster operation and sourcetables

### IGS global relay operation

Publish all official IGS real-time products at each global broadcaster, relay station and product streams unchanged, and provide user access free of charge. Pull missing direct feeds from another global or regional broadcaster, favoring a short path close to the source. Keep a hot or cold local standby and synchronize stream availability with the other broadcasters.

### IGS sourcetable records

Publish `CAS` (caster), `NET` (network), and `STR` (stream) records and fill every field in the IGS sourcetable. Each sample line below illustrates one record. Number fields from 1, including the record tag.

```text
CAS;caster.example;2101;Demo;Demo;0;DEU;52.38;13.07;0.0.0.0;0;Primary
NET;IGS;Demo;N;N;https://caster.example/;https://caster.example/rinex-skeletons/;https://caster.example/register;Real-time stations
STR;POTS00DEU0;Potsdam;RTCM 3.3;1006(60),1008(60),1019(10),1033(60),1077(1);2;GPS;IGS;DEU;52.38;13.07;0;0;ReceiverModel;none;N;N;2400;Station operator
```

- Include the serving caster's own `CAS` record. Global casters should also advertise other IGS global casters and `rtcm-ntrip.org`. Prefer a hostname in field 2. Use `0.0.0.0` and `0` in fields 10 and 11 to indicate that no fallback caster is configured.
- Provide a `NET` record for every network named by `STR` field 8. Use `IGS` for accepted stations and `PROPOSED` for proposed stations. Set `NET` field 7 (`web-str`) to a valid directory of IGS station RINEX skeleton files.
- Make `STR` field 5 exactly match the emitted message types and update periods, consistently across broadcasters. Take latitude and longitude in fields 10 and 11 from the station log, and use the exact receiver name and type from the log for an observation stream's field 14 (`generator`).
- `CAS` field 6 describes whether the caster can accept client NMEA position messages. `STR` field 12 tells the client whether this stream requires them (`1` send, `0` omit). `STR` field 13 uses `0` for a single base and `1` for a network solution.
- In `STR` field 19 (`misc`), identify a pulled feed by its upstream host or IP address, original mountpoint, and pull count in brackets. For a pushed feed, give the uploading organization's name.
