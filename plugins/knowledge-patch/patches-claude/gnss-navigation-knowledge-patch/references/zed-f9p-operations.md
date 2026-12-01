# ZED-F9P Operations

## Hardware, configuration, and port defaults

### Receiver variants and signal combinations

The `-01B`, `-02B`, `-04B`, and `-05B` use GPS and QZSS L1/L2, GLONASS L1OF/L2OF, Galileo E1/E5b, and BeiDou B1I/B2I by default. The `-15B` defaults to GPS L1 C/A, GLONASS L1OF, Galileo E1/E5a, BeiDou B1I/B2a, and QZSS L1/L5. (Integration manual, §3.1.2)

Enable both the constellation and its signal keys under `CFG-SIGNAL-*`, pairing the two bands except for the permitted GPS L1-only and BeiDou B1-only combinations. An unsupported combination returns `UBX-ACK-NAK` and can emit `inv sig cfg`. QZSS requires GPS, and SBAS requires GPS or Galileo. On an E5b variant, enable Galileo with `CFG-SIGNAL-GAL_ENA=1`, `CFG-SIGNAL-GAL_E1_ENA=1`, and `CFG-SIGNAL-GAL_E5B_ENA=1` together. (Integration manual, §3.1.4.3)

### Generation 9 configuration and acknowledgments

Use `UBX-CFG-VALSET`, `VALGET`, and `VALDEL` for the key-value configuration database. Target RAM for changes until the next reset or power-down, BBR for retention while backup power is present, and flash for persistent settings. Wait for the configuration response before sending the next write. Sending commands back to back can pause input processing and produce `wait for cfg ACK`. (Integration manual, §3.1)

### UART defaults and firmware limits

Both UARTs default to 38400 baud, 8N1. UART1 and USB emit NMEA by default. UART2 defaults to RTCM input, adds SPARTN input from HPG 1.30, and has no periodic output enabled. HPG 1.30 adds configurable UBX input and output on UART2, with UBX input enabled by default from HPG 1.32. Keep UART1 or another full host interface available for startup output, firmware loading, safeboot, and backup functions. (Integration manual, §3.1.3)

### Per-port message cadence

Set a `CFG-MSGOUT-*` key for the specific port and enable the matching output protocol. For example, `CFG-UART1OUTPROT-UBX=1` and `CFG-MSGOUT-UBX_NAV_PVT_UART1=2` emit PVT every second navigation epoch. Nonperiodic `UBX-INF-*` and NMEA TXT output use `CFG-INFMSG-*` instead. (Integration manual, §3.1.4.2)

### High-precision NMEA output

Set `CFG-NMEA-HIGHPREC=1` for seven fractional digits in latitude and longitude and three in altitude. The extension requires compatibility mode and the 82-character output limit to be disabled. (Integration manual, §3.1.4.5)

### Configuration lock persistence

On HPG 1.30 and later, test `CFG-SEC-CFG_LOCK=1` on the RAM layer first. A lock active in RAM prevents writes to every configuration layer. A RAM-only lock clears on power cycle, a BBR lock lasts while backed up, and a flash lock is cleared by a firmware upload that erases flash. (Integration manual, §3.14.4.3)

## Static bases and RTCM correction streams

### Configuring survey-in with receiver keys

Use the following `UBX-CFG-VALSET` example for a temporary base and monitor progress with `UBX-NAV-SVIN`. To establish corrected base coordinates, apply corrections in rover mode first, then enter the result as a fixed base position. (Integration manual, §3.1.5.5 and Appendix C.1)

```text
CFG-TMODE-MODE           = SURVEY_IN
CFG-TMODE-SVIN_MIN_DUR   = 60       # seconds
CFG-TMODE-SVIN_ACC_LIMIT = 50000    # 5 m in 0.1 mm units
```

### Fixed base coordinate precision

With `CFG-TMODE-MODE=FIXED` and `CFG-TMODE-POS_TYPE=ECEF`, use `CFG-TMODE-ECEF_X`, `_Y`, and `_Z` for centimetres and the matching `_HP` keys for the finer position component. `CFG-TMODE-FIXED_POS_ACC` contributes to the reported accuracy estimate, so set the coordinates themselves from the measured antenna reference point. (Integration manual, §3.1.5.5.2)

