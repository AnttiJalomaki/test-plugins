# Parsers and Tools

## Rust nmea0183 streaming and filters

### Streaming with Rust `nmea0183` 0.6.0

Keep one `Parser::new()` per stream and pass raw bytes without splitting the input into lines. `parse_from_byte(u8)` returns `None` until a result is available, and `parse_from_bytes(&[u8])` iterates over results while retaining partial sentences across chunks.

```rust
use nmea0183::{ParseResult, Parser};

let input = b"$GPGGA,,,,,,,,,,,,,,*56\r\n";
let mut parser = Parser::new();
for chunk in input.chunks(8) {
    for result in parser.parse_from_bytes(chunk) {
        match result {
            Ok(ParseResult::GGA(Some(_fix))) => { /* valid fix */ }
            Ok(ParseResult::GGA(None)) => { /* valid sentence, no fix */ }
            Ok(_) => {}
            Err(error) => eprintln!("{error}"),
        }
    }
}
```

### Rust parser errors and recovery

The error values are strings, including `Unsupported sentence type.`, `Checksum error!`, `Source is not supported!`, and `NMEA format error!`. On a format error the parser drops its accumulated input and resumes looking for a sentence, so continue feeding the same instance.

### Rust source and sentence filters

Use `source_only` for one source and the bitwise-OR masks accepted by `source_filter` and `sentence_filter` for multiple values. The public Galileo variant is spelled `Source::Gallileo`.

```rust
use nmea0183::{Parser, Sentence, Source};

let gps_fixes = Parser::new()
    .source_only(Source::GPS)
    .sentence_filter(Sentence::RMC | Sentence::GGA);
let gps_or_galileo = Parser::new().source_filter(Source::GPS | Source::Gallileo);
```

### Rust sentence length feature

The documented `MAX_SENTENCE_LENGTH` with `strict` is 79 characters. For longer receiver output, build without `strict` to accept up to 120 characters.

```toml
[dependencies]
nmea0183 = { version = "0.6.0", default-features = false }
```

### Rust memory and decoder coverage

The crate uses only `core` and needs no heap allocation. Its overview advertises `RMC`, `VTG`, `GGA`, and `GLL` decoding and lists `GSA` and `GSV` parsing as planned even though it exposes structs for both, so verify those decoders with receiver input if you depend on them.

## Hazer decoding and diagnostics

### Hazer sentence decoding and recognition

Hazer decodes `GGA`, `GLL`, `GSA`, `GSV`, `RMC`, `TXT`, `VTG`, `ZDA`, and the proprietary `PUBX,00` (position), `PUBX,03` (satellite status), and `PUBX,04` (time). General `PAIR`, `PGRM`, `PMTK`, `PSRF`, and `PUBX` prefix recognition provides logging.

### Hazer constellation identification

Hazer recognizes `GA`, `GB`, `GI`, `GL`, `GN`, `GP`, and `GQ`, plus `BD` for BeiDou and `QZ` for QZSS. Receivers can reuse satellite numbers across constellations, so prefer the GSA System ID when present and treat satellite-number inference as a fallback for older output.

### Hazer satellite-number fallback

For GSA and GSV, Hazer recognizes GPS 1–32, SBAS 33–64 or 152–158, GLONASS 65–96, IMES 173–182, QZSS 193–197, BeiDou 201–235 or 401–437, and Galileo 301–336.

### Hazer C parse results

Check the return value first for the NMEA, UBX, and RTCM parsing functions. A nonnegative return means valid input and updated structures, a negative return with `errno == 0` means a valid record without a solution and leaves the structures untouched, and a negative return with positive `errno` means invalid input.

### Hazer malformed-input diagnostics

For parser errors, `EINVAL` denotes an invalid field character, `EIO` bad end matter such as a checksum or CRC, `ENODATA` insufficient length or fields, `ENOMSG` bad start matter or missing identifiers, and `ERANGE` a value outside its allowed range.

## gpstool capture, routing, and device I/O

### `gpstool` stream resynchronization

For the NMEA, UBX, and RTCM streams, `Sync Start` means a complete frame validated. `Sync Lost` means the next frame's start was unrecognized and `Sync Stop` means all parsers gave up, both of which normally trigger resynchronization unless `-z` exits when all parsers stop.

### `gpstool` raw capture and validated output

Input can come from stdin, a serial device with `-D DEVICE`, or a file or FIFO with `-S FILE`. Use `-C FILE` for raw input, `-Q FILE` for validated frames, and `-L FILE` for a pretty-printed listing.

```sh
gpstool -S receiver.log -P -C raw.log -Q validated.nmea -q 1
```

### `gpstool` UDP routing and protocol masks

