# Statistics and Graphics

## Wilcoxon inference

### Wilcoxon inference with ties and asymptotic corrections
Version boundary: Changed in R 4.6.0

`wilcox.test()` can compute exact conditional p-values when observations are tied. For asymptotic inference it can optionally use up to three Edgeworth correction terms.

```r
wilcox.test(c(1, 2, 2, 4), exact = TRUE)
wilcox.test(1:10, exact = FALSE, correct = 3)
```

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

### Wilcoxon p-values with Edgeworth corrections
Version boundary: Changed in R 4.6.1

With `exact = FALSE` and Edgeworth corrections enabled, `wilcox.test()` now includes the previously missing normal-density factor `dnorm(z)` in the p-value calculation for both one- and two-sample tests.

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

### Exact Wilcoxon p-values near 0 or 1
Version boundary: Changed in R 4.6.2

With `exact = TRUE`, `wilcox.test()` now avoids severe cancellation when the p-value is close to 0 or 1.

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

## Other statistical methods and diagnostics

### Stratified distribution-free one-way inference
Version boundary: Added in R 4.6.0

`stats::free1way()` provides likelihood- and permutation-based inference for stratified K-sample one-way layouts. Use `power.free1way.test()` for approximate power and sample-size planning, `rfree1way()` for simulations, and `plot()` or `ppplot()` for diagnostics.

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

### GLM residuals and influence measures
Version boundary: Changed in R 4.6.0

`weighted.residuals()` now returns weighted working residuals for GLMs, and `influence.glm()` exposes both `wt.res` and `dev.res`. Several GLM influence measures now use Pearson residuals and skip leave-one-out dispersion estimates for models with fixed dispersion.

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

### Combined influence diagnostics
Version boundary: Changed in R 4.6.2

The diagnostics returned by `influence.measures()` now incorporate the earlier updates to `dffits()`, `dfbetas()`, and `covratio()`.

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

### STL seasonal windows and robustness summaries
Version boundary: Changed in R 4.6.1

`stl()` now handles `s.window = 0` and `s.window = 1`. Its `summary()` method mentions robustness weights only if robustness iterations ran.

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

### Empty evaluation grids in `ksmooth()`
Version boundary: Changed in R 4.6.2

Explicitly passing `x.points = NULL` to `ksmooth()` now returns an empty pair of `x` and `y` results.

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

### Residuals-versus-leverage smoother
Version boundary: Changed in R 4.6.0

`plot.lm()` omits the smoother from the residuals-versus-leverage plot by default. Pass `panel.raw = panel.smooth` to restore it.

```r
plot(lm(mpg ~ wt, data = mtcars), which = 5, panel.raw = panel.smooth)
```

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

## Sampling and numeric functions

### Hypergeometric sampling for large populations
Version boundary: Changed in R 4.6.2

`rhyper()` switches to its large-population sampling path when `m + n` exceeds `.Machine$integer.max`, avoiding integer overflow.

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

### Bessel functions at very large orders
Version boundary: Changed in R 4.6.2

Calls such as `besselI(1, 1e11)`, `besselK(1, 1e11)`, and `besselK(1, -1e11)` now warn and return `NaN` for the excessive order magnitude.

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

### Infinite precision in `zapsmall()`
Version boundary: Changed in R 4.6.1

When `x` contains an infinite value, `zapsmall(x, digits = Inf)` now returns `x` unchanged.

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

## Graphics and devices

### Graphics device API version
Version boundary: Changed in R 4.6.0

`R_GE_version` is now 17, so packages that provide devices should be reinstalled. External devices can use `GEcreateDD()` and `GEfreeDD()` for `DevDesc` allocation and release, and on-screen devices should consider `R_eval_with_gd()` to protect a drawing callback from a device closure during evaluation.

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

### Base graphics panel hooks
Version boundary: Added in R 4.6.0

`hist()` via `plot.histogram()`, `barplot()`, `bxp()`, and consequently `boxplot()` accept `panel.first`. `barplot()`, `bxp()`, and `boxplot()` also gain `panel.last`.

```r
hist(c(1, 2, 2, 3), panel.first = grid())
```

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

### Axis limits using complete coordinate pairs
Version boundary: Added in R 4.6.0

With `lim2 = TRUE`, `plot.default()` uses only pairs in which both coordinates are finite when computing default `xlim` and `ylim`.

```r
plot(c(1, 2, 100), c(1, 3, NA), lim2 = TRUE)
```

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>

### Variable font axes in graphics
Version boundary: Added in R 4.6.0

`glyphFont()` accepts a `variations` vector such as `c(wght = 100)` to select variable font axis values. Support currently covers `quartz()` and Cairo-based devices other than `cairo_pdf()`.

Source: <https://cran.r-project.org/doc/manuals/r-release/NEWS.html>
