# Model Syntax and Estimation

## R version, arguments, and syntax

### Minimum R version
Version boundary: unversioned, documented as of 2026-07-16

The CRAN package for lavaan 0.7-2 requires R 3.4 or later.

Source: <https://cran.r-project.org/package=lavaan>

### Snake-case arguments and options
Version boundary: Changed in 0.7-2

Nearly all user-facing formal arguments now use snake case, for example `sampling_weights`, `sample_cov`, and `int_ov_free`, and lavaan options may be written in snake case or uppercase. Dotted names still work, are deprecated, and may be removed in a future release.

Source: <https://lavaan.ugent.be/history/dot7.html>

### List option names and selectors
Version boundary: Changed in 0.7-3

Elements of list-valued options such as `estimator_args`, `rotation_args`, and `fm_args` now also use snake case. Selectors such as `lavInspect()`'s `what`, fit measure names, `type`, and `method` accept dots or underscores and lower or upper case, and the old dotted names still work.

Source: <https://lavaan.ugent.be/history/dot7.html>

### List-valued arguments
Version boundary: Added in 0.7-2

You can pass `estimator`, `rotation`, and `bootstrap` as lists to supply their settings in the same argument in place of the separate `*.args` arguments.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Default model parser
Version boundary: Changed in 0.7-2

The `open` syntax parser is now the default for lavaan models.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Composing a CFA model from separate strings
Version boundary: unversioned, documented as of 2026-12-20

Pass the model fragments as a character vector to `cfa()`. This lets you reuse the loading definitions and supply a separate fragment for constraints.

```r
loadings <- '
  visual =~ x1 + x2 + x3
  textual =~ x4 + x5 + x6
'
constraint <- 'visual ~~ 0*textual'
fit <- lavaan::cfa(c(loadings, constraint), data = lavaan::HolzingerSwineford1939)
```

Source: <https://lavaan.ugent.be/tutorial/syntax1.html>

### Data-defined moderated parameters
Version boundary: Added in 0.7-3

Use `:~` to define a parameter as a function of observed variables wrapped in `data()`. Lavaan handles the syntax and bookkeeping, and estimation requires an external backend.

```r
model <- '
  y ~ b*x
  b :~ data(z)
'
```

Source: <https://lavaan.ugent.be/history/dot7.html>

## Indicators and model structures

### Poor marker indicators
Version boundary: Changed in 0.7-3

Lavaan now warns and retains the first indicator as the marker when it detects a poor marker. Set `bad_marker_switch = TRUE` to enable automatic switching.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Composite models
Version boundary: Changed in 0.7-2

Composite models using `<~` gain robust mean structures, higher-order factors, multilevel support, and a `composites_cov` option. The analytic gradient lets you drop the `optim_gradient = "numerical"` workaround.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Partial correlation structures
Version boundary: Added in 0.7-2

Pass a vector of variable names to `correlation` to specify a partial correlation structure. This also works with `fixed_x = TRUE`.

```r
fit <- lavaan::sem(model, data = dat, correlation = c("y1", "y2"),
                   fixed_x = TRUE)
```

Source: <https://lavaan.ugent.be/history/dot7.html>

### ML by default for correlation structures
Version boundary: Changed in 0.7-3

With `correlation = TRUE`, the default estimator is now ML. The release adds support for `conditional_x = TRUE`, mean structures, `missing = "ml"`, composites, and partial correlation structures, and `lavPredict()` now uses the correct metric for correlation-structure fits.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Covariances between latent and observed exogenous variables
Version boundary: Added in 0.7-2

Set `auto_cov_x = TRUE` to freely estimate covariances between latent and observed exogenous variables. The default in 0.7-2 is `FALSE`.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Exogenous covariates under EQS and LISREL emulation
Version boundary: Changed in 0.7-3

Both `mimic = "EQS"` and `mimic = "LISREL"` now set `fixed_x = FALSE`.

Source: <https://lavaan.ugent.be/history/dot7.html>

## Estimators

### Declaring all endogenous variables ordered
Version boundary: unversioned, documented as of 2026-12-20

You can use `cfa(model, data = dat, ordered = TRUE)` to treat all endogenous variables as categorical when they are binary or ordinal. This selects WLSMV by default, and pairwise maximum likelihood (`estimator = "PML"`) is also available for these outcomes. Full-information maximum likelihood is currently unsupported for them.

Source: <https://lavaan.ugent.be/tutorial/cat.html>

### Additional estimators for continuous data
Version boundary: unversioned, documented as of 2026-12-20

For continuous data, set `estimator = "DLS"` in `cfa()` to use distributionally weighted least squares. Pairwise maximum likelihood (`estimator = "PML"`) is another available estimator for continuous data.

