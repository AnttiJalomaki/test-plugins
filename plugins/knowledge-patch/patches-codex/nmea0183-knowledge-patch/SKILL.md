---
name: nmea0183-knowledge-patch
description: NMEA 0183
version: "4.30"
license: MIT
metadata:
  author: Nevaberry
---


# NMEA 0183 Knowledge Patch

Load this skill when wiring NMEA interfaces, interpreting navigation sentences,
configuring receiver output, integrating OpenCPN, or using the documented parsers
and capture tools. The references contain field layouts, commands, examples,
receiver-specific behavior, and NMEA 2000 installation and capture guidance.

## Reference index

| Reference | Topics |
| --- | --- |
| [Protocol and wiring](references/protocol-and-wiring.md) | Polarity, isolation, loading, port rates, checksums, queries, NMEA 2000 wiring and CAN captures |
| [GNSS and receiver output](references/gnss-and-receiver-output.md) | GNSS sentence changes, EBP, GGA profiles, talker selection, quality, UTC, PPS, receiver configuration |
| [Sentences and navigation](references/sentences-and-navigation.md) | Steering, routes, waypoint timing, validity, legacy layouts, vessel measurements, distress |
| [OpenCPN integration](references/opencpn-integration.md) | Core and Dashboard inputs, uploads, heading, targets, buddy reports, DSC expansion |
| [Parsers and tools](references/parsers-and-tools.md) | Rust streaming, Hazer decoding, diagnostics, capture, routing, PPS, CSV, JSON, builds |
| [Garmin and SiRF extensions](references/garmin-and-sirf.md) | PGRM configuration and output, PSRF commands, ephemeris, power modes, beacon data |
| [Inertial and motion output](references/inertial-and-motion.md) | sbgECom quality, DVL, depth, IMU, attitude, heave, status masks, lever arms |

## Compatibility changes and parsing traps

Release 2.102.3 aligned GGA talker IDs with NMEA 0183 v4.11, but legacy
`NMEA-GP-GGA_*` profiles can still carry multi-constellation data under `GP`.
That prefix alone does not establish a GPS-only fix.

The source suffix in `NMEA-GN-GGA_*` profiles is absent from the transmitted
sentence, so enable one GGA source per port. These profiles report ellipsoidal
height and leave both geoid-separation fields empty. High-precision output can
exceed the standard 82-character limit.

Verify raw sentences before normalizing fields: the documented `VTG` receiver
uses a literal ASCII space for magnetic course, and that space contributes to
the checksum. A v1.5 `APB` can omit the checksum; allow that on the v1.5 input
path and validate any checksum present.

Older `GLL` can stop after the longitude hemisphere, with no UTC or validity
field. In the NMEA 0183 v2.3 mode profile, only `A` and `D` indicate reliable
data; `E`, `N`, `S`, and an empty field mean estimated, invalid, simulated, and
unspecified mode. The trailing mode was added to `RMC`, `RMB`, `VTG`, and `GLL`
and can also appear on `BWC` and `XTE`.

The legacy `PGRMC` layout uses field 11 value `2` for no filtering and field 12
for PPS. Revision C uses field 11 values `2`–`255` as filter seconds, leaves
fields 12–13 empty, and puts the dead-reckoning validity interval in field 14.
The exact layouts and examples are in the Garmin and SiRF reference.

For sbgECom `PASHR`, decode heave using the configured log ID: `2` is positive
down and `12` is positive up. Documented `PSBGB`, `PHOCT`, `INDYN`, and
`PTNL,GGK` frames can exceed 82 characters including terminators; size the
input buffer for the configured output.

## Selecting GNSS sources, quality, and timing

`NMEA-GN-GGA_GNSS1` and `NMEA-GN-GGA_GNSS2` expose individual receivers.
`NMEA-GN-GGA_GNSS` requires valid fixes from both, averages time and position,
and takes fix type, satellite count, and DOP from the best receiver.

