# Data Pipeline Tools

## gpscat display-safe dumps

`gpscat` reads a file or serial port directly. Its default dump renders nonprinting bytes other than ASCII whitespace as hex escapes and adds a final newline, which makes the output suitable for inspection.

## gpscat packet boundaries

`-p` uses the daemon's packet sniffer and prints one packet per line with embedded line breaks escaped, while `-t` also prefixes the packet type and length. Packetizing keeps reading after bad packets and can appear to hang when the input contains no recognized packets.

```sh
gpscat -t receiver.log
```

## gpscat serial framing

`-s` sets the baud rate before reading a device and accepts an optional suffix with a parity letter (`N`, `O`, or `E`) and a stop-bit count (`1` or `2`).

```sh
gpscat -p -s 4800N1 /dev/ttyUSB0
```

## gpspipe capture modes

Select at least one of `-r` for received or synthesized NMEA, `-R` for exact receiver bytes, or `-w` for GPSD JSON. Use `-R` alone for binary captures intended for later decoding.

## gpspipe capture limits and output

Use `-n COUNT` to stop after that many output messages, `-x SEC` to stop after elapsed seconds, or `-B` to disable output buffering. Background mode (`-d`) requires `-o FILE`, and `-l` waits ten seconds before connecting so the daemon has time to start.

## gpspipe serial output

`-s DEV` writes to the specified serial device at 4800 baud, 8N1. Pair it with `-r` to feed equipment that expects an NMEA receiver on a serial port.

```sh
gpspipe -r -s /dev/ttyS1
```

## gpspipe timestamps

`-t` prefixes each sentence with a UTC timestamp using `%F %T` by default. Use `-T FMT` for a custom `strftime` format, `-Z` for ISO 8601, `-u` for microsecond precision, or `-uu` for the `sec.usec` form, all of which enable timestamps.

## gpspipe report modifiers

Use `-P` to include PPS drift JSON in NMEA or raw mode, or `-p` for JSON profiling data. For AIS and SUBFRAME reports, `-S` selects scaled JSON values, and `-2` asks for AIS Type 24 halves separately.

## gps2udp destination and report selection

Repeat `-u HOST:PORT` to send NMEA (`-n`), JSON (`-j`), or both to up to five UDP destinations. `-a` filters to AIS, and `-t` filters to TPV and implies JSON.

```sh
gps2udp -a -n -u 192.0.2.10:5000 -u 192.0.2.11:5000
```

## gps2udp continuous runs and diagnostics

The client reconnects after gpsd restarts, can run in the background with `-b`, and can stop after sending `-c COUNT` sentences. Debug level `-d 1` prints sent packets to stdout, and level `-d 2` shows ignored packets.

## gpsdecode output modes

`gpsdecode` reads receiver packets on stdin and defaults to GPSD JSON on stdout. `-n` emits generated NMEA, `-e` parses and re-emits JSON for round-trip testing, and `-v` inserts each textual input packet ahead of its decoded output.

## gpsdecode packet-type filter

`-t` takes comma-separated numeric AIS, RTCM2, and RTCM3 message types. It filters packets of those families while passing other packets, including ordinary GPS packets, through unconditionally.

```sh
gpsdecode -t 1,5 < receiver.log > decoded.json
```

## gpsdecode AIS values and Type 24 halves

`-u` preserves AIS numeric values and codes without scaling or text expansion. Use `-s` to emit the two Type 24 halves as separate reports.

## gpsdecode AIS delimiter-separated output

`-c` emits unscaled AIS payload fields in wire order, separated by `|`, with six-bit strings decoded to ASCII. Date fields become ISO 8601 UTC timestamps, the 19-bit TDMA status group in types 1–4 and unused regional fields use `0x` hex, and variable-length binary fields use `<bit-length>:<hex>`.

## gpsfake replay lifecycle

Replay loops by default, and `-1` plays the capture once. Use `-P PORT` to give the test daemon its own listening port, `-o="OPTS"` to pass daemon flags, or `-n` to make the daemon read immediately.

`gpsfake` can attach multiple capture logs to one daemon as separate live devices, allowing a test to exercise simultaneous receiver input.

## gpsfake watcher output

`-p` opens a watcher and sends its output to stdout. It initializes with `?WATCH={"enable":true,"json":true}` unless you supply a command with `-r STR`.

```sh
gpsfake -1 -P 2948 -p -o="-D 4" receiver.log
```

## gpsfake replay pacing

`-c SECONDS` sets the delay between sentences and accepts fractional seconds, with zero delay by default. Use `-S` for realistic pacing when fast pseudo-TTY replay is flaky.

