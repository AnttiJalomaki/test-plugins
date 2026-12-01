# RTCM Base Streams and RTKBase

## Stationary base coordinates and message set

### Survey-in and RTCM 1005 output

The ZED-F9P starts sending an enabled `1005` only after fixed coordinates are entered or survey-in meets both the minimum duration and the 3D position-accuracy threshold. If observation messages arrive without `1005`, check the receiver's time mode before troubleshooting the caster. [ZED-F9P Integration Manual R16](https://content.u-blox.com/sites/default/files/ZED-F9P_IntegrationManual_UBX-18010802.pdf)

### Fixed position from a corrected rover

To establish fixed base coordinates from corrections, first run the receiver as a corrected rover, then enter its estimated position in fixed mode. Keep RTCM input off while running survey-in. [ZED-F9P Integration Manual R16](https://content.u-blox.com/sites/default/files/ZED-F9P_IntegrationManual_UBX-18010802.pdf)

### Reference-position input and output

For stationary ZED-F9P base output, use `1005` for the antenna reference point. A ZED-F9P rover needs MSM4 or MSM7 observations plus either `1005` or `1006` (reference point plus antenna height) before it can attempt to fix ambiguities. [ZED-F9P Integration Manual R16](https://content.u-blox.com/sites/default/files/ZED-F9P_IntegrationManual_UBX-18010802.pdf)

### Recommended RTCM messages for the default constellations

Enable `1005`, `1074` (GPS), `1084` (GLONASS), `1094` (Galileo), `1124` (BeiDou), and `1230`. Where bandwidth and rover compatibility permit MSM7, replace the four observation messages with `1077`, `1087`, `1097`, and `1127`, respectively. [ZED-F9P Integration Manual R16](https://content.u-blox.com/sites/default/files/ZED-F9P_IntegrationManual_UBX-18010802.pdf)

## Observation consistency and rover fixing

### Observation rates and receiver ports

Send all constellation observations at the same rate and use one MSM class throughout, since mixing MSM4 and MSM7 can set the multiple-message bit incorrectly. Keep the RTCM configuration consistent across enabled receiver ports. [ZED-F9P Integration Manual R16](https://content.u-blox.com/sites/default/files/ZED-F9P_IntegrationManual_UBX-18010802.pdf)

### Reference-position rate and station ID

The reference-position message can run at a lower rate than observations. Check a decoded capture at the rover to confirm that `1005` or `1006` carries the same station ID as the MSM observations. [ZED-F9P Integration Manual R16](https://content.u-blox.com/sites/default/files/ZED-F9P_IntegrationManual_UBX-18010802.pdf)

### GLONASS ambiguity fixing

GLONASS ambiguity fixing on the documented ZED-F9P firmware requires `1230` (code-phase biases) or `1033` (receiver and antenna description). Without either message, GLONASS remains float even when the rest of the solution is fixed. [ZED-F9P Integration Manual R16](https://content.u-blox.com/sites/default/files/ZED-F9P_IntegrationManual_UBX-18010802.pdf)

### Proprietary reference and moving-base messages

Check the exact ZED-F9P type and firmware before using the proprietary `4072.0` or `4072.1` messages for reference or moving-base information. [ZED-F9P Integration Manual R16](https://content.u-blox.com/sites/default/files/ZED-F9P_IntegrationManual_UBX-18010802.pdf)

### Correction-age cutoff

The ZED-F9P rover defaults to discarding corrections older than 60 seconds and falling back to a non-RTK mode. The timeout is configurable, so check the rover's correction age alongside the NTRIP connection state. [ZED-F9P Integration Manual R16](https://content.u-blox.com/sites/default/files/ZED-F9P_IntegrationManual_UBX-18010802.pdf)

## RTKBase outputs and relay diagnostics

### RTKBase receiver setup and outputs

RTKBase can detect and configure F9P, mosaic-X5, and UM980/UM982 receivers, with base coordinates and NTRIP credentials entered in its headless web interface. Outputs include up to two external NTRIP casters, a local caster or RTCM server, serial for radio, and raw-data logs. [RTKBase README](https://github.com/Stefal/rtkbase/blob/master/README.md)

### Locating a broken RTKBase relay

Check receiver output in the main `str2str` local TCP stream, then check the downstream conversion or relay service and the caster mountpoint. At the rover end, verify that AgIO forwards corrections to the intended receiver interface and that the receiver reports RTCM reception. [RTKBase README](https://github.com/Stefal/rtkbase/blob/master/README.md) · [AgOpenGPS RTK setup](https://docs.agopengps.com/software/06.-RTK-Setup/)

## AgOpenGPS receiver profiles

### AgOpenGPS receiver profiles and persistence

The F9P guide offers Config-O-Matic profiles for single-antenna, dual-heading, and radio-base roles, with u-center for manual configuration. Its workflow uses `460800` baud and requires saving the applied settings to receiver memory. [AgOpenGPS F9P configuration guide](https://docs.agopengps.com/hardware/boards/configuring-boards/configuring-the-zed-f9p/)

### Tested firmware for AgOpenGPS profiles

The guide pairs HPG 1.32 with its tested single-receiver profile and HPG 1.13 with its tested dual-heading profile, and warns about dual-heading behavior on 1.32. Match the downloaded profile to the board role, receiver hardware, and firmware listed for that profile. [AgOpenGPS F9P configuration guide](https://docs.agopengps.com/hardware/boards/configuring-boards/configuring-the-zed-f9p/)
