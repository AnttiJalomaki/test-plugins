# SSR and observation conversion

## SSR delivery and mountpoint changes

### Replacement mountpoints for historical CLK streams

The 2020 migration replaced `CLK90` and `CLK92` with `SSRC00CNE0`, and `CLK91` and `CLK93` with `SSRA00CNE0`. (Mountpoint migration; source: `sources/rtcm3-rtklibexplorer-ssr-ppp.md`)

### Relay TLS-only SSR feeds to RTKNAVI

Pull the mountpoint with BNC and publish its raw RTCM3 output on a local TCP port under **Miscellaneous**. Point the RTKNAVI **Correction** input at that port on `localhost` and check for decoded updates in the **RTCM SSR/(3) Corrections** monitor. (Relay setup; source: `sources/rtcm3-rtklibexplorer-ssr-ppp.md`)

## SSR message dispatch and catalog scope

### IGS SSR product message dispatch

The IGS SSR 1.00 mapping assigns `IM021`–`IM027` to GPS, `IM041`–`IM047` to GLONASS, `IM061`–`IM067` to Galileo, and `IM101`–`IM107` to BeiDou. Within each set, suffixes `1`–`7` identify orbit, clock, combined orbit and clock, high-rate clock, code bias, phase bias, and user range accuracy in that order. `IM201` carries ionospheric VTEC spherical harmonics.

In the guide's comparison to RTCM 10403.3, the RTCM equivalents for orbit, clock, combined, high-rate clock, code bias, and user range accuracy are `1057, 1058, 1060, 1062, 1059, 1061` for GPS and `1063, 1064, 1066, 1068, 1065, 1067` for GLONASS. The guide marks phase bias, Galileo and BeiDou SSR, and `IM201` as undefined in that RTCM comparison.

### Additional RTCM SSR message blocks

The linked RTCM catalog lists six-message SSR blocks starting at `1240` for Galileo, `1246` for QZSS, `1252` for SBAS, and `1258` for BeiDou. In each block the order is orbit, clock, code bias, combined orbit and clock, user range accuracy, and high-rate clock. (RTCM message catalog; source: `sources/rtcm3-kernelsat-rtcm3.md`)

### RTCM SSR ionosphere and phase-bias IDs

The same catalog assigns `1264` to ionospheric spherical harmonics and `1265`–`1270` to satellite phase biases for GPS, GLONASS, Galileo, QZSS, SBAS, and BeiDou in that order. (RTCM message catalog; source: `sources/rtcm3-kernelsat-rtcm3.md`)

## PPP configuration and correction coverage

### RTCM SSR coverage in the 2018 demo5 example

The 2018 RTKLIB demo5 changes enabled Phase 1 satellite orbit, clock, and code-bias corrections for PPP. The example feed `CLK93` also carried Phase 2 phase biases and vertical ionosphere corrections, which that build left unused, and omitted Phase 3 regional slant-ionosphere and troposphere corrections. (SSR PPP example; source: `sources/rtcm3-rtklibexplorer-ssr-ppp.md`)

### Configure SSR inputs for static PPP

Supply receiver observations and the SSR correction stream separately, and include the broadcast navigation file for post-processing. In the 2018 example, select **PPP-Static**, set the satellite antenna file to `ngs14.atx`, and match **Satellite Ephemeris/Clock** to the orbit reference point using **Broadcast+SSR APC** for antenna phase center or **Broadcast+SSR CoM** for center of mass. (SSR PPP example; source: `sources/rtcm3-rtklibexplorer-ssr-ppp.md`)

The APC example used these settings for dual-frequency ionosphere correction and zenith tropospheric delay estimation. The demonstrated build ran float PPP and ignored ambiguity-resolution settings.

```ini
pos1-sateph=brdc+ssrapc
pos1-ionopt=dual-freq
pos1-tropopt=est-ztd
```

### PPP day-boundary correction

For PPP discontinuities at a day boundary, enable **DBCorr** in the GUI or set `pos1-posopt6=on` in the configuration. (February 2026 update; source: `sources/rtcm3-rtklibexplorer-ssr-ppp.md`)

## Observation time tags and base coordinates

### Preserve observation consistency at millisecond epochs

Legacy observations and MSM, including MSM7, encode epoch time in 1 ms steps. Before encoding an off-grid receiver epoch, apply the clock shift to pseudorange in metres and to carrier phase in cycles using the speed of light and the signal frequency, respectively, so both observables agree with the rounded time tag. (Epoch conversion example; source: `sources/rtcm3-rtklibexplorer-rtcm-limitations.md`)

### Historical RTKLIB time-tag adjustment support

The older RTKLIB decoder described in the 2017 discussion supported `-TADJ` for `RXM-RAW` only. The reported round-trip conversion through RTCM required a fix to how the adjustment handled invalid carrier-phase observations. (Time-tag adjustment discussion; source: `sources/rtcm3-rtklibexplorer-rtcm-limitations.md`)

### GLONASS compensation in receiver raw messages

The sampled `TRK_MEAS` time tags were already millisecond-aligned, but that output lacked the GLONASS inter-channel delay compensation carried by `RXM-RAWX`. Substituting it to avoid epoch rounding can therefore change the GLONASS measurements. (Raw measurement comparison; source: `sources/rtcm3-rtklibexplorer-rtcm-limitations.md`)

### Base coordinates for STR2STR-generated 1005

When STR2STR generates `1005`, supply the base coordinates in its command-line options. The reported RTKRCV decoding of latitude −90°, longitude 0°, and height about −6,373,187 m indicated an all-zero ECEF position. (STR2STR discussion; source: `sources/rtcm3-rtklibexplorer-rtcm-limitations.md`)
