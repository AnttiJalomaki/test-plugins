---
name: ntrip-rtklib-knowledge-patch
description: NTRIP / RTKLIB
version: null
license: MIT
metadata:
  author: Nevaberry
---


# NTRIP / RTKLIB

Load this skill for NTRIP caster or VRS setup, RTKLIB and Demo5 streaming,
receiver-log conversion, RINEX handling, positioning, ambiguity resolution,
BNC correction services, or build and decoder troubleshooting.

## Reference index

| Reference | Topics |
| --- | --- |
| [Applications and streaming](references/applications-and-streaming.md) | GUI migration, receiver commands, STR2STR, STRSVR, RTKRCV, RTKPOST, RNX2RTKP, downloads |
| [BNC client](references/bnc-client.md) | Configuration, transports, TLS, RINEX, QC, PPP, SSR combination and uploads |
| [Diagnostics and platforms](references/diagnostics-and-platforms.md) | Builds, traces, input errors, RTKPLOT, solution and status layouts |
| [NTRIP casters and VRS](references/ntrip-casters-and-vrs.md) | Protocol revisions, sourcetables, GGA, VRTK2, authorization, hosted casters |
| [Positioning and ambiguity](references/positioning-and-ambiguity.md) | Modes, masks, weighting, AR, GLONASS biases, antennas, PPP, tides |
| [RINEX and conversion](references/rinex-and-conversion.md) | CONVBIN, RTKCONV, decoder options, signal codes, observation and navigation records |
| [Core and support](references/rtklib-core-and-support.md) | C/Python APIs, format limits, RTCM registries, decoder and patch-level fixes |

## Compatibility changes that affect existing jobs

| Situation | Required distinction or action |
| --- | --- |
| Migrating GUI settings to RTKLIB 2.4.2 | Copy INI files from `C:\Windows` to the installation's `rtklib_2.4.2\bin` directory. |
| Migrating a STR2STR 2.4.1 command to 2.4.2 | `-p` changes from latitude/longitude to latitude/longitude/height; add the third value. |
| Configuring SNR masks | Stock 2.4.2 uses `pos1-snrmask_r` and `pos1-snrmask_b`; the configuration guide uses `pos1-snrmask-r` and `pos1-snrmask-b`. |
| Selecting combined processing in Demo5 | **Combined** resets phase biases; **Combined – no phase reset** carries them over. Older guide builds instead use `pos2-armode`: `continuous` carries states over and `fix-and-hold` resets them. |
| Using M8N raw command profiles | Firmware 3.01 removed `UBX-TRK-MEAS` and `UBX-TRK-SFRBX`; the documented profiles require firmware that still emits them. |
| Restarting BNC | Same-named output files are overwritten by default. `rnxAppend=2` enables append mode for all file types. |
| Using BNC skeletons | RINEX 2 output can use a RINEX 3 or 4 `.skl`; RINEX 3 or 4 output with a skeleton requires the target format. |

The stock and Demo5 `$CLK` and `$SAT` layouts differ. Use the layouts in
[Diagnostics and platforms](references/diagnostics-and-platforms.md), including
the stock receiver ID and Demo5's relative constellation clock biases.

## Known failures and targeted repairs

| Symptom or input | Guidance |
| --- | --- |
| F9P Galileo navigation missing in 2.4.3 b34 | In `src/rcv/ublox.c`, change `raw->len < 44 + off` to `raw->len < 40 + off` and rebuild affected applications. |
| SP3-d with more than 99 satellites fails in b34 | In `src/preceph.c`, use `ns = (int)str2num(buff, 3, 3);` for the header count and rebuild. |
| RINEX OBS has only the last epoch after empty startup records in b34 | Check OBS coverage independently; NAV can still contain the full navigation data. |
| Zero GLONASS phases from MSM4/MSM6 | Supply channels via `1020` or MSM5/MSM7. RTKCONV b34 can also use its configured channel table; CONVBIN requires channels from the feed. |
| MSM output exceeds 64 satellite-by-signal cells | Split observations across `gen_rtcm3()` calls even when some pairs are empty. STRSVR/STR2STR automatic splitting arrived in 2.4.3 b31. |
| UTC or GLONASS processing from 2017-01-01 on the 2.4.2 line | Use p12 or later; p11 omits the December 2016 leap second. |

