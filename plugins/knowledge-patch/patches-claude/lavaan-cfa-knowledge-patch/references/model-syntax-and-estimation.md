# Model Syntax and Estimation

## Argument and option names

### snake_case argument and option names
Version boundary: Deprecated in 0.7-2

The formal arguments of (almost) all user-facing functions are renamed to snake_case, for example `sampling.weights` → `sampling_weights`, `sample.cov` → `sample_cov`, and `int.ov.free` → `int_ov_free`. The old dotted names still work, but they are deprecated and may be removed in a future release. The same holds for lavaan option names, which may now also be written in snake_case or with capital letters. The maintainers hope to finalize the transition in 0.7-3.

```r
# sampling.weights = "w" still works but is deprecated
fit <- cfa(model, data = d, sampling_weights = "w")
```

Source: <https://lavaan.ugent.be/history/dot7.html>

### snake_case transition (almost) complete
Version boundary: Changed in 0.7-3

This release extends the snake_case renaming:
- The documentation and all messages now use the snake_case option names.
- The elements of list-valued options (`estimator_args`, `rotation_args`, `fm_args`, …) are now also snake_case.
- Selector keywords can be written with dots or underscores, in lower or upper case. This covers the `what=` argument of `lavInspect()`, fit measure names, `type=`, `method=`, and similar.

The old (dotted) names still work.

```r
fitMeasures(fit, c("cfi_robust", "RMSEA.ROBUST"))
```

Source: <https://lavaan.ugent.be/history/dot7.html>

### List-valued estimator=, rotation=, bootstrap=
Version boundary: Changed in 0.7-2

The `estimator=`, `rotation=` and `bootstrap=` arguments can now be given as a list. This replaces the separate `*.args` arguments.

Source: <https://lavaan.ugent.be/history/dot7.html>

## Model syntax and markers

### 'open' syntax parser is the default
Version boundary: Changed in 0.7-2

The 'open' model-syntax parser is now the default parser.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Poor first-indicator marker: warning only
Version boundary: Changed in 0.7-3

If the first indicator of a latent variable is a poor marker, lavaan now only produces a warning. It no longer switches to another marker automatically. To switch the marker, use `bad_marker_switch = TRUE`.

```r
fit <- cfa(model, data = d, bad_marker_switch = TRUE)
```

Source: <https://lavaan.ugent.be/history/dot7.html>

### Composites (`<~`)
Version boundary: Changed in 0.7-2

Composites now use an analytic gradient, so the `optim.gradient = "numerical"` workaround is no longer needed. They also gain:
- a robust mean structure
- higher-order factors
- multilevel support
- a new `composites_cov` option

Source: <https://lavaan.ugent.be/history/dot7.html>

### `:~` operator for data-defined parameters
Version boundary: Added in 0.7-3

The new `:~` operator specifies data-defined (moderated) parameters. Such a parameter is a function of observed variables, which are wrapped in `data()`. lavaan only handles the syntax and the housekeeping; the estimation is left to external backends.

Source: <https://lavaan.ugent.be/history/dot7.html>

## Missing data and input checks

### Missing data: aux= and conditional.x support
Version boundary: Added in 0.7-2

- The new `aux=` argument specifies auxiliary variables under missing data.
- `missing = "ml"` (FIML), `missing = "two.stage"` and `missing = "robust.two.stage"` now support `conditional.x = TRUE`, including the standard errors and a correct Gamma (NACOV). This applies to single-level, continuous data.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Missing data and input checks
Version boundary: Changed in 0.7-3

- `missing = "two.stage"` and `missing = "robust.two.stage"` now support sampling weights.
- Combining continuous data, `missing = "pairwise"`, and robust standard errors or test statistics now results in an informative error. This applies to the ML and GLS estimators when the data contain missing values.
- A warning is given if the `sample_cov=` matrix is not symmetric.

Source: <https://lavaan.ugent.be/history/dot7.html>

## Exogenous variables and correlation structures

### auto.cov.x option
Version boundary: Added in 0.7-2

The new `auto.cov.x` option freely estimates the covariances between latent and observed exogenous variables. It is currently set to FALSE by default.

Source: <https://lavaan.ugent.be/history/dot7.html>

### mimic = "EQS"/"LISREL" set fixed_x = FALSE
Version boundary: Changed in 0.7-3

`mimic = "EQS"` and `mimic = "LISREL"` now set `fixed_x = FALSE`.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Partial correlation structures
Version boundary: Added in 0.7-2

Passing a vector of variable names to `correlation=` fits a partial correlation structure. This also works with `fixed.x = TRUE`.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Correlation structures: ML default and wider support
Version boundary: Changed in 0.7-3