## gpsfake inactivity timeouts

The inactivity timeout defaults to 60 seconds and can overrun by about 20 seconds. Set it with `--wait SEC`, using zero to disable it, or try increasing `WRITE_PAD` for intermittent timeouts, starting at `WRITE_PAD=0.005`.

## gpsfake transport and capture headers

Pseudo-TTY replay defaults to 4800 baud, which `-s SPEED` can override, and `-t` or `-u` selects TCP or UDP when pseudo-TTYs are unavailable. Leading capture comments can select a transport with `#Transport: TCP` or `#Transport: UDP`, set slave serial framing with `#Serial: 4800 7N2`, or seed the daemon's initial date with `# Date: 2026-12-01`.

## gpsfake delays inside packets

A `Delay-Cookie` capture header takes a delimiter character and a numeric delay in seconds as two whitespace-separated fields. Replay then splits on the delimiter and pauses after each feed, allowing writes to end inside packets.

## gpsfake packet inspection

`-i` steps through the capture, feeding a packet after each Enter. Use `-l` to log packet numbers and contents before feeding, with binary packets shown as hex and RTCM payloads omitted.

## gpsfake debugger and daemon selection

Use `-g` or `-G` for GDB or LLDB with the inactivity timeout disabled, or `-m PROG` to run the test daemon under another monitor. Set `GPSD_HOME` to the directory containing the daemon executable if it is outside `PATH`.

## gpsfake scripted sessions

The Python `gpsfake` module can script a test daemon, client sessions, and simulated receivers fed by captures. Its API documentation ships with the development tools.

## gpsrinex raw-observation setup

RINEX observation files require pseudorange and carrier-phase measurements from a receiver and driver that support raw observations. For a receiver that implements `UBX-RXM-RAWX`, export `UBXOPTS="-P PROTOCOL_VERSION"` with its actual protocol version, configure the receiver to send binary packets, and verify that it emits `UBX-RXM-RAWX` after enabling raw measurements.

Enable binary output before disabling NMEA so the receiver keeps sending packets.

```sh
gpsctl -s 115200
ubxtool -e BINARY
ubxtool -d NMEA
ubxtool -e RAWX
```

## gpsrinex epochs and constellation filtering

Set the number of epochs with `-n COUNT` (default 20), the interval with `-i SECONDS` (default 30.000, with millisecond resolution), and the output filename with `-f FILE` (default `gpsrinexYYYYjjjHHMMSS.obs`). Use `-g CODES` to keep selected RINEX systems (`C` BeiDou, `E` Galileo, `G` GPS, `I` IRNSS, `J` QZSS, `R` GLONASS, `S` SBAS).

## Signal identification in gpsrinex and xgps

GPSD 3.27 expands `gpsrinex` support for newer L1, L2 and L5 signal IDs. `xgps` can display signal names for identifying those observations in the sky view.

## gpsrinex offline conversion

`gpsrinex -F FILE` reads previously decoded GPSD JSON, so run a byte-exact receiver recording through `gpsdecode` first. Use the same epoch options to control the observation file.

```sh
gpspipe -R -x 14400 gps.example.org > receiver.ubx
gpsdecode < receiver.ubx > receiver.json
gpsrinex -F receiver.json -i 30 -n 480 -f session.obs
```

## gpsrinex observation headers

Set RINEX 3 header strings with `--agency`, `--observer`, `--comment`, `--marker_name`, `--marker_type`, `--ant_num`, `--ant_type`, `--rec_num`, `--rec_type`, and `--rec_vers`. Use `--ant_e`, `--ant_n`, and `--ant_h` to record the antenna's east, north, and height offsets from the marker in meters as header metadata.

```sh
gpsrinex -g GE -f station.obs --marker_name STATION --ant_h 1.50
```

## gpsrinex capture for OPUS

OPUS requires dual-frequency observations and 15 minutes to 48 hours of data. It accepts capture intervals of 1, 2, 3, 5, 10, 15, or 30 seconds and reduces the input to 30-second spacing.

## Offline GPX and depth logging

Starting with 3.25, `gpxlogger -F FILE` (`--filein`) reads GPSD JSON from a file, and `-g` (`--garmin`) enables the GPX depth extension.

```sh
gpxlogger -g -F receiver.json > track.gpx
```

## JSON conversion and navigation tools

GPSD 3.22 ships `gpscsv` for converting GPSD JSON to CSV, `gpsplot` for plotting a live GPSD JSON stream and `gpssubframe` for decoding `SUBFRAME` JSON reports.