See [Core and support](references/rtklib-core-and-support.md) for additional
patch-specific stream, conversion, positioning, and GUI repairs.

## Establish NTRIP and VRS connections

A Rev2 rover client should also accept Rev1 `ICY 200 OK`; RTCM can begin
immediately after the status line's CRLF. Use a Rev1 listener for upstream
RTKLIB clients. Rev1 uploads use `SOURCE` with `Source-Agent`; Rev2 uses `POST`.

On Rev1 VRS connections, send WGS 84 GGA on the same socket after `ICY 200 OK`
before waiting for RTCM. Follow the provider's refresh interval, typically
5–60 seconds. A caster can stay silent until GGA is accepted; stricter services
also validate its timestamp, satellite count, and fix status.

In a sourcetable `STR` row, the two fields after longitude indicate the GGA
requirement and solution type. Decode RTCM 1005/1006 to compare the reference
coordinates with the GGA position in the same coordinate system.

For RTK2go rovers, use a valid email address as username without creating an
account; the ignored password can be empty or `none`. Use port 2101 for plain
Rev1/Rev2 and 2102 for Rev2 TLS. Base uploads require a reserved mountpoint and
its assigned password and NTRIP revision.

## Relay, convert, or replay streams

Add `#format` to the input and each output needing conversion. RTCM 3 message
intervals in `-msg` are seconds; `-sta` selects the station ID.

```sh
str2str -in 'serial://ttyUSB0:115200#ubx' -out 'tcpsvr://:22101#rtcm3' \
  -msg '1005(10),1077(1)' -p 48.5 2.2 120 -sta 42 -opt '-EPHALL'
```

In the benchmark-era build, RTCM-to-RTCM conversion drops `1230` because the
converter cannot generate it. Omit format suffixes or turn off **Conversion
From** to relay existing `1230` messages byte for byte.

For Demo5 receiver-port sharing, this serial output carries corrections while
`#1000` exposes receiver bytes on TCP port 1000; `-b 1` returns the first
output's bytes to the caster for VRS feedback. Enable receiver GGA and use its
configured baud rate.

```sh
str2str -in 'ntrip://user:pass@caster.example:2101/VRS' -b 1 \
  -out 'serial://ttyACM0:115200:8:n:1#1000'
```

For timed replay, retain the recording's `.tag` sidecar and use the optional
start offset and speed modifiers:

```sh
str2str -in 'file://rover.ubx::T::+60::x2' -out tcpsvr://:22101
```

## Operate RTKRCV

Start from Demo5's `rtknavi_example.conf`. Set stream types and paths separately;
`inpstr2-nmeareq=single` sends the standalone rover position as GGA, and
`ant2-postype=rtcm` uses base coordinates delivered in RTCM. Use `inpstr3` for an
additional correction feed and `logstr3` for its raw log.

Run `rtkrcv -s -o rtkrcv_pi.conf`, then `status 1` for one-second updates.
Use Ctrl+C to return to the prompt and `stream`, `observ`, `navidata`, or `error`
for diagnostics. `shutdown` exits. Changes through `set` or `load` take effect
after `restart`; `load` and `save` default to `rtkrcv.conf`.

Set `out-outsingle=on` to continue emitting available standalone positions
when corrections are unavailable. Demo5 supports `-nc` without a console and
the spelling `--deamon` to detach.

## Convert and post-process observations

For RTCM conversion, supply an approximate recording time with `convbin -tr`.
Override filename-based decoder selection with `-r`: packaged `convbin` treats
`.log` as Superstar II, so an SBF recording with that suffix needs `-r sbf`.

