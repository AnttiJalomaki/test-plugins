# Augmentation, Corrections, and Precise Products

## Correction format compatibility

### SPARTN version compatibility

Use SPARTN 2.0.3 for Galileo E5 and E6 support. Version 2.0.2 extended the BeiDou code and phase bias signal set to BDS-3, and 2.0 added Galileo, BeiDou, QZSS, and proprietary messages. High Precision Atmosphere Corrections (HPAC) and area definitions appeared in 1.6.2. Version 1.8 added Basic Precision Atmosphere Corrections (BPAC), encryption, dynamic key messages, and message authentication. The published version table marks all releases before 2.0.3 as deprecated. SPARTN version roadmap

### IGS SSR v1.0 payloads

IGS SSR v1.0 carries multi-GNSS orbit and clock corrections, differential code biases, phase biases, and ionospheric delays for real-time processing. Satellite attitude, antenna phase-center offsets and variations, and group delay variations are listed as extensions to the format. IGS formats and standards

## RTCM decoders and equipment requirements

### RTCM 2.x and 3.x format compatibility

RTCM 2.3 (10402.3) uses 30-bit words. RTCM 3 has incompatible framing and requires a separate decoder, and revision 3.1 (10403.1) adds GPS network corrections, GPS and GLONASS orbital-parameter messages, and a Unicode text message.

### RTCM 2.3 correction and observation message IDs

Type 1 carries differential GPS corrections, type 2 carries delta corrections, type 3 carries reference-station parameters, and type 9 carries corrections for a partial satellite set. For RTK, types 18 and 19 carry uncorrected carrier-phase and pseudorange measurements respectively, while types 20 and 21 carry the corresponding carrier-phase and pseudorange corrections.

### RTCM reference stations and integrity monitors

RTCM 10401.2 is the Reference Stations and Integrity Monitors (RSIM) companion to the 10402.3 message standard. Use it for performance requirements on equipment that broadcasts DGPS corrections.

## RINEX observation and navigation formats

### RINEX 4.02 epoch precision and navigation subtypes

Preserve picosecond resolution when reading or writing observation epoch tags. For navigation files, accept NavIC L1 and GLONASS L1/L3 CDMA messages and dispatch `ION` records by subtype for the two QZSS and NavIC ionosphere models. RINEX 4.02 summary

### RINEX 4.01 observation codes

RINEX 4.01 adds NavIC L1 observation codes and GPS L1/L2 observation codes for Block IIIF RMP-antenna M-code signals. RINEX 4.01 summary

### GLONASS compatibility in RINEX 3

RINEX 3.02 makes the GLONASS frequency-to-slot header mandatory and adds a header record for GLONASS code-phase biases. Account for the additional GLONASS navigation flags and values when reading 3.05. RINEX version summaries

## Augmentation services

### Retired maritime DGPS beacon services

The US Nationwide DGPS service ended in June 2020, and Australia's maritime DGPS service ended on 1 July 2020. The UK and Ireland decommissioned their service in March 2022, and Canada ended its service on 15 December 2022.

### GBAS local broadcast and approach data

GBAS broadcasts pseudorange corrections at 2 Hz over VHF Data Broadcast (VDB), with a nominal local coverage distance of 23 nautical miles (43 km). The broadcast also carries integrity parameters and WGS 84 Final Approach Segment data, so one facility can serve up to 48 approaches across multiple runway ends.

### EGNOS data access outside the satellite broadcast

The EGNOS Data Access System (EDAS) provides professional users with additional EGNOS data through terrestrial channels. The EGNOS Open Service is freely available over Europe, and the Safety of Life Service carries the stricter signal-in-space performance commitments.

### MSAS broadcast migration

The Japanese MSAS broadcast moved from MTSAT to the geostationary QZS-3 satellite in April 2020, using the QZSS SBAS transmission service. QZSS also provides a separate positioning, navigation, and timing service that supplies ranging signals.

### GAGAN approach service on L1

India's GAGAN broadcasts SBAS navigation data on L1 and was certified for Approach with Vertical Guidance (APV-I) in 2015.

### SDCM constellation coverage

Russia's SDCM is designed to provide corrections and integrity for both GPS and GLONASS. Check constellation coverage for the specific SBAS service before using corrections for a mixed-constellation solution.

## Reference networks and correction transport

### Classical DGNSS baseline planning

Classical DGNSS gives roughly 1 m accuracy (1σ) within a few tens of kilometres when the rover and reference station can observe the same satellites. The US radionavigation plan and IALA cite an estimated error growth of 0.67 m per 100 km of separation, while measurements in Portugal found 0.22 m per 100 km.

### Wide-area RTK reference spacing

Wide-area RTK (WARTK) supplies explicit ionospheric corrections to support reference-station spacings of roughly 500–900 km. This figure describes the spacing between network stations.

