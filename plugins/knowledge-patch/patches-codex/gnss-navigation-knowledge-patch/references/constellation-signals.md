# Constellation Signals and Broadcast Systems

## GPS tracking and navigation decoding

### L1C pilot overlay

Use the satellite-specific secondary code `L1CO` when coherently integrating the `L1CP` pilot across primary-code periods. The pilot time-multiplexes BOC(1,1) and BOC(6,1), and the BOC(1,1) `L1CD` component carries the navigation data. [GPS L1 signal plan](https://gssc.esa.int/navipedia/index.php/GPS_Signal_Plan#GPS_L1_Band)

### Proposed CHIMERA authentication

The CHIMERA enhancement described for L1C embeds cryptographic watermarks in the ranging signal. It is intended to let receivers detect spoofed signals and support location verification by another party. [GPS L1 signal plan](https://gssc.esa.int/navipedia/index.php/GPS_Signal_Plan#GPS_L1_Band)

### L2C replica timing

Generate CM and CL with the same polynomial and their specified initial states, resetting CM after 10,230 chips (20 ms) and CL after 767,250 chips (1.5 s), with code epochs aligned to P-code X1 epochs. Interleave the 511.5 kchip/s branches into alternating slots of the 1.023 Mchip/s composite. [GPS L2 signal plan](https://gssc.esa.int/navipedia/index.php/GPS_Signal_Plan#GPS_L2_Band)

### L2C data coding modes

On Block IIR-M, ground commands can select direct 50 bit/s data or 25 bit/s data with rate-1/2 convolutional coding for the CM component. Both yield 50 transmitted symbols/s, so symbol timing alone cannot select the decoder. [GPS L2 signal plan](https://gssc.esa.int/navipedia/index.php/GPS_Signal_Plan#GPS_L2_Band)

### L5 code generation

For each time-aligned I5 and Q5 replica, XOR the repeating 8,190-chip XA sequence with the 8,191-chip XB sequence at the phase specified for that satellite and component, restarting at each 10,230-chip (1 ms) epoch. Apply the separate synchronization sequence on each component and recover navigation data from I5. [GPS L5 signal plan](https://gssc.esa.int/navipedia/index.php/GPS_Signal_Plan#GPS_L5_Band)

### L5 safety-of-life availability

L5 can be tracked during the pre-operational rollout before a full 24-satellite complement is broadcasting it. Check its operational service status separately for safety-of-life use. [L5 rollout](https://en.wikipedia.org/wiki/Global_Positioning_System#cite_note-15)

### Broadcast ephemeris and almanac cadence

Nominal ephemeris updates come about every two hours, with roughly four hours of usable fit and update intervals of six hours or more possible under non-nominal conditions. The almanac typically updates once a day and takes 12.5 minutes to broadcast in full. [GPS message format](https://en.wikipedia.org/wiki/Global_Positioning_System#Message_format)

### GPS week rollover

Resolve a truncated week number to the matching full week nearest a trusted approximate date. The reference must be less than half a rollover period away, which is 512 weeks (3,584 days) for the 10-bit legacy field and 4,096 weeks for the 13-bit CNAV field. [GPS time format](https://en.wikipedia.org/wiki/Global_Positioning_System#Format)

## BeiDou tracking and signal availability

### Shared carriers and signal access

The authorized signals B1Q, B1A and B2Q share carriers with the open signals B1I, B1C and B2I respectively, and B3Q and B3A both share B3I's carrier. At 1207.14 MHz, B2I uses a 2046-chip BPSK(2) code at 2.046 Mchip/s, and B2b is a separate open signal on the same carrier.

### Open signals by orbit class

Open-service B1C is limited to BDS-3 MEO and IGSO satellites. B3I is broadcast by MEO, IGSO and GEO satellites in both BDS-2 and BDS-3.

### B1C correlator components

At 1575.42 MHz, the 100-symbol/s B1C data channel uses sine BOC(1,1) at 0° with 1/4 of the total signal power. The QMBOC pilot puts 29/44 of the total power into sine BOC(1,1) at 90° and 1/11 into sine BOC(6,1) at 0°, with a reference bandwidth of 32.736 MHz for the full signal.

### B2a data and pilot

At 1176.45 MHz, B2a uses equal-power BPSK(10) data and pilot components, with the pilot 90° from the data. Use a 200-symbol/s data rate and a 20.46 MHz reference bandwidth for the full signal.

### B1C and B2a code alignment

On each signal, data-symbol and secondary-code chip edges are aligned to ranging-code chip edges. The periodic data code starts on a data-symbol boundary, the primary code starts on a secondary-code chip boundary, and ranging-code phases across components may differ by up to 10 ns.

### Legacy reference bandwidth and phase jitter

The reference bandwidths are 4.092 MHz for B1I at 1561.098 MHz and 20.46 MHz for B3I at 1268.52 MHz. For B1I, B2I and B3I, the specified inter-signal ranging-code phase jitter is below 1 ns (1σ), and code-to-carrier initial phase jitter is below 3° (1σ).

### Reference received power

The signal plan gives −163 dBW for B1I and B3I, −159 dBW for MEO B1C and −161 dBW for IGSO B1C, and −156 dBW for MEO B2a and −158 dBW for IGSO B2a. The B1I, B3I and B2a values are referenced to the output of a 0 dBi RHCP receiving antenna with the satellite above 5° elevation.

### GEO augmentation and MEO search and rescue

BDS-3 GEO satellites broadcast PPP corrections on B2b and carry a separate satellite-based augmentation service (SBAS). Search-and-rescue transponders are carried on MEO satellites.

### MEO ground-track repeat

For a fixed receiver comparing multipath across passes, the nominal BeiDou MEO ground track repeats after 13 revolutions in seven sidereal days.

## Galileo tracking and ranging codes

### Receiver reference bandwidths

The receiver reference bandwidths are 24.552 MHz for E1 (1575.420 MHz), 40.920 MHz for E6 (1278.750 MHz), and 51.150 MHz for full-band E5 (1191.795 MHz). For single-sideband reception, use the 20.460 MHz reference bandwidth at either E5a (1176.450 MHz) or E5b (1207.140 MHz). [Galileo Signal Plan](https://gssc.esa.int/navipedia/index.php/Galileo_Signal_Plan)

### E1 CBOC replicas

Use stored ranging codes for the E1 Open Service and include the secondary code in the E1-C pilot replica. CBOC assigns 1/11 of the power to BOC(6,1), adding it to BOC(1,1) for E1-B and subtracting it for E1-C. [Galileo E1 signal plan](https://gssc.esa.int/navipedia/index.php/Galileo_Signal_Plan#Galileo_E1_Band)

### E5 full-band and sideband tracking

Full-band E5 uses AltBOC(15,10), with a 10.23 Mchip/s code rate and a 15.345 MHz subcarrier. A receiver can track either sideband with a QPSK(10) replica, with data on I and a pilot on Q, and decode F/NAV from E5a-I. [Galileo E5 signal plan](https://gssc.esa.int/navipedia/index.php/Galileo_Signal_Plan#Galileo_E5_Band)

### E5 ranging code generation

Set the two parallel shift registers to the specified initial states and XOR their outputs to generate the primary ranging code. Use the secondary code specified for the same satellite and channel. [Galileo Open Service SIS ICD](https://www.gsc-europa.eu/sites/default/files/sites/all/files/Galileo_OS_SIS_ICD_v2.0.pdf)

### E6 data and pilot

E6-B and E6-C use published ranging codes and share the BPSK(5) carrier component with equal power, with E6-C as the pilot. For over-the-air HAS, decode the E6-B data component, which carries the HAS message at 448 bit/s per connected satellite. [E6-B and E6-C ranging codes](https://www.gsc-europa.eu/sites/default/files/sites/all/files/E6BC_SIS_Technical_Note.pdf) · [HAS SIS ICD](https://www.gsc-europa.eu/sites/default/files/sites/all/files/Galileo_HAS_SIS_ICD_v1.0.pdf)

### MEO ground-track repeat

For fixed-site multipath comparisons, use the nominal Galileo MEO ground-track repeat of 17 revolutions in 10 sidereal days. [Galileo space segment](https://en.wikipedia.org/wiki/Galileo_(satellite_navigation)#Space_segment)

## GLONASS tracking and navigation decoding

### Legacy navigation string boundaries

Each 2-second open FDMA string carries 85 data and check bits in the first 1.7 seconds, followed by a 0.3-second time mark. Extract the transmitting satellite’s ephemeris, clock and status from strings 1–4 of any 30-second frame, and collect the almanac across the five-frame, 150-second cycle. [Legacy FDMA message](https://en.wikipedia.org/wiki/GLONASS#FDMA)

### Broadcast reference frame

GLONASS switched its broadcast datum to PZ-90.02 on 17 September 2007 and to PZ-90.11 on 31 December 2013. PZ-90.11 aligns with ITRF2008 at epoch 2011.0 at the centimetre level, so apply the frame conversion when processing at that precision. [GLONASS reference frame](https://en.wikipedia.org/wiki/GLONASS#Accuracy)

### Restricted FDMA data modulation

The restricted FDMA signals use a 5.11 Mchip/s code in quadrature with the open signal on the same carrier. L1SF uses direct 50 bit/s data modulation, and L2SF has been reported carrying intermittent 250 bit/s bursts. [Legacy FDMA signals](https://en.wikipedia.org/wiki/GLONASS#FDMA)

### Signal availability by spacecraft

Open FDMA L2OF was introduced with GLONASS-M and uses the same standard-precision ranging code as L1OF. L3OC is supported by GLONASS-K1 and GLONASS-M spacecraft built from 2014 (serial 755 onward), while GLONASS-K2 supports L1OC, L2OC and L3OC alongside L1/L2 FDMA. [Legacy FDMA](https://en.wikipedia.org/wiki/GLONASS#FDMA) · [CDMA roadmap](https://en.wikipedia.org/wiki/GLONASS#CDMA)

### L1OC chip interleaving

At 1600.995 MHz, L1OC time-multiplexes equal-power data and pilot chips, each with a 0.5115 Mchip/s PRN stream. The BPSK(1) data branch XORs the PRN with the 500-symbol/s OC1 overlay and 250-symbol/s convolutional encoder output, and the BOC(1,1) pilot XORs its PRN with a repeating `0101` meander clocked at 2.046 MHz. [GLONASS L1 band](https://gssc.esa.int/navipedia/index.php/GLONASS_Signal_Plan#GLONASS_L1_Band) · [CDMA signal plan](https://en.wikipedia.org/wiki/GLONASS#CDMA)

### L2OCp pilot tracking

Use L2OCp at 1248.06 MHz for ranging and obtain the navigation message from another signal. The BOC(1,1) pilot is chip-interleaved with L2 CSI and combines a 0.5115 Mchip/s PRN, the 50-symbol/s OC2 overlay and a 2.046 MHz meander. [GLONASS L2 band](https://gssc.esa.int/navipedia/index.php/GLONASS_Signal_Plan#GLONASS_L2_Band)

### L3OC quadrature and overlays

At 1202.025 MHz, track equal-power BPSK(10) components at 10.23 Mchip/s with data on I and pilot on Q. The data branch combines 200 convolutionally encoded symbols/s with a five-chip Barker overlay at 1,000 chips/s, and the pilot uses a ten-chip NH overlay at 1,000 chips/s. [GLONASS L3 band](https://gssc.esa.int/navipedia/index.php/GLONASS_Signal_Plan#GLONASS_L3_Band) · [CDMA signal plan](https://en.wikipedia.org/wiki/GLONASS#CDMA)

### CDMA normal string framing

On L1OC, use 125 bit/s and 250-bit, 2-second strings with the 12-bit timecode `0x5F1`, a 16-bit onboard time count in 2-second units and a 16-bit CRC. On L3OC, use 100 bit/s and 300-bit, 3-second strings with the 20-bit timecode `0x0494E`, a 15-bit onboard time count in 3-second units and a 24-bit CRC. [L1OC data](https://gssc.esa.int/navipedia/index.php/GLONASS_Signal_Plan#L1OCd) · [CDMA navigation fields](https://en.wikipedia.org/wiki/GLONASS#Navigational_message)

### CDMA satellite ID and validity flags

The six-bit system satellite ID uses values 1–63, with zero reserved during FDMA coexistence. A set satellite state bit indicates a satellite error, and a set data reliability bit indicates unreliable navigation data. [CDMA navigation fields](https://en.wikipedia.org/wiki/GLONASS#Navigational_message)

### CDMA message ordering

Dispatch on the six-bit string type and skip unsupported types in the variable message schedule. Collect ephemeris and clock/frequency offsets from the consecutive type `10`, `11` and `12` packet, typically followed by three type-`20` almanac records. [CDMA string scheduling](https://en.wikipedia.org/wiki/GLONASS#CDMA)

### Additional CDMA navigation payloads

Type `25` carries Earth rotation and ionospheric parameters plus a UTC(SU)–TAI model. Types `31` and `32` carry long-term orbit parameters, and type `50` carries Cospas-Sarsat messages on L1OC only. [CDMA string types](https://en.wikipedia.org/wiki/GLONASS#Common_properties_of_open_CDMA_signals)

### CDMA leap-second strings

Read `КР` as the quarter-end leap-second forecast (0 none, 1 positive, 2 unknown, 3 negative), and use `А=1` to identify a correction immediately after the current string. Allow for an anomalous final string of type `1` (negative, 1 second on L1OC or 2 seconds on L3OC) or type `2` (positive, 3 or 4 seconds respectively), and discard its navigation payload. [CDMA navigation fields](https://en.wikipedia.org/wiki/GLONASS#Navigational_message) · [L1OC durations](https://gssc.esa.int/navipedia/index.php/GLONASS_Signal_Plan#L1OCd) · [L3OC durations](https://gssc.esa.int/navipedia/index.php/GLONASS_Signal_Plan#L3OCd)

### CDMA almanac identity and day count

In a type-`20` string, the header’s satellite ID `j` identifies the satellite described by the almanac record. Decode `NA` as day 1–1461 in Moscow decree time from 1 January of the most recent leap year, counting years divisible by 100 as leap years. [CDMA almanac fields](https://en.wikipedia.org/wiki/GLONASS#Common_properties_of_open_CDMA_signals)

### CDMA almanac signal flags

The three most significant bits of the five-bit signal status field denote L1, L2 and L3 in that order. A zero bit means the corresponding signal is transmitted. [CDMA almanac fields](https://en.wikipedia.org/wiki/GLONASS#Common_properties_of_open_CDMA_signals)

### Orbit-type-0 CDMA almanac scales

Multiply each decoded field by its least-significant-bit weight below. Add the scaled inclination delta to 64.8° after converting semicircles to degrees, and add the scaled period delta to 40,544 seconds. [CDMA almanac fields](https://en.wikipedia.org/wiki/GLONASS#Common_properties_of_open_CDMA_signals)

```text
Field                            Bits   LSB weight
τA    clock correction             14   2^-20 s
λA    ascending node longitude     21   2^-20 semicircles
tλA   ascending node time          21   2^-5 s
ΔiA   inclination delta            15   2^-20 semicircles
εA    eccentricity                 15   2^-20
ωA    argument of perigee          16   2^-15 semicircles
ΔTA   draconic period delta        19   2^-9 s
ΔṪA   draconic period change        7   2^-14 s/orbit
```

### MEO ground-track repeat

For fixed-site multipath comparisons on the same satellite, use a nominal GLONASS ground-track repeat of 17 revolutions in eight sidereal days. [GLONASS system description](https://en.wikipedia.org/wiki/GLONASS#System_description)