`NMEA-GN-GGA_FUSION` uses fusion time and position. Its quality follows the best
GNSS receiver while fusion uses GNSS, becomes `6` during dead reckoning, and
becomes `0` when fusion is invalid, including before initialization even if a
receiver already has a valid fix.

Use `NMEA-GN-GGA_GNSS1TOS`, `NMEA-GN-RMC_GNSS1TOS`, or
`NMEA-GN-ZDA_GNSS1TOS` with GNSS1 PPS. The GGA form emits strict output at 1 Hz
on the GNSS1 second boundary regardless of the high-precision setting.

`NMEA-GN-GGA_NTRIP` requests a virtual reference station with strict 1 Hz GGA,
GNSS-synced system time, and a position retained for up to 30 seconds in the
priority order GNSS1, GNSS2, fusion. Its quality, satellite count, and DOP are
synthetic: `1`, `10`, `02.00` with a position; `0`, `0`, `99.99` without one.

On receivers with `NMEATALKER`, the factory default `NMEATALKER GP` restricts
affected logs to GPS. Use `AUTO` for multi-constellation output from `GPGLL`,
`GPGRS`, `GPGSA`, `GPGST`, `GPGSV`, `GPRMC`, and `GPVTG`.
The reference lists inertial and fixed-talker exceptions, including `GPGGA`
retaining `GP` under `AUTO`.

```text
nmeatalker auto
log gprmc ontime 1
```

For the integrated GNSS/INS receiver, `GPGGA` uses `BESTPOS`, which can include
INS. Its INS-solution DOP updates at 1 Hz even if GGA is logged faster.
`GPGGA` and `GPRMC` can emit UTC with default parameters before a valid almanac;
check that the `TIME` UTC status is `VALID` for real almanac parameters.

That receiver uses GGA quality `9` for WAAS/SBAS. TerraStar-L PPP uses `1` while
converging and `2` when converged; TerraStar-C PRO and TerraStar-X use `2` and
`5` respectively. Read `BESTPOS` to distinguish these from other fix types.

## Wiring and combining streams

Connect talker `A/+` to listener `A/+` and `B/-` to `B/-`. At idle and logic `1`,
including the stop bit, `A` is negative relative to `B`; logic `0`, including
the start bit, makes `A` positive relative to `B`.

Use shielded twisted pair and bond each listener cable shield to the talker
chassis only. A v2.0+ listener must be opto-isolated, receive 2.0 V differential
while drawing at most 2.0 mA, and withstand ±15 V differential without damage.

For a single-ended talker, connect data to listener `RX A/+` and signal ground
to `RX B/-`. For a ground-referenced differential talker feeding a single-ended
listener, connect `TX A/+` and signal grounds, leaving `TX B/-` open. Use `B/-`
as the return only when the output is explicitly rated for that wiring.

Talkers drive during idle: give each talker a separate multiplexer input.
Use a buffer if combined listener load exceeds the talker's drive rating.
Connect computers through an opto-isolated NMEA-to-RS-232 adapter or an isolated
NMEA-to-USB interface. Configure both ends for a rate their actual ports support.

## Steering and OpenCPN integration

`APB` field 8 is origin-to-destination bearing, field 11 is present-position
bearing to the destination, and field 13 is heading to steer; each has its own
following `M` or `T`. Some autopilots interpret field 8 as present-position
bearing, which can produce incorrect steering when off course.

For an active destination, `RMB` field 12 is closing velocity in knots:
`SOG × cos(COG − bearing)`, with a common angular reference. Arrival in field 13
is separate from receiver status in field 1. Prefer measured `XTE` over
dead-reckoning `XTR` when available.

OpenCPN core skips `BOD` and received `RTE`, while GPS uploads send `WPL` and
`RTE`. Enable **Treat WPL sentences as APRS position reports** in AIS settings
to interpret incoming `WPL` that way. Dashboard input support has its own list.

OpenCPN uses variation from `HDG` when magnitude and the `E`/`W` flag are both
present, otherwise `RMC`, then manually selected variation if configured or
the WMM plugin. For `THS`, it uses only autonomous mode `A`.