### Ambiguity continuity during network RTK handover

Choose a network RTK service that supplies carrier-phase observations with consistent ambiguities across stations when the rover has to switch references without reinitializing ambiguity fixing. Network RTK behavior

### RTCM 3 backhaul sizing

Use roughly 500 bytes/s as an initial backhaul budget for the example correction feed with RTCM 3 messages `1005`, `1077`, `1087`, and `1230`. RTK correction transport

## Precise orbit, clock, and frame products

### IGS orbit and clock archive names

Look under `gnss/products/WWWW/` by GPS week. Operational products from GPS week 2238 and `repro3` use long gzip names with a `YYYYDDDHHMM` epoch. For older operational data, use the short Unix-compressed names keyed by GPS week and day (`D` runs from 0 to 6). IGS orbit and clock products

```text
Final orbit         igsWWWWD.sp3.Z      IGS0OPSFIN_YYYYDDD0000_01D_15M_ORB.SP3.gz
Final 5-min clock   igsWWWWD.clk.Z      IGS0OPSFIN_YYYYDDD0000_01D_05M_CLK.CLK.gz
Final 30-s clock    igsWWWWD.clk_30s.Z  IGS0OPSFIN_YYYYDDD0000_01D_30S_CLK.CLK.gz
Rapid 5-min clock   igrWWWWD.clk.Z      IGS0OPSRAP_YYYYDDD0000_01D_05M_CLK.CLK.gz
Ultra-rapid orbit   iguWWWWD_HH.sp3.Z   IGS0OPSULT_YYYYDDDHH00_02D_15M_ORB.SP3.gz
Latest orbit        igu.sp3.Z           latest/IGS0OPSULT.SP3.gz
```

### IGS orbit and clock coverage

Each ultra-rapid orbit file covers 48 hours at 15-minute intervals, with 24 observed hours followed by 24 predicted hours. Releases at 03, 09, 15, and 21 UTC move the window by six hours, and the most recent observed epoch is about three hours old at release. Rapid products arrive around 17:00 UTC after the observation day. Final products are published weekly, with the 30-second clock cadence applying to satellites and station clocks sampled every five minutes. IGS clock offsets are relative to the IGS timescale, which is linearly aligned to GPS time in one-day segments. IGS product schedules and clock reference

### IGS terrestrial frame solutions

Use the daily or weekly `SOL.SNX.gz` variant when you need the covariance matrix. The `CRD.SNX.gz` variant omits it, and weekly solutions still carry daily Earth rotation parameters. In the operational series, daily combined SINEX starts at GPS week 1702. For long-term station motion, select the applicable position and velocity segment in the cumulative solution and apply its post-seismic deformation model where provided. IGS terrestrial frame products

## Atmosphere, bias, and comparison archives

### Combined IONEX grids and ROTI files

Read the combined rapid and final IONEX VTEC maps on a 5° longitude by 2.5° latitude grid at two-hour intervals. Rapid maps update daily with less than 24 hours of latency, and final maps update weekly with about 11 days of latency. During the filename transition, look in `gnss/products/ionex/YYYY/DDD/` for both forms, such as `igrgDDD0.YYi.Z` and `IGS0OPSRAP_YYYYDDD0000_01D_02H_GIM.INX.gz`. The daily `ROT.INX.gz` product (legacy `rotiDDD0.YYf.Z`) maps TEC-rate fluctuations over 50°–90° geomagnetic north and 00–24 magnetic local time. IGS ionospheric products

### IGS station troposphere files

Under `gnss/products/troposphere/zpd/YYYY/`, look for `IGS0OPSFIN_YYYYDOYHHMM_01D_05M_SITENAME_TRO.TRO.gz` with the nine-character station name. Each daily Tropo SINEX file contains five-minute zenith path delays and north/east gradients and is available about three weeks after the observation day. IGS tropospheric products

### Archived MGEX differential code biases

In `gnss/products/bias/`, use `CAS0MGXRAP_YYYYDDD0000_01D_01D_DCB.BSX.gz` for daily satellite and station biases with two to three days of latency. DLR files ending in `_07D_DCB.BSX.gz` carry weekly satellite bias averages, while `_01D_DCB.BSX.gz` carries daily satellite and station biases. For DLR Bias-SINEX 1.00, parse two-digit years in validity intervals through Q4 2016 and four-digit years starting in Q1 2017. Archived IGS differential code biases

### Archived IGS real-time comparison products

The comparison archive retains short names in `gnss/products/rtpp/WWWW/`. Use `igcWWWWD.sp3.Z` for 30-second orbit and clock samples from the IGC01 stream, referenced to satellite center of mass, or `igcWWWWD.clk.Z` for its 10-second clocks. `igt` is the batch combination from daily submissions, and `ritWWWWD.sum.Z` compares the streams against the IGS rapid solution. IGS real-time comparison products
