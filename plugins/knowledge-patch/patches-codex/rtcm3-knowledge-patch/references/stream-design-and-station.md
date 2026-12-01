# Stream design and station messages

## Reach-to-Reach correction output

Enable the required antenna reference point message 1006 at 0.1 Hz and keep GPS MSM4
(1074) at 1 Hz as the recommended minimum observation message. The full profile also
sends GLONASS MSM4 (1084), Galileo MSM4 (1094), BeiDou MSM4 (1124), and GLONASS
code-phase biases (1230) at 1 Hz.

## Legacy rover observation and station profiles

For a Reach base feeding a legacy third-party rover, the documented profile uses 1004
(GPS) and 1012 (GLONASS) at 1 Hz for legacy L1/L2 observations. It sends 1008 (antenna
descriptor and serial number) and 1033 (receiver and antenna descriptors) at 0.1 Hz.

The requested message set for an NTRIP stream feeding rovers without MSM4 support also
includes `1006` for the base antenna reference point, alongside the legacy observations
and station descriptors.

For a bandwidth-limited L1-only feed, use the extended L1 messages `1002` (GPS) and
`1010` (GLONASS) when the rover supports them. The more widely supported `1004` and
`1012` can also carry observations when only L1 is available.

## Serve legacy and MSM rover generations

Use separate mountpoints for legacy and MSM observations when serving both rover
generations. The caster’s PFAT Translate feature can convert between legacy
`1004`/`1012` and MSM in either direction starting with release 2-12.

## GLONASS biases and conditional omission

For full GLONASS interoperability, include a `1230` code-phase bias for every GLONASS
FDMA signal carried in the feed, whether its observations are legacy or MSM. The
receiver descriptors in `1033` can help a rover identify a calibration, and `1230`
supplies the biases explicitly.

A dual-frequency, dual-constellation base–rover pair was reported to work with a base
that lacked RTCM `1230` output. Before omitting `1230` on a bandwidth-limited link,
verify RTK operation with GLONASS on the intended base–rover pair.

## OEM7 antenna coordinates and descriptors

Use `THISANTENNAPCO` or `THISANTENNATYPE` to set phase-center offsets for the ARP
coordinates in `1005` and `1006`. With offsets unset, both messages report the
coordinates set by `FIX`.

The firmware always writes zero for the `1006` antenna height and null for the `1008`
antenna serial number. It fills in the receiver type and firmware version in `1033`
automatically. The documented OEM7 station-message pair is `1006` and `1033`.

## Message inventories and repeat intervals

RTCM `1013` advertises which message types the stream sends, their repeat intervals, and
the current leap-second count. In an NTRIP `STR` format-details field such as
`1004(1),1005(10),1012(1)`, the optional parenthesized values are repeat intervals in
seconds.
