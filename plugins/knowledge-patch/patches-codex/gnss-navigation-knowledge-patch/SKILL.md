---
name: gnss-navigation-knowledge-patch
description: GNSS
version: null
license: MIT
metadata:
  author: Nevaberry
---


# GNSS Navigation

Load this skill for GNSS signal tracking and navigation decoding, receiver setup,
RTK and PPP corrections, raw-measurement analysis, authentication, and timing.
Use the topic references for complete parameters, formulas, and procedures.

| Reference | Topics |
| --- | --- |
| [Atmosphere and multipath](references/atmosphere-and-multipath.md) | Clock-reference pairs, second-order ionosphere, SBAS troposphere, PPP wet delay, multipath diagnostics |
| [Augmentation, corrections, and products](references/augmentation-corrections-and-products.md) | SBAS and GBAS services, DGNSS and network RTK, RTCM, SPARTN, RINEX, IGS products and archives |
| [Constellation signals](references/constellation-signals.md) | GPS, BeiDou, Galileo, and GLONASS tracking, code generation, navigation decoding, ground-track repeats |
| [Galileo services and OSNMA](references/galileo-services-and-osnma.md) | HAS, search and rescue, trust provisioning, authentication, navigation policy, service notices |
| [Receiver software and timing](references/receiver-software-and-timing.md) | Android, GNSS Analysis, GNSS-SDR, classic u-center base setup, MPG20X and ntpd |
| [ZED-F9P operations](references/zed-f9p-operations.md) | Variant and firmware constraints, configuration, correction streams, navigation validity, host ports, time pulses, OSNMA, board presets |

## Compatibility changes and retired capabilities

- RTCM 2.3 uses 30-bit words. RTCM 3 has incompatible framing and requires a
  separate decoder. Revision 3.1 adds GPS network corrections, GPS and GLONASS
  orbital-parameter messages, and a Unicode text message.
- The SPARTN version table marks releases before 2.0.3 as deprecated. Use 2.0.3
  for Galileo E5 and E6 support. ZED-F9P implements a subset of SPARTN 2.0.1
  from HPG 1.30; group and embedded authentication are unsupported.
- HPG L1L5 1.40 omits legacy GPS and GLONASS RTCM observations `1001–1004`
  and `1009–1012`, and moving-base messages. Check incoming message types with
  `UBX-RXM-RTCM`.
- GNSS Analysis 4.6.0.1 removes the Mission Planner tab; its release notes point
  to external GNSS mission-planning tools. The GPS Measurement Tools repository
  contains preliminary GNSSLogger source; the store build is distributed as a separate fork.
- Maritime DGPS services ended in the US in June 2020, Australia on 1 July 2020,
  the UK and Ireland in March 2022, and Canada on 15 December 2022.
- RINEX 3.02 makes the GLONASS frequency-to-slot header mandatory and adds a
  code-phase-bias header. Account for additional GLONASS navigation flags and
  values when reading 3.05.

## Configure ZED-F9P receivers and RTK bases

- Enable both constellation and signal keys under `CFG-SIGNAL-*`, pairing the
  bands except for the permitted GPS L1-only and BeiDou B1-only combinations.
  QZSS requires GPS; SBAS requires GPS or Galileo. Unsupported combinations
  return `UBX-ACK-NAK` and can emit `inv sig cfg`.
- Use `UBX-CFG-VALSET`, `VALGET`, and `VALDEL` for the configuration database.
  RAM lasts until reset or power-down, BBR while backup power is present, and
  flash provides persistent settings. Wait for the response before the next write.
- Enable both the port's message key and output protocol. For example,
  `CFG-UART1OUTPROT-UBX=1` with `CFG-MSGOUT-UBX_NAV_PVT_UART1=2` emits PVT every
  second navigation epoch. Nonperiodic `UBX-INF-*` and NMEA TXT output use `CFG-INFMSG-*`.
- Both UARTs default to 38400 baud, 8N1. UART2 has no periodic output enabled;
  configurable UBX input/output starts with HPG 1.30, and UBX input defaults to
  enabled from HPG 1.32. Keep a full host interface for startup and firmware loading.
- For a temporary ZED-F9P base, configure survey-in and monitor `UBX-NAV-SVIN`.
  To establish corrected base coordinates, apply corrections in rover mode first,
  then enter the result as a fixed base position.
- In classic u-center base setup, survey-in needs both the minimum observation
  time and accuracy threshold. RTCM `1005` starts after survey-in succeeds even
  if observation messages appear earlier. Update fixed coordinates when the base moves.
- Match the reference-station ID in `1005` or `1006` to the MSM observations.
  Supply `1230` or `1033` for GLONASS ambiguity fixing, otherwise those ambiguities
  remain float. Use one MSM type and the same observation rate across constellations.
