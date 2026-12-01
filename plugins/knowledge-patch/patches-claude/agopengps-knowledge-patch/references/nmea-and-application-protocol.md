# NMEA and Application Protocol Boundaries

## Sentence dispatch and navigation inputs

### Active sentence dispatch in AgIO 6.8.5

For separate position and ground-speed updates, configure GGA and VTG using either of the listed talker IDs. RMC dispatch is disabled in this release, so RMC-only output will leave AgIO without navigation updates. [AgIO 6.8.5 NMEA parser](https://github.com/AgOpenGPS-Official/AgOpenGPS/blob/6.8.5/SourceCode/AgIO/Source/Forms/NMEA.Designer.cs)

- `$GPGGA` and `$GNGGA` for fixes, and `$GPVTG` and `$GNVTG` for ground course and speed.
- `$GPHDT` and `$GNHDT` for true heading, and `$GNTRA` and `$GPTRA` for attitude and heading.
- `$PAOGI`, `$PANDA`, `$KSXT`, and `$GPHPD` for compound navigation data.
- `$PSTI` subtypes `032`, `035`, and `036`, and `$PTNL` AVR.

### Position, speed, and heading inputs

AgIO reads latitude, longitude, fix quality, satellite count, HDOP, altitude, and differential-correction age from GGA. VTG supplies true course over ground and speed in km/h. For heading at standstill, use a configured source that supplies true heading or attitude, such as HDT from a heading system or a suitable dual-receiver or IMU compound sentence. [AgIO 6.8.5 NMEA parser](https://github.com/AgOpenGPS-Official/AgOpenGPS/blob/6.8.5/SourceCode/AgIO/Source/Forms/NMEA.Designer.cs)

### Checksum exception for `$KS`

AgIO 6.8.5 normally validates the NMEA XOR checksum. A sentence beginning with `$KS` can pass validation when the checksum-length check fails. [AgIO 6.8.5 NMEA parser](https://github.com/AgOpenGPS-Official/AgOpenGPS/blob/6.8.5/SourceCode/AgIO/Source/Forms/NMEA.Designer.cs)

## Decoded UDP navigation and capture

### Parsed navigation UDP packet

AgIO sends decoded navigation values to the local AgOpenGPS application using custom UDP PGN `0xD6` and can also send them to network modules when the corresponding option is enabled. A bridge should keep ASCII NMEA input, binary RTCM corrections routed to the receiver, and the decoded `0xD6` output distinct on their respective interfaces. [AgIO 6.8.5 NMEA parser](https://github.com/AgOpenGPS-Official/AgOpenGPS/blob/6.8.5/SourceCode/AgIO/Source/Forms/NMEA.Designer.cs) · [AgOpenGPS custom UDP framing](https://github.com/AgOpenGPS-Official/AgOpenGPS/blob/6.8.3/docs/pgn-protocol.md)

### Serial capture for intermittent navigation updates

AgIO's serial monitor can save incoming NMEA as `zAgIO_SerialMon_log.txt`. Compare timestamps with the `0xD6` UDP capture to see whether a fix or heading update reached both interfaces. [Serial monitor](https://docs.agopengps.com/software/08.-Serial-Monitor/) · [UDP monitor](https://docs.agopengps.com/software/07.-UDP-Monitor/)
