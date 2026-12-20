# Inference, Effects, and Diagnostics

## Model tests

### Explicit robust test selection
Version boundary: unversioned, documented as of 2026-12-20

Set `test = "robust"` in the fitting call to request a robust test statistic explicitly.

Source: <https://lavaan.ugent.be/tutorial/est.html>

### Corrected model-test statistics
Version boundary: Added in 0.7-2

The new test statistics include Foldnes–Moss–Grønneberg and Hayakawa corrections. The corrected test selections listed in the release are `test = "mean.var.adjusted.corrected"` and `test = "scaled.shifted.corrected"`.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Robust score and Wald tests
Version boundary: Changed in 0.7-2

When the model uses a robust estimator, `lavTestScore()` and `lavTestWald()` now also report scaled, adjusted, and robust versions of their test statistics.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Browne's residual-based test with ML
Version boundary: Changed in 0.7-3

With `estimator = "ML"`, lavaan now computes the model-based normal-theory Browne test (`"browne.residual.nt.model"`) by default and shows it alongside the standard chi-square test in the summary. In small samples its type I error rates are much closer to nominal.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Browne tests for two-level models and incomplete data
Version boundary: Changed in 0.7-4

Browne's residual-based test is now computed by default for two-level ML models and is available with nonlinear equality constraints. With `missing = "ml"` or `"two.stage"`, the sample-based versions, `"browne.residual.nt"` and `"browne.residual.adf"`, are now available and are the default.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Nesting and equivalence checks
Version boundary: Changed in 0.7-3

Use the new `lavTestNET()` to test models for nesting or equivalence. `lavTestLRT()` now checks nesting with `check_nested = TRUE` and warns when the models were fitted to different data.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Difference tests with a negative scaling factor
Version boundary: Changed in 0.7-3

When the scaled difference test has a negative scaling factor, `lavTestLRT()` reports the unscaled test statistic and p-value.

Source: <https://lavaan.ugent.be/history/dot7.html>

## Fit measures and residuals

### Goodness-of-fit index names
Version boundary: Changed in 0.7-2

In `fitMeasures()`, `gfi` now returns the Maydeu-Olivares et al. (2024) index. Request `gfi_lisrel` or `agfi_lisrel` for the previous GFI or AGFI, respectively.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Level-specific model fit
Version boundary: Added in 0.7-2

Multilevel summaries can show fit measures based on partially saturated models for each level. The `fit_by_level` option controls this, and `fitMeasures(fit, level = ...)` requests measures for a specific level.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Robust fit measures with restricted thresholds
Version boundary: Changed in 0.7-4

For categorical fits with restricted thresholds, such as thresholds constrained equal across groups, `fitMeasures()` now returns `NA` with a warning for robust fit measures such as `cfi.robust` and `rmsea.robust`.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Fit measures for saturated fits and custom h1 models
Version boundary: Changed in 0.7-4

`fitMeasures()` now returns consistent values for saturated models (`df = 0`). With `missing = "ml"`, its robust fit measures now honor a custom `h1` model.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Residual analysis
Version boundary: Changed in 0.7-2

Use `lavResiduals(fit, output = "text")` for tables of the largest residuals. The function now supports per-element standard errors and z-tests, conditional and multilevel fits, and a user-supplied saturated model via `h1`.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Residuals for multigroup two-level and correlation models
Version boundary: Changed in 0.7-4

`lavResiduals()` now supports two-level models with multiple groups and correlation structures fitted with GLS, WLS, or ULS.

Source: <https://lavaan.ugent.be/history/dot7.html>

## Effects and standard errors

### Uncertainty for direct, indirect, and total effects
Version boundary: Added in 0.7-2

Use `lavEffects()` for direct, indirect, and total effects with delta-method, Monte Carlo, or bootstrap standard errors.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Uncertainty for defined parameters
Version boundary: Added in 0.7-2

