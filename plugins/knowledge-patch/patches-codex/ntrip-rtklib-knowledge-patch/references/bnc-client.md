# BNC Client and Correction Services

## Installation and active job configuration

### BNC 2.13 packages and Qt requirements

The download index lists 2.13.6 for Windows and the shared Linux builds, including Debian 12, Raspberry Pi OS Bookworm, openSUSE 15, and separate EL8 and EL9 downloads. The macOS package listed there is 2.13.1. Linux shared binaries need Qt 5. For a Linux source build, install the Qt 5 development tools and OpenSSL dependencies, then run `qmake bnc.pro` and `make`. OpenStreetMap track maps require a shared Qt build with Qt WebEngine Widgets and internet access, including during offline RINEX processing.

### Headless configuration and CLI overrides

The default Unix configuration is `~/.config/BKG/BNC.bnc`. Use `--nw --conf job.bnc` for a background job or `--conf /dev/null` on Unix to start from built-in defaults. Repeat `--key name value` to override settings for the run, prefix PPP keys with `PPP/`, and quote values containing spaces or list separators. BNC checkboxes use `2` for enabled and `0` for disabled.

```sh
bnc --nw --conf job.bnc --key rnxAppend 2 --key PPP/minObs 5
```

### Live configuration reload

GUI fields and the disk file are separate from the active job. **Reread & Save Configuration** applies supported GUI edits and saves them. In online headless mode, set `onTheFlyInterval` in the configuration, for example `1 min`, to reread `mountPoints`, `outWait`, `outSampl`, and `outFile` at the interval boundary without restarting unrelated streams.

### Windows serial ports above COM9

*BNC; 2026-07-ntrip-rtklib-release-notes.*

BNC 2.13.7 supports higher-numbered Windows serial ports such as `COM11` and `COM17`.

## Stream connections, authentication, and recovery

### Stream transports and mountpoint syntax

In `mountPoints`, each caster entry is `//user:password@host:port/mount decoder country latitude longitude nmea transport`, with semicolons between entries. BNC uses `1` for Rev1 TCP, `2` for Rev2 TCP, `2s` for Rev2 TLS, `R` for Rev2 RTSP/RTP, and `U` for Rev2 UDP. Its direct-input selectors are `N` for TCP, `UN` for a local UDP port, and `S` for serial. **Get Table** displays the `STR` rows of the sourcetable, so retrieve the full table separately to inspect its `NET` records.

```sh
bnc --nw --conf /dev/null \
  --key mountPoints '//user:pass@caster.example:443/BRUX00BEL0 RTCM_3.3 BEL 50.80 4.36 no 2s'
```

### Proxy and TLS certificate lookup

An empty proxy setting makes BNC try the system proxy. `sslCaCertPath` points to a directory of `.crt` and `.pem` files used for peer validation, including HTTPS skeleton downloads. For mutual TLS, `sslClientCertPath` points to a directory with a certificate named `<hostname>.<port>.crt` and an unencrypted private key named `<hostname>.<port>.key`. Use the bare host name, for example `caster.example.443.key`.

### Decoder overrides and raw forwarding

BNC picks a decoder from the sourcetable's format fields. Edit the stream's decoder when those fields are wrong. The Streams canvas accepts `RTCM_2.x`, `RTCM_3.x`, and `RTNET`, while direct-input dialogs label the first two `RTCM_2` and `RTCM_3`. Set `miscMount` and `miscPort` to forward unmodified input on a local TCP port. `ZERO` bypasses decoding, and `ZERO2FILE` additionally saves the stream as `<mountpoint>_YYMMDD`.

### Serial VRS feedback

For `serialMountPoint`, set `serialAutoNMEA` to `Auto` to forward the rover's GGA sentences upstream and optionally save them with `serialFileNMEA`. `Manual GPGGA` and `Manual GNGGA` use the stream's latitude and longitude and `serialHeightNMEA` in meters above mean sea level. The stream must have `nmea=yes`, and `serialHeightNMEASampling=0` sends one initial GGA. BNC records its configured VRS latitude and longitude in an `NMEA` comment in the generated RINEX header.

### Stream outages and diagnostic logs

BNC reconnects after more than 20 seconds without bytes, with retry delays doubling from 1 second to 256 seconds. Set `adviseObsRate` to enable outage and corruption advisories. `adviseFail` and `adviseReco` are continuous-condition thresholds in minutes, defaulting to 15 and 5, with `0` reporting immediately. The `adviseScript` examples pass the mountpoint and `Begin_Outage`, `End_Outage`, `Begin_Corrupted`, or `End_Corrupted` as the first two arguments, followed by timestamps.

