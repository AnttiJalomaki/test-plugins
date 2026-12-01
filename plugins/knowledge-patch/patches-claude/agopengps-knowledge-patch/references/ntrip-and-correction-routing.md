# NTRIP and Correction Routing

## AgIO caster connection and position reporting

### Mountpoint selection in AgIO

Use **Verify** to test whether AgIO can reach the caster at the configured host and TCP port. Use **Get Source Table** to list the caster's mountpoints, then select the entry for the correction stream the rover needs. [AgOpenGPS RTK setup](https://docs.agopengps.com/software/06.-RTK-Setup/)

### AgIO 6.8.5 request modes

AgIO 6.8.5 sends `GET /<mountpoint>` using HTTP/1.0 or HTTP/1.1 according to its configured mode, with optional HTTP Basic authorization. Test HTTP/1.1 mode against the intended caster to confirm support for any NTRIP v2 features it requires. [AgIO 6.8.5 NTRIP implementation](https://github.com/AgOpenGPS-Official/AgOpenGPS/blob/6.8.5/SourceCode/AgIO/Source/Forms/NTRIPComm.Designer.cs)

### Outbound GGA position and interval

AgIO generates periodic GGA for the caster from either a manually entered fixed position or the live receiver position. An interval of `0` disables periodic GGA, and a position-dependent mountpoint may send no corrections or select unsuitable corrections if the reported position is missing or stale. [AgOpenGPS RTK setup](https://docs.agopengps.com/software/06.-RTK-Setup/) · [AgIO 6.8.5 NTRIP implementation](https://github.com/AgOpenGPS-Official/AgOpenGPS/blob/6.8.5/SourceCode/AgIO/Source/Forms/NTRIPComm.Designer.cs)

## Correction input, output, and inspection

### RTCM correction outputs

AgIO's RTK page can forward corrections through serial, UDP, or both. For an All-In-One Teensy installation, the setup guide lists UDP port `2233` as the usual correction destination. [AgOpenGPS RTK setup](https://docs.agopengps.com/software/06.-RTK-Setup/)

### Serial NTRIP input

Use **Serial NTRIP** to take RTCM from a selected COM port for onward routing through the serial or UDP correction outputs. [AgOpenGPS RTK setup](https://docs.agopengps.com/software/06.-RTK-Setup/)

### RTCM message inspection

Use AgIO's built-in sentence grouping as a first pass. For message-level verification, inspect a capture with a dedicated RTCM decoder. [AgOpenGPS RTK setup](https://docs.agopengps.com/software/06.-RTK-Setup/)

## AgOpen Ntripcaster deployment

### AgOpen Ntripcaster deployment

AgOpen Ntripcaster runs separately from AgIO, with an ASP.NET backend, PostgreSQL storage, and a React/TypeScript interface for managing mountpoints, users, groups, and permissions. Its documented NTRIP listener uses TCP port `2101`. [AgOpenNtripCaster repository](https://github.com/AgOpenGPS-Official/AgOpenNtripCaster)

### Caster revision and source uploads

Pin a commit or deployment image because the repository has no published release series in this snapshot. The README shows legacy `SOURCE` syntax for uploads from the base, so verify that the intended base sender works with the pinned caster revision. [AgOpenNtripCaster repository](https://github.com/AgOpenGPS-Official/AgOpenNtripCaster)
