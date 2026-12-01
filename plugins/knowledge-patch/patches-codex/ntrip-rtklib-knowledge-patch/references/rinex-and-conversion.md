# RINEX and Data Conversion

## CONVBIN inputs, windows, defaults, and output selection

### RTCM time reference and conversion window

Pass `-tr y/m/d h:m:s` with an approximate time from the RTCM recording so `convbin` can interpret its message times. Use `-ts` and `-te` to bound the conversion, `-span` for a span in hours, and `-ti` for the output observation interval in seconds.

```sh
convbin -tr 2026/12/01 12:00:00 -ts 2026/12/01 12:05:00 -ti 5 base.rtcm3
```

### Raw log format detection

The packaged RTKLIB 2.4.3 `convbin` infers the decoder from the filename, so a `.log` suffix selects Superstar II, `.gps` selects NovAtel OEMV/4/6 or OEMStar, and `.bin` selects Hemisphere Eclipse/Crescent. Override the inference with `-r` when the recording uses a different format.

```sh
convbin -r sbf rover.log
```

### BINEX framing

Use `-r binex` for BINEX input. The packaged decoder documents big-endian forward records with regular CRC (sync byte `0xE2`), with navigation records `0x01-01`, `0x01-02`, `0x01-03`, `0x01-04`, and `0x01-06` and observation record `0x7f-05`.

### CONVBIN defaults and observation selection

**RTKLIB 2.4.1.** The command defaults to RINEX `2.10` and two frequencies, with Doppler and SNR enabled only by `-od` and `-os`. Some `-r` names differ from the live input configuration, including `nov` for `oem4` and `stq` for `skytraq`, and `-ro` passes options to the selected decoder.

```sh
convbin -r stq -od -os rover.stq
```

**RTKLIB 2.4.2.** The 2.4.2 `convbin` default output version is RINEX 2.11, up from 2.10. Select the NV08C BINR decoder explicitly with `-r nvs`.

```sh
convbin -r nvs -v 3.02 receiver.binr
```

The packaged `convbin` defaults to RINEX 2.11 and two frequencies, with `-f` selecting the frequency count. Signal lists for `-mask` and `-nomask` use comma-separated codes such as `GL1C,EL5X`, with the constellation letter before the phase observation code. Use `-x` to exclude a satellite and `-y` to exclude a constellation.

```sh
convbin -nomask GL1W -x G12 -y S rover.ubx
```

### RINEX output naming

`convbin` defaults to the input directory, and `-d` selects a different output directory while `-c staid` enables RINEX naming for that station ID. The explicit navigation filenames are `-g` for GNAV, `-h` for HNAV, `-q` for QNAV, and `-l` for LNAV. Use `-s` for the RTKLIB-format SBAS message file.

```sh
convbin -d rinex -c base base.rtcm3
```

### BeiDou and IRNSS navigation output paths (Demo5)

Demo5 `convbin` accepts `-b FILE` for the BeiDou navigation output and `-i FILE` for the IRNSS navigation output.

### RINEX header fields

Pass slash-separated fields to `-ho` for observer and agency, `-hr` for receiver number, type, and version, and `-ha` for antenna number and type. Use `-hp x/y/z` for the approximate position and `-hd h/e/n` for antenna offsets in height, east, north order.

```sh
convbin -ho 'Operator/Survey' -hr '123/Receiver/FW1' -ha '456/Antenna'   -hp 1111111/-4444444/4444444 -hd 1.5/0.02/0.03 base.ubx
```

### Optional navigation header records

Ionospheric correction, time-system correction, and leap-second records are each off by default in the packaged `convbin`. Request them with `-oi`, `-ot`, and `-ol`, respectively.

```sh
convbin -oi -ot -ol base.ubx
```

### Conversion epoch tolerance (Demo5)

In Demo5 `convbin`, `-tt` sets the observation epoch matching tolerance in seconds, defaulting to `0.005`. For example, use `convbin -ti 1 -tt 0.02 rover.ubx` for one-second output with a 20 ms tolerance.

### Half-cycle handling in conversion (Demo5)

Demo5 `convbin` leaves half-cycle ambiguity correction disabled by default. Enable it with `convbin -halfc rover.ubx`.

## RTKCONV sessions and observation scanning

### RTKCONV multi-session overwrite behavior (RTKLIB 2.4.1)

Enable **Time Start**, **Time End**, and **Unit** for a multi-session conversion and put time keywords in the input and output filenames. RTKCONV overwrites existing outputs without prompting in this mode, so choose an output template that resolves to a distinct file for each session.