Set `miscMount` to a mountpoint or `ALL` when using `miscScanRTCM=2` for message numbers, antenna metadata, and RTCM 3 observation types, or `miscIntr` for latency and gap statistics. Synchronize the host clock for latency measurements. General log filenames gain `_YYMMDD`. The GUI Log tab uses UTC and the general disk log uses GPS time.

### NTRIP Version 2 outage recovery

*BNC; 2026-07-ntrip-rtklib-release-notes.*

BNC 2.13.7 adds a timeout that allows reconnection after an outage on NTRIP Version 2 (`2`) and Version 2 over TLS (`2s`) streams.

### Restart behavior and raw replay

By default, BNC overwrites same-named output files at startup. `rnxAppend=2` applies append mode to all file types. `rawOutFile` creates one daily multiplexed recording with a GPS reception timestamp, mountpoint, decoder format, and byte count before each payload. `--file` replays that recording with the selected job configuration and implies `--nw`.

```sh
bnc --nw --conf job.bnc --key rawOutFile /data/bnc/raw.output
bnc --conf job.bnc --file /data/bnc/raw.output_261201
```

## RINEX conversion, skeletons, and quality control

### RTCM to RINEX conversion limits

RTCM 3 messages `1001`, `1003`, `1009`, and `1011` with unresolved range ambiguities produce invalid RINEX ranges modulo 299792.458 m. GLONASS MSM4 `1084` needs channel metadata from `1020` or MSM5/MSM7, which BNC can receive on an additional stream. With RTCM 2, BNC handles `18/19` or `20/21` with station metadata in `3/22`. The `20/21` correction path also requires broadcast ephemeris such as RTCM 3 `1019` and `1020`.

### RINEX observation file rotation

Point `rnxPath` to an existing directory. `rnxIntr` defaults to one day and zero sampling keeps every received epoch. RINEX 3 is the observation default, and `rnxVersion=4` selects RINEX 4. BNC derives station identifiers from the mountpoint, using nine characters for the long-name format and four for RINEX 2. RINEX 3 observation headers are marked mixed even for single-system files. `rnxScript` receives the output file path as its first argument at interval close or, if a stream outage prevents that, on reconnection.

```sh
bnc --nw --conf streams.bnc --key rnxPath /data/rinex \
  --key rnxIntr '15 min' --key rnxSampl '1 sec' --key rnxVersion 4
```

### RINEX observation skeletons

BNC looks for public skeletons at startup and daily at midnight using field 7 of the caster's `NET` record. A matching local skeleton takes precedence. Set `rnxSkelPath` to the local directory or use the observation output directory by default. With `rnxSkel=skl`, a RINEX 3/4 mountpoint `BRUX00BEL0` uses `BRUX00BEL.skl`, and RINEX 2 uses the four-character `BRUX.skl`. Include the observation type records for the intended signals and omit `TIME OF FIRST OBS`. Without a skeleton BNC uses default header information and a limited signal set, or skips the affected stream entirely with `rnxOnlyWithSKL=2`.

### RINEX 2 output from newer skeletons

*BNC; 2026-07-ntrip-rtklib-release-notes.*

BNC can write RINEX 2 using a RINEX 3 or 4 `.skl` file. For RINEX 3 or 4 output with a skeleton, use a skeleton in the target format.

### RINEX version conversion and navigation output

`rnxV2Priority` and `reqcV2Priority` choose which tracking attribute survives conversion to RINEX 2. For example, `G:12&PWCSLX G:5&IQX` assigns a descending priority per GPS band group. In a priority list, `_` matches a missing attribute and `?` allows a remaining signal as a fallback. RTCM 2 and RINEX 2 inputs can lack tracking attributes needed for valid RINEX 3/4 observations.

Navigation output has its own `ephVersion` setting. It defaults to RINEX 3.05, with `2` selecting 2.11 and `4` selecting 4.x. The setting affects both the files in an existing `ephPath` directory and the ASCII loopback feed on `ephOutPort`. Supply RTCM 3 navigation messages, including Galileo `1046` I/NAV for the documented navigation workflow.

### QZSS L1C/B signal mapping

*BNC; 2026-07-ntrip-rtklib-release-notes.*