### RTCM input compatibility

The receiver accepts RTCM 3 MSM4, MSM5, and MSM7 for GPS, GLONASS, Galileo, and BeiDou, and its base can emit MSM4 or MSM7. HPG L1L5 1.40 omits the legacy GPS and GLONASS observations `1001–1004` and `1009–1012` and the moving-base messages. Check incoming message types with `UBX-RXM-RTCM`. (Integration manual, §3.1.5 and Appendix C.2)

### RTCM stream consistency

Match the reference-station ID in `1005` or `1006` to the MSM observation messages. Supply `1230` or `1033` for GLONASS ambiguity fixing, otherwise GLONASS ambiguities remain float. Broadcast all observations at the same rate and use one MSM type across constellations. Apply identical RTCM output settings on every enabled port to preserve correct multiple-message bits. The reference-position message can have a separate, slower cadence. (Integration manual, §3.1.5)

### Forwarding RTCM from an I²C base

With the GNSS Arduino library in the GPS-RTK2 guide, enable the correction messages on `COM_PORT_I2C`. The library separates RTCM from mixed NMEA output and delivers each RTCM byte through `SFE_UBLOX_GNSS::processRTCM(uint8_t incoming)`, where the sketch can forward it to its correction transport. (Headless base and RTCM callback)

### RTCM reference-station filtering

From HPG 1.13, set `CFG-RTCM-DF003_IN` to the desired station ID with `CFG-RTCM-DF003_IN_FILTER=RELAXED` for the recommended filter policy. Set `CFG-RTCM-DF003_OUT` on a base to stamp its station ID in messages carrying DF003. (Integration manual, §3.1.5)

### RTK ambiguity policy and status

HPG 1.50 adds `CFG-NAVHPG-DGNSSMODE=RTK_CAR` for conservative fixing, which can increase time to fix or leave more solutions float. RMC and GNS distinguish float and fixed with mode `F` and `R`, while GLL and VTG report `D` for both. On `RTK_STAT`, blinking means a valid correction stream is in use with no fixed solution, steady low means fixed, and high means no carrier solution. (Integration manual, §3.1.5.4 and §3.9.8)

### Correction expiry and output reference frame

RTCM older than `CFG-NAVSPG-CONSTR_DGNSSTO` is discarded, with a default of 60 seconds. If SBAS is enabled and available, it can take over after this interval. Corrected positions use the provider's reference frame, so track correction mode when comparing coordinates across fallback to standalone or SBAS. (Integration manual, §3.1.5.4, §3.3, and Appendix B)

### ZED-F9P long-baseline warning

Beyond roughly 10 km from the correction station, the rover can report `WARNING: DGNSS baseline big: 10km` and still maintain an RTK fix with degraded accuracy. (RTK reference station distance)

### VRS corrections over UART2

For a VRS mountpoint, return rover GGA to the caster. When the NTRIP client is attached to UART2, enable NMEA output for UART2 in `UBX-CFG-PRT` and enable GGA on that port while keeping RTCM input enabled. (Integration manual, Appendix C.2) · (VRS receiver preset)

## Moving bases and relative heading

### Moving-base RTCM and relative heading

Send `4072.0` with every observation epoch and match the measurement and navigation rates on both receivers. HPG 1.12 requires MSM7 and `4072.1` as well. From HPG 1.13, use MSM4 or MSM7 and omit `4072.1`. A moving base can take external RTCM corrections for its absolute position while generating the moving-base stream. (Integration manual, §3.1.5.6)

Aim for link latency below the navigation period minus 50 ms. The rover can reduce the effective rate to 1 Hz to wait for matching observations and marks the relative position invalid if those observations miss the deadline. Gate the heading on `UBX-NAV-RELPOSNED.relPosValid` and `relPosHeadingValid`. On HPG 1.12 the matching limit is 700 ms and the rover can report up to 3 seconds of extrapolated data with `refPosMiss` or `refObsMiss`. (Integration manual, §3.1.5.6)

## SPARTN and CLAS correction inputs

### SPARTN messages required for fixing