- Apply identical RTCM output settings on every enabled port to preserve correct
  multiple-message bits. The reference-position message can have a slower cadence.
- For a VRS mountpoint, return rover GGA to the caster. With the NTRIP client on
  UART2, enable that port's NMEA and GGA output while retaining RTCM input.
- Beyond roughly 10 km, a ZED-F9P rover can report
  `WARNING: DGNSS baseline big: 10km` and retain an RTK fix with degraded accuracy.

## Moving bases and correction inputs

- Send `4072.0` every moving-base observation epoch and match measurement and
  navigation rates. HPG 1.12 also requires MSM7 and `4072.1`; from HPG 1.13,
  use MSM4 or MSM7 and omit `4072.1`.
- Aim for latency below the navigation period minus 50 ms. The rover can reduce
  its effective rate to 1 Hz to wait for matching observations. Gate heading on
  `UBX-NAV-RELPOSNED.relPosValid` and `relPosHeadingValid`.
- ZED-F9P SPARTN HPAC must carry a tropospheric model to reach RTK fixed. Select
  one source with `CFG-SPARTN-USE_SOURCE`: `IP` for raw frames or `LBAND` for intact
  `UBX-RXM-PMP`. The latter requires both UBX and SPARTN input on the port.
- Poll `UBX-RXM-SPARTNKEY` at startup, load the current key followed by the next,
  and replenish before the last expires. Check use and decryption in `UBX-RXM-COR`.
- Pass CLAS `UBX-RXM-QZSSL6` through unchanged. The manual recommends a receiver
  reset when changing correction type among CLAS, SPARTN, and RTCM.
- RTCM older than `CFG-NAVSPG-CONSTR_DGNSSTO` is discarded; the default is 60 seconds.
  Enabled, available SBAS can then take over. Corrected positions use the provider's
  reference frame, so track correction mode when comparing fallback coordinates.

## Navigation validity and receiver integrity

- Check `UBX-NAV-PVT.gnssFixOK` before consuming a position. Ordinary input and
  position-output filters apply to ordinary fixes; RTK handles float/fixed validity
  internally. HPG 1.50's `CFG-NAVHPG-DGNSSMODE=RTK_CAR` provides conservative fixing,
  which can increase time to fix or leave more solutions float.
- When `CFG-SBAS-USE_INTEGRITY` applies, every signal without integrity data is
  excluded, including all non-GPS signals. The receiver needs integrity data for
  at least five GPS satellites before applying it.
- From HPG 1.30, interpret `UBX-NAV-PL.plPos1/2/3` only with `plPosValid=1` and
  a valid `plPosFrame`. Exceedance probability is per axis and per epoch:
  `tmirCoeff × 10^tmirExp` percent.
- The spoofing detector relies on a transition from genuine signals. Absence
  of alerts cannot establish signal authenticity at startup. `UBX-SEC-SIGLOG`
  holds the last 16 events, which clear on restart.
- On HPG 1.30 and later, test `CFG-SEC-CFG_LOCK=1` in RAM first. An active RAM
  lock prevents writes to every configuration layer; a RAM-only lock clears on
  power cycle. A flash lock is cleared by a firmware upload that erases flash.

## OSNMA authentication and navigation policy

- Load the certified GSC Merkle root before relying on signal-delivered public
  keys or authenticating an Alert Message. Provision the active public key with
  its key ID and signature algorithm, and protect stored cryptographic material.
- Synchronize to GST before processing OSNMA. Service guidance permits time error
  from 30 to 300 seconds depending on mode. The ZED-F9P receiver specifies
  fast MACs below 15 seconds, slow MACs from 15 to below 165 seconds, and suspension
  from 165 seconds; supply independently trusted time and monitor its accuracy.
- From each CRC-valid nominal E1-B odd page part, including Spare Words, take
  8 OSNMA bits for HKROOT and 32 for MACK. Discard Dummy Message and Alert Page
  fields; an all-zero field means the satellite carries no OSNMA data.
- Initial Service needs at least 40 equivalent verified tag bits per navigation
  data set. `COP=0` is a dummy tag and contributes no authentication.
- `Operational` carries service commitments; `Test` has no operational guarantees;
  `Don't use` prohibits authentication with the broadcast OSNMA data. Apply Open
  Service health rules separately. After authenticating an OSNMA Alert Message,
  stop using OSNMA and obtain GSC recovery instructions.
- Keep the latest authenticated navigation data while valid under Open Service
  rules and newer data await verification. Collect OSNMA as soon as tracking starts
  above the horizon so it can be used in the position solution from 5° elevation.
- On ZED-F9P `-05B` from HPG 1.50, enable `CFG-GAL-USE_OSNMA` and provision trust
  material through the host. Select authenticated-data-only primary navigation
  with `CFG-NAVSPG-ONLY_AUTHDATA`; the secondary solution has its own policy.