### RTKCONV RINEX input and navigation outputs (RTKLIB 2.4.1)

The 2.4.1 conversion procedure describes selecting **RINEX** as the input format to convert observations between RINEX 2 and 3. It describes separate GNAV, HNAV, and QNAV outputs for RINEX 2 and one combined NAV output for RINEX 3.

### RTKCONV observation-type scan (RTKLIB 2.4.2)

Enable **Scan Obs Types** when converting to RINEX 3 so RTKCONV scans the input for available observation types before writing the header and data. With the scan off, RTKCONV derives the header list from the input decoder's default observation types and the **Signal Mask**.

### Dual-band output in RTKCONV

For the F9P PPK workflow, match **Satellite Systems** to the constellations in the raw log and enable both **L1** and **L2/E5b** under **GNSS Signals** to retain observations from both bands.

## Decoder signal, phase, timing, and antenna options

### RTCM MSM and BINEX signal selection (RTKLIB 2.4.2)

Pass space-separated receiver options through RTKNAVI's input **Opt** dialog or as one `convbin -ro` argument. The RTCM 3 MSM and BINEX decoders accept `-GLss`, `-RLss`, `-ELss`, `-JLss`, and `-CLss` to select a signal for the corresponding constellation, and `-EPHALL` to read all ephemerides.

```sh
convbin -r rtcm3 -ro '-GL2X -RL2C -EPHALL' -tr 2013/04/29 12:00:00 -v 3.02 base.rtcm3
```

### Default signal priorities (RTKLIB 2.4.2)

Without explicit selectors, the priority table puts GPS `1C` first on L1 and `2P`, `2Y`, then `2W` on L2, while GLONASS prefers P over C/A on G1 and G2 and Galileo prioritizes `1C` on E1. C callers can use `setcodepri()` and `getcodepri()` in `rtkcmn.c` to change or query these priorities.

### Proprietary signal selectors (RTKLIB 2.4.2)

The NovAtel OEM4/V/6 decoder offers `-GL1P`, `-GL2X`, and `-RL2C`. The JAVAD decoder offers `-GL1W` or `-GL1X`, `-GL2X`, `-RL1C`, `-RL2C`, and `-JL1Z` or `-JL1X`.

### Raw decoder phase and timing options (RTKLIB 2.4.2)

Use `-INVCP` for reversed carrier-phase polarity with u-blox LEA-4T/5T/6T or SkyTraq S1315F, and `-TADJ=tint` to align u-blox or NVS NV08C time tags to multiples of `tint` seconds. For JAVAD, `-NOET` discards the `::` epoch-time message.

```sh
convbin -r ubx -ro '-TADJ=0.1' receiver.ubx
```

### UBX carrier-phase standard deviation checks (Demo5)

`-MAX_STD_CP=n` rejects carrier-phase observations above the receiver's reported standard deviation threshold. The documented decoder limits are `5` for Gen8 and `8` for Gen9. `-STD_SLIP=n` sets a cycle-slip flag above its threshold, and `-MULTICODE` preserves multiple signal codes per frequency.

```sh
convbin -r ubx -ro '-MAX_STD_CP=8 -STD_SLIP=5' rover.ubx
```

### RTCM 3 decoder filters (Demo5)

`-STA=nnn` restricts the decoder to the specified RTCM station ID. `-GALINAV` and `-GALFNAV` select the Galileo ephemeris family, with both families accepted by default. `-INVPRR` reverses the polarity of PhaseRangeRate.

```ini
inpstr2-format=rtcm3
inpstr2-rcvopt=-STA=42 -GALINAV
```

### SBF antenna and measurement block selection (Demo5)

SBF defaults to the main antenna. Use `-AUX1` or `-AUX2` to select an auxiliary antenna, and `-NO_MEAS2` or `-NO_MEAS3` to ignore the corresponding range-measurement block version.

```ini
inpstr1-format=sbf
inpstr1-rcvopt=-AUX1 -NO_MEAS2
```

### RINEX phase shift on input (Demo5)

In post-processing, set `misc-rnxopt1` for the rover and `misc-rnxopt2` for the base. Append a signed shift to a signal selector to add that many cycles to its carrier phase. Separate multiple options with spaces.

```ini
misc-rnxopt1=-GL1C=+0.25 -EL5Q
```

## Legacy RTCM conversion and SBAS logs

### CONVBIN 2.4.1 RTCM message coverage (RTKLIB 2.4.1)

