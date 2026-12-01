# RTKLIB Applications and Streaming

## GUI configuration and receiver commands

### GUI profiles and window titles (RTKLIB 2.4.1)

The 2.4.1 Windows GUI normally stores its INI files in `C:\Windows`. RTKNAVI, RTKPOST, RTKCONV, and STRSVR accept `-i` to select a separate settings file and `-t` to distinguish the windows of concurrent instances.

```bat
rtknavi.exe -i rover-east.ini -t "East rover"
```

### GUI INI migration (RTKLIB 2.4.2)

The default Windows GUI INI location moves to the installation's `rtklib_2.4.2\bin` directory. Copy existing INI files from `C:\Windows` when upgrading, and use `rtkget.exe -i products.ini -t "GNSS products"` to give RTKGET its own settings and window title.

### RTKLAUNCH startup options (RTKLIB 2.4.2)

`-mkl` makes the launcher open the MKL builds of RTKNAVI and RTKPOST, and `-tray` starts the launcher in the Windows task tray.

```bat
rtklaunch.exe -mkl -tray
```

### Exporting RTKPOST defaults

To export a fresh default configuration, close RTKPOST, move `rtkpost.ini` aside, restart the application, and use **Save** in the Options dialog.

### RTKNAVI receiver initialization (RTKLIB 2.4.1)

Use **Input Streams → Cmd** on a serial input and enable the startup or shutdown checkbox for each command block you want sent. The 2.4.1 command interpreter encodes `!UBX` and `!STQ` lines as binary receiver commands, as in this startup block for a one-second UBX measurement interval.

```text
!UBX CFG-RATE 1000 1 1
```

### NVS binary receiver commands (RTKLIB 2.4.2)

RTKNAVI can encode `!NVS CFG-PVTRATE` and `!NVS CFG-RAWRATE` commands for the NV08C receiver. Use `!NVS CFG-SMOOTH` to configure range smoothing or `!NVS CFG-BINR` followed by space-separated hex bytes to send a BINR command.

### General hex receiver commands

Upstream 2.4.2 p8 adds `!HEX` to send arbitrary bytes in an RTKLIB receiver command file.

```text
!HEX 01 02 03
```

### Demo5: Per-stream command files in `str2str`

Use `-c` to send startup and shutdown commands to the input stream and `-c1` through `-c4` to select an output stream. In a command file, a line starting with `@` separates startup from shutdown commands, and `!WAIT 1000` inserts a one-second delay.

## Raw recording, replay, and receiver connections

### Raw capture in RTKNAVI

In **Input Streams** (**I**), select **Serial** for the rover, choose its port and receiver format, and use **Cmd** to load the receiver's initialization file from `data/` if needed. In **Log Streams** (**L**), set the rover log to **File**, choose its destination, and press **Start** to capture the raw stream. [Raw logging workflow](https://wiki.openstreetmap.org/wiki/RTKLIB#Collecting_traces)

### Receiver UART settings affect USB throughput

In the Pi receiver setup, an enabled UART with a low baud rate can throttle raw logging over USB even when nothing is connected to that UART. Disable unused UARTs with `PORT` in the receiver configuration view and persist the change to flash with `CFG`.

### Timestamped raw logging

`str2str -out` accepts a bare file path and expands RTKLIB keywords when opening it. This saves the raw receiver stream for PPK with the month, day, hour, and minute in the filename.

```sh
str2str -in serial://ttyACM0 -out rover_%m%d_%h%M.ubx
```

### RTKNAVI log files for replay (RTKLIB 2.4.1)

Enable **Time-Tag** while recording a raw file in **Log Streams** and keep the resulting `<file>.tag` alongside the recording when setting the replay speed or start offset in **Input Streams**. To rotate a solution or log file with **Swap Intv**, include time keywords that generate a different path at each swap.

### Time-tagged file replay and rotation

For timed replay, use `path::T::+offset::xspeed`, with the offset and speed modifiers optional. Set the swap interval in the `str2str` path with `::S=swap`. The `-f sec` overlap margin defaults to 30 seconds.

```sh
str2str -in 'file://rover.ubx::T::+60::x2' -out tcpsvr://:22101
```

### Reading a configured Linux TTY as a file

