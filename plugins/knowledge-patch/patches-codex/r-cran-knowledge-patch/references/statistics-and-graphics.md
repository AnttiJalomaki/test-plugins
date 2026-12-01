# Statistics and Graphics

## Model methods, residuals, and influence

### S4 model statistics (r-4.6.0)

`confint.default()` works on S4 objects with suitable `coef()` and `vcov()` methods. The default `AIC()` and `BIC()` methods use the `stats4` generics when the `methods` namespace is loaded, so packages can drop an explicit `stats4` load for this purpose.

### Binomial identity links (r-4.6.0)

`binomial(identity)` and `quasibinomial(identity)` now accept the unquoted identity link.

### GLM residuals and influence (r-4.6.0)

`weighted.residuals()` returns weighted working residuals for GLMs, and `influence.glm()` exposes those as `wt.res` and deviance residuals as `dev.res`. Several GLM influence measures now use Pearson residuals and omit leave-one-out dispersion estimates for fixed-dispersion models.

### GLM diagnostics from influence.measures() (2026-12-r-and-cran-documentation)

For GLMs, `influence.measures()` now picks up the diagnostic calculation changes already applied to `dffits()`, `dfbetas()`, and `covratio()`.

## Wilcoxon inference

### Wilcoxon inference with ties (r-4.6.0)

`wilcox.test()` can perform exact conditional inference with tied observations. For asymptotic p-values, it can also include up to three Edgeworth correction terms in the normal approximation.

### Wilcoxon p-values with Edgeworth corrections (r-4.6.1)

The correction in `wilcox.test(..., exact = FALSE, correct = k)` now includes the missing `dnorm(z)` factor in both one- and two-sample tests, changing affected approximate p-values.

### Exact Wilcoxon p-values near the endpoints (2026-12-r-and-cran-documentation)

`wilcox.test(..., exact = TRUE)` is less susceptible to cancellation when computing p-values close to 0 or 1.

## Stratified one-way inference

### Distribution-free stratified one-way inference (r-4.6.0)

Use `stats::free1way()` for likelihood- or permutation-based inference in distribution-free stratified K-sample one-way layouts. Use `power.free1way.test()` for approximate power or sample-size planning, `rfree1way()` for simulation, and `plot()` or `ppplot()` for diagnostics.

## Time series, smoothing, sampling, and numeric functions

### STL seasonal windows and robustness summaries (r-4.6.1)

`stl()` checks its tuning parameters in R, safely handles `s.window = 0`, and computes correctly with `s.window = 1`. Its `summary()` method mentions robustness weights only when robustness iterations ran.

### Empty kernel smoothing grids (2026-12-r-and-cran-documentation)

`ksmooth(1:3, 1:3, x.points = NULL)` now returns an empty pair of `x` and `y` results.

### Hypergeometric sampling for large populations (2026-12-r-and-cran-documentation)

`rhyper()` selects its large-population algorithm when `m + n` exceeds `.Machine$integer.max`, even if each population count fits in an integer. This prevents integer overflow in calls such as `rhyper(1, .Machine$integer.max, 1, 1)`.

### Infinite values in zapsmall() (r-4.6.1)

`zapsmall(x, digits = Inf)` returns `x` unchanged when `x` contains an `Inf` entry.

### Bessel functions at very large orders (2026-12-r-and-cran-documentation)

Calls such as `besselI(1, 1e11)` and `besselK(1, -1e11)` now warn and return `NaN`.

## Plot construction and fonts

### Plot drawing hooks (r-4.6.0)

`hist()`, `barplot()`, and `bxp()` accept `panel.first`. `barplot()` and `bxp()` also gain `panel.last`, with both hooks available through `boxplot()`, for example `boxplot(mpg ~ cyl, data = mtcars, panel.first = grid())`.

### Plot limits from finite pairs (r-4.6.0)

Use `plot(x, y, lim2 = TRUE)` to compute default limits from observations where both coordinates are finite.

### Stacked bar order (r-4.6.0)

Pass `orderH` to `barplot()` to sort the segments within each stacked bar by size.

### Data-frame plot formulas (r-4.6.0)

Use `plot(mtcars, formula = mpg ~ wt)` to supply a formula to the data-frame plotting method.

### Residuals versus leverage smoother (r-4.6.0)

`plot.lm()` omits the smoother by default in the residuals versus leverage plot. Restore it with `plot(fit, which = 5, panel.raw = panel.smooth)`.

### Variable font axes (r-4.6.0)

Pass named axis values to `glyphFont()`, for example `variations = c(wght = 100)`. Variable axes are supported on `quartz()` and Cairo-based devices other than `cairo_pdf()`.
