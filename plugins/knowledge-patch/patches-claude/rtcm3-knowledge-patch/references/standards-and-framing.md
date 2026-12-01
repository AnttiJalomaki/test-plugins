# Standards and framing

## Specifications and assignment registries

### RTCM publication versions

Use RTCM `10403.4` with Amendment 1 (2024-11-01) as the Version 3 format reference and `10402.3` for Version 2.3. The application-layer specification for NTRIP Version 2 is `10410.1`. (Published standards; source: `sources/_index-rtcm-standards.md`)

### Proprietary message and SSR provider assignments

Use the published CSV registries to look up RTCM 3 message assignees and the IDs carried in the SSR provider field `DF414`. [Proprietary message types, Table 3.6-1](https://www.rtcm.org/assets/Standards/RTCM%20SC104%20-%20Version%203%20Proprietary%20Message%20Types.csv) · [SSR provider IDs](https://www.rtcm.org/assets/Standards/RTCM%20SC104%20-%20Version%203%20SSR%20Provider%20IDs.csv)

## Radio interoperability

### Interoperable RTK radio framing

For over-the-air RTK interoperability across radio brands, use the DGNSS radio-layer standard `13500.1`. RTCM publishes worked examples for generating the radio header and payload. [Header example](https://www.rtcm.org/assets/Standards/HeaderGeneration13500.png) · [Payload example](https://www.rtcm.org/assets/Standards/PayloadGeneration13500.png)

## RTCM 2 decoding and conversion

### RTCM 2 word framing and header

Unpack six data bits per serial byte and restore the MSB-first word order. Each 30-bit word carries 24 data bits followed by six GPS-style parity bits, and parity checking depends on the preceding word.

- Word 1 starts with the 8-bit preamble `0x66`, then a 6-bit message type and a 10-bit station ID.
- Word 2 starts with the 13-bit modified Z-count, then a 3-bit sequence number, a 5-bit length field, and a 3-bit station health code. Health `0b111` indicates station failure. (Version 2 framing; source: `sources/rtcm3-wiki-rtcm-sc104.md#version-2`)

### RTCM 2 Type 1 correction records

Read satellite records as a contiguous bitstream across the 24-bit word payloads. Each 40-bit record contains, in order, a 1-bit scale selector, 2-bit UDRE, 5-bit satellite ID, 16-bit pseudorange correction, 8-bit range-rate correction, and 8-bit issue of data. Three records fill five word payloads, and unused bits in the last payload word alternate ones and zeros. (Version 2 correction packing; source: `sources/rtcm3-wiki-rtcm-sc104.md#version-2`)

### RTCM 2 correction and auxiliary message types

Type `2` carries GPS correction updates, Type `9` is an alternative to Types `1` and `2`, and Type `6` is a null fill message. Type `16` carries ASCII text and Type `59` is proprietary. (Version 2 message types; source: `sources/rtcm3-wiki-rtcm-sc104.md#version-2`)

### RTCM 2 minor-version message support

Version 2.1 adds RTK observations in Types `18` and `19` and observation corrections in Types `20` and `21`. Version 2.2 adds GLONASS Types `31`–`37`, with `31` and `32` corresponding to GPS Types `1` and `2`. Version 2.3 adds antenna identification and description in Type `23` and antenna height in Type `24`. (Version 2 evolution; source: `sources/rtcm3-wiki-rtcm-sc104.md#version-2`)

### RTCM 2 to RTCM 3 observation conversion

When converting an RTCM 2 stream, decode the observations before encoding them into RTCM 3. For example, dual-frequency GPS carrier phase and pseudorange split across RTCM 2 Types `18` and `19` can be combined in RTCM 3 Type `1003`. The original RTCM 3.0 release defined Types `1001`–`1013`, so verify support for later assignments on early Version 3 equipment. (Version 3 formats; source: `sources/rtcm3-wiki-rtcm-sc104.md#version-3`)