Set `se_def = "mc"` for Monte Carlo standard errors and confidence intervals on parameters defined with `:=`. The `se_delta_second_order` option is also available for second-order delta-method inference.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Robust standard errors for ordered and mixed data
Version boundary: Changed in 0.7-3

For categorical data, WLSMV, ULSMV, and related estimators now use observed information for the sandwich bread, with observed derivatives for continuous variables in mixed ordered and continuous data. The change can slightly alter only the robust standard errors, and `information_bread = "expected"` restores the previous standard errors.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Sandwich information and small-sample corrections
Version boundary: Added in 0.7-3

Set `information_bread` to choose the information used for the sandwich bread independently of the meat. Use `information_meat_hc` to select an HC1, HC2, or HC3 small-sample correction for robust sandwich standard errors.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Approximate bootstrap methods
Version boundary: Added in 0.7-4

Use `bootstrap = list(R = 1000, method = "ij")` for the infinitesimal jackknife or select `method = "hoij2"` for its second-order version. These approximate methods avoid refitting the model for each sample.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Standardization of observed product terms
Version boundary: Changed in 0.7-4

The standardized solution now uses the component standard deviations for product terms with an observed component, such as `x1:x2` and `f1:x1`. Set `std_ov_interaction = "product"` for the previous behavior.

Source: <https://lavaan.ugent.be/history/dot7.html>

## Factor scores and casewise distances

### Factor-score prediction
Version boundary: Added in 0.7-2

`lavPredict()` can now return standard errors for categorical factor scores and accepts `newdata` for two-level models.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Factor-score transformation with categorical or incomplete data
Version boundary: Changed in 0.7-3

`lavPredict(fit, transform = TRUE)` now supports categorical data and fits that use `missing = "ml"`.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Factor scores for ordered data and transformed scores
Version boundary: Changed in 0.7-4

For ordered indicators, `lavPredict(fit, method = "EAP")` returns posterior means, and factor scoring now accounts for residual covariances by default. Set `local_independence = TRUE` for the previous behavior. Standard errors are available with `transform = TRUE`.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Casewise distances for categorical data
Version boundary: Added in 0.7-2

Casewise Mahalanobis distances (`mdist`) in `lavPredict()` and `lavInspect()` now also support categorical and ordered data.

Source: <https://lavaan.ugent.be/history/dot7.html>

## Sample statistics and parameter diagnostics

### Unrestricted sample statistics for refitting
Version boundary: Added in 0.7-3

`lavH1()` computes unrestricted (h1) sample statistics and can also compute their standard errors. Set `output = "lavMoments"` to get an object that can be used to refit a model from summary statistics alone, including with two-stage and least-squares approaches.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Parameter table selector
Version boundary: unversioned, documented as of 2026-12-20

`lavInspect(fit, what = "list")` returns the same parameter table as `parTable(fit)`, with columns such as `group`, `free`, `label`, and `start`.

Source: <https://lavaan.ugent.be/tutorial/inspect.html>

### Inspection selectors for data, constraints, and random starts
Version boundary: Added in 0.7-3

New `lavInspect()` and `lavTech()` selectors include `"sampling_weights"` and `"patterns_stats"` for data and sample statistics, `"constraints"` and `"con_jac"` for constraints and their Jacobian, and `"rstarts"` for random-start results.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Robust modification indices and standardized effect sizes
Version boundary: Added in 0.7-4

`modindices()` adds a `mi.scaled` column of robust modification indices when the fit uses a robust estimator. Its `delta_std` argument expresses the effect size delta on a standardized scale.

Source: <https://lavaan.ugent.be/history/dot7.html>

## Simulation

### Simulation studies
Version boundary: Added in 0.7-4

`lavSimulate()` generates data from a population model, fits an analysis model to each dataset, and summarizes bias, standard errors, coverage, test statistics, and fit measures. It determines the true parameter values automatically.

Source: <https://lavaan.ugent.be/history/dot7.html>