For legacy recordings, the documented conversion set is RTCM 2 types `1,3,9,14,16,17,18,19,22` and RTCM 3 types `1002,1004,1005,1006,1010,1012,1019,1020`. Check that a recording carries supported observation messages before relying on it to produce a RINEX observation file.

### SBAS log framing (RTKLIB 2.4.1)

An RTKCONV SBAS log row carries GPS week, seconds of week, satellite PRN, and message type, followed by `:` and a 29-byte hex payload. The payload omits the 24 parity bits and ends with six zero padding bits after the 226 message bits.

```text
1471 349007 137 25 : C666A0A7F1FE6000027F80000003468000000000000000000000000000
```

### RTCM observation encoding and decoding (RTKLIB 2.4.2)

The stock RTCM 3 decoder accepts MSM4–MSM7, while MSM1–MSM3 and legacy compact messages `1001`, `1003`, `1009`, and `1011` are encode-only. RTCM 2 types `1` and `9` are read-only and unavailable as positioning corrections.

### RTCM SSR message families (RTKLIB 2.4.2)

For orbit, clock, code bias, combined orbit and clock, URA, and high-rate clock corrections, Appendix D lists GPS `1057–1062`, GLONASS `1063–1068`, Galileo `1240–1245`, and QZSS `1246–1251` in that order. The Galileo and QZSS IDs are the draft assignments documented for 2.4.2.

## RINEX 3.04 signal codes and satellite identifiers

### BeiDou legacy B1 and BDS-3 signal codes (RINEX 3.04)

When importing a 3.02 BeiDou file, normalize either `1I/1Q/1X` or `2I/2Q/2X` for the legacy 1561.098 MHz signal to band `2`. In 3.04, band `1` at 1575.42 MHz identifies a different signal, so apply the rewrite only to legacy files.

- Legacy B1 and B3 use `2I/2Q/2X` and `6I/6Q/6X`, respectively. B3A uses `6A`.
- BDS-3 uses `1D/1P/1X` for B1 and `5D/5P/5X` for B2a (data, pilot, combined). B1A uses `1A`. Codeless B1 has `L1N`, `D1N`, and `S1N`.
- At 1207.14 MHz, BDS-2 uses `7I/7Q/7X` and BDS-3 uses `7D/7P/7Z`. The combined B2a+B2b band uses `8D/8P/8X`. For example, `C7Z` is the BDS-3 combined data-and-pilot B2b pseudorange.

### GLONASS CDMA signal codes (RINEX 3.04)

Use `4A/4B/4X` for G1a at 1600.995 MHz (L1OCd, L1OCp, combined) and `6A/6B/6X` for G2a at 1248.06 MHz (L2CSI, L2OCp, combined). Their phase references are `L4A` and `L6A`, with zero inter-signal shift for the other codes in each band. G3 uses `3I/3Q/3X` at 1202.025 MHz.

### QZSS augmentation IDs and signal codes (RINEX 3.04)

RINEX 3.04 assigns all QZSS signals to `J01`–`J09`. Compute the suffix as PRN minus 192 for standard signals and L6D, minus 182 for L1-SAIF/L1S, or minus 202 for L6E (PRNs 204–211 give `J02`–`J09`). Map L5S PRNs 196, 200, and 197 directly to `J02`, `J03`, and `J07`, respectively.

- `1Z` covers historical L1-SAIF and its replacement L1S. Block II L5S uses `5D/5P/5Z` for data, pilot, and combined tracking.
- L6D uses `6S` on both blocks. Block I uses `6L/6X` for L6P and D+P, including the corresponding historical LEX channels. Block II uses `6E/6Z` for L6E and D+E.
- For raw L1 phase alignment, the `L1S` correction is zero on Block I and +0.25 cycle on Block II. The `L1L` correction is +0.25 on both.

### IRNSS observation codes and SBAS identifiers (RINEX 3.04)

IRNSS uses system `I`, band `5` for L5 and band `9` for S. The attributes are `A` for SPS, `B` for restricted-service data, `C` for restricted-service pilot, and `X` for B+C. SBAS uses system `S` with the PRN reduced by 100, so PRN 120 is `S20`. Its observation time defaults to GPS.

## RINEX 3.04 filenames, observations, and metadata

### Long filenames for exchanging files (RINEX 3.04)

