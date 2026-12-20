# Inference, Effects, and Diagnostics

## Model tests and fit measures

### Goodness-of-fit index names
Version boundary: Changed in 0.7-2

In `fitMeasures()`, `gfi` now returns the Maydeu-Olivares et al. (2024) index. Request `gfi_lisrel` or `agfi_lisrel` for the previous GFI or AGFI, respectively.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Browne's residual-based test with ML
Version boundary: Changed in 0.7-3

With `estimator = "ML"`, lavaan now computes the model-based normal-theory Browne test (`"browne.residual.nt.model"`) by default and shows it alongside the standard chi-square test in the summary. In small samples its type I error rates are much closer to nominal.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Corrected model-test statistics
Version boundary: Added in 0.7-2

The new test statistics include Foldnes–Moss–Grønneberg and Hayakawa corrections. The corrected test selections listed in the release are `test = "mean.var.adjusted.corrected"` and `test = "scaled.shifted.corrected"`.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Explicit robust test selection
Version boundary: unversioned, documented as of 2026-12-20

Set `test = "robust"` in the fitting call to request a robust test statistic explicitly.

Source: <https://lavaan.ugent.be/tutorial/est.html>

### Robust score and Wald tests
Version boundary: Changed in 0.7-2

When the model uses a robust estimator, `lavTestScore()` and `lavTestWald()` now also report scaled, adjusted, and robust versions of their test statistics.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Nesting and equivalence checks
Version boundary: Changed in 0.7-3

Use the new `lavTestNET()` to test models for nesting or equivalence. `lavTestLRT()` now checks nesting with `check_nested = TRUE` and warns when the models were fitted to different data.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Fit indices with full-information ML
Version boundary: unversioned, documented as of 2026-12-20

For continuous data with observations missing completely at random (MCAR) or missing at random (MAR), `missing = "ML"` enables full-information ML. The fit automatically estimates the unrestricted (h1) model, so all common fit indices remain available.

Source: <https://lavaan.ugent.be/tutorial/est.html>

## Standard errors and effects

### Robust standard errors for ordered and mixed data
Version boundary: Changed in 0.7-3

For categorical data, WLSMV, ULSMV, and related estimators now use observed information for the sandwich bread, with observed derivatives for continuous variables in mixed ordered and continuous data. The change can slightly alter only the robust standard errors, and `information_bread = "expected"` restores the previous standard errors.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Sandwich information and small-sample corrections
Version boundary: Added in 0.7-3

Set `information_bread` to choose the information used for the sandwich bread independently of the meat. Use `information_meat_hc` to select an HC1, HC2, or HC3 small-sample correction for robust sandwich standard errors.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Uncertainty for direct, indirect, and total effects
Version boundary: Added in 0.7-2

Use `lavEffects()` for direct, indirect, and total effects with delta-method, Monte Carlo, or bootstrap standard errors.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Uncertainty for defined parameters
Version boundary: Added in 0.7-2

Set `se_def = "mc"` for Monte Carlo standard errors and confidence intervals on parameters defined with `:=`. The `se_delta_second_order` option is also available for second-order delta-method inference.

Source: <https://lavaan.ugent.be/history/dot7.html>

## Residuals and fit inspection

### Residual analysis
Version boundary: Changed in 0.7-2

Use `lavResiduals(fit, output = "text")` for tables of the largest residuals. The function now supports per-element standard errors and z-tests, conditional and multilevel fits, and a user-supplied saturated model via `h1`.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Parameter table selector
Version boundary: unversioned, documented as of 2026-12-20

`lavInspect(fit, what = "list")` returns the same parameter table as `parTable(fit)`, with columns such as `group`, `free`, `label`, and `start`.

Source: <https://lavaan.ugent.be/tutorial/inspect.html>

### Inspection selectors for data, constraints, and random starts
Version boundary: Added in 0.7-3

New `lavInspect()` and `lavTech()` selectors include `"sampling_weights"` and `"patterns_stats"` for data and sample statistics, `"constraints"` and `"con_jac"` for constraints and their Jacobian, and `"rstarts"` for random-start results.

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

### Casewise distances for categorical data
Version boundary: Added in 0.7-2

Casewise Mahalanobis distances (`mdist`) in `lavPredict()` and `lavInspect()` now also support categorical and ordered data.

Source: <https://lavaan.ugent.be/history/dot7.html>

## SAM inference and diagnostics

### Inference for clustered and multilevel SAM
Version boundary: Added in 0.7-2

With `sam()`, single-level clustered models support cluster-robust standard errors, and two-level models support local standard errors and a corrected structural test. Global SAM (`sam.method = "global"`) supports the Yuan–Chan rescaled test.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Conditional covariates and standard errors in SAM
Version boundary: Added in 0.7-2

With `sam()`, `conditional_x = TRUE` supports continuous and categorical data, including ordinal indicators and ordered outcomes, with robust standard errors and a corrected structural test. The `se = "twostep.huber.white"` option is experimental, and `se = "local"` now also works with `estimator = "PML"`.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Inference for the local SAM structural model
Version boundary: Changed in 0.7-3

The corrected Hayakawa adjusted test statistics are now available for the structural part of a local `sam()` model. With `se = "local"`, the structural sandwich bread now uses observed information.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Truncation of lambda corrections in local SAM
Version boundary: Added in 0.7-3

The local SAM options `lambda1_floor` and `lambda2_floor` provide debiased truncation of the lambda correction in small samples or low-reliability settings. The standard errors account for the truncation.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Missing data in local SAM with latent interactions
Version boundary: Added in 0.7-3

Local `sam()` models with latent interactions now support `missing = "ml"`.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Diagnostics for SAM fits
Version boundary: Added in 0.7-2

You can now call `fitMeasures()`, `lavResiduals()`, and `modindices()` on objects returned by `sam()`.

Source: <https://lavaan.ugent.be/history/dot7.html>
