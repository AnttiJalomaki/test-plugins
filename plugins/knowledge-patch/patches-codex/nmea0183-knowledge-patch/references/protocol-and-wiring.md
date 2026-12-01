# Protocol and Wiring

## Electrical connections and isolation

### Differential polarity and shielding

Connect talker `A/+` to listener `A/+` and talker `B/-` to listener `B/-`. At idle and for a logic `1`, including the stop bit, `A` is negative relative to `B`. A logic `0`, including the start bit, puts `A` positive relative to `B`.

### Listener input limits

A v2.0+ listener must be opto-isolated and receive a 2.0 V differential signal while drawing at most 2.0 mA at that voltage. Its input must withstand ±15 V differential from legacy talkers without damage.

### Cable shield termination

Use shielded twisted pair and bond each listener cable shield to the talker chassis only.

### Single-ended talker to differential listener

Check the physical port because some devices emit v2.0+ sentences over a single-ended output. Connect the talker's data output to listener `RX A/+` and its signal ground to `RX B/-` to complete the isolated input circuit.

### Differential talker to single-ended listener

For a ground-referenced differential talker, connect `TX A/+` to the listener's data input and connect the signal grounds, leaving `TX B/-` open. Grounding a driven `TX B/-` can overload the driver, so use `B/-` as the return only when the output is explicitly rated for that wiring.

### Talker drive and listener load

Talkers keep driving the line during idle, so feed each talker into a separate multiplexer input when combining streams. Some talker outputs can drive only one or two listeners, so use a buffer if the combined listener load exceeds the talker's drive rating.

### Isolated computer interfaces

Connect a PC serial port through an opto-isolated NMEA-to-RS-232 adapter, or use an isolated NMEA-to-USB interface, to keep the computer and instrument signal grounds separate. A USB-to-RS-232 adapter can supply the computer side of a serial isolator.

## Port rates and standard-speed or high-speed operation

### High-speed port settings

Version 3.0 added NMEA 0183-HS at 38,400 baud for AIS and ARPA. Some equipment also offers 115,200 baud for NMEA sentence output, so configure both ends for a rate supported by the actual ports.

### NMEA 0180 and 0182 ports

NMEA 0180 and 0182 use different baud rates and transmission parameters, so an 0183 port cannot directly receive those streams.

### Shared sentence definitions for NMEA 0183-HS

Version 4.30 includes NMEA 0183-HS as an appendix. Use the main standard’s sentence definitions on both standard-speed and high-speed ports.

## Sentence framing, checksums, and queries

### Legacy checksum acceptance

A v1.5 `APB` sentence can end after the last data field with `<CR><LF>`, whereas later `APB` examples use `*hh` before the terminator. If a reader has to support v1.5 input, allow the omitted checksum on that path and validate any checksum present.

### Blank fields in checksum validation

Verify the raw sentence before normalizing fields. This receiver leaves the magnetic-course value in `VTG` as a literal ASCII space, which contributes to the checksum.

```text
$GPVTG,309.62,T, ,M,0.13,N,0.2,K,A*23
```

### Query sentence addressing

Put the requester’s two-character ID first and the addressed talker’s ID second, then append `Q`, a comma, and the requested sentence mnemonic. In the documented GPS example, `$CCGPQ,GGA` followed by `\r\n` asks `GP` to emit `GGA` once per second until a different query is received.

## NMEA 2000 network installation

### NMEA 2000 drop and node limits

On a single backbone, allow up to 50 devices and 6 m per drop cable, with all drops totaling at most 78 m. Count drop cable separately from the backbone, which can run up to 100 m with Micro cable.

### Backbone power and cable ratings

Feed the backbone from a grounded 9–16 V DC supply, typically the vessel's 12 V supply. DeviceNet Mini (Thick) cable is rated up to 8 A and Micro (Thin) cable with a five-pin M12 connector up to 3 A, so use the cable ratings when sizing a powered backbone.

### Certification classes and conditional approval

Class 1 devices have one NMEA 2000 interface, and Class 2 devices have two for redundancy. Check the device's supported PGNs separately from certification, and use products labeled “Certified for use with” with the specific approved product or certified gateway indicated on the label.

## CAN transport and engine captures

### Fast Packet reassembly

A Fast Packet carries up to 223 payload bytes, and every fragment keeps the original PGN in its CAN identifier. Group fragments by CAN identifier and the sequence counter in byte 0, order them by the frame counter in that same byte, and pass the number of payload bytes declared in frame 0's byte 1 to the PGN decoder after stripping the transport bytes.

```text
Frame 0          00 09 11 22 33 44 55 66
Frame 1          01 77 88 99 FF FF FF FF
Decoded payload  11 22 33 44 55 66 77 88 99
```

### Engine PGNs on an NMEA 2000 capture

An engine gateway may publish a subset of J1939 engine data under NMEA 2000 PGNs. For example, engine speed in J1939 PGN `61444` (`0xF004`) can appear in NMEA 2000 PGN `127488` (`0x1F200`). Decode any original J1939 PGNs in the same capture with a J1939 DBC.

### Capturing original engine traffic

For engine PGNs missing from the backbone capture, log the engine's J1939 diagnostic bus directly on a separate CAN input. Verify the diagnostic connector pinout before attaching the logger because two common nine-pin connector variants look nearly identical and use different pin assignments.