The recommended name uses a nine-character station field (`XXXXMRCCC`, with one digit each for monument and receiver and an alpha-3 country code), a source (`R` receiver, `S` stream, `U` unknown), nominal start `YYYYDDDHHMM` in the file's time system, the intended span, and the two-character system/type field. Include the sampling field for observation files and omit it for navigation. Use uppercase ASCII letters and digits within fields, zero-pad numeric fields, and use lowercase extensions. `05Z` means 5 Hz, `01C` means 100 Hz, `30S` means 30 seconds, and `00U` marks an unspecified rate or span.

```text
ALGO00CAN_S_20121601000_01H_05Z_MO.crx.gz
ALGO00CAN_R_20121600000_01D_MN.rnx.gz
```

`.crx.gz` indicates Hatanaka-compressed observation data inside gzip. `.rnx.gz` is gzip around ordinary RINEX.

### Per-system observation lists and fixed-width satellite rows (RINEX 3.04)

Read the type count and order from `SYS / # / OBS TYPES` for the satellite's system, including continuation lines after 13 codes. Encode known tracking attributes for ordinary observations. Each satellite row starts with its three-character ID and uses 16 columns per observation (`F14.3` and one digit each for LLI and SSI). Preserve interior blanks, accept blank or zero missing observations and truncated trailing blanks, and allow rows beyond 80 columns.

```text
C    3 C2I L2I C7Z                                          SYS / # / OBS TYPES
E    2 C1C L1C                                              SYS / # / OBS TYPES
> 2018 11 23 00 00  0.0000000  0  2
C19  23540000.125       12345.625 7  23540003.250
E11  22810000.250       24567.125 8
```

Header labels start in column 61. Keep `RINEX VERSION / TYPE` first and `END OF HEADER` last, put observation lists before DCB and scale records, and keep `PRN / # OF OBS` records immediately after `# OF SATELLITES` when present.

### Epoch flags and mid-file header updates (RINEX 3.04)

On `>` records the flag is in column 32 and the following record count occupies columns 33–35. Flags `0/1` carry observations (`1` indicates a power failure since the preceding epoch). Flags `2/3` mark movement and new site occupation, with at least `MARKER NAME` following flag `3`. Flag `4` introduces header records that can update the active header, `5` marks an external event, and `6` carries slip counts in the observation layout with blank or zero LLI and SSI. Use the record count to skip unhandled events. Event timestamps may be blank when the time is immaterial, and events can share timestamps with observation epochs.

```text
>                              4  1
    30.000                                                  INTERVAL
```

### Loss-of-lock bits and half cycles (RINEX 3.04)

Read LLI on phase observations as a bit mask. Bit 0 (value `1`) signals loss of lock since the preceding observation, bit 1 (`2`) flags a possible half-cycle ambiguity or slip for the current epoch, and bit 2 (`4`) optionally identifies Galileo BOC tracking of an MBOC signal. Skip the affected phase if the solver cannot handle bit 1. For GPS codeless squaring signals such as `L1N` and `L2N`, write the phase in full cycles while resolving ambiguities in half wavelengths. If a phase overflows `F14.3`, wrap it into range and set bit 0.

### Phase alignment and `SYS / PHASE SHIFT` (RINEX 3.04)

Align carrier phase before writing to the constellation and band's reference in Appendix A23 even if that signal is absent from the file. The mandatory header records give the additive correction in cycles (`stored = input + shift`). Subtract a numeric shift to reconstruct the converter input. Use a blank correction for a reference signal, zero when the input was already aligned, and a blank observation code and correction for exceptionally unknown alignment. A blank or zero satellite count applies to the whole system. Use continuation lines after ten satellites.

```text
G L2S -0.25000  03 G15 G16 G17                              SYS / PHASE SHIFT
```

The example applies the GPS `L2S` correction to three satellites. Galileo `L1C` is +0.5 cycle to `L1B`, `L5Q` is −0.25 to `L5I`, and `L6C` is −0.5 to `L6B`. GPS `L2C` has zero shift on Blocks II/IIA/IIR and −0.25 cycle on IIR-M/IIF/III.

### Mandatory GLONASS observation metadata (RINEX 3.04)

`GLONASS SLOT / FRQ #` maps satellite slots to signed FDMA frequency numbers. Put the satellite count on the first line and use continuation lines after eight pairs. `GLONASS COD/PHS/BIS` carries metre biases named by code (`C1C`, `C1P`, `C2C`, `C2P`). Before writing the corresponding phase, add the bias divided by that satellite's wavelength. Use zero for already aligned input and leave all four fields blank when the alignment is unknown.

