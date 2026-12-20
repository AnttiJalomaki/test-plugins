# Model Syntax and Estimation

## Installation and API naming

### Installation requirements

*Attribution: `0.7-2`.*

The CRAN package requires R 3.4 or newer and does not require compilation.

### Snake-case arguments and options

*Attribution: `0.7-2`.*

Almost all user-facing formal arguments now use snake case, including `sampling_weights`, `sample_cov`, and `int_ov_free`. Dotted argument names still work and are deprecated. Option names also accept snake-case and uppercase forms.

```r
fit <- lavaan::cfa(model, data = dat, sampling_weights = "weight")
```

### Option and selector names

*Attribution: `2026-10-lavaan-and-confirmatory-factor-analysis-release-notes`.*

The elements of list-valued options such as `estimator_args`, `rotation_args`, and `fm_args` now use snake case, with dotted aliases accepted. Selectors such as `lavInspect()`'s `what` argument, fit-measure names, `type`, and `method` accept dots or underscores and either case.

### List-valued configuration

*Attribution: `0.7-2`.*

Pass a list directly as `estimator`, `rotation`, or `bootstrap` in place of its separate `*.args` argument.

## Model specification

### Default model parser

*Attribution: `0.7-2`.*

The `open` syntax parser is now the default.

### Composing model syntax from character vectors

*Attribution: `cfa-modeling`.*

`cfa()` accepts a character vector as `model`. Pass separate model fragments together with `c()` to reuse a measurement model across specifications.

```r
measurement <- '
  visual =~ x1 + x2 + x3
  textual =~ x4 + x5 + x6
'
restriction <- 'visual ~~ 0*textual'
fit <- lavaan::cfa(model = c(measurement, restriction),
                   data = lavaan::HolzingerSwineford1939)
```

### Composite models

*Attribution: `0.7-2`.*

Models using `<~` can drop the old `optim_gradient = "numerical"` workaround. Composites now support a robust mean structure, higher-order factors, and multilevel models, and have a new `composites_cov` option.

### Partial correlation structures

*Attribution: `0.7-2`.*

Pass a vector of variable names to `correlation` to specify a partial correlation structure. This also works with `fixed_x = TRUE`.

```r
fit <- lavaan::sem(model, data = dat, correlation = c("x1", "x2"), fixed_x = TRUE)
```

### ML by default for correlation structures

*Attribution: `2026-10-lavaan-and-confirmatory-factor-analysis-release-notes`.*

With `correlation = TRUE`, ML replaces GLS as the default estimator. Correlation models now support `conditional_x = TRUE`, mean structures, `missing = "ml"`, and composites, and `lavPredict()` uses the fitted model's metric.

### Latent–observed exogenous covariances

*Attribution: `0.7-2`.*

Set `auto_cov_x = TRUE` to freely estimate covariances between latent and observed exogenous variables. It defaults to `FALSE`.

### Data-defined moderated parameters

*Attribution: `2026-10-lavaan-and-confirmatory-factor-analysis-release-notes`.*

Use `:~` to define a model parameter as a function of observed variables wrapped in `data()`. lavaan parses the specification and an external backend estimates the model.

```text
y ~ b*x
b :~ data(z)
```

### Poor marker indicators

*Attribution: `2026-10-lavaan-and-confirmatory-factor-analysis-release-notes`.*

If the first indicator is a poor marker, lavaan now issues a warning and retains it by default. Set `bad_marker_switch = TRUE` to let lavaan switch to another marker automatically.

### Exogenous covariates under EQS and LISREL emulation

*Attribution: `2026-10-lavaan-and-confirmatory-factor-analysis-release-notes`.*

`mimic = "EQS"` and `mimic = "LISREL"` now set `fixed_x = FALSE`, treating observed exogenous covariates as random.

## Estimators

### Mean- and variance-adjusted ML tests

*Attribution: `cfa-modeling`.*

With complete data, `estimator = "MLMVS"` uses the Satterthwaite adjustment and `estimator = "MLMV"` uses a scaled and shifted test statistic. Both return robust standard errors.

