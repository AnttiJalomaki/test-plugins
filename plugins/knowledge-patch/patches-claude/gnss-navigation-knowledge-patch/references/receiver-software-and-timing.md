# Receiver Software and Timing Integration

## Classic u-center base and port setup

### RTCM 3 output on a USB base

In classic `u-center`, open **View → Message View** and enable each RTCM message for USB under `UBX-CFG-MSG`. Separately enable RTCM 3 in `UBX-CFG-PRT` for port `3 - USB`, using `5 - RTCM3` for a correction-only stream or `0+1+5 - UBX+NMEA+RTCM3` for mixed output. (Base output setup)

```text
CFG-MSG  USB enabled for 1005, 1077, 1087, 1097, 1127, 1230
CFG-PRT  Port         3 - USB
CFG-PRT  Protocol out 5 - RTCM3
```

### Base time mode and RTCM 1005

Set `UBX-CFG-TMODE3` to `1` for survey-in, `2` for fixed coordinates, or `0` to disable base mode. Survey-in needs both the minimum observation time and position-accuracy threshold to be met, for example 300 seconds and 3 metres for a coarse temporary setup. The RTCM `1005` base position starts after survey-in succeeds, even if observation messages appear earlier. (Survey-in setup)

For a fixed base, enter measured coordinates as ECEF XYZ or latitude, longitude and ellipsoidal height. A base coordinate error carries into the rover's absolute position, so update the configured coordinates whenever the base moves. (Fixed-mode setup)

### Saving and checking receiver settings

In classic `u-center`, **Send** applies edits and **Poll** refreshes the displayed values from the receiver. To retain edits across a power cycle, open `UBX-CFG-CFG`, select **Save current configuration**, highlight the available **Devices**, and send the command. (Readback controls) · (Receiver storage)

### Windows serial driver selection

If the receiver appears in Device Manager as a GNSS location sensor and exposes no COM port, use **Update driver → Browse my computer for drivers → Let me pick → USB Serial Device**. Select the resulting COM port in classic `u-center`. (Windows driver setup)

### Correction input defaults on the single-UART receiver

The receiver in the port guide enables RTCM 3 input on I²C and UART1 by default. USB is an independent serial interface, so it can monitor the receiver while corrections arrive on either input. Use `UBX-CFG-PRT` to change the I²C address if another device uses `0x42`. (Receiver port settings)

## MPG20X Linux timing

### MPG20X time input to ntpd

Start `gpsd -n /dev/ttyACM0` using the receiver's actual device path. In `/etc/ntp.conf` for classic `ntpd`, use shared-memory unit 0 for serial time and add unit 1 when gpsd has PPS, then check the peers with `ntpq -p`. (Linux timing setup)

```conf
server 127.127.28.0 minpoll 4 maxpoll 4
fudge 127.127.28.0 time1 0.0 refid GPS
server 127.127.28.1 minpoll 4 maxpoll 4
fudge 127.127.28.1 refid PPS
```

### MPG20X TIMEPULSE defaults

The 3.3 V TIMEPULSE signal on pin 2 of the external I/O connector stays high until the receiver has a satellite fix. With a fix, it pulses at 1 Hz with 200 ms high and 800 ms low. (TIMEPULSE output)

## Android measurements, calibration, and logs

### Android raw-measurement availability

Android requires raw GNSS measurement support from Android 10 (API 29), and on Android 9 and earlier for devices with hardware year 2016 or newer. Check availability per device for pseudorange and pseudorange rate, navigation messages, automatic gain control (AGC), accumulated delta range (ADR or carrier phase), and additional frequencies. (Android device requirements)

### Android antenna corrections

From Android 11 (API 30), use `GnssAntennaInfo` for antenna phase-center offsets, phase-center variation corrections, and signal gain corrections. The calibration applies to the device model as a whole. (Antenna calibration)

### SUPL sample ephemeris requests

For real-time ephemeris, the `SuplTester` sample configures a TCP connection to `supl.google.com`, sends an LPP SUPL request for a supplied latitude and longitude, and prints the response. (SUPL client sample)

### GNSSLogger source and store build

The GPS Measurement Tools repository contains the preliminary GNSSLogger source. The store build is distributed as a separate fork. (Android logging tools) · (Android tool directory)

### Android raw-log interoperability

GNSS Analysis can open raw logs from both GNSSLogger and GPSTest. To pass the same raw-measurement CSV format to tools that expect RINEX, convert it with `android_rinex`. (Compatible Android logs) · (RINEX converter)

## GNSS Analysis desktop workflow

### GNSS Analysis desktop runtime

GNSS Analysis is distributed as a standalone executable for Linux, macOS, and Windows. It installs the MATLAB Runtime it needs. (Desktop downloads and runtime)

### GNSS Analysis reference PVT and weighting

For receiver clock and measurement diagnostics, choose the computed mean position, enter a known latitude, longitude, and altitude, or supply an NMEA file with reference position, velocity, and time for a moving test. The app's weighted least-squares position solution uses the uncertainties reported with the raw pseudoranges. (Reference inputs and measurement plots)

### GNSS Analysis 4.6.0.1 diagnostics and controls

The release adds a per-constellation C/N0 comparison table with L1 versus L5 and a pseudorange-rate residual plot, and generates antenna C/N0 analysis even when the chipset omits `BaseBandCNo`. The reference PVT controls combine stationary and moving selections, and **Make Report** now sends results to the Status Window. (GNSS Analysis release notes)

### GNSS Analysis 4.6.0.1 ephemeris downloads

The app now uses `igs-ftp.bkg.bund.de` and falls back to NASA CDDIS for GPS and GLONASS ephemerides if BKG is unavailable. Analysis continues if a Galileo, QZSS, or BeiDou ephemeris download fails. (GNSS Analysis release notes)

### GNSS Analysis mission planning

Version 4.6.0.1 removes the Mission Planner tab. The release notes point to external GNSS mission-planning tools. (GNSS Analysis release notes)

## GNSS-SDR configuration and data interfaces

### GNSS-SDR receiver configuration

A GNSS-SDR configuration file defines the receiver graph. Set the baseband engine sample rate, telecommand, and assisted GNSS under the global receiver parameters, and use the block-specific settings for the source, conditioning (type adapter, input filter, and resampler), channels, acquisition, tracking, telemetry decoding, observables, PVT, and monitor. (Signal processing blocks)

### GNSS-SDR sample inputs and output formats

Use a USB or Ethernet RF front end for live samples or a raw sample file for post-processing. The receiver can write RINEX, serve RTCM 3.2 messages in real time over TCP/IP, and save navigation results as KML or GeoJSON. (GNSS-SDR inputs and outputs)