```text
  2 R01  1 R06 -6                                           GLONASS SLOT / FRQ #
 C1C  -10.000 C1P  -10.123 C2C  -10.432 C2P  -10.634        GLONASS COD/PHS/BIS
```

### Observation scaling and already-applied corrections (RINEX 3.04)

Divide stored observations by the `SYS / SCALE FACTOR` value (`1`, `10`, `100`, or `1000`) before use. A blank or zero observation count applies to all types for that constellation, and omission of the record implies a factor of `1`. `SYS / DCBS APPLIED` and `SYS / PCVS APPLIED` name the program and source of corrections already applied per system.

```text
G   10   1 L1C                                              SYS / SCALE FACTOR
```

### Raw signal strength and the one-digit SSI (RINEX 3.04)

Use `S` observations and `SIGNAL STRENGTH UNIT` set to `DBHZ` for raw carrier-to-noise measurements. If also writing the one-digit SSI, clamp `floor(C/N0 / 6)` to `1`–`9` (for example 48 dB-Hz gives `8`), with blank or zero for unknown strength. Associate SSI with phase, or with code when only pseudorange is available.

### Ionosphere and receiver-channel pseudo-observations (RINEX 3.04)

An `I` observation uses a band digit and blank tracking attribute, with at most one ionosphere value per satellite. At the specified band, add the value in cycles to phase and subtract its wavelength-scaled value in metres from pseudorange. The `X` pseudo-observation likewise leaves the attribute blank. Section 5.13 assigns it band `1`, while Appendix A2 assigns it band `0`. Its value packs up to five receiver channels from `1`–`99` as two digits each, right-justified with `.000` (for example `0910.000` for channels 9 and 10).

### Antenna metadata for moving and tilted installations (RINEX 3.04)

`MARKER TYPE` is required except for `GEODETIC` and `NON_GEODETIC`, and a moving platform may omit `APPROX POSITION XYZ`. Use `ANTENNA: DELTA X/Y/Z` for the antenna reference point in body coordinates and provide attitude separately in the same frame. `ANTENNA: B.SIGHT XYZ` and `ANTENNA: ZERODIR XYZ` are unit vectors in that frame for vehicles or in local north/east/up for a tilted fixed antenna. For fixed stations, `ANTENNA: DELTA H/E/N` locates the antenna reference point relative to the marker. The phase-center record gives a per-system and per-signal offset from the antenna reference point, in north/east/up for fixed stations and body X/Y/Z for vehicles.

### Observation time system and receiver-clock correction (RINEX 3.04)

Put the time system (`GPS`, `GLO`, `GAL`, `QZS`, `BDT`, or `IRN`) in `TIME OF FIRST OBS` for mixed observations, and use it throughout the file and in `TIME OF LAST OBS` if present. `GLO` uses UTC hours and incorporates leap seconds. BeiDou time is nominally 14 seconds behind GPS.

If you report an optional epoch receiver clock offset in seconds, include `RCV CLOCK OFFS APPL`. A value of `1` means the writer subtracted the offset from the epoch, `c × offset` from code in metres, and `frequency × offset` from phase in cycles. A value of `0` leaves the measurements as received. Separately, remove whole time-scale offsets from raw mixed-clock pseudoranges when needed. For example, subtract `c × (GPS − UTC)` from raw GLONASS code measured with a GPS-time receiver clock.

## RINEX 3.04 navigation and meteorological records

### Mixed navigation blocks and continuous weeks (RINEX 3.04)

Use the satellite prefix to choose the layout and record count. GLONASS and SBAS take four lines including the epoch line, and GPS, Galileo, QZSS, BeiDou, and IRNSS take eight. Read the numeric fields by column (`D19.12`), including adjacent signed values. Accept `D`, `d`, `E`, and `e` exponents with two zero-padded digits.

Navigation epochs stay in each system's time scale even in a mixed file. Galileo and IRNSS use continuous weeks aligned to GPS in the broadcast-orbit records. BeiDou's continuous week starts on 2006-01-01. For GPS, Galileo, BeiDou, and IRNSS, adjust the message transmission time by ±604800 seconds when needed to reference the ephemeris week, and use `0.9999E9` for unknown transmission time.

### Navigation time-system correction header (RINEX 3.04)

In `TIME SYSTEM CORR`, 3.04 renames the Galileo-minus-GPS record from `GPGA` to `GAGP` with the same sign. The coefficients give `a0 + a1 × (t − t_ref)` for the fractional offset, excluding leap seconds. Reference weeks use the GPS epoch, with `BDUT` using the BeiDou epoch. Appendix A5 specifies zero reference seconds and week for GLONASS and `a0 = −TauC` for `GLUT` or `+TauGPS` for `GLGP`, with zero drift. Appendix A5 reserves the source and UTC identifier fields for SBAS.