Dashboard legacy `MDA` reads only pressure in bars from the second value/unit
pair, accepting 0.8–1.1. Use `XDR` for supported temperature and attitude data;
the reference lists the exact type, unit, and transducer-name combinations.

## Receiver commands and inertial output

`PGRM` configuration inputs leave empty fields unchanged and accept a shortened
sentence ending after the last supplied field. End commands with `\r\n`;
checksums are optional in this input profile and use uppercase hex when supplied.

`PSRF` commands require all required fields, a two-digit checksum, and `\r\n`.
The receiver processes them in NMEA mode; from binary mode, use binary message
ID `129` to switch first. `PSRF103` can disable output checksums but still
requires the input checksum. Its periods count seconds normally and wake
cycles in TricklePower mode.

sbgECom uses class `0x02` for standard outputs and `0x03` for proprietary output.
An unaligned INS can report GGA quality `0` even with a receiver RTK fix.
Its INS quality codes derive from estimated horizontal position deviation;
GNSS-sourced data uses the usual GNSS quality and DOP definitions.

sbgECom `VBW` needs valid bottom and water tracking from the DVL. `DPT` needs
valid external pressure-sensor data and copies surface-referenced depth in
metres, positive down. `ROT` needs valid roll, pitch, and heading; otherwise it
emits an empty rate with status `V`.

## Streaming parsers and capture tools

With Rust `nmea0183` 0.6.0, keep one `Parser::new()` per stream and feed raw bytes
without line splitting. `parse_from_byte(u8)` returns `None` until a result is
available; `parse_from_bytes(&[u8])` retains partial sentences across chunks.
Continue feeding the same parser after a format error. The public Galileo
variant is `Source::Gallileo`.

The crate's `strict` feature sets `MAX_SENTENCE_LENGTH` to 79 characters;
building without `strict` accepts up to 120. Its overview lists `GSA` and `GSV`
parsing as planned despite exposing structs, so verify those decoders with
receiver input if needed.

For Hazer's NMEA, UBX, and RTCM parsing functions, a nonnegative return means
valid input and updated structures. A negative return with `errno == 0` means
a valid record without a solution and leaves structures untouched; positive
`errno` with a negative return means invalid input.

Use `gpstool -C FILE` for raw input and `-Q FILE` for validated frames.
Protocol masks for `-g`, `-k`, and `-q` use NMEA=1, UBX=2, RTCM=4, CPO=8.

```sh
gpstool -S receiver.log -P -C raw.log -Q validated.nmea -q 1
```

For Hazer, prefer the GSA System ID when present and treat satellite-number
inference as a fallback for older output. Its CSV trace writes unavailable
values as `0.`; `CLK` and `TIM` are host and
GNSS UTC in decimal POSIX seconds. The parser reference includes routing,
device writes, PPS, CSV-to-JSON forwarding, and build commands.

## GNSS sentence additions and NMEA 2000 captures

When upgrading GNSS decoders to NMEA 0183 v4.30, review its sentence definitions
and use its expanded GNSS Identification Table, including RINEX observation
codes. `GIR` carries enhanced integrity information, `GRP` high-accuracy
positioning, `GGC` and `GCF` autonomous-platform integration, and `GSN` SBAS
information. `RLM` improves search-and-rescue support. Use the main standard's
sentence definitions on standard-speed and high-speed ports.

On a single NMEA 2000 backbone, allow up to 50 devices, 6 m per drop, and 78 m
total drops; count drops separately from a Micro backbone's 100 m limit.

Fast Packet carries up to 223 payload bytes. Group fragments by CAN identifier
and the sequence counter in byte 0; order by that byte's frame counter. Strip
transport bytes and pass the payload length declared in frame 0's byte 1 to
the PGN decoder.

An engine gateway may publish only a subset of J1939 data. Decode original
J1939 PGNs with a J1939 DBC. For missing engine PGNs, capture the diagnostic bus
on a separate CAN input and verify the connector pinout before attaching it.
