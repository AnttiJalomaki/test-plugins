# Precise Point Positioning

## Prepare observations

### PPP capture prerequisites

Use gpsd 3.26 or later for this workflow and confirm a stable 3D fix in `cgps` before setting up the receiver. For serial receivers, use at least 57,600 baud to carry the raw measurements.

### Static averaging with gpsprof

The position scatter plot includes mean latitude, longitude and altitude from ordinary fixes. With a stationary receiver and no raw observation feed, collect at least six continuous hours of fixes, preferably 24.

### UBX raw output by receiver generation

Enable binary output before disabling NMEA so the receiver keeps sending packets, and on generation 8 keep only GPS and QZSS enabled for RAWX output. Verify the constellation settings with `CFG-GNSS` on generation 8 and use the configuration-item interface on generation 9 and later, where additional constellations can stay enabled.

```sh
ubxtool -d GLONASS
ubxtool -d BEIDOU
ubxtool -d GALILEO
ubxtool -d SBAS
ubxtool -e GPS
ubxtool -p CFG-GNSS
```

### GREIS raw observation setup

Use `zerk` to set the serial speed, disable the existing message output and enable raw reports. Poll `CONS` to inspect enabled constellations and check for `[PC]` carrier-phase reports before starting the capture.

```sh
zerk -S 115200
zerk -p DM
zerk -e RAW
zerk -p CONS
zerk -v 2 | grep -F '[PC]'
```

### Receiver configuration after a gpsd restart

Keep gpsd running between receiver setup and capture on UBX generations 7 and 8 and on GREIS receivers. Repeat receiver setup from the beginning if gpsd restarts.

### Static session duration and processing delay

For a full-day static session, collect 2,880 epochs at 30-second spacing. A processing service can take 10 to 60 minutes to accept a fresh observation file, and final orbits take about two weeks.

## Submit observations

### CSRS-PPP submission

CSRS-PPP accepts single-frequency RINEX 3 observations with a free account. For the static workflow, select Static and ITRF, then retrieve `full_output.zip` from the results email. [CSRS-PPP upload](https://webapp.geod.nrcan.gc.ca/geod/tools-outils/ppp.php)

### CSRS-PPP observation codes

The July 2025 input list specifies these RINEX codes.

- GPS — `C1C`, `L1C`, `C2C`, `L2C`, `C1W`, `L1W`, `C2W`, `L2W`, `C1L`, `L1L`, `C2L`, `L2L`, `C2S`, `L2S`, `C1X`, `L1X`, `C2X`, `L2X`
- GLONASS — `C1C`, `L1C`, `C2C`, `L2C`, `C1P`, `L1P`, `C2P`, `L2P`
- Galileo — `C1X`, `L1X`, `C5X`, `L5X`, `C1C`, `L1C`, `C5Q`, `L5Q`

### RTX upload requirements

Change the RINEX extension from `.obs` to `.YYo`, where `YY` is the two-digit observation year, and submit 10 minutes to 24 hours of L1 and L2 pseudorange and carrier phase from GPS, GLONASS, Galileo, BeiDou or QZSS. RTX recommends at least one hour and averages data sampled faster than once every 10 seconds to 10-second spacing. [RTX upload](https://trimblertx.com/Home.aspx)

### GAPS input compatibility

GAPS requires L2 P or L5 I+Q observations. The gpsd HOWTO lists GAPS as unsupported.
