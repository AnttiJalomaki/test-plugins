# RTKLIB Core, APIs, and Patch-Level Support

## C integration and Python observation pairing

### C API version boundaries (RTKLIB 2.4.1)

Check `src/rtklib.h` and the matching function comments before porting calls across 2.4.1, since Appendix C is a function index and flags several changed interfaces, including `readrnx()`, `readrnxt()`, `satpos()`, `satposs()`, `decode_frame()`, `strsvrstart()`, `rtksvrstart()`, and `rtksvrostat()`. The index marks `readtec()` and `iontec()` in `ionex.c` as additions for loading a TEC grid and using it for ionospheric correction.

### Streamed RINEX input in C (RTKLIB 2.4.2)

The RINEX control API in `rinex.c` adds `init_rnxctr()`, `open_rnxctr()`, `input_rnxctr()`, and `free_rnxctr()` for sequential RINEX input through a control object.

### Stream conversion in C (RTKLIB 2.4.2)

`streamsvr.c` adds `strconvnew()` and `strconvfree()` for stream converter lifetime management. Use the 2.4.2 declaration of `strsvrstart()` when integrating a converter, since the stream server start interface changed in this release.

### GNSS downloader API (RTKLIB 2.4.2)

In `download.c`, use `dl_readurls()` and `dl_readstas()` to load URL and station lists, `dl_test()` to check for existing local files, and `dl_exec()` to run the downloads.

### RINEX decoding and epoch pairing in rtklib-py