BNC 2.13.7 maps QZSS L1C/B to RINEX signal code `1E`.

### End-of-epoch comments in RINEX observations

*BNC; 2026-07-ntrip-rtklib-release-notes.*

BNC labels the `END OF EPOCH` entry in RINEX observation files as `COMMENT`.

### Batch RINEX editing and QC

`reqcObsFile` and `reqcNavFile` accept comma-delimited paths or quoted patterns expanded by BNC. Concatenation reconciles changing observation headers into one set of types. `reqcUseObsTypes` accepts entries such as `G:L1C` for a specific tracking mode or `G:L1` for all L1 phase modes. A `reqcNewMarkerName` alone replaces every marker name, while adding `reqcOldMarkerName` limits the replacement to matching names. `reqcComment` accepts literal `\n` to add multiple header comments.

```sh
bnc --nw --conf /dev/null --key reqcAction Edit/Concatenate \
  --key reqcObsFile 'Input/BRUX00BEL_S_2021125*_15M_01S_MO.rnx' \
  --key reqcOutObsFile Output/hourly.rnx --key reqcRnxVersion 3 \
  --key reqcSampling '30 sec' --key reqcUseObsTypes 'G:C1C G:L1'
```

For `Analyze`, pair observation and navigation files. `reqcSkyPlotSignals 'G:1C&5X E:1&7'` selects bands with optional tracking attributes. An empty signal string restores the built-in selection. `reqcLogSummaryOnly=2` limits the report and `reqcPlotDir` selects PNG output. Plotting in Linux batch mode still needs graphics support, for example Xvfb with `-display :1` or the documented `--platform offscreen` invocation.

### RINEX Editing & QC elevation cutoff

*BNC; 2026-07-ntrip-rtklib-release-notes.*

Set **Minimum Elevation** in **RINEX Editing & QC** to apply an elevation cutoff in that workflow.

### SP3 comparison

Set `sp3CompFile` to two comma-separated paths and `sp3CompOutLogFile` to the report path. For example, `sp3CompExclude=G04,G31,R` excludes two GPS satellites and all GLONASS satellites. BNC compares only coincident epochs, adjusts clock differences for radial orbit differences, and removes common epoch offsets and per-satellite offsets before reporting clock RMS.

## ASCII observations and broadcast correction feeds

### ASCII observation feeds

`outPort` serves synchronized ASCII observations on loopback, and `outFile` saves the same format. `outWait` defaults to five seconds and late observations are dropped from the synchronized feed while remaining eligible for RINEX output. Use `outSampl` for the feed cadence. Synchronized blocks begin with `> <GPS-week> <seconds-of-week>` and end with a blank line. `outUPort` forwards observations immediately per stream, with GPS week and seconds of week between the mountpoint and satellite in each row. Phase values are followed by a slip counter, and optional `T` observations carry lock time in seconds.

### BNC ASCII broadcast corrections

Set `corrPath` to an existing directory for rotated `.ssr` files or `corrPort` for the same format on loopback. `corrIntr` defaults to one day. The format is used as input for offline PPP. Each `>` header carries `ORBIT`, `CLOCK`, `CODE_BIAS`, `PHASE_BIAS`, or `VTEC`, a GPS calendar timestamp, an update interval code, a record count, and the source mountpoint. For this orbit block the code `2` means five seconds. The satellite row contains broadcast ephemeris IOD, radial/along-track/cross-track offsets in meters, and rates in mm/s.

```text
> ORBIT 2022 10 01 23 59 45.0 2 1 SSRA00CNE1
G01 93 -0.1588 -0.8664 -0.0600 0.2210 -0.1200 -0.0400
```

### SSR orbit and clock extrapolation

*BNC; 2026-07-ntrip-rtklib-release-notes.*

BNC uses each SSR orbit or clock correction’s declared update interval to limit how far it extrapolates that correction.

## PPP station setup, estimation, and output

### PPP correction sources and SPP fallback

Set `PPP/dataSource` to `Real-Time Streams` for configured observations, broadcast ephemeris, and APC-referenced RTCM-SSR or IGS-SSR orbit and clock corrections. Add a dedicated ephemeris stream when the receiver omits those messages or sends them infrequently. `PPP/biasMount` and `PPP/ionoMount` can select separate SSR feeds. Leaving them empty uses biases and VTEC from the corrections stream when present.