From HPG 1.30 the receiver implements a subset of SPARTN 2.0.1. It consumes GPS, GLONASS, and Galileo OCB (`SM 0-0/1/2`), HPAC (`SM 1-0/1/2`), and area definitions (`SM 2-0`). BeiDou `SM 0-3` and `SM 1-3` are listed from HPG L1L5 1.40. HPAC must carry a tropospheric model to reach RTK fixed. Group and embedded authentication are unsupported. (Integration manual, §3.1.6.1)

### SPARTN source selection

The host selects one source with `CFG-SPARTN-USE_SOURCE`. Use `IP` for raw SPARTN frames, including frames unpacked by the host, or `LBAND` for intact `UBX-RXM-PMP` messages. For the latter, enable both UBX and SPARTN input on the receiving port. Use `UBX-RXM-COR` to check the source, subtype, and whether the receiver used the correction. (Integration manual, §3.1.6.2)

### SPARTN dynamic keys

Poll `UBX-RXM-SPARTNKEY` at startup and load the current key followed by the next key using the same message. The receiver promotes the next key on expiry of the current one. Replenish the pair before the last key expires and check encryption and decryption status for the selected stream in `UBX-RXM-COR`. (Integration manual, §3.1.6.3)

### CLAS corrections

Pass `UBX-RXM-QZSSL6` from the external L6 receiver through unchanged. Check application of the corrections per signal using `UBX-NAV-SIG.corrSource` and check message use in `UBX-RXM-COR`. The manual recommends a receiver reset when changing correction type among CLAS, SPARTN, and RTCM. (Integration manual, §3.1.6.4–5)

## Navigation solutions, integrity, and validity

### Independent standalone navigation output

Enable the secondary solution and its port-specific messages separately. Both solutions use the same navigation epochs, with the primary `UBX-NAV-*` series ending at `UBX-NAV-EOE` before the `UBX-NAV2-*` series ending at `UBX-NAV2-EOE`. Counterpart messages have identical payload layouts. Use `CFG-NAV2-SBAS_USE_INTEGRITY` to set the secondary policy independently. (Integration manual, §3.2)

```text
CFG-NAV2-OUT_ENABLED         = 1
CFG-UART1OUTPROT-UBX         = 1
CFG-MSGOUT-UBX_NAV2_PVT_UART1 = 1
```

### SBAS selection and integrity

From HPG 1.13 use `CFG-SBAS-PRNSCANMASK` to restrict the receiver's choice of primary correction satellite to the intended service, and inspect corrections applied in `UBX-NAV-SBAS`. When `CFG-SBAS-USE_INTEGRITY` applies, the navigation engine excludes every signal without integrity data, including all non-GPS signals. The receiver requires integrity data for at least five GPS satellites before applying it. (Integration manual, §3.3)

### QZSS SLAS measurement policy

From HPG 1.13, enable `CFG-SIGNAL-QZSS_L1S_ENA` and `CFG-QZSS-USE_SLAS_DGNSS` to use SLAS corrections and inspect them in `UBX-NAV-SLAS`. With `CFG-QZSS-USE_SLAS_RAIM_UNCORR=1`, the receiver tries to use corrected measurements exclusively and drops the corrections if the required corrected measurements are unavailable. With the key cleared it can mix corrected and uncorrected measurements. (Integration manual, §3.4)

### Fix validity and motion filters

Check `UBX-NAV-PVT.gnssFixOK` before consuming a position. The `CFG-NAVSPG` input and position output filters apply to ordinary fixes, while the RTK engine handles float and fixed validity internally. With the low-speed course filter inactive, inaccurate velocity or speed below 0.1 m/s can freeze course over ground at its previous value. RMC and VTG omit the frozen value by default. (Integration manual, §3.1.8)

### Per-axis protection levels

From HPG 1.30, use `UBX-NAV-PL.plPos1/2/3` as per-axis confidence intervals. Check `plPosValid=1` and a valid `plPosFrame` before interpreting the axes or comparing them to application limits. The per-axis probability that the true error exceeds the interval is `tmirCoeff × 10^tmirExp` percent per epoch. (Integration manual, §3.7)

### Geofence uncertainty and state

Configure up to four circles using `CFG-GEOFENCE-*` and read each state and the union in `UBX-NAV-GEOFENCE`. The union is inside if any circle is confidently inside, outside if all are confidently outside, and unknown otherwise. The optional status pin represents unknown as high, so use the UBX message when the host needs to distinguish unknown from a high level representing a configured state. (Integration manual, §3.5)