In `rinex.py`, use `rnx_decode` with `decode_nav()` for navigation and `decode_obsh()` and `decode_obs()` for observations, and use `next_obs()` to pair rover and base epochs with different sampling rates. In `rtkcmn.py`, `Obs` exposes the epoch and satellite IDs as `t` and `sat`, with measurements in `P`, `L`, `D`, and `S` for pseudorange, phase, Doppler, and signal strength, while `Nav` separates `eph` from GLONASS `geph` and stores ionosphere parameters in `ion`. [RINEX decoder](https://github.com/rtklibexplorer/rtklib-py/blob/5d8968d8/src/rinex.py#L194-L371) · [Data structures](https://github.com/rtklibexplorer/rtklib-py/blob/5d8968d8/src/rtkcmn.py#L142-L272)

## Format capabilities and RTCM standards

### Format limits in upstream 2.4.2

The upstream 2.4.2 overview lists RINEX through 3.02 for observations and navigation, plus 3.02 for clocks. In the corresponding toolset, NMEA 0183 is a solution output format, BINEX has partial input support, and SP3-c, IONEX, and EMS 2.0 are input formats. [Upstream format list](https://www.rtklib.com/) · [Format directions](https://wiki.openstreetmap.org/wiki/RTKLIB#Supported_file_formats)

### Unsupported RTCM network and transformation messages

The 2.4.2-era tools lack decoding for RTCM 3 network RTK messages `1014`–`1017` and coordinate transformation messages `1021`–`1027`, which carry datum transforms, residual grids, and projections. Account for these gaps when choosing a network correction stream or a coordinate transformation workflow. [RTCM limits](https://wiki.openstreetmap.org/wiki/RTKLIB#Missing_features)

### CONVBIN 2.4.1 RTCM message coverage

For legacy recordings, the documented conversion set is RTCM 2 types `1,3,9,14,16,17,18,19,22` and RTCM 3 types `1002,1004,1005,1006,1010,1012,1019,1020`. Check that a recording carries supported observation messages before relying on it to produce a RINEX observation file.

### RTCM observation encoding and decoding (RTKLIB 2.4.2)

The stock RTCM 3 decoder accepts MSM4–MSM7, while MSM1–MSM3 and legacy compact messages `1001`, `1003`, `1009`, and `1011` are encode-only. RTCM 2 types `1` and `9` are read-only and unavailable as positioning corrections.

### RTCM SSR message families (RTKLIB 2.4.2)

For orbit, clock, code bias, combined orbit and clock, URA, and high-rate clock corrections, Appendix D lists GPS `1057–1062`, GLONASS `1063–1068`, Galileo `1240–1245`, and QZSS `1246–1251` in that order. The Galileo and QZSS IDs are the draft assignments documented for 2.4.2.

### RTCM 3 edition and proprietary message assignments

The listed Version 3 DGNSS specification is RTCM 10403.4 with Amendment 1, dated November 1, 2024. To identify a proprietary RTCM 3 message by number, look it up in the [Assigned Proprietary Message Types CSV (Table 3.6-1)](https://www.rtcm.org/assets/Standards/RTCM%20SC104%20-%20Version%203%20Proprietary%20Message%20Types.csv).

### SSR provider identifier registry

To identify the correction provider, look up the value of RTCM SSR field `DF414` in the [SSR Provider IDs CSV](https://www.rtcm.org/assets/Standards/RTCM%20SC104%20-%20Version%203%20SSR%20Provider%20IDs.csv).

### Interoperable RTK radio framing

RTCM 13500.1 specifies the radio layer for real-time DGNSS so RTK radios from different manufacturers can interoperate. When implementing the framing, use the [header generation example](https://www.rtcm.org/assets/Standards/HeaderGeneration13500.png) and the [payload generation example](https://www.rtcm.org/assets/Standards/PayloadGeneration13500.png).

## Receiver decoding, observation conversion, and satellite coverage

### F9P Galileo navigation in 2.4.3 b34

Conversion of F9P `UBX-RXM-SFRBX` logs can omit every Galileo ephemeris from RINEX NAV, and the same decoder affects RTKNAVI and RTKRCV. In `src/rcv/ublox.c`, change the E5b I/NAV length guard from `raw->len < 44 + off` to `raw->len < 40 + off` and rebuild the affected applications.

### High-rate BINEX epoch tags in 2.4.3 b34

RTKCONV and CONVBIN can write high-rate BINEX observation epochs 100 ns off in either direction, for example `00.0599999` for `00.0600000`. In `src/rcv/binex.c`, apply the whole-minute and fractional-second offsets separately and rebuild.

```c
raw->time = timeadd(epoch2time(gpst0), min * 60.0);
raw->time = timeadd(raw->time, msec * 0.001);
```

### RINEX OBS conversion after empty startup epochs

A receiver log that starts with null observation records can produce a RINEX OBS file containing only the last epoch in 2.4.3 b34 RTKCONV or CONVBIN. The NAV output can still contain the full navigation data, so check the OBS epoch coverage independently.

### Galileo BINEX ephemeris records

Use legacy BINEX `0x01-04` for Galileo ephemerides with 2.4.2 p13, which ignores upgraded record `0x01-14` even when the record appears in the raw log. Upstream 2.4.3 b34 decodes `0x01-14`.

### GLONASS frequency channel table in RTKCONV

If RTKCONV emits zero GLONASS carrier phases from MSM4 or MSM6 (`1084` or `1086`), supply frequency channel numbers through ephemeris message `1020` or use MSM5 or MSM7 (`1085` or `1087`). In 2.4.3 b34, RTKCONV can also use a frequency channel table enabled and filled in under its conversion options. CONVBIN in that build requires the RTCM feed to supply the channel numbers.

### Galileo and BeiDou satellite ranges

Upstream 2.4.2 p13 rejects observations and navigation data above Galileo E30 and BeiDou C35. Use 2.4.3 b34 for Galileo E01–E36 and BeiDou C01–C63, or raise `MAXPRNGAL` to 36 and `MAXPRNCMP` to 37 in `src/rtklib.h` and rebuild p13 if you only need Galileo E31–E36 and BeiDou C36–C37.

### M8N raw receiver command files

The `data/ubx_m8n_glo_raw_1hz.cmd` and `data/ubx_m8n_bds_raw_1hz.cmd` profiles rely on `UBX-TRK-MEAS` and `UBX-TRK-SFRBX`. M8N firmware 3.01 removed those messages, so the profiles require firmware that still emits them.

### Raw receiver input on ARM

Use 2.4.2 p13 on ARM for signed-byte raw receiver decoding, for JAVAD input that triggers a bus error, or when RTKRCV or STR2STR discards NVS measurements after the initial CPU-time check. Before p13, an NVS first epoch more than a day from the system clock can cause all measurements to be discarded.

### Nonstandard RINEX 2 files

For upstream 2.4.2, use standard RINEX or the supported JAXA RINEX 2.12 QZSS extension. The reader does not support TEQC's “2.11 extended” variant, the 2.11 Galileo/QZSS/BeiDou navigation extensions, or the 2.12 BeiDou navigation extension.

### GPS C2 in RINEX 2.11

Use 2.4.2 p10 to interpret RINEX 2.11 GPS `C2` as L2C (`C2X`). The p9 code could read it as `C2W` for L2 Z-tracking.

### Released RINEX 3.02 BeiDou B1 codes

Use 2.4.2 p7 to read or convert BeiDou B1 observations using the final RINEX 3.02 band-1 codes. Earlier 2.4.2 builds expected band 2 for B1, following the draft specification.

### Raw receiver formats added by 2.4.2 patches

Use p8 for M8N `TRK-MEAS` and `TRK-SFRBX` or JAVAD `[lD]`. Use p9 for Trimble RT17 GPS observations and navigation, or for `TRK-TRKD5`. Use p10 for `RXM-RAWX` and `RXM-SFRBX` from NEO/LEA-M8T receivers.

## RTCM generation, relay compatibility, and reconnects

### RTCM MSM cell mask limits

For MSM output, give each `gen_rtcm3()` call observations whose number of valid satellites times number of distinct signals is at most 64. Split a larger set across calls, even if some satellite-signal pairs are empty. STRSVR and STR2STR gained automatic splitting in 2.4.3 b31. The 2.4.2 p13 converters can emit invalid frames above that limit.

### RTCM observation compatibility in 2.4.2 p13

Use p13 when 2.4.2 STRSVR or STR2STR MSM conversion produces lock-time fields a rover rejects, or when MSM6/MSM7 input fails to show cycle slips in RTKNAVI, RTKRCV, RTKCONV, or CONVBIN. The same patch fixes MT1004 L2C conversion, where earlier RINEX 3 output could label it `2C` and RINEX 2 output could lose the L2C pseudorange.

### Station coordinates in converted RTCM 3

Use 2.4.2 p13 when using `str2str -p` to set the station coordinates in a format-converted stream. Earlier affected builds can put invalid station coordinates in the generated messages `1005` and `1006`.

### STR2STR format-qualified paths in 2.4.2 p10

The p10 command-line parser can misread arguments when `-in` or `-out` includes a `#format` suffix. Use p11 or later for format conversion on that release line.

### TCP server writes during a client disconnect

In 2.4.2 p13, a disconnected TCP server client can cause the next `strwrite()` to skip sending that message to clients later in the server's client list. Upstream 2.4.3 b34 continues sending to the other clients, which matters when using one relay to feed multiple rovers.

### NTRIP reconnect after transient DNS failure

With early 2.4.2 builds, a temporary DNS failure during reconnect after inactivity can leave STRSVR, STR2STR, RTKNAVI, or RTKRCV in a persistent error state until restarted. Apply p7 to restore automatic recovery.

## Precise products, positioning, and GNSS time fixes

### SP3-d satellite count in 2.4.3 b34

RTKPOST and `rnx2rtkp` fail to read SP3-d precise ephemerides containing more than 99 satellites. In `src/preceph.c`, read the three-column header count with `ns = (int)str2num(buff, 3, 3);` in place of the two-column parse and rebuild.

### SSR orbit and clock issue-of-data checks

On affected 2.4.2 builds, an `inconsist ssr correction:` trace under **Broadcast+SSR APC** or **Broadcast+SSR CoM** can be caused by RTKLIB rejecting valid orbit and clock corrections. Apply p13 before diagnosing the correction provider from that warning.

### The December 2016 leap second

Upstream 2.4.2 p11 omits the leap second at the end of 2016. Use p12 or later for UTC and GLONASS handling from 2017-01-01 onward.

### Moving-Base with combined filtering

Upstream 2.4.2 p10 produces invalid solutions when RTKPOST or RNX2RTKP combines **Moving-Base** positioning with the **Combined** filter. Use p11 for that mode combination.

### PPP-Fixed selection in RTKRCV

On the 2.4.2 release line, update from p10 to p11 to make **PPP-Fixed** selectable in RTKRCV.

### RINEX antenna lookup in 2.4.2 p10

In p10 RTKPOST and RNX2RTKP, automatic antenna selection from `ANT # / TYPE` works only with **Precise** or **Broadcast+SSR CoM** ephemerides. Apply p11 to use the automatic selection with the other ephemeris settings.

### Ionosphere and pole tide corrections in 2.4.2 p10

Use p11 for GLONASS or BeiDou ionosphere corrections in **Single** or **PPP** when using Broadcast, SBAS, IONEX TEC, QZSS Broadcast, or QZSS LEX. For RTKPOST or RNX2RTKP pole tides, p11 also corrects the ERP interpolation used with **Solid/OTL** and an **EOP Data File**.

### BeiDou positioning and ambiguity resolution in 2.4.2

Apply p7 to use BeiDou in real-time and post-processed solutions. Earlier builds could convert and plot BeiDou input. The p7 patch also permits single-point solutions with GLONASS, Galileo, or BeiDou alone, and p10 adds the BeiDou ambiguity-resolution control `pos2-bdsarmode` in RTKRCV and RNX2RTKP and the corresponding GUI option in RTKNAVI and RTKPOST.

### Long-running GLONASS ephemeris-only streams

Use 2.4.2 p10 for continuous RTCM `1020` feeds that contain no observations. Older builds can keep using the day captured when the stream opened to interpret GLONASS ephemeris times, making the ephemerides invalid after roughly a day.

### Observation limits in 2.4.2 p7

The p7 baseline solver's 64-observation cap counts the rover and base together. A baseline with more than 32 satellites visible at both receivers can lose observations. Use p8 for those data sets.

## Desktop repairs, recording support, and patch installation

### RTKPLOT Single Solution in 2.4.3 b34

Reading RINEX OBS and NAV with **Receiver Position** set to **Single Solution** can crash RTKPLOT in b34. To restore that mode, change the local `azel[2]` declaration in `app/winapp/rtkplot/plotdata.cpp` to `azel[2 * MAXOBS]` and rebuild RTKPLOT.

### Leaflet Map View on Windows

The NTRIP Browser uses Leaflet with OpenStreetMap in 2.4.3 b34. If the Leaflet view is blank or reports a script error in RTKPLOT or the NTRIP Browser, set the corresponding executable's `REG_DWORD` browser emulation value to 11000 (decimal) for IE11 mode.

```reg
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Internet Explorer\Main\FeatureControl\FEATURE_BROWSER_EMULATION]
"rtkplot.exe"=dword:00002af8
"srctblbrows.exe"=dword:00002af8
```

### Solution status rotation in 2.4.2

Use p9 or later to rotate RTKNAVI and RTKRCV solution-status files during uninterrupted operation. Earlier builds let the status file grow for the duration of the session.

### Time-tagged log playback on 64-bit builds

Use 2.4.2 p3 for timed playback in 64-bit STR2STR or RTKRCV. Earlier code reads the file positions in the time-tag sidecar as 32-bit values. The supplied 32-bit Windows executables are unaffected.

### Installing upstream RTKLIB patch archives

For the upstream ZIP patches, extract the archive over the matching RTKLIB installation to replace the affected executables and source files. Archives from 2.3.0 onward include Windows binaries. For a Windows source build, run the application's `install.bat` after rebuilding to copy the new executable into `bin`.