Use `-G :PORT` to receive and `-G HOST:PORT` to forward validated frames. `-K` sends datagram input to the serial device opened with `-D`, and the `-g` (UDP sink), `-k` (device sink), and `-q` (validated file) masks take NMEA=1, UBX=2, RTCM=4, and CPO=8, with 15 accepting all four.

```sh
gpstool -G :5555 -D /dev/ttyUSB0 -b 115200 -K -k 4
```

### `gpstool` reports and data expiry

Use `-R` for stdout reports, `-E` for an ANSI display, `-H FILE` for headless reports, or `-P` to keep processing with no report. `-F SECONDS` sets the minimum interval between report updates (0 for every update, negative for no updates), and `-t SECONDS` expires GNSS data after the specified interval from 0 to 255 seconds.

```sh
gpstool -S receiver.log -R -F 1 -t 5
```

### `gpstool` framed device writes

On the device opened with `-D`, `-W STRING` adds NMEA end matter, `-U STRING` adds UBX end matter, `-A STRING` also waits for UBX ACK or NAK, and `-Z STRING` writes without appending framing. An empty string with any of those options exits when it is processed, and `-x` requests exit on NAK.

```sh
gpstool -D /dev/ttyUSB0 -b 4800 -W "$nmea_command" -W ''
```

### `gpstool` pulse-per-second I/O

With `-D`, use `-c` for 1PPS on serial DCD (implies modem control) or `-I CHIP:LINE` or `-I NAME` for GPIO input. `-p` mirrors the input pulse to a GPIO output and requires one of those input options, and a negative line number or `-NAME` selects active-low polarity.

```sh
gpstool -D /dev/ttyUSB0 -c -p gpiochip0:18 -R
```

## RTCM forwarding and keepalives

### Hazer RTCM routing and keepalives

The Tumbleweed UDP format carries a four-byte sequence number followed by a raw RTCM message, whereas NTRIP uses a different transport. Hazer validates the RTCM CRC, uses zero-payload messages as keepalives, and supports forwarding corrections from a base to multiple rovers with `rtktool -p :PORT -t SECONDS`, where `-t` sets the client timeout.

```sh
rtktool -p :22222 -t 30
```

## CSV traces and JSON forwarding

### `gpstool` CSV trace selection

`-T FILE` records the current position, velocity, and time solution once per second by default, and `-f SECONDS` changes the interval. Selection prefers `UBX-NAV-HPPOSLLH`, then an ensemble GNSS solution, then GPS, GLONASS, Galileo, and BeiDou in that order, with attitude from `UBX-NAV-ATT` when available.

### `gpstool` CSV fields and missing values

Unavailable fields are written as `0.`, and `NAM` is the hostname with a trailing `!` on SIGHUP. `FIX` codes 0–5 are no fix, dead reckoning, 2D, 3D, combined, and time only, and `SYS` codes 0–4 are ensemble, GPS, GLONASS, Galileo, and BeiDou.

```text
NAM,NUM,FIX,SYS,SAT,CLK,TIM,LAT,LON,HAC,MSL,GEO,VAC,SOG,COG,ROL,PIT,YAW,RAC,PAC,YAC,OBS,MAC
```

`CLK` and `TIM` are host and GNSS UTC respectively, in decimal POSIX seconds. `LAT` and `LON` are WGS84 decimal degrees, `MSL` and `GEO` are metres above mean sea level and the ellipsoid, and `SOG` is in knots.

### Hazer CSV-to-JSON forwarding

`csv2dgm -j` reads the trace on stdin and emits a subset of fields as JSON, with `-U HOST:PORT` for UDP and `-D DEVICE` for serial. Use `csvfollow HOST:PORT FILE` for a live trace or `csvplayback HOST:PORT FILE` to replay a recorded trace at approximately its original cadence.

```sh
csv2dgm -j -U 127.0.0.1:5555 < trace.csv
```

## Hazer build and logging setup

### Building and running Hazer from its checkout

Build the Diminuto dependency for `gpstool` from a checkout alongside Hazer, then build Hazer. Source Hazer's generated setup script to set `PATH` and `LD_LIBRARY_PATH` for the two projects from the build tree.

```sh
(cd com-diag-diminuto/Diminuto && make pristine && make depend && make all)
cd com-diag-hazer/Hazer
make pristine && make depend && make all
. out/host/bin/setup
```

### Hazer capture locations and logging

Most scripts save output under `out/${TARGET}/tmp`, with `host` as the usual target and `COM_DIAG_HAZER_SAVDIR` as the override. Set the eight-bit log mask via `COM_DIAG_DIMINUTO_LOG_MASK`, or put a mask in `com_diag_hazer_log_mask.msk` in the `gpstool` working directory for it to read at startup and on SIGHUP.

```sh
export COM_DIAG_HAZER_SAVDIR="$PWD/captures"
export COM_DIAG_DIMINUTO_LOG_MASK=0xfe
```