`str2str` can open a TTY through `file:///dev/...` after the device has been set up with `stty`. This example exposes raw UBX on a TCP server. [TTY examples](https://wiki.openstreetmap.org/wiki/RTKLIB#str2str)

```sh
stty -F /dev/ttyACM1 clocal raw
str2str -in 'file:///dev/ttyACM1#ubx' -out tcpsvr://:22101
```

### Forwarding corrections and sharing the receiver port

Append `#1000` to a Demo5 `str2str` serial output path to expose the bytes read from that same receiver to a TCP client on port 1000. In this example the serial output carries RTCM to the receiver, `-b 1` relays bytes from the first output back to the caster for VRS feedback, and a local client can read the receiver's stream without opening the serial device. Enable GGA on the receiver port and use its configured baud rate.

```sh
str2str -in 'ntrip://user:pass@caster.example:2101/VRS' -b 1 \
  -out 'serial://ttyACM0:115200:8:n:1#1000'
```

## Relaying, converting, and serving streams

### Standard streams and connection defaults in `str2str`

Omit `-in` to read stdin or `-out` to write stdout. The timeout (`-s`) and reconnect interval (`-r`) both default to 10000 ms, and the GGA request interval (`-n`) defaults to 0 ms, which disables periodic requests. Send SIGINT to stop a background relay.

### RTCM message intervals in `str2str`

Add `#format` to the input and to each output that needs conversion. RTCM 2 and raw receiver formats such as `ubx` are input formats. For RTCM 3 output, `-msg` takes comma-separated message IDs with optional intervals in seconds.

```sh
str2str -in 'serial://ttyUSB0:115200#ubx' -out 'tcpsvr://:22101#rtcm3'   -msg '1005(10),1077(1)' -p 48.5 2.2 120
```

### Station position and equipment metadata in `str2str`

Use `-px x y z` for an ECEF station position in metres and `-o e n u` for east, north, and up antenna offsets in metres. The `-a antinfo` and `-i rcvinfo` arguments take comma-separated antenna and receiver metadata.

### STR2STR 2.4.1 GGA and relay controls

The 2.4.1 manual presents `str2str` as a byte relay and documents two arguments to `-p`, latitude and longitude in degrees. It also exposes `-x` for an HTTP/NTRIP proxy and `-d` for the status display interval, which defaults to 5000 ms.

```sh
str2str -in ntrip://caster.example:2101/VRS -out tcpsvr://:22101 -n 5000 -p 48.5 2.2
```

### STR2STR conversion arguments (RTKLIB 2.4.2)

In 2.4.2, `-p` takes latitude, longitude, and height, so add the third value when migrating a 2.4.1 command. Use `-sta` for the station ID and `-opt` for receiver-dependent input options.

```sh
str2str -in 'serial://ttyUSB0:115200#ubx' -out 'tcpsvr://:22101#rtcm3' \
  -msg '1005(10),1077(1)' -p 48.5 2.2 120 -sta 42 -opt '-EPHALL'
```

### Receiver-to-RTCM conversion in STRSVR

For a serial base receiver that emits a proprietary raw format, set the STRSVR output to **NTRIP Server** and enter the caster settings. Under **Conversion Option**, select the receiver's binary format as the source and **RTCM 3** as the destination, then fill in **Message Types**, for example `1002(1),1019(1)` for GPS observations and ephemerides. [STRSVR base setup](https://wiki.openstreetmap.org/wiki/RTKLIB#Set_up_your_own_base_station_and_NTRIP_caster)

### STRSVR conversion cadence (RTKLIB 2.4.2)

In an output's **Conv** dialog, enable format conversion and set **Message Types** to entries such as `1005(10),1077`. The parenthesized interval is in seconds, and an omitted interval uses the input message cadence.

### Preserving RTCM 1230 during relay

In the benchmark-era build, RTCM 3 to RTCM 3 conversion drops message `1230` because the converter cannot generate it. Turn off **Conversion From** in the GUI or omit the format suffixes in `str2str` to relay existing `1230` messages byte for byte.

```sh
str2str -in serial://ttyUSB0:115200 -out tcpsvr://:22101
```

### Demo5: UDP forwarding with `str2str`

Use `udpsvr://:port` on the input side and `udpcli://host:port` on the output side.

```sh
str2str -in udpsvr://:5000 -out udpcli://127.0.0.1:5001
```

### NTRIP upload and local caster paths

For a `str2str` upload, use `ntrips://:password@caster:2101/MOUNT`, with an optional `:str` suffix after the mountpoint. In Demo5 RTKRCV, `help path` lists `ntripsvr` upload paths as `[passwd@]addr:port/mntpnt[:str]` and `ntripcas` local caster paths as `user:passwd@:[port]/mpoint[:srctbl]`.

```sh
str2str -out 'ntrips://:password@caster.example:2101/BASE' < base.rtcm3
```

### Demo5: Local NTRIP caster with `str2str`

Use `ntripc://[user:pass@][:port]/mount[:srctbl]` as the output path to serve a local mountpoint. This example serves an input that already carries RTCM.

```sh
str2str -in serial://ttyACM0 -out 'ntripc://user:pass@:2101/BASE'
```

### Older Demo5 local caster scheme

The 2022 Demo5 example uses `ntripc_s://` as the `str2str` output scheme. This feeds an existing serial RTCM stream to mountpoint `BASE` on port `12345`.

```sh
str2str -in serial://ttyUSB1:115200 -out ntripc_s://:12345/BASE
```

### NTRIP ports by stream role (RTKLIB 2.4.1)

In the RTKNAVI dialogs, an empty port uses `2101` for an NTRIP Client input and `80` for an NTRIP Server output. An NTRIP Server output in 2.4.1 uploads to an external caster using the mountpoint, password, and optional source-table string.

### Selecting RTCM-only USB output for an F9P relay

For a direct `str2str` relay to RTK2go from an F9P's native USB port, open **View → Configuration View → PRT** in the receiver utility and set **Target** to **3-USB** and **Protocol out** to **5-RTCM3**. To isolate a caster problem, temporarily serve the same serial input to a rover over a local TCP output and check whether it obtains a fix.

## RTKRCV inputs, runtime controls, and monitoring

### RTKRCV rover and VRS streams

Start from Demo5's `rtknavi_example.conf` and set stream types and paths separately. Select `inpstr2-nmeareq=single` to send RTKRCV's standalone rover position as GGA, and `ant2-postype=rtcm` to use the base coordinates delivered in RTCM. The solution output has its own format setting. A second solution output can also be enabled with `outstr2-format=nmea`.

```ini
inpstr1-type=serial
inpstr1-path=ttyACM0
inpstr1-format=ubx
inpstr2-type=ntripcli
inpstr2-path=user:pass@caster.example:2101/VRS
inpstr2-format=rtcm3
inpstr2-nmeareq=single
ant2-postype=rtcm
outstr1-type=file
outstr1-path=rtkrcv_%m%d_%h%M.pos
outstr1-format=llh
logstr1-type=file
logstr1-path=rover_%m%d_%h%M.ubx
logstr2-type=file
logstr2-path=base_%m%d_%h%M.rtcm3
```

### Single-point output during correction loss

Set `out-outsingle=on` to continue emitting available standalone positions from RTKRCV when the correction stream is unavailable.

### Additional RTKRCV correction input

Use `inpstr3` for an additional correction feed and `logstr3` for its raw input log. Demo5 exposes receiver-specific decoder options per input as `inpstr1-rcvopt`, `inpstr2-rcvopt`, and `inpstr3-rcvopt`.

```ini
inpstr3-type=tcpcli
inpstr3-path=127.0.0.1:2102
inpstr3-format=rtcm3
logstr3-type=file
logstr3-path=corrections.rtcm3
```

### Fixed GGA position and send cycle (RTKLIB 2.4.1)

On the second input, `inpstr2-nmeareq=latlon` sends a fixed GGA position, with negative degrees for south or west. Set the send period independently in milliseconds with `misc-nmeacycle`.

```ini
inpstr2-nmeareq=latlon
inpstr2-nmealat=60.17
inpstr2-nmealon=24.94
misc-nmeacycle=5000
```

### Navigation message source (RTKLIB 2.4.1)

Set `misc-navmsgsel` to `all`, `rover`, `base`, or `corr` to restrict the navigation messages used by real-time positioning to the chosen input, for example when only the rover supplies the ephemerides you want to use.

```ini
misc-navmsgsel=rover
```

### RTKRCV start and stop hooks

Set `misc-startcmd` and `misc-stopcmd` in the RTKRCV configuration to run host commands when positioning starts and stops. Give scripts execute permission. [RTKRCV hook example](https://wiki.openstreetmap.org/wiki/RTKLIB#rtkrcv)

```ini
misc-startcmd=../rtkstart.sh
misc-stopcmd=../rtkshut.sh
```

### RTKRCV option changes and persistence

Use `option inpstr3` to list matching keys or `option` alone to list every option. `set key` prompts for a value when it is omitted, and changes made with `set` or `load` take effect after `restart`. Both `load` and `save` default to `rtkrcv.conf` when called without a filename.

### Headless Demo5 RTKRCV

Pass `-nc` to start the positioning server without a console. Use the spelling `--deamon` to detach.

```sh
rtkrcv -nc -o rover.conf --deamon
```

### RTKRCV console and monitor ports

Use `-p port` for a Telnet console and `-m port` for the monitor stream. Demo5 accepts `-w password` for the remote console, with `-w ''` disabling password authentication. In a Telnet session, `exit` logs out while positioning continues. The Debian manpage also documents SIGUSR2 for shutting down the process.

### RTKRCV terminal and abbreviated commands (RTKLIB 2.4.1)

Use `rtkrcv -d dev` to attach the console to a terminal device. In the console `help path` shows stream path forms, commands may be abbreviated by their leading characters, and `!command` runs a noninteractive shell command.

```sh
rtkrcv -d /dev/ttyS1 -o rover.conf
```

### RTKRCV live checks

Run `rtkrcv -s -o rtkrcv_pi.conf`, then enter `status 1` at the RTKRCV prompt for one-second updates. Check for base coordinate messages such as RTCM 1005 or 1006 when the base input has bytes but the solver has no base position. Use Ctrl+C to return from the status display to the prompt, `stream`, `observ`, `navidata`, or `error` for diagnostics, and `shutdown` to exit. Start with `-t 3` to write a trace file.

### RTKRCV console logs and solution status

Use `log field.log` to capture console output and `log off` to stop. The startup flag `-r 1` writes solution states to the solution-status file, and `-r 2` includes residuals. In Demo5, `ssr 1` displays SSR corrections at one-second intervals.

### RTKNAVI monitor port (RTKLIB 2.4.1)

The RTKNAVI **Monitor Port Number** defaults to TCP `52001`, with subsequent instances taking the following port numbers and `0` disabling it. **Plot** connects RTKPLOT automatically, and a remote RTKPLOT can use **File → Connection Settings**, select **TCP Client**, and point at that port.

### RTKNAVI NMEA output intervals (RTKLIB 2.4.2)

With an NMEA output stream, `out-nmeaintv1` sets the RMC/GGA interval and `out-nmeaintv2` sets the GSA/GSV interval, both in seconds.

```ini
out-nmeaintv1=1
out-nmeaintv2=5
```

## Post-processing input selection and batch jobs

### `rnx2rtkp` input order and file expansion

Pass the rover as the first RINEX observation file and, in relative modes, the base as the second. Include at least one broadcast RINEX navigation file (NAV, GNAV, or HNAV) even when supplying precise ephemerides, and quote wildcard paths to have `rnx2rtkp` expand them.

```sh
rnx2rtkp -o rover.pos rover.obs base.obs 'nav/*.nav'
```

### Reusing RTKPOST options in `rnx2rtkp`

Use **Options → Save** in RTKPOST to export a `.conf` file and load it with `rnx2rtkp -k`. Explicit command-line options override the file, so a batch job can reuse the configuration and run once per station with a separate observation input and output path for each.

```sh
rnx2rtkp -k ppk.conf -p 3 -o station.pos station.obs base.obs broadcast.nav
```

### `rnx2rtkp` processing mode and epoch selection

`-p` selects `0` single, `1` DGPS, `2` kinematic (default), `3` static, `4` moving-base, `5` fixed, `6` PPP kinematic, or `7` PPP static. For relative processing `-f` selects `1` for L1, `2` for L1+L2 (default), or `3` for L1+L2+L5, while `-m` sets the elevation mask in degrees (default `15`).

Use `-ts` and `-te` with separate `yyyy/mm/dd hh:mm:ss` arguments to bound the processing window, and `-ti` to select the interval in seconds.

```sh
rnx2rtkp -p 3 -f 1 -m 15 -ts 2026/12/01 12:00:00 -te 2026/12/01 12:30:00 \
  -ti 5 -o static.pos rover.obs base.obs broadcast.nav
```

### `rnx2rtkp` filter direction and ambiguity options

Use `-b` for backward processing or `-c` to combine the forward and backward solutions. Select instantaneous AR with `-i` or Fix-and-Hold with `-h`, and use `-v` for the validation ratio threshold (`3.0` by default, `0` disables AR).

```sh
rnx2rtkp -c -i -v 3.0 -o rover.pos rover.obs base.obs broadcast.nav
```

### Reference coordinates on the command line

The `rnx2rtkp` default is to average the base's single-point positions. To supply known coordinates, use `-r x y z` for ECEF metres or `-l lat lon hgt` for latitude and longitude in degrees and ellipsoidal height in metres.

```sh
rnx2rtkp -l 40.0 -105.0 1600 -o rover.pos rover.obs base.obs broadcast.nav
```

### `rnx2rtkp` output format and status files

The default solution goes to stdout in decimal latitude/longitude/height with GPS week and seconds of week. Use `-o` for a file, `-e` for ECEF XYZ, `-a` for baseline East/North/Up, `-n` for NMEA GGA, and `-g` for degrees/minutes/seconds in latitude/longitude output.

Use `-t` for calendar timestamps, `-u` for UTC, `-d` for time decimals (default `3`), and `-s` for the field separator (default space). `-y 1` requests solution states and `-y 2` also requests residuals in the solution-status file.

```sh
rnx2rtkp -t -u -e -s , -y 2 -o rover.pos rover.obs base.obs broadcast.nav
```

### Precise orbit and clock inputs for PPP

Select **Precise** under **Setting1 → Satellite Ephemeris / Clock** and supply the orbit and clock products for the observation interval. Pass SP3 orbits (`.sp3` or `.eph`) and RINEX clocks (`.clk`) as input paths to `rnx2rtkp` when using the exported PPP configuration.

```sh
rnx2rtkp -k ppp.conf -o station.pos station.obs broadcast.nav precise.sp3 precise.clk
```

### IONEX and ANTEX files in RTKPOST

For single-frequency processing with an external TEC map, choose **IONEX TEC** for ionosphere correction in **Setting1**, then select the map in **Files**. Load the ANTEX calibration file in **Files** as well when applying antenna corrections and use the calibration identified in the RINEX clock header when specified.

### RTKPOST navigation file discovery (RTKLIB 2.4.1)

When the first two auxiliary input fields are blank, RTKPOST derives navigation paths from the observation filename. It looks for `.*nav` alongside `.obs` and substitutes year-matched `N`, `G`, `H`, `Q`, or `P` extensions for `.yyO`, such as `base0010.11N` for `base0010.11O`.

### RTKPOST batch path expansion (RTKLIB 2.4.1)

Enable **Time Start** and **Time End** for time keywords and set **Unit** in hours to split the run into sessions. Enter station IDs under **Misc → Rovers** and **Base Stations** to expand `%r` and `%b`, and use those IDs and a time keyword in the output path to keep session results distinct.

```text
%r_%b_%Y%m%d_%h.pos
```

### Geodetic height output (RTKLIB 2.4.1)

In 2.4.1, `rnx2rtkp -z` requests geodetic height. For an external geoid in the shared configuration, select `out-height=geodetic`, set `out-geoid` to the matching grid format, and supply the grid path with `file-geoidfile`.

```ini
out-height=geodetic
out-geoid=egm96
file-geoidfile=WW15MGH.DAC
```

## Scheduled products and RTKGET downloads

### Scheduled SP3 downloads (RTKLIB 2.4.1)

In 2.4.1, FTP and HTTP are available only on the **Correction** input in RTKNAVI, with SP3 as the supported download format and **Files → FTP/HTTP Local Directory** as the destination. The interval and download offset schedule attempts in GPS time (6 h with a 2 h offset tries 02:00, 08:00, 14:00, and 20:00), while **Time Offset in Path** shifts just the time used for URL keywords such as `%W` (GPS week), `%D` (day of week), and `%hb` (six-hour slot).

### Scheduled FTP and HTTP paths

RTKRCV accepts an optional `::T=poff,tint,off,rint` schedule on FTP and HTTP paths. Use `user:passwd@addr/path` for FTP and `addr/path` for HTTP. The `str2str` option `-l local_dir` selects the local FTP/HTTP download directory.

### RTKGET URL list format (RTKLIB 2.4.2)

RTKGET defaults to `data/URL_LIST.txt`, whose space-separated rows give a data type ID, an FTP or HTTP URL template, and a default local directory. Underscores in an ID delimit categories, `#` starts a comment, and a checked **Local Directory** field overrides the directory from the list.

```text
OBS_DAILY http://archive.example/obs/%Y/%n/%s%n0.%yd C:\gnss\%s\%Y
```

### RTKGET template expansion (RTKLIB 2.4.2)

RTKGET expands time tags from **Start**, **End**, and **Intv** in GPS time, including `%n` for three-digit day of year, `%H` for hour code `a`–`x`, and `%M` for minutes. In URL or local-directory templates, `%N` comes from **No.** and accepts ranges such as `1-99`, `%s` and `%S` substitute lower- and upper-case station names, `%r` preserves the listed spelling, and `%{env}` expands an environment variable.

### RTKGET local checks and error logs (RTKLIB 2.4.2)

Use **Test** to report which files already exist locally before downloading. To retain diagnostics, enable **Keep Error Info on Download Error** for `<local dir>\<file>.err` and **Keep Remote Directory Listing** for `.listing` in the working directory.
