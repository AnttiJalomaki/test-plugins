# Inference, Effects, and Diagnostics

## Goodness-of-fit indices

### GFI redefined; LISREL GFI/AGFI renamed
Version boundary: Changed in 0.7-2

`fitMeasures()` adds a new goodness-of-fit index (GFI, Maydeu-Olivares et al. 2024). The old `gfi`/`agfi` are renamed to `gfi_lisrel`/`agfi_lisrel`, so request the classical indices by their new names.

```r
fitMeasures(fit, c("gfi_lisrel", "agfi_lisrel"))
```

Source: <https://lavaan.ugent.be/history/dot7.html>

### New GFI reported with a confidence interval
Version boundary: unversioned, documented as of 2026-12-20

`fitMeasures()` reports the new `gfi` together with a confidence interval. The interval comes in three elements: `gfi.ci.lower`, `gfi.ci.upper` and `gfi.ci.level`. The tutorial output shows a level of `0.900`. The output also lists `cn_05` and `cn_01`, next to `gfi_lisrel`, `agfi_lisrel` and `pgfi`. To get the interval, request these elements by name:

```r
fitMeasures(fit, c("gfi", "gfi.ci.lower", "gfi.ci.upper", "gfi.ci.level"))
```

Source: <https://lavaan.ugent.be/tutorial/inspect.html>

## Test statistics and model comparisons

### Browne's residual-based test shown by default for ML
Version boundary: Changed in 0.7-3

With `estimator = "ML"`, lavaan now computes Browne's residual-based test by default. This is the model-based, normal-theory version, `"browne.residual.nt.model"`. It appears in the summary next to the standard chi-square test. In small samples, its type I error rates are much closer to the nominal level.

Source: <https://lavaan.ugent.be/history/dot7.html>

### New test statistics
Version boundary: Added in 0.7-2

New Foldnes-Moss-Gronneberg (FMG) test statistics are available. There is also a new Hayakawa test statistic: `test = "mean.var.adjusted.corrected"` and `"scaled.shifted.corrected"`. References are in `?lavTestLRT` and `?lavTest`.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Robust lavTestScore() / lavTestWald()
Version boundary: Changed in 0.7-2

When a robust estimator is used, `lavTestScore()` and `lavTestWald()` now also report scaled, adjusted and robust versions of their test statistics.

Source: <https://lavaan.ugent.be/history/dot7.html>

### lavTestNET() and nesting checks in lavTestLRT()
Version boundary: Added in 0.7-3

- The new `lavTestNET()` function performs nesting and equivalence testing.
- `lavTestLRT()` now checks whether the models are nested (`check_nested = TRUE`).
- `lavTestLRT()` warns if the models were not fitted to the same data.

Source: <https://lavaan.ugent.be/history/dot7.html>

## Robust standard errors

### Categorical WLSMV/ULSMV: observed-information bread
Version boundary: Changed in 0.7-3

This applies to categorical data with WLSMV/ULSMV (and friends):
- The 'bread' of the sandwich used for the robust standard errors is now based on the observed information, instead of the expected information.
- For mixed (ordered + continuous) data, observed derivatives are now used for the continuous variables.

As a result, standard errors may differ slightly from 0.7-2. Point estimates and test statistics are not affected. Use `information_bread = "expected"` to get the classic standard errors.

```r
fit <- cfa(model, data = d, ordered = c("y1", "y2", "y3", "y4"),
           estimator = "WLSMV", information_bread = "expected")
```

Source: <https://lavaan.ugent.be/history/dot7.html>

### information_bread= and information_meat_hc= options
Version boundary: Added in 0.7-3

- `information_bread=` sets the type of information used for the bread of the sandwich, independent of the meat.
- `information_meat_hc=` gives small-sample (HC1/HC2/HC3) corrections of the robust (sandwich) standard errors.

Source: <https://lavaan.ugent.be/history/dot7.html>

## Defined parameters and effects

### Defined parameters: se.def = "mc"
Version boundary: Added in 0.7-2

`se.def = "mc"` gives Monte Carlo standard errors and confidence intervals for defined (`:=`) parameters. There is also a new `se.delta.second.order` option.

Source: <https://lavaan.ugent.be/history/dot7.html>

### New functions: lavEffects(), lavResidualsY()
Version boundary: Added in 0.7-2

- `lavEffects()` computes total, indirect and direct effects, with delta-method, Monte Carlo and bootstrap standard errors.
- `lavResidualsY()` returns residuals of the 'y' variables.

Source: <https://lavaan.ugent.be/history/dot7.html>

## Residuals, factor scores, and inspection

### lavResiduals() overhaul
Version boundary: Changed in 0.7-2

`lavResiduals()` gains:
- `output = "text"`, with largest-residuals tables
- per-element residual standard errors with z-tests
- support for `conditional.x` and multilevel models
- a user-provided saturated model via `h1=`

```r
lavResiduals(fit, output = "text")
```

Source: <https://lavaan.ugent.be/history/dot7.html>

### lavPredict() / lavInspect() extensions
Version boundary: Added in 0.7-2

- `lavPredict()` gives standard errors for categorical factor scores.
- `lavPredict()` supports `newdata=` for two-level models.
- Casewise Mahalanobis-distance diagnostics (`mdist=`) in `lavPredict()` and `lavInspect()` are now also available for categorical/ordered data.

Source: <https://lavaan.ugent.be/history/dot7.html>

### lavPredict() and lavInspect() additions
Version boundary: Added in 0.7-3

- In `lavPredict()`, `transform = TRUE` now also works for categorical data and for `missing = "ml"`.
- `lavInspect()`/`lavTech()` gain many new keywords:
  - data and sample-statistics internals, e.g. `"sampling_weights"`, `"patterns_stats"`
  - constraints: `"constraints"`, `"con_jac"`
  - random-start results: `"rstarts"`

Source: <https://lavaan.ugent.be/history/dot7.html>

## Unrestricted sample statistics

### lavH1()
Version boundary: Added in 0.7-3

`lavH1()` computes the unrestricted (h1) sample statistics, optionally with standard errors. With `output = "lavMoments"`, you can use the result to refit a model from summary statistics only. This includes two-stage and least-squares approaches.

Source: <https://lavaan.ugent.be/history/dot7.html>
