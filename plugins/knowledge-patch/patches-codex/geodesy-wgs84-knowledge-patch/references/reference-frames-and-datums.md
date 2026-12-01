# Reference Frames and Datums

## GNSS broadcast reference frames

### Satellite reference point in GPS broadcast ephemerides

GPS broadcast ephemerides locate the satellite antenna phase center in WGS 84. Receiver coordinates solved from those ephemerides use the same WGS 84 Earth-fixed frame. [GPS reference frame](https://gssc.esa.int/navipedia/index.php/Reference_Frames_in_GNSS#GPS_reference_frame_WGS-84)

### Early WGS 84 realization labels

In archived GPS coordinates, WGS 84 (G730) corresponds to ITRF92 and WGS 84 (G873) corresponds to ITRF94. The number in each label denotes a GPS week. [Early WGS 84 realizations](https://gssc.esa.int/navipedia/index.php/Reference_Frames_in_GNSS#GPS_reference_frame_WGS-84)

### Original PZ-90 to WGS 84

For metre-level conversion of original PZ-90 Earth-fixed coordinates, the published approximation is `r_WGS84 = r + T + D*r + R × r`, with `r` in metres, `T = (0.07, 0, -0.77) m`, `D = -3e-9`, and `R = (-19, -4, 353) mas`. Convert the rotations to radians using `1 mas = 4.84813681e-9 rad` before taking the cross product. [Original PZ-90 transformation](https://gssc.esa.int/navipedia/index.php/Reference_Frames_in_GNSS#GLONASS_reference_frame_PZ-90)

### PZ-90.11 to ITRF2008

GLONASS broadcasts switched to PZ-90.11 on 31 December 2013. Convert PZ-90.11 Earth-fixed coordinates to ITRF2008 by adding `(0.003, 0.001, 0.001) m`, with `0.002 m` uncertainty per component and zero rotation and scale change. [GLONASS broadcast transition and transformation](https://gssc.esa.int/navipedia/index.php/Reference_Frames_in_GNSS#GLONASS_reference_frame_PZ-90)

### Galileo broadcast frame alignment

Galileo broadcast ephemerides and the positions derived from them use GTRF, an independent realization of ITRS. The alignment requirement is less than 3 cm at 2σ at the ITRF markers used to realize GTRF, so use the valid parameters for the aligned ITRF realization when converting to another terrestrial frame. [Galileo terrestrial reference frame](https://gssc.esa.int/navipedia/index.php/Reference_Frames_in_GNSS#Current_Galileo_Terrestrial_Reference_Frame)

### BeiDou navigation datum and ellipsoid constants

The BeiDou Coordinate System used for navigation data is consistent with CGCS2000, which is tied to ITRF97 at epoch 2000.0. Use GRS 1980 values for the semimajor axis, `J2`, and mean Earth angular velocity, the WGS 84 value for `GM`, and flattening `1/298.257222101`. [BeiDou coordinate system](https://gssc.esa.int/navipedia/index.php/Reference_Frames_in_GNSS#BeiDou_Coordinate_System_(BDC))

## Realizations, alignment, accuracy, and CRS identifiers

### WGS 84 to ITRF at centimetre precision

For the aligned WGS 84 and ITRF realizations at the same coordinate epoch, the seven Helmert parameters are zero by design, with alignment within 1 cm in each Cartesian component. Precise-orbit comparisons and SINEX offsets from precise point positioning provide checks on that alignment. [Reference frame and alignment data](https://earth-info.nga.mil/index.php?dir=wgs84&action=wgs84#ref-frame-data-wrap)

### Accuracy of early WGS 84 coordinates

The original WGS 84 realization had 1–2 m absolute accuracy. The first GPS-based realization, G730, achieved about 10 cm RMS per component, which matters when assessing archived positions labeled WGS 84. [Realization history](https://en.wikipedia.org/wiki/World_Geodetic_System#Updates_and_new_standards)

### Historical WGS 84 alignments

WGS 84 (G1150) aligns to ITRF2000 with a reference epoch of 2001.0, and G1762 agrees with ITRF2008 and ITRF2014 at about 1 cm RMS overall when compared at the same epoch. G2139 uses the ITRF2014-aligned IGb14 at epoch 2016.0, and G2296 aligns to ITRF2020 through IGS20 from 7 January 2024. [Realization comparison](https://www.e-education.psu.edu/geog862/node/1804) · [Alignment history](https://en.wikipedia.org/wiki/International_Terrestrial_Reference_System_and_Frame#Users)

### NAD83 realization shifts

The statewide HARN readjustments, also called HPGN, typically shifted coordinates by 0.3–1.0 m from the original NAD83 adjustment. NAD83(2011) has reference epoch 2010.0, and its coordinates in the continental U.S. can differ from WGS 84 (G1762) by 1–2 m. [NAD83 realizations and comparison](https://www.e-education.psu.edu/geog862/node/1804)

### ETRS89 ensemble and realization codes

Use EPSG:4258 for 2D and EPSG:4937 for 3D geographic coordinates in the 0.1 m ETRS89 ensemble, or EPSG:9067 and EPSG:7931 respectively to specify ETRF2000. EPSG:9423 combines 2D ETRS89 with mean-tide EVRF2019 physical height. [ETRS89 CRS identifiers](https://en.wikipedia.org/wiki/European_Terrestrial_Reference_System_1989)

### Reference epochs for archived ITRF coordinates

ITRF91, ITRF92 and ITRF93 use frame reference epoch 1988.0, ITRF94 uses 1993.0, and ITRF96, ITRF97 and ITRF2000 use 1997.0. ITRF2005 and ITRF2008 use 2000.0 and 2005.0 respectively. [ITRF versions](https://en.wikipedia.org/wiki/International_Terrestrial_Reference_System_and_Frame#Versions)

## ITRF station products, motion, and frame transformations

### ITRF2020-u2024 frame alignment

ITRF2020-u2024 extends the four input series through 2025.0. All Helmert parameters and rates relative to ITRF2020 are zero, so reuse the ITRF2020 frame transforms and take station estimates from the update. [Release description](https://itrf.ign.fr/en/solutions/ITRF2020-u2024#description) · [Frame definition](https://itrf.ign.fr/en/solutions/ITRF2020-u2024#frame-definition)

### Station coordinates and post-seismic displacement

Select the station solution valid at the coordinate epoch using the matching `*-soln-*.snx` discontinuity file, and use the matching `*-TRF.SNX.gz` for positions and velocities with covariance or `*-TRF.SSC` for positions and velocities alone. For ITRF2020, `psd-example.f` calls `parametric.f` with CATREF `ITRF2020-psd-*.dat` coefficients to add the post-seismic displacement to XYZ at the requested epoch, and `psdmatc.f` supplies matrix terms for propagating the log or exponential model variance. [Station products](https://itrf.ign.fr/en/solutions/ITRF2020-u2024#itrf2020-u2024-files) · [Post-seismic routines](https://itrf.ign.fr/en/solutions/itrf2020#subroutines-in-fortran)

### Seasonal station-motion origins

Use the annual and semiannual coefficients for the intended axes (XYZ or ENU) and origin (SLR center of mass, CM, or center of figure, CF). For example, `ITRF2020-u2024-Frequencies-XYZ-CM.snx` uses the SLR origin and `ITRF2020-u2024-Frequencies-XYZ-CF.snx` uses the origin that makes a weighted sum of seasonal station motions zero. The update still uses the original `ITRF2020-geocenter-motion.dat` model. [ITRF2020 origin definitions](https://itrf.ign.fr/en/solutions/itrf2020#frame-definition) · [Updated seasonal products](https://itrf.ign.fr/en/solutions/ITRF2020-u2024#seasonal-station-motions) · [Update frame definition](https://itrf.ign.fr/en/solutions/ITRF2020-u2024#frame-definition)

### ITRF2020 long-term origin, scale, and orientation

The long-term origin follows the ILRS SLR frame over 1993.0–2021.0, with zero translation at 2015.0 and zero translation rates relative to that solution. The scale and scale rate follow the average from selected VLBI sessions through 2013.75 and SLR weeks from 1997.7 to 2021.0, while orientation has zero rotation at 2015.0 and zero rotation rates relative to ITRF2014. [Frame definition](https://itrf.ign.fr/en/solutions/itrf2020#frame-definition)

### ITRF2020 to ITRF2014 parameters

In the ITRF2020-to-ITRF2014 direction, the 2015.0 parameters are translations `(-1.4, -0.9, +1.4) mm` and scale `-0.42 ppb`, with translation rates `(0, -0.1, +0.2) mm/yr` and zero rotations, rotation rates, and scale rate. This example converts ECEF metres at coordinate epoch 2025.0. [Published parameters](https://itrf.ign.fr/en/solutions/itrf2020#transformation-parameters-from-itrf2020-to-itrf2014)

```sh
cct -d 6 +proj=helmert +t_epoch=2015.0 \
  +x=-0.0014 +y=-0.0009 +z=0.0014 +s=-0.00042 \
  +dy=-0.0001 +dz=0.0002 <<'EOF'
1110000 -4840000 3980000 2025.0
EOF
```

### Plate-motion origin-rate bias

When using the rotation poles in `ITRF2020-PMM.dat`, include the file's origin-rate bias in the predicted horizontal velocity for consistency with ITRF2020. Discard the vertical velocity resulting from the bias. [Plate-motion model](https://itrf.ign.fr/en/solutions/itrf2020#itrf2020-plate-motion-model)

### Corrected Earth-orientation series

Replace copies of `ITRF2020_EOP-F1.DAT` and `ITRF2020_EOP-F2.DAT` downloaded before the 9 August 2023 correction to UT1 and length of day. F1 groups parameters into one record per day, keyed by Modified Julian Date, and F2 uses one line per parameter. [Erratum](https://itrf.ign.fr/en/solutions/itrf2020#erratum) · [File formats](https://itrf.ign.fr/en/solutions/itrf2020#itrf2020-files)

## Observation epochs and receiver output frames

### Reference-frame conversion at the observation epoch

In `latlon-ellipsoidal-referenceframe.js`, the constructor defaults to ITRF2014 and the chosen frame's reference epoch. Supply the actual observation epoch as a decimal year because `convertReferenceFrame()` uses the 14-parameter Helmert transform at that epoch and carries the epoch into the result. The bundled transform set covers selected ITRF2000 and later frames and ties to NAD83, ETRF2000, and GDA94.

```js
import LatLon from 'geodesy/latlon-ellipsoidal-referenceframe.js';

const frames = LatLon.referenceFrames;
const observed = new LatLon(52.205, 0.119, 30, frames.ITRF2014, 2025.5);
const regional = observed.convertReferenceFrame(frames.ETRF2000); // Epoch 2025.5
```

### Reference frames in correction streams

A `BESTUTMA` datum field can say `WGS84` for both an augmented ITRF2005 solution and a network RTK solution expected to be in ETRF2000. Confirm the realization with the correction provider before choosing a transform. [Correction-stream example](https://novatel.com/support/known-solutions/wgs84-to-etrs89-datum-transformations)

### ETRF2000 output on legacy receivers

On OEM4, OEMV, OEMStar and OEM6, `USEREXPDATUM` stores a realization-specific transform in nonvolatile memory, and the subsequent `DATUM USER` command activates it for position logs such as `PSRPOS` and `RTKPOS`. The example is for ITRF2008 input and ETRF2000 output at parameter epoch 2012.0. [Receiver command reference](https://novatel.com/support/known-solutions/wgs84-to-etrs89-datum-transformations)

```text
USEREXPDATUM,6378137,298.257222101,-0.0533,-0.0505,0.0801,-0.0000000090320789,-0.0000000546385019,0.0000000883136602,0.00230,-0.0001,-0.0001,0.0018,-0.0000000003926991,-0.0000000023755870,0.0000000038397244,0.00008,2012
DATUM USER
```