## Host transports, recording, and retained state

### On-receiver flash logs

Create one circular or stop-on-full log with `UBX-LOG-CREATE` and enable recording with `CFG-LOGFILTER-RECORD_ENA=1`. Fix records hold valid positions and round latitude and longitude to millionths of a degree and time to whole seconds. Use host capture of `UBX-RXM-RAWX` and `UBX-RXM-SFRBX` when recording for PPK. (Integration manual, §3.6) · (PPK preset)

Retrieve with `UBX-LOG-RETRIEVE` in batches of at most 256 entries. Wait for each batch to finish before sending another logging command, since that interrupts retrieval. Pause recording first if a circular log could overwrite entries being downloaded. (Integration manual, §3.6.5)

### UART throughput and baud changes

UART has no hardware flow control and drops new messages when its output buffer fills. After a baud-change command, wait about 100 ms before sending at the new rate. More than 100 receive framing errors in a second can shut off UART RX until the end of that interval. (Integration manual, §3.8.1)

### I²C and SPI stream reads

Read the pending I²C byte count at `0xFD/0xFE` and the stream at `0xFF`. A single-byte I²C write selects a register, so send at least two bytes per message-write transaction. `CFG-I2C-ADDRESS` stores the address shifted left one bit, such as `0x84` for bus address `0x42`. Leave `D_SEL` open for I²C and UART1, or select SPI by pulling it low. (Integration manual, §3.8.2–3)

On SPI, capture the byte read during every byte written, clock with `0xFF` when idle, and discard that fill value only outside messages. If using `TX_READY` to avoid polling, read back its configuration because a port ACK can still leave the pin disabled, and allow for up to 16 pending bytes after it deasserts. The default I²C/SPI scheduler stops after about two seconds of inactivity. Extended TX timeout instead lets the pending queue reach 4 kB. (Integration manual, §3.8.3 and §3.9.5)

### Navigation state across shutdown

Use backup power on `V_BCKP` to retain operational state, aiding data, and the real-time clock across loss of main power. The host can also use `UBX-UPD-SOS` for save-on-shutdown to flash or store and replay the messages from a `UBX-MGA-DBD` navigation database dump. (Integration manual, §3.11.2)

## UTC and time-pulse integration

### UTC validity and signed nanoseconds

Use `iTOW` to associate messages from the same epoch. For absolute UTC, check `validDate`, `validTime`, and `fullyResolved` in `UBX-NAV-PVT`, and use the confirmation flags when `confirmedAvai` is set. Add signed `nano` to the reported whole-second UTC date and time, allowing rollover into the previous day or year. The calendar fields are rounded to match NMEA, so midnight with `nano=-700000` means 23:59:59.999300000 on the previous day. (Integration manual, §3.12.3–7)

### Time-pulse reference and delay

Select the grid using `CFG-TP-TIMEGRID_TP1` and the UTC realization using `CFG-NAVSPG-UTCSTANDARD`. Match the enabled GNSS signals to that grid and expect a possible cold-start wait for UTC conversion data. A positive antenna cable delay advances the pulse, while a positive user delay retards it. Keep both the high and low intervals at least 50 ns when enabling output. (Integration manual, §3.13.1)

### Associating timing messages with pulses

For one `UBX-TIM-TP` per pulse, use `CFG-RATE-MEAS=1000` ms and a 1 Hz time pulse. Each message describes the next pulse. If multiple reports precede an edge, use the last for its most accurate quantization error. For external edges, enable `UBX-TIM-TM2` to get only the final rising and final falling edge seen on EXTINT between measurement epochs, with the configured `CFG-TP-*` delays applied. (Integration manual, §3.13)

## Interference monitoring and navigation decoding

### Receiver interference monitoring

Use `UBX-SEC-SIG` for current indications and `UBX-SEC-SIGLOG` for the last 16 events, which clear on restart. The spoofing detector relies on observing a transition from genuine signals, so an absence of alerts cannot establish signal authenticity at startup. Tune `CFG-SEC-JAMDET_SENSITIVITY_HI` if interference detection produces excessive false alerts. (Integration manual, §3.14.1–3)

