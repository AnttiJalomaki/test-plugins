# SSR and observation conversion

## IGS SSR product message dispatch

The IGS SSR 1.00 mapping assigns `IM021`–`IM027` to GPS, `IM041`–`IM047` to GLONASS,
`IM061`–`IM067` to Galileo, and `IM101`–`IM107` to BeiDou. Within each set, suffixes
`1`–`7` identify orbit, clock, combined orbit and clock, high-rate clock, code bias,
phase bias, and user range accuracy in that order. `IM201` carries ionospheric VTEC
spherical harmonics.

In the guide's comparison to RTCM 10403.3, the RTCM equivalents for orbit, clock,
combined, high-rate clock, code bias, and user range accuracy are `1057, 1058, 1060,
1062, 1059, 1061` for GPS and `1063, 1064, 1066, 1068, 1065, 1067` for GLONASS. The
guide marks phase bias, Galileo and BeiDou SSR, and `IM201` as undefined in that RTCM
comparison.

## Historical demo5 PPP correction coverage

The 2018 RTKLIB demo5 changes enabled Phase 1 satellite orbit, clock, and code-bias
corrections for PPP. The example feed `CLK93` also carried Phase 2 phase biases and
vertical ionosphere corrections, which that build left unused, and omitted Phase 3
regional slant-ionosphere and troposphere corrections.

## Configure SSR inputs for static PPP

Supply receiver observations and the SSR correction stream separately, and include the
broadcast navigation file for post-processing. In the 2018 example, select
**PPP-Static**, set the satellite antenna file to `ngs14.atx`, and match **Satellite
Ephemeris/Clock** to the orbit reference point using **Broadcast+SSR APC** for antenna
phase center or **Broadcast+SSR CoM** for center of mass.

The APC example used these settings for dual-frequency ionosphere correction and zenith
tropospheric delay estimation. The demonstrated build ran float PPP and ignored
ambiguity-resolution settings.

```ini
pos1-sateph=brdc+ssrapc
pos1-ionopt=dual-freq
pos1-tropopt=est-ztd
```

## PPP day-boundary correction (February 2026 update)

For PPP discontinuities at a day boundary, enable **DBCorr** in the GUI or set
`pos1-posopt6=on` in the configuration.

## Replacement mountpoints for historical CLK streams

The 2020 migration replaced `CLK90` and `CLK92` with `SSRC00CNE0`, and `CLK91` and
`CLK93` with `SSRA00CNE0`.

## Relay TLS-only SSR feeds to RTKNAVI

Pull the mountpoint with BNC and publish its raw RTCM3 output on a local TCP port under
**Miscellaneous**. Point the RTKNAVI **Correction** input at that port on `localhost`
and check for decoded updates in the **RTCM SSR/(3) Corrections** monitor.

## Preserve observation consistency at millisecond epochs

Legacy observations and MSM, including MSM7, encode epoch time in 1 ms steps. Before
encoding an off-grid receiver epoch, apply the clock shift to pseudorange in metres and
to carrier phase in cycles using the speed of light and the signal frequency,
respectively, so both observables agree with the rounded time tag.

## Historical RTKLIB time-tag adjustment support

The older RTKLIB decoder described in the 2017 discussion supported `-TADJ` for
`RXM-RAW` only. The reported round-trip conversion through RTCM required a fix to how
the adjustment handled invalid carrier-phase observations.

## GLONASS compensation in receiver raw messages

The sampled `TRK_MEAS` time tags were already millisecond-aligned, but that output
lacked the GLONASS inter-channel delay compensation carried by `RXM-RAWX`. Substituting
it to avoid epoch rounding can therefore change the GLONASS measurements.

## Base coordinates for STR2STR-generated 1005

When STR2STR generates `1005`, supply the base coordinates in its command-line options.
The reported RTKRCV decoding of latitude −90°, longitude 0°, and height about −6,373,187
m indicated an all-zero ECEF position.
