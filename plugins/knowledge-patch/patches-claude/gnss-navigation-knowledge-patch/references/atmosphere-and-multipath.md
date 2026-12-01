# Atmospheric and Multipath Error Modeling

## Ionospheric corrections

### Satellite clock reference for ionosphere-free code

Timing group delay (TGD) corrections cancel when the ionosphere-free code combination uses the same signal pair that defines the satellite clock. Check the clock reference pair before omitting TGD corrections for a different pair.

### Second-order ionospheric correction

The first-order ionosphere-free combination leaves a second-order term that scales with `1/f³` and depends on the magnetic field along the ray. For each frequency `f`, use SI units with `c` the speed of light, `N_e` the electron density, `B` the field magnitude, and `theta` the angle between the magnetic field and signal propagation.

```text
I2_phase = -(7527 * c / (2 * f^3)) * integral(N_e * B * cos(theta) dl)
I2_code  = -2 * I2_phase
```

## Tropospheric models and estimation

### SBAS tropospheric correction

For each of pressure `P` (mbar), temperature `T` (K), water vapour pressure `e` (mbar), temperature lapse rate `beta` (K/m), and water vapour lapse rate `lambda` (dimensionless), interpolate the tabulated mean and seasonal amplitude at the receiver's absolute latitude, using the endpoint rows at or beyond 15° and 75° on their respective sides. Use day of year `D` with January 1 as day 1, `D_min = 28` in the Northern Hemisphere or `211` in the Southern Hemisphere, and receiver height `H` in metres above mean sea level. The same mapping factor applies to both zenith delays for satellite elevations `E` above 5°.

```text
parameter = mean - amplitude * cos(2*pi*(D - D_min)/365.25)

dry_at_sea_level = 1e-6 * 77.604 * 287.054 * P / 9.784
wet_at_sea_level = 1e-6 * 382000 * 287.054 * (e/T) / ((lambda + 1)*9.784 - beta*287.054)
height_factor   = 1 - beta*H/T
zenith_dry      = dry_at_sea_level * height_factor^(9.80665/(287.054*beta))
zenith_wet      = wet_at_sea_level * height_factor^((lambda + 1)*9.80665/(287.054*beta) - 1)
slant_delay     = (zenith_dry + zenith_wet) * 1.001 / sqrt(0.002001 + sin(E)^2)
```

### PPP wet-delay filter state

A PPP setup without surface weather measurements can use `2.3 * exp(-0.000116 * H)` metres for zenith dry delay with height `H` in metres above sea level, and `0.1 m + delta_wet` for zenith wet delay, with separate dry and wet elevation mappings. Estimate `delta_wet` jointly with position as a random walk with typical process noise of `1 cm²/h`. The fitted state also absorbs error in the dry-delay approximation.

## Multipath diagnostics and mitigation

### Geometry-free multipath diagnostic

Plot the code difference `P2 - P1` alongside the carrier-phase difference `L1 - L2`, with both in metres, so the first-order ionospheric term has the same sign in both traces. Look for excess fluctuations in the code trace near satellite rise and set, where low-elevation reflections tend to be strongest.

### Multipath mitigation by reflection delay

When antenna placement is constrained, long-delay reflections are typically handled by receiver processing, while short-delay reflections are typically mitigated by the antenna.

### Ground-track repeats for multipath comparisons

For a fixed receiver comparing multipath across passes, the nominal BeiDou MEO ground track repeats after 13 revolutions in seven sidereal days.

For fixed-site multipath comparisons, use the nominal Galileo MEO ground-track repeat of 17 revolutions in 10 sidereal days. [Galileo space segment](https://en.wikipedia.org/wiki/Galileo_(satellite_navigation)#Space_segment)

For fixed-site multipath comparisons on the same satellite, use a nominal GLONASS ground-track repeat of 17 revolutions in eight sidereal days. [GLONASS system description](https://en.wikipedia.org/wiki/GLONASS#System_description)