### Broadcast navigation message decoding

Dispatch `UBX-RXM-SFRBX` by `gnssId` and `sigId`, using `numWords` for length. It emits complete, parity-checked subframes and already handles GPS L1 data inversion. Ignore padding, including the top two bits of each BeiDou B1I/B2I word. Handle GLONASS `svId=255` as unknown, and treat any appended frame and superframe numbers as receiver-derived, with zero meaning unavailable. (Integration manual, §3.15.1)

### Spectrum monitor bins

From HPG 1.13, enable `UBX-MON-SPAN` for one spectrum report per second. Inspect `numRfBlocks` for the L1 block and any second band. Within a block, magnitudes use 0.25 dB units and bin `i` runs from 0 to 255 at `center + span × (i − 128) / 256` Hz. (Integration manual, §3.18)

## Receiver OSNMA provisioning and navigation policy

### Receiver OSNMA provisioning

On the `-05B` from HPG 1.50, enable `CFG-GAL-USE_OSNMA` and provision the trust material over the host interface. Send `UBX-MGA-GAL-OSNMA_PUBKEY` with key ID, hash type, and public-key point, or `UBX-MGA-GAL-OSNMA_MERKLE` with the root and its current or future applicability. The receiver retains the supplied material across power-down and can renew an expired public key from the broadcast when it has a valid root. (Integration manual, §3.14.5.1) · (Product variants)

### Receiver OSNMA trusted time

`CFG-GAL-OSNMA_TIMESYNC` defaults to requiring trusted time. Supply independently trusted time with the trusted flag in `UBX-MGA-INI-TIME_UTC` or `UBX-MGA-INI-TIME_GNSS` and refresh it based on the propagated accuracy in `UBX-NAV-TIMETRUSTED`. The receiver uses fast MACs below 15 seconds of difference from broadcast time, slow MACs from 15 to below 165 seconds, and suspends authentication from 165 seconds. (Integration manual, §3.14.5.2)

### Receiver OSNMA navigation policy

Use `CFG-NAVSPG-ONLY_AUTHDATA` for authenticated-data-only primary navigation and `CFG-NAV2-NAVSPG_ONLY_AUTHDATA` for the secondary solution. Check protocol status with `UBX-SEC-OSNMA`, per-signal use with `UBX-NAV-SIG`, and the fix result with `UBX-NAV-PVT.nmaFixStatus`. The separate `authTime` flag compares receiver time against the trusted host time using `CFG-NAVSPG-MAX_TIMETRUSTED_ACC`. (Integration manual, §3.14.5.3–4)

## Board presets and IMX integration

### simpleRTK2B presets and Lite transfers

For the board's 10 Hz rover preset, use HPG 1.13 with a 100 ms navigation interval, BeiDou and SBAS disabled, and GSV disabled on UART. The HPG 1.51 preset offers SPARTN and supports up to 8 Hz on these boards. On the Lite, set both the toolbar and firmware-update baud to 115200. If a configuration transfer changes the UART1 baud midway, reconnect at the new baud and restart the transfer. (Firmware and receiver presets)

### IMX routing and RTK presets

For Rugged-3 with IMX firmware 1.8.5 or later, set the following fields in `DID_FLASH_CONFIG`. Dual rover mode assigns precision position to GPS1 and compass to GPS2. In base mode disable the rover functions and choose an available correction output port. The base configuration lists 0.4 s MSM epochs and 2 s periods for `1005` and `1230`. (IMX settings and base messages)

```text
                         ioConfig    RTKCfgBits
Single GNSS on serial 1  0x0244a040  0x00000002
Dual GNSS on serial 1/0  0x025ca040  0x00000006
Base preset                          0x00000900
```

### Updating a receiver through the IMX bridge

Check `DID_GPS1_VERSION` or `DID_GPS2_VERSION` and send `DID_SYS_CMD` with `SYS_CMD_ENABLE_SERIAL_PORT_BRIDGE_USB_TO_GPS1` or its `GPS2` counterpart. Open the resulting port in `u-center` at 921600, set the updater to 921600, clear **Enter safeboot before update**, enable **Send training sequence**, and power-cycle the IMX after upload. (IMX firmware update)
