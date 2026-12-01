# OpenCPN Integration

## Core inputs, uploads, heading, and variation

### OpenCPN core inputs

The manual lists `HDM`, `HDG`, `HDT`, `THS`, `RMB`, `RMC`, `WPL`, `GGA`, `GLL`, `GSV`, `VTG`, `APB`, `XTE`, `AIVDM`, `AIVDO`, `TTM`, `TLL`, `OSD`, and `FPROS` as core inputs. The core skips `BOD` and received `RTE`.

### OpenCPN waypoint transfer and APRS reports

The application sends `WPL` and `RTE` for GPS uploads. To turn incoming `WPL` into AIS-APRS position reports, enable **Treat WPL sentences as APRS position reports** in AIS settings.

### OpenCPN heading and variation

The core uses variation from `HDG` when both magnitude and `E`/`W` flag are present, otherwise falling back to `RMC`, then the manually selected variation if configured or the WMM plugin. For `THS`, it uses only autonomous mode `A`.

## Targets, buddy positions, and distress messages

### OpenCPN radar targets

OpenCPN passes radar `TTM` and `TLL` through its AIS target decoder. A negative `TTM` time to closest point of approach indicates that the target is opening, and the `TLL` decoder ignores the target number and reference-target fields.

### Buddy updates with `FPROS`

`FPROS` delivers a buddy position to OpenCPN. Its fields run latitude and `N`/`S`, longitude and `E`/`W`, altitude in metres above mean sea level, speed over ground in knots, heading over ground in degrees, date, UTC time, and buddy name.

### DSC position expansion

The manual describes partial support for `CDDSC` and `CDDSE`. With data code `00`, `CDDSE` adds the fractional minutes to the whole minutes from the preceding `CDDSC`, using four digits for latitude followed by four for longitude.

## Dashboard measurements

### OpenCPN Dashboard input selection

The Dashboard accepts `DBT`, `DPT`, `MTW`, `MDA`, `MTA`, `VHW`, `VLW`, `VTG`, `VDR`, `RSA`, `MWD`, `MWV`, `VWR`, `VWT`, and `XDR` for depth, weather, and vessel measurements. Its other documented inputs are `RMA`, `RMB`, `RMC`, `GSV`, `GGA`, `GLL`, `GNS`, `ALM`, `HDG`, `HDM`, `HDT`, `ZDA`, `TLL`, `OSD`, `XTE`, `BWW`, `BWR`, `BWC`, `BOD`, `APA`, and `APB`.

### Dashboard pressure from `MDA`

For legacy `MDA`, the Dashboard reads only barometric pressure in bars, in the second value/unit pair, and accepts a value in the documented 0.8–1.1 range. Use `XDR` for the supported temperature and attitude measurements.

```text
$IIMDA,,,1.02481,B,,,,,,,,,,,,,,,,*2A
```

### Dashboard transducer names in `XDR`

Each group is type, value, unit, and name. The documented Dashboard combinations are `P`/`B` with `Barometer` (accepted numeric ranges 0.8–1.1 and 800–1100), `C`/`C` with `TempAir` or `ENV_OUTAIR_T` for air or `ENV_WATER_T` for water, and `A`/`D` with `PTCH` or `PITCH` for pitch or `ROLL` for roll. Positive pitch is bow-up and positive roll is to starboard.

```text
$IIXDR,C,19.52,C,TempAir,P,1.02481,B,Barometer*7E
```
