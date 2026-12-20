# Groups, Multilevel Models, and Weights

## Multigroup CFA and ESEM

### Group-specific starting values
Version boundary: unversioned, documented as of 2026-12-20

To initialize a loading differently in each group, pass a vector to `start()` with one value per group in group order.

```r
fit <- lavaan::cfa(
  'textual =~ x4 + start(c(1.2, 0.6))*x5 + x6',
  data = lavaan::HolzingerSwineford1939,
  group = "school"
)
```

Source: <https://lavaan.ugent.be/tutorial/groups.html>

### Equality constraints on observed residual covariances
Version boundary: unversioned, documented as of 2026-12-20

Use `group.equal = "residual.covariances"` to constrain observed residual covariances across groups. The `"residuals"` keyword covers observed residual variances.

Source: <https://lavaan.ugent.be/tutorial/groups.html>

### Alignment for multigroup CFA
Version boundary: Added in 0.7-4

Set `alignment = "fixed"` or `alignment = "free"` to fit a multigroup CFA with alignment, including with ordered indicators, covariates, and bootstrap standard errors. Use `lavTestAlignment()` for invariance analysis of the aligned parameters and `lavCompareGroups()` to display loadings, intercepts, or thresholds side by side across groups.

```r
fit <- lavaan::cfa(
  'visual =~ x1 + x2 + x3',
  data = lavaan::HolzingerSwineford1939,
  group = "school",
  alignment = "fixed"
)
```

Source: <https://lavaan.ugent.be/history/dot7.html>

### Factor scales with equal ESEM loadings
Version boundary: Changed in 0.7-4

In multigroup ESEM with `group_equal = "loadings"`, the factor variances and covariances are now free in all but the first group.

Source: <https://lavaan.ugent.be/history/dot7.html>

## Two-level estimation and panel data

See [Indexed names and variable ranges in model syntax](model-syntax-and-estimation.md#indexed-names-and-variable-ranges-in-model-syntax) for the `lagged_model` example.

### Two-level least-squares estimation
Version boundary: Added in 0.7-2

Two-level models support WLS and DWLS, including WLSMV for categorical data. These models also support exogenous covariates through `fixed_x` and `conditional_x`.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Optimizer default for incomplete two-level data
Version boundary: Changed in 0.7-2

With a two-level model and `missing = "ml"`, lavaan now defaults to `optim_method = "em"`.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Two-level estimation and fit diagnostics
Version boundary: Changed in 0.7-4

Two-level models now support `estimator = "GLS"` and automatic `bounds`, and the `level:` blocks can appear in either order. `lavScores()` returns cluster-wise scores, and the fit measures include `srmr_within_mplus` and `srmr_between_mplus`.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Long panel data and lags
Version boundary: Added in 0.7-4

Pass the subject ID and time columns as `panel = c(id = "pid", time = "wave")` to reshape long data to wide format before fitting. With a two-level model the data stay long, and lavaan automatically creates lags specified in the model, for example `y ~ y[t-1]`, optionally with a random slope.

```r
fit <- lavaan::sem(
  lagged_model,
  data = long_data,
  panel = c(id = "pid", time = "wave")
)
```

Source: <https://lavaan.ugent.be/history/dot7.html>

## Random slopes

### Random slopes in two-level models
Version boundary: Added in 0.7-2

Use the `rv()` modifier to specify random slopes in continuous two-level models. These models support ML with `nlminb` or EM, robust MLR standard errors, empirical Bayes predictions, and both complete data and `missing = "ml"`.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Covariates in random-slope models
Version boundary: Changed in 0.7-3

Random-slope models now error with `fixed_x = FALSE`.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Random-slope covariances and missing data
Version boundary: Changed in 0.7-4

In two-level models, `rv()` random slopes now correlate by default with other between-level random effects. Set `auto_cov_rv = FALSE` for the previous behavior. These models now support missing values in between-only endogenous variables.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Positive-definite latent covariance during optimization
Version boundary: Added in 0.7-4

The `pd_lv` option controls whether optimization keeps the latent variance-covariance matrix positive definite and accepts `TRUE`, `FALSE`, or `"auto"`. The default is `"auto"` in models with random slopes and `FALSE` otherwise.

Source: <https://lavaan.ugent.be/history/dot7.html>

## Sampling weights

### Sampling-weight semantics
Version boundary: Changed in 0.7-2

Use `sampling_weights_type` to distinguish design weights from frequency weights. Weights now normalize within each group by default, and least-squares estimators use a weighted Gamma matrix (`NACOV`).

Source: <https://lavaan.ugent.be/history/dot7.html>

### Sampling weights with two-stage missing-data estimation
Version boundary: Added in 0.7-3

Both `missing = "two.stage"` and `missing = "robust.two.stage"` now support sampling weights.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Sampling weights in two-level models
Version boundary: Added in 0.7-4

Use `sampling_weights_cluster` for cluster weights and `sampling_weights` for level-1 unit weights. Two-level weights also work with `missing = "ml"` and least-squares estimators.

Source: <https://lavaan.ugent.be/history/dot7.html>

## SAM

### Inference for clustered and multilevel SAM
Version boundary: Added in 0.7-2

With `sam()`, single-level clustered models support cluster-robust standard errors, and two-level models support local standard errors and a corrected structural test. Global SAM (`sam.method = "global"`) supports the Yuan–Chan rescaled test.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Conditional covariates and standard errors in SAM
Version boundary: Added in 0.7-2

With `sam()`, `conditional_x = TRUE` supports continuous and categorical data, including ordinal indicators and ordered outcomes, with robust standard errors and a corrected structural test. The `se = "twostep.huber.white"` option is experimental, and `se = "local"` now also works with `estimator = "PML"`.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Diagnostics for SAM fits
Version boundary: Added in 0.7-2

You can now call `fitMeasures()`, `lavResiduals()`, and `modindices()` on objects returned by `sam()`.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Missing data in local SAM with latent interactions
Version boundary: Added in 0.7-3

Local `sam()` models with latent interactions now support `missing = "ml"`.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Truncation of lambda corrections in local SAM
Version boundary: Added in 0.7-3

The local SAM options `lambda1_floor` and `lambda2_floor` provide debiased truncation of the lambda correction in small samples or low-reliability settings. The standard errors account for the truncation.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Inference for the local SAM structural model
Version boundary: Changed in 0.7-3

The corrected Hayakawa adjusted test statistics are now available for the structural part of a local `sam()` model. With `se = "local"`, the structural sandwich bread now uses observed information.

Source: <https://lavaan.ugent.be/history/dot7.html>

### SAM standard-error default
Version boundary: Changed in 0.7-4

`sam()` now defaults to `se = "default"`, which selects `"local"` when available and `"twostep"` otherwise. Since `se = "local"` implies `fixed_x = FALSE`, exogenous covariate variances and covariances are reported as free parameters.

Source: <https://lavaan.ugent.be/history/dot7.html>

### SAM structural and measurement models
Version boundary: Changed in 0.7-4

`sam()` supports composites (`<~`) and includes all latent variables in the structural model, including those absent from regressions. With `orthogonal = TRUE` it uses the local approach. The measurement blocks can use `"IV"`, `"JS"`, and `"JSA"`, and the local option `bias_correction = "plugin"` can correct small-sample attenuation of latent correlations detected by the new diagnostic.

Source: <https://lavaan.ugent.be/history/dot7.html>