```text
GAGP -2.0081643015D-09-9.769962617D-15 432000 1849          TIME SYSTEM CORR
```

### Leap-second schedule records (RINEX 3.04)

In observation or navigation headers, `LEAP SECONDS` can give the current count, the past or future count, the corresponding continuous week, the system day preceding the event, and `GPS` or `BDS`. A blank system means GPS. GPS-based day numbers are `1`–`7` and weeks count from 1980-01-06. For BDS-only files using BDS leap seconds, days are `0`–`6` and weeks count from 2006-01-01. The example schedules the GPS-to-UTC offset to rise from 16 to 17 seconds at the 2015 leap second.

```text
    16    17  1851     3GPS                                 LEAP SECONDS
```

### BeiDou ionosphere header records (RINEX 3.04)

In navigation files, write `BDSA` and `BDSB` under `IONOSPHERIC CORR` for the two sets of four model coefficients. Include the transmitting satellite number and the BDT transmission hour coded `A`–`X` for 00–23. The header may carry repeated records. When selecting a set, prefer GEO, then IGSO, then MEO.

```text
BDSA   1.0000D-08  2.0000D-08 -3.0000D-08  4.0000D-08 A 10  IONOSPHERIC CORR
```

### Galileo navigation source mask and validity (RINEX 3.04)

Convert the second `BROADCAST ORBIT - 5` field to the nearest integer before testing bits. Bits `0` and `2` denote E1-B and E5b-I I/NAV and can coexist. Bit `1` denotes E5a-I F/NAV and belongs in a separate block. Exactly one of bits `8/9` indicates the pair for clock, `Toc`, and SISA (`8` E5a/E1, `9` E5b/E1). SISA is in metres with `−1` for unavailable or unknown. A source mask of `258` sets bits `1` and `8` for E5a-I F/NAV.

For I/NAV use E1-B and E5b validity and health, plus both BGDs. For F/NAV use E5a validity and health, plus BGD E5a/E1. Ignore the zero-filled inapplicable fields. Preserve separate I/NAV and F/NAV records even when their IOD is the same, and retain later records whose health or data validity changes without an IOD change.

### Constellation-specific navigation fields (RINEX 3.04)

- GPS writes the fit interval in hours, derived from the broadcast flag and IODC. QZSS writes `0` for two hours, `1` for more than two hours, or blank if unknown. QZSS also uses `2` for the L2 channel code, `1` for the L2P data flag, and blank TGD for the broadcast do-not-use pattern.
- BeiDou writes AODE in `BROADCAST ORBIT - 1` and AODC in `BROADCAST ORBIT - 7`, both `0`–`31`. `BROADCAST ORBIT - 6` carries SatH1 and the two group delays relative to B3, in seconds.
- GLONASS writes `−TauN`, `+GammaN`, and frame time in UTC seconds of week on the epoch line. Its health field is the most significant bit of Bn (`0` healthy), and its state vectors use km, km/s and km/s².
- SBAS uses kilometre-based state vectors, GPS epochs, and the start of message transmission referenced to the ephemeris week. Health bits `0`–`3` hold MT17 health, bit `4` marks unavailable MT17 health, and bit `5` marks URA index 15. Use `32767` metres for that URA index.
- IRNSS writes one joint issue of data (`IODEC`). Its health integer uses the two low bits separately, with `2` marking L5 unhealthy and `1` marking S unhealthy.

### Meteorological records and sensor metadata (RINEX 3.04)

Meteorological files use type `M` and GPS epochs with a four-digit year. Write `F7.1` readings in `# / TYPES OF OBSERV` order and continue after eight readings on the first line. Repeat `SENSOR MOD/TYPE/ACC` for each observable and supply `SENSOR POS XYZ/H` for the barometer with ellipsoidal height. Standard fields include `PR` (mbar), `TD` (°C), `HR` (%), `ZW/ZD/ZT` (wet/dry/total delay in mm), `WD` (direction the wind comes from), `WS` (m/s), `RI` (rain increment in tenths of a millimetre since last measurement), and `HI` (nonzero if hail was detected since last measurement).

```text
     3    PR    TD    HR                                    # / TYPES OF OBSERV
                                               1234.5678 PR SENSOR POS XYZ/H
 2018 11 23  0  0 15  987.1   10.6   89.5
```