### First-order derivative standard errors

*Attribution: `cfa-modeling`.*

`estimator = "MLF"` uses first-order derivatives for standard errors and reports the conventional ML test statistic. It supports both complete and incomplete data.

### Additional robust least-squares estimators

*Attribution: `cfa-modeling`.*

Use `estimator = "WLSMVS"` for a robust DWLS variant, or `estimator = "ULSM"` or `"ULSMVS"` for robust ULS variants. Robust WLS variants use the diagonal weight matrix for estimation and the full weight matrix for standard-error and test-statistic corrections.

### Model-implied instrumental variables

*Attribution: `0.7-2`.*

Use `lavaan::sem(model, data = dat, estimator = "IV")` for MIIV-2SLS. It supports multiple groups, categorical data, simple equality constraints, two-stage missing-data handling, and Sargan and Hansen overidentification tests. The new `|~` model operator declares external instruments. See `?estimator_iv` for model specifications.

### LIML and Fuller instrumental-variable estimation

*Attribution: `2026-10-lavaan-and-confirmatory-factor-analysis-release-notes`.*

With `estimator = "IV"`, choose `iv_method = "LIML"` or `iv_method = "FULLER"`. The default remains `"2SLS"`.

### Noniterative James–Stein and multiple group estimators

*Attribution: `2026-10-lavaan-and-confirmatory-factor-analysis-release-notes`.*

The `"JS"`, `"JSA"`, and `"MGM"` estimators now support delta-method standard errors, Browne's residual-based test, fit measures, multiple groups, equality constraints, and two-stage missing-data handling. `"MGM"` also supports cross-loadings and correlated residuals and can estimate measurement blocks in `sam()`.

## Missing data and supplied statistics

### Auxiliary variables for missing data

*Attribution: `0.7-2`.*

The new `aux` argument supplies auxiliary variables for missing-data estimation.

### Missing data with conditional covariates

*Attribution: `0.7-2`.*

Single-level continuous models fitted with `conditional_x = TRUE` now support `missing = "ml"`, `"two.stage"`, and `"robust.two.stage"`, including standard errors and the appropriate Gamma (NACOV) matrix.

### Pairwise missing data with robust ML or GLS

*Attribution: `2026-10-lavaan-and-confirmatory-factor-analysis-release-notes`.*

With continuous data containing missing values, ML and GLS now raise an error when `missing = "pairwise"` is combined with robust standard errors or robust test statistics.

### Symmetry checks for a supplied covariance matrix

*Attribution: `2026-10-lavaan-and-confirmatory-factor-analysis-release-notes`.*

An asymmetric covariance matrix supplied through `sample_cov` now triggers a warning.

## Scaling, optimization, and rotation

### Automatic data rescaling

*Attribution: `2026-10-lavaan-and-confirmatory-factor-analysis-release-notes`.*

When observed variances differ substantially, lavaan now rescales the variables internally by default and transforms the fitted solution back to the original metric. The `rescale_data` option controls this behavior.

### Runaway solutions

*Attribution: `2026-10-lavaan-and-confirmatory-factor-analysis-release-notes`.*

The optimizer now flags parameters that drift toward infinity as a convergence failure.

### Gauss–Newton optimizer controls

*Attribution: `0.7-2`.*

With `optim_method = "gn"`, pass optimizer controls in the `gn_args` list.

### ESEM rotation targets by block

*Attribution: `0.7-2`.*

Pass a named list of target matrices in `rotation_args$target` to use a different target for each EFA block. Match the names to the blocks, for example `rotation_args = list(target = list(block1 = target1, block2 = target2))`.

### Gradient projection for rotation

*Attribution: `2026-10-lavaan-and-confirmatory-factor-analysis-release-notes`.*

The gradient projection algorithm now uses a Barzilai–Borwein step size by default. Set `rotation_args = list(gpa_algorithm = "legacy")` to use the previous algorithm.