For `RINEX Files`, set `PPP/rinexObs` and `PPP/rinexNav` to RINEX 2, 3, or 4 inputs and use BNC's ASCII files for `PPP/corrFile`, `PPP/biasFile`, and `PPP/ionoFile`. An empty corrections selection in either mode gives single-point positioning. A change in the incoming IOD SSR resets all PPP ambiguities.

### PPP station table and tracking priorities

`PPP/staTable` selects which stations get solutions. Its semicolon-delimited rows carry the station ID, three North/East/Up sigmas, three North/East/Up process noise values, troposphere sigma and noise, local NMEA port, and signal priorities. The station is the observation mountpoint in real time or the station ID from the RINEX filename in file mode. The station priorities select bands and tracking attributes, with the documented default `G:12&CWPSLX R:12&CP E:1&CBX E:5&QIX C:26&IQX`.

```sh
bnc --nw --conf ppp.bnc \
  --key PPP/staTable 'WTZR00DEU0,100,100,100,100,100,100,0.1,3e-6,7777,G:12&W R:12&P E:1&C E:5&Q C:26&I'
```

### PPP coordinates and antenna calibration

In `PPP/crdFile`, key each row by the live mountpoint or the first four characters of a RINEX 2 observation filename or first nine of RINEX 3/4. The remaining fields are marker XYZ, antenna North/East/Up eccentricities in meters, the 20-character ANTEX antenna and radome field, and receiver type. Use zero XYZ for an unknown or mobile position. `PPP/antexFile` and a matching antenna field enable phase-center corrections, and antenna eccentricities refer the solution to the marker. `PPP/blqFile` supplies ocean loading coefficients.

```text
WTZR00DEU0 4075580.27823 931854.08861 4801568.30495 0.0000 0.0000 0.0710 LEIAR25.R3      LEIT LEICA GR25
```

### PPP observation modes and timing

The constellation keys `PPP/lcGPS`, `PPP/lcGLONASS`, `PPP/lcGalileo`, and `PPP/lcBDS` take `Pi&Li` for dual-frequency uncombined code and phase or `P3&L3` for their ionosphere-free combination. Use `P1&L1` for single-frequency code and phase, `no` to disable a constellation, or explicit bands such as `P125&L125` for GPS. Ionosphere pseudo-observations require an uncombined solution and SSR VTEC. Code and phase elevation weighting are separately enabled and both default to equal weighting. The minimum observation count and elevation default to four and zero degrees.

`PPP/corrWaitTime=0` processes with the latest available clock corrections. A positive value buffers epochs until corrections within that age in seconds are available. `PPP/seedingTime` constrains the solution to the known stationary coordinate for that many seconds at startup. After a solution gap longer than 60 seconds, it constrains the solution to the last estimated position for the same duration.

### PPP ambiguity resolution controls

BNC enables PPP-AR by constellation through `PPP/arGPS`, `PPP/arGalileo`, and `PPP/arBDS`. `PPP/arMinNumEpo` gates eligibility by the number of epochs each ambiguity has been observed, and `PPP/arMinNumSat` gates the search by the tracked count per constellation. Positive `PPP/arMaxFrac` and `PPP/arMaxSig` bound the absolute fractional part and sigma of the BIE estimate. `PPP/arUseYaw=2` uses yaw from the SSR phase-bias message in place of the standard attitude model.

```sh
bnc --nw --conf ppp-ar.bnc --key PPP/arGPS 2 \
  --key PPP/arMinNumEpo 20 --key PPP/arMinNumSat 5 --key PPP/arUseYaw 2
```

### PPP solution files and SINEX troposphere output

`PPP/logPath` writes one daily `.ppp` file per station with residuals and ambiguity status, and `PPP/nmeaPath` writes daily GPGGA/GPRMC files in the same format as the station NMEA port. For SINEX TRO, use an existing output directory, supply a receiver type in the coordinates file, and set the file interval, sampling, three-character analysis-center code, and one-character solution ID.

```sh
bnc --nw --conf ppp.bnc --key PPP/snxtroPath /data/tro \
  --key PPP/snxtroIntr '1 hour' --key PPP/snxtroSampl '10 sec' \
  --key PPP/snxtroAc ACX --key PPP/snxtroSolId 1
```

## Combining, generating, and uploading corrections

### Combining corrections and checking the result in PPP