## Signal tracking and navigation decoding

- GPS L1C pilot integration across primary-code periods needs the satellite's
  `L1CO` secondary code. CHIMERA is a proposed L1C authentication enhancement.
- GPS L2C's direct and convolutionally coded CM modes on Block IIR-M both transmit
  50 symbols/s, so symbol timing alone cannot select the decoder. Check L5 service
  status separately for safety-of-life use during its pre-operational rollout.
- Resolve truncated GPS weeks nearest a trusted approximate date less than half
  a rollover period away: 512 weeks for legacy 10-bit fields, 4,096 for 13-bit CNAV.
- Open-service BeiDou B1C is limited to BDS-3 MEO and IGSO satellites. B3I covers MEO, IGSO,
  and GEO in BDS-2 and BDS-3. BDS-3 GEO carries B2b PPP corrections and separate SBAS.
- Galileo E1 uses stored ranging codes; include the E1-C pilot secondary code.
  Full-band E5 uses AltBOC(15,10); either sideband can use a QPSK(10) replica.
  For over-the-air HAS, decode E6-B at 448 bit/s per connected satellite.
- GLONASS CDMA type-`20` header ID `j` identifies the satellite described by the
  almanac. In the signal-status field, zero means the corresponding signal is
  transmitted. Discard the navigation payload of anomalous leap-second strings.

## Atmospheric corrections and multipath

- TGD cancels for an ionosphere-free code combination when its signal pair
  defines the satellite clock. Check the clock reference before omitting TGD for
  another pair. A second-order term remains, scaling with `1/f³` and depending on
  the magnetic field along the ray.
- For SBAS troposphere, interpolate mean and seasonal amplitude at absolute latitude,
  using endpoint rows at or beyond 15° and 75°. Use mean-sea-level receiver height;
  the same mapping factor applies to both zenith delays above 5° satellite elevation.
- PPP without surface weather can use `2.3 * exp(-0.000116 * H)` metres for dry
  zenith delay and `0.1 m + delta_wet` for wet delay, with separate elevation mappings.
  Height `H` is in metres above sea level. Estimate `delta_wet` jointly with position
  as a random walk with typical process noise `1 cm²/h`; it also absorbs dry-model error.
- Plot `P2 - P1` and `L1 - L2` in metres so first-order ionosphere has the same sign.
  Look for excess code fluctuations near rise/set. With constrained antenna placement,
  receiver processing typically handles long-delay reflections and the antenna short-delay ones.

## PPP products and analysis formats

- HAS Initial Service provides orbit/clock corrections and code biases for Galileo
  E1/E5a/E5b/E6 and GPS L1/L2C; phase biases are planned for Full Service. Use the
  satellite antenna calibration in HAS metadata when applying corrections in PPP.
- RINEX 4.02 observation epochs require picosecond resolution. Navigation handling
  includes NavIC L1, GLONASS L1/L3 CDMA, and subtype dispatch for `ION` records.
- IGS operational products from GPS week 2238 and `repro3` use long gzip names;
  older operational products use short Unix-compressed names. Ultra-rapid orbit
  files contain 24 observed hours followed by 24 predicted hours.
- Use `SOL.SNX.gz` for covariance matrices; `CRD.SNX.gz` omits them. For long-term
  station motion, select the applicable position/velocity segment and apply its
  post-seismic deformation model where provided.

## Raw measurements, logging, and timing

- Check raw-measurement availability per Android device. From Android 11 (API 30),
  `GnssAntennaInfo` supplies antenna corrections calibrated for the device model.
  GNSS Analysis accepts GNSSLogger and GPSTest raw logs; use `android_rinex` when
  passing the same raw-measurement CSV format to tools that expect RINEX.
- For ZED-F9P PPK recording, capture `UBX-RXM-RAWX` and `UBX-RXM-SFRBX` on the host.
  On-receiver fix logs round coordinates to millionths of a degree and time to seconds.
- For ZED-F9P UTC, check `validDate`, `validTime`, and `fullyResolved`, and confirmation
  flags when `confirmedAvai` is set. Add signed `nano` to whole-second UTC, allowing
  date rollover: midnight with `nano=-700000` is the previous day's 23:59:59.999300000.
- A positive antenna cable delay advances the ZED-F9P pulse; positive user delay
  retards it. Keep high and low intervals at least 50 ns. Each `UBX-TIM-TP` describes
  the next pulse; use the last report before an edge for its most accurate quantization error.
- For MPG20X with classic `ntpd`, start `gpsd -n /dev/ttyACM0` using the actual device
  path, use shared-memory unit 0 for serial time, add unit 1 when gpsd has PPS,
  and inspect peers with `ntpq -p`.