```sh
convbin -tr 2026/12/01 12:00:00 -ts 2026/12/01 12:05:00 -ti 5 base.rtcm3
```

For F9P conversion in RTKCONV, match **Satellite Systems** to the log and enable
both **L1** and **L2/E5b**. Enable **Scan Obs Types** for RINEX 3 to scan actual
observations before writing the header and data.

Pass rover observations first and base observations second in relative modes.
Include broadcast navigation even with precise products. Quote wildcards for
`rnx2rtkp` expansion. Export RTKPOST options with **Options → Save** and load
with `-k`; explicit CLI options override the file.

```sh
rnx2rtkp -k ppk.conf -p 3 -o station.pos station.obs base.obs broadcast.nav
```

For PPP, select **Precise** and provide orbit and clock products for the
observation interval. Recorded SSR instead needs broadcast navigation and
`brdc+ssrapc` or `brdc+ssrcom` matching the correction reference point.

## Qualify integer fixes and diagnose hold feedback

`pos2-arlockcnt` counts epochs: 150 is about 30 seconds at 5 Hz.
`pos2-arelmask` is the minimum fixing elevation in degrees. Demo5's
`pos2-arfilter=on` delays a new or reacquired satellite when adding it
significantly degrades the AR ratio and can be used with the fixed epoch delay.

`pos2-arthres1` limits position variance before attempting a fix;
`pos2-arminfix` counts consecutive fixed epochs before hold. Demo5's zero AR
ratio means it was never computed for that epoch; persistent startup zeros
can reflect position variance above the fixing threshold.

Hold feedback can sustain a false fix and inflate both the ratio and fixed
fraction. Reprocess in Continuous mode to check without hold feedback.
Demo5 b26b defaulted `pos2-varholdamb` to `0.001`; the August 2024 manual gives
`0.1`. Larger values weaken feedback and make false fixes easier to release.

For mixed receivers with GLONASS Auto Cal problems, check the inter-channel
hardware bias. GLONASS **Fix-and-Hold** can be used when the bias is unknown;
its bias calibration begins after the first GPS hold.

## Run BNC jobs and correction products

BNC uses `--nw --conf job.bnc` for a background job and repeated `--key name
value` overrides. Prefix PPP keys with `PPP/`; checkbox values are `2` enabled
and `0` disabled. Quote values containing spaces or list separators.

```sh
bnc --nw --conf job.bnc --key rnxAppend 2 --key PPP/minObs 5
```

For online headless reloads, configure `onTheFlyInterval` to reread
`mountPoints`, `outWait`, `outSampl`, and `outFile` at interval boundaries.
Transport `2s` selects Rev2 TLS. BNC 2.13.7 adds timeout recovery for `2` and
`2s` outages and maps QZSS L1C/B to RINEX `1E`.

BNC PPP accepts APC-referenced corrections; an empty corrections selection
produces single-point positioning. A change in incoming IOD SSR resets all
PPP ambiguities. **Combine Corrections** combines clocks while copying one
input's orbits, with failover when that source drops out. A weight factor
above `1` increases clock sigma and reduces the input's contribution.

## Inspect failures and preserve record semantics

Start GUI **Output Debug Trace** at level 2 for input and setup diagnostics;
level 3 adds AR details, 4 stream diagnostics, and 5 solution matrices.
A leading `1` is an error and `2` a warning, so level 1 can miss the explanation.

For persistent `Q=0`, check time overlap and navigation coverage. Large
startup outliers across all satellites with persistent `Q=2` can indicate
base coordinates from another station or recording.

RINEX phase shifts are additive when writing (`stored = input + shift`);
subtract the numeric shift to reconstruct input. Divide stored observations
by `SYS / SCALE FACTOR`. Preserve separate Galileo I/NAV and F/NAV records
even with the same IOD, and later records whose health or validity changes.