**Combine Corrections** takes APC-referenced streams and live RTCM 3 broadcast ephemeris. It combines satellite clocks while copying orbits from one input, with failover when that source drops out. A weight factor above `1` enlarges the clock sigma and reduces the input's contribution. `cmbMethodFilter` selects `Single-Epoch` or `Filter`. The clock residual and orbit displacement limits are in meters, and epochs arriving more than one `cmbSampl` interval late are discarded. `PPP/corrMount INTERNAL` feeds combined corrections directly into a configured PPP solution.

```sh
bnc --nw --conf combination.bnc --key cmbStreams 'SSR_A ACA 1.0;SSR_B ACB 2.0' \
  --key cmbMethodFilter Filter --key cmbSampl '10 sec' --key PPP/corrMount INTERNAL
```

### RTNET input for generating SSR

**Upload Corrections** can take precise IGS20 ECEF orbits and clocks from a TCP input with decoder `RTNET`, together with a separate broadcast ephemeris stream. Send epochs at intervals of at most 15 seconds to avoid stream timeouts. A record begins with the satellite ID followed by counted fields such as `APC`, `CoM`, `Vel`, `Clk`, and `ClkSig`, with `ClkSig` required for Clock RINEX. Epochs end with `EOE`.

```text
* 2022 11 25 22 04 05.000
G01 Clk 2 73898.6410 -0.00164097340 ClkSig 2 0.0024 0.00021199856 CoM 3 -3022799.7396 -14423300.4562 -22402573.0244 Vel 3 2691.3388 -619.5739 69.3300 APC 3 -3022799.9547 -14423299.6874 -22402571.6928 CodeBias 3 1C -2.6653 1W -3.0640 2W -5.0462
EOE
```

### SSR upload sampling, frame, and continuity

Upload rows can select `IGS-SSR` or `RTCM-SSR` and target IGS20, ETRF2000, GDA2020, SIRGAS2000, DREF91, or a custom Helmert transform. Corrections default to APC and the **Center of Mass** checkbox selects CoM. The upload waits 60 seconds after receiving a new broadcast ephemeris before referencing it. `uploadSamplRtcmEphCorr` set to `0 sec` generates combined orbit/clock messages. A positive orbit interval sends separate messages, with clocks following the input cadence and code biases following the orbit cadence. Configure PID for the provider, SID for the solution, and a new IOD SSR when the generating configuration changes in a way that affects rovers.

### Clock files and the Center of Mass setting

*BNC; 2026-07-ntrip-rtklib-release-notes.*

In **Upload Corrections**, the **Center of Mass** checkbox applies only to the uploaded SSR broadcast correction stream. SP3 and Clock RINEX clock values are the same in either checkbox state.

### SP3, Clock RINEX, and SINEX Bias from streamed corrections

To produce SP3 or Clock RINEX without uploading, pull a single correction stream plus broadcast ephemeris, enter that stream in **Combine Corrections**, and set the desired file paths in **Upload Corrections**. Leave out a second correction feed even if it is a backup copy. Supply ANTEX for CoM SP3 output. Without it, the written positions refer to APC. `${V3PROD}` in an output path expands to `YYYYDDDHHMM_LEN_SMP_CNT`, as in `/data/ACX0MGXRTS${V3PROD}.SP3`. The same panel supports `.CLK` and `.BIA` outputs. An interval of zero for file sampling stores all available samples. SP3 may contain epoch headers without position/clock rows during an outage, and the first header's epoch count may need correction before use by strict readers.

### Satellite attitude for SP3 output

*BNC; 2026-07-ntrip-rtklib-release-notes.*

Select the attitude model BNC uses to convert antenna phase center (APC) corrections to center-of-mass (CoM) positions for SP3. Choose **Computed** (default) to model GPS noon and midnight turns, GLONASS yaw-fixed mode, and Galileo and BeiDou orbit-normal mode switching, **Nominal** for continuous Sun pointing, or **SSR** to use yaw from the SSR phase-bias message when available for the satellite and epoch.

### Ephemeris and raw stream uploads

`uploadEphMountpointsOut` takes semicolon-delimited `host,port,mount,version,user,password,systems` rows. `uploadSamplRtcmEph` defaults to a full ephemeris set every five seconds. `uploadRawMountpointsOut` instead takes `sourceMount,host,port,mount,version,user,password` rows and forwards input bytes unchanged. For example, the following relays a mountpoint already defined in `streams.bnc`.

```sh
bnc --nw --conf streams.bnc \
  --key uploadRawMountpointsOut 'BRUX00BEL0,caster.example,443,BRUX_RELAY,2s,user,pass'
```