With `correlation = TRUE`, the default estimator is now ML (instead of GLS). Correlation structures now support:
- `conditional_x = TRUE`
- a mean structure
- `missing = "ml"`
- composites
- partial correlation structures

`lavPredict()` now works in the correct metric for these models.

Source: <https://lavaan.ugent.be/history/dot7.html>

## Estimators

### MIIV-2SLS: estimator = "IV" and the `|~` operator
Version boundary: Added in 0.7-2

`estimator = "IV"` gives model-implied instrumental variables (MIIV-2SLS) estimation. It supports:
- multiple groups and categorical data
- (simple) equality constraints and two-stage missing data
- user-specified/external instruments
- Sargan/Hansen overidentification tests

The new model-syntax operator `|~` specifies (external) instruments. See `?estimator_iv` for more information and examples.

```r
fit <- cfa(model, data = d, estimator = "IV")
```

Source: <https://lavaan.ugent.be/history/dot7.html>

### estimator = "IV": iv_method
Version boundary: Added in 0.7-3

With `estimator = "IV"`, the new `iv_method = "LIML"` and `iv_method = "FULLER"` are available, next to the default `"2SLS"`.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Noniterative estimators JS/JSA/MGM rewritten
Version boundary: Changed in 0.7-3

The noniterative estimators `"JS"`/`"JSA"` (James-Stein) and `"MGM"` (multiple group method) have been rewritten. They now offer:
- (delta method) standard errors
- Browne's residual-based test
- fit measures
- multiple groups
- equality constraints
- two-stage missing data

`"MGM"` also handles cross-loadings and correlated residuals, and can be used for the measurement blocks in `sam()`. See `?estimator_js`.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Reduced-bias M-estimation (RBM)
Version boundary: Added in 0.7-2

Initial support is added for the reduced-bias M-estimation framework, which aims to improve finite-sample bias. See <https://doi.org/10.1080/10705511.2025.2610462>.

Source: <https://lavaan.ugent.be/history/dot7.html>

## Optimizers and data scaling

### Gauss-Newton optimizer rewritten
Version boundary: Changed in 0.7-2

`optim.method = "gn"` is now a Levenberg-Marquardt damped Fisher-scoring optimizer. Its options now live in the `gn_args=` list.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Runaway solutions are detected
Version boundary: Changed in 0.7-3

The optimizer now detects 'runaway' solutions, where a parameter drifts to infinity. Previously it reported convergence in such cases.

Source: <https://lavaan.ugent.be/history/dot7.html>

### rescale_data option
Version boundary: Added in 0.7-3

The new `rescale_data` option handles observed variables whose variances are very different. By default, lavaan rescales such variables internally and transforms the solution back to the original metric.

Source: <https://lavaan.ugent.be/history/dot7.html>

## Rotation

### ESEM: per-block rotation targets
Version boundary: Added in 0.7-2

A separate rotation target matrix can be specified for each EFA block. Pass them as a named list in `rotation_args$target`.

Source: <https://lavaan.ugent.be/history/dot7.html>

### GPA rotation: gpa_algorithm
Version boundary: Changed in 0.7-3

The gradient projection rotation algorithm now uses a Barzilai-Borwein step size. The new `gpa_algorithm` element of `rotation_args` selects the algorithm; use `"legacy"` for the old behavior.

```r
fit <- efa(data = d, nfactors = 2, rotation = "geomin",
           rotation_args = list(gpa_algorithm = "legacy"))
```

Source: <https://lavaan.ugent.be/history/dot7.html>

## Estimation with sam()

### sam() extensions
Version boundary: Added in 0.7-2

- Cluster-robust standard errors for single-level clustered data.
- For two-level models: local standard errors and a corrected structural test.
- The Yuan-Chan rescaled test for `sam.method = "global"`.
- `conditional.x = TRUE` is supported for continuous and categorical data (ordinal indicators and ordered outcomes), including a corrected structural test and robust standard errors.
- New, experimental `se = "twostep.huber.white"`.
- `se = "local"` now also works for `estimator = "PML"`.
- `fitMeasures()`, `lavResiduals()`, `modindices()` and friends now work on sam objects.

Source: <https://lavaan.ugent.be/history/dot7.html>

### sam() changes
Version boundary: Changed in 0.7-3

- Local sam with latent interactions now supports `missing = "ml"`.
- New local options `lambda1_floor` and `lambda2_floor` give a (debiased) truncation of the lambda correction in small-sample or low-reliability settings. The standard errors take the truncation into account.
- The corrected (Hayakawa) adjusted test statistics are now available for the structural part of a local sam model.
- `se = "local"` now uses the observed information for the bread of the structural sandwich.

Source: <https://lavaan.ugent.be/history/dot7.html>
