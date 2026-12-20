# Inference, Effects, and Diagnostics

## Model tests and fit measures

### Browne's residual-based test with ML

*Attribution: `2026-10-lavaan-and-confirmatory-factor-analysis-release-notes`.*

With `estimator = "ML"`, lavaan now computes the model-based normal-theory residual test (`"browne.residual.nt.model"`) by default and shows it alongside the conventional chi-square test in the summary.

### Corrected model-test statistics

*Attribution: `0.7-2`.*

Foldnes–Moss–Grønneberg tests are now available. Select a Hayakawa test with `test = "mean.var.adjusted.corrected"` or `test = "scaled.shifted.corrected"`. See `?lavTest` and `?lavTestLRT`.

### Robust score and Wald tests

*Attribution: `0.7-2`.*

With a robust estimator, `lavTestScore()` and `lavTestWald()` also report scaled, adjusted, and robust versions of their test statistics.

### Nesting and equivalence checks

*Attribution: `2026-10-lavaan-and-confirmatory-factor-analysis-release-notes`.*

Use `lavTestNET()` to test model nesting and equivalence. `lavTestLRT()` checks nesting with `check_nested = TRUE` and warns when the models were fitted to different data.

### Goodness-of-fit index names

*Attribution: `0.7-2`.*

`fitMeasures()` adds the Maydeu-Olivares et al. (2024) GFI. To retrieve the previous GFI and AGFI, use `lavaan::fitMeasures(fit, c("gfi_lisrel", "agfi_lisrel"))`.

### Fit indices with full-information ML

*Attribution: `cfa-modeling`.*

With `missing = "ML"` for continuous data, lavaan automatically fits the unrestricted (H1) model so the usual fit indices remain available.

## Robust standard errors

### Robust standard errors for ordered and mixed data

*Attribution: `2026-10-lavaan-and-confirmatory-factor-analysis-release-notes`.*

WLSMV, ULSMV, and related estimators now use observed information for the sandwich bread with ordered data. Mixed ordered and continuous data also use observed derivatives for the continuous variables. Set `information_bread = "expected"` to reproduce the 0.7-2 standard errors.

### Sandwich information and small-sample corrections

*Attribution: `2026-10-lavaan-and-confirmatory-factor-analysis-release-notes`.*

Use `information_bread` to choose the information matrix for the sandwich bread independently of the meat. Use `information_meat_hc` to select an HC1, HC2, or HC3 small-sample correction for robust standard errors.

## Effects and defined parameters

### Effect estimates and standard errors

*Attribution: `0.7-2`.*

`lavEffects()` estimates total, indirect, and direct effects with delta-method, Monte Carlo, or bootstrap standard errors.

### Uncertainty for defined parameters

*Attribution: `0.7-2`.*

For parameters defined with `:=`, set `se_def = "mc"` to obtain Monte Carlo standard errors and confidence intervals. The new `se_delta_second_order` option enables the second-order delta method.

## Structured-after-measurement models

### Structured-after-measurement inference

*Attribution: `0.7-2`.*

`sam()` now supports cluster-robust standard errors for single-level clustered data and local standard errors and a corrected structural test for two-level models. `sam_method = "global"` gains the Yuan–Chan rescaled test.

`conditional_x = TRUE` now works with continuous and categorical data, including ordinal indicators and ordered outcomes, with a corrected structural test and robust standard errors. `se = "twostep.huber.white"` is experimental, and `se = "local"` now also works with `estimator = "PML"`.

### Missing data and truncation in local SAM

*Attribution: `2026-10-lavaan-and-confirmatory-factor-analysis-release-notes`.*

Local `sam()` models with latent interactions now accept `missing = "ml"`. The local options `lambda1_floor` and `lambda2_floor` provide debiased truncation of the lambda correction for small samples or low reliability, with standard errors that account for the truncation.

### Inference for the local SAM structural model

*Attribution: `2026-10-lavaan-and-confirmatory-factor-analysis-release-notes`.*

Adjusted Hayakawa test statistics are now available for the structural part of local `sam()` models. With `se = "local"`, the structural sandwich now uses observed information for its bread.

### Diagnostics for SAM fits

*Attribution: `0.7-2`.*

Pass a `sam()` fit to `fitMeasures()`, `lavResiduals()`, or `modindices()`.

## Residuals and factor-score prediction

### Residual diagnostics

*Attribution: `0.7-2`.*

`lavaan::lavResiduals(fit, output = "text")` shows tables of the largest residuals. The function provides standard errors and z-tests for individual residuals, supports conditional-x and multilevel models, and accepts a user-supplied saturated model through `h1`.

### Factor-score prediction

*Attribution: `0.7-2`.*

`lavPredict()` can now return standard errors for categorical factor scores and accepts `newdata` for two-level models.

### Factor-score transformation with categorical or incomplete data

*Attribution: `2026-10-lavaan-and-confirmatory-factor-analysis-release-notes`.*

`lavPredict(fit, transform = TRUE)` now also works for categorical fits and fits using `missing = "ml"`.

### Casewise Mahalanobis distances

*Attribution: `0.7-2`.*

The `mdist` diagnostics in `lavPredict()` and `lavInspect()` now support categorical and ordered data.

## Inspection and refitting

### Parameter table extraction

*Attribution: `cfa-groups-diagnostics`.*

Use `what = "list"` to retrieve the parameter table with free-parameter indices, labels, starting values, estimates, and standard errors. The result is equivalent to `parTable(fit)`.

```r
lavaan::lavInspect(fit, what = "list")
```

### Inspection selectors for data, constraints, and random starts

*Attribution: `2026-10-lavaan-and-confirmatory-factor-analysis-release-notes`.*

`lavInspect()` and `lavTech()` now accept `what` selectors such as `"sampling_weights"` and `"patterns_stats"`, `"constraints"` and `"con_jac"` for constraints and their Jacobian, and `"rstarts"` for random-start results.

### Unrestricted sample statistics for refitting

*Attribution: `2026-10-lavaan-and-confirmatory-factor-analysis-release-notes`.*

`lavH1()` computes unrestricted sample statistics with optional standard errors. Set `output = "lavMoments"` to obtain input for refitting from summary statistics alone, including two-stage and least-squares estimation.
