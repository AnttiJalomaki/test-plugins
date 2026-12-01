# Stream design and station messages

## Correction-preset changes

### RTCMV3 preset adds Type 1230

The OEM 7.09.05 release notes list `RTCM1230` as an addition to the `GENERATERTKCORRECTIONS` command's preconfigured `RTCMV3` message sets. If a custom configuration already logs `RTCM1230`, check the output for duplicate messages after enabling the preset. (Firmware release notes; source: `sources/_index-novatel-oem7-70905-rtcm-change.md`)

## Reach base observation profiles

### Reach-to-Reach correction output

Enable the required antenna reference point message 1006 at 0.1 Hz and keep GPS MSM4 (1074) at 1 Hz as the recommended minimum observation message. The full profile also sends GLONASS MSM4 (1084), Galileo MSM4 (1094), BeiDou MSM4 (1124), and GLONASS code-phase biases (1230) at 1 Hz.

### Correction output for legacy third-party rovers

For a Reach base feeding a legacy third-party rover, the documented profile uses 1004 (GPS) and 1012 (GLONASS) at 1 Hz for legacy L1/L2 observations. It sends 1008 (antenna descriptor and serial number) and 1033 (receiver and antenna descriptors) at 0.1 Hz.

### Base position in legacy NTRIP streams

The requested message set for an NTRIP stream feeding rovers without MSM4 support also includes `1006` for the base antenna reference point, alongside the legacy observations and station descriptors.

## Legacy bandwidth and mountpoint compatibility

### L1-only observations in legacy streams

For a bandwidth-limited L1-only feed, use the extended L1 messages `1002` (GPS) and `1010` (GLONASS) when the rover supports them. The more widely supported `1004` and `1012` can also carry observations when only L1 is available.

### Legacy and MSM stream compatibility

Use separate mountpoints for legacy and MSM observations when serving both rover generations. The caster’s PFAT Translate feature can convert between legacy `1004`/`1012` and MSM in either direction starting with release 2-12.

## GLONASS bias interoperability

### GLONASS bias coverage

For full GLONASS interoperability, include a `1230` code-phase bias for every GLONASS FDMA signal carried in the feed, whether its observations are legacy or MSM. The receiver descriptors in `1033` can help a rover identify a calibration, and `1230` supplies the biases explicitly.

### When a correction stream can omit 1230

A dual-frequency, dual-constellation base–rover pair was reported to work with a base that lacked RTCM `1230` output. Before omitting `1230` on a bandwidth-limited link, verify RTK operation with GLONASS on the intended base–rover pair.