Source: <https://lavaan.ugent.be/tutorial/est.html>

### Mean- and variance-adjusted ML tests
Version boundary: unversioned, documented as of 2026-12-20

`estimator = "MLMVS"` applies the Satterthwaite adjustment, and `estimator = "MLMV"` uses a scaled and shifted test statistic. Both provide robust standard errors and require complete data.

Source: <https://lavaan.ugent.be/tutorial/est.html>

### ML standard errors from first-order derivatives
Version boundary: unversioned, documented as of 2026-12-20

`estimator = "MLF"` computes standard errors from first-order derivatives and reports the conventional ML test statistic. It supports both complete and incomplete data.

Source: <https://lavaan.ugent.be/tutorial/est.html>

### Additional robust least-squares estimators
Version boundary: unversioned, documented as of 2026-12-20

For a robust variant of diagonally weighted least squares, you can set `estimator = "WLSMVS"`. Robust unweighted least-squares variants include `estimator = "ULSM"` and `estimator = "ULSMVS"`.

Source: <https://lavaan.ugent.be/tutorial/est.html>

### Model-implied instrumental variables
Version boundary: Added in 0.7-2

Use `estimator = "IV"` for model-implied instrumental-variable estimation by two-stage least squares and `|~` in the model syntax to specify external instruments. This estimator supports multiple groups, categorical data, simple equality constraints, two-stage missing-data handling, and Sargan and Hansen overidentification tests.

Source: <https://lavaan.ugent.be/history/dot7.html>

### LIML and Fuller instrumental-variable estimation
Version boundary: Added in 0.7-3

With `estimator = "IV"`, choose `iv_method = "LIML"` or `iv_method = "FULLER"`. The default is `"2SLS"`.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Noniterative James–Stein and multiple group estimators
Version boundary: Changed in 0.7-3

The noniterative `JS` and `JSA` (James–Stein) and `MGM` (multiple group method) estimators now offer delta-method standard errors, Browne's residual-based test, fit measures, multiple groups, equality constraints, and two-stage missing-data handling (see `?estimator_js`). `MGM` also handles cross-loadings and correlated residuals and can fit the measurement blocks in `sam()`.

Source: <https://lavaan.ugent.be/history/dot7.html>

## Missing data and sample statistics

### Pairwise missing data with robust ML or GLS
Version boundary: Changed in 0.7-3

For continuous data containing missing values, ML and GLS now raise an error if `missing = "pairwise"` is combined with robust standard errors or robust test statistics.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Missing data with conditional covariates
Version boundary: Added in 0.7-2

For single-level continuous data, `conditional_x = TRUE` now works with full-information ML (`missing = "ml"`) and with `missing = "two.stage"` or `"robust.two.stage"`. This support includes standard errors and a correctly computed Gamma matrix (`NACOV`).

Source: <https://lavaan.ugent.be/history/dot7.html>

### Auxiliary variables for missing data
Version boundary: Added in 0.7-2

Use the `aux` argument to supply auxiliary variables when handling missing data.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Automatic data rescaling
Version boundary: Added in 0.7-3

The new `rescale_data` option defaults to internally rescaling observed variables when their variances are very different. Lavaan transforms the solution back to the original metric.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Symmetry checks for a supplied covariance matrix
Version boundary: Changed in 0.7-3

Lavaan now warns when the matrix supplied through `sample_cov` is asymmetric.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Unrestricted sample statistics for refitting
Version boundary: Added in 0.7-3

`lavH1()` computes unrestricted (h1) sample statistics and can also compute their standard errors. Set `output = "lavMoments"` to get an object that can be used to refit a model from summary statistics alone, including with two-stage and least-squares approaches.

Source: <https://lavaan.ugent.be/history/dot7.html>

## Optimization and rotation

### Runaway solutions
Version boundary: Changed in 0.7-3

A parameter drifting to infinity now triggers runaway-solution detection and prevents the optimizer from reporting convergence.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Gauss–Newton optimizer settings
Version boundary: Changed in 0.7-2

With `optim_method = "gn"`, pass optimizer settings through the `gn_args` list.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Gradient projection for rotation
Version boundary: Changed in 0.7-3

Gradient projection rotation now uses a Barzilai–Borwein step size. Set `rotation_args = list(gpa_algorithm = "legacy")` for the previous algorithm.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Rotation targets by EFA block
Version boundary: Added in 0.7-2

Use a named list of target matrices in `rotation_args$target` to specify separate ESEM rotation targets. Match the names to the EFA blocks, for example `rotation_args = list(target = list(block1 = target1, block2 = target2))`.

Source: <https://lavaan.ugent.be/history/dot7.html>
