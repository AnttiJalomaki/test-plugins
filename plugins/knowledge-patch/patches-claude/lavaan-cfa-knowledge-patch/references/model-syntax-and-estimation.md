# Model Syntax and Estimation

## Installation and interface spelling

### Installation requirements

The CRAN package requires R 3.4 or newer and does not require compilation.
(0.7-2)

### Snake-case arguments and options

Almost all user-facing formal arguments now use snake case, including
`sampling_weights`, `sample_cov`, and `int_ov_free`. Dotted argument names
still work and are deprecated. Option names also accept snake-case and
uppercase forms. (0.7-2)

```r
fit <- lavaan::cfa(model, data = dat, sampling_weights = "weight")
```

### Option elements and selectors

Elements of list-valued options such as `estimator_args`, `rotation_args`,
and `fm_args` now use snake case, with dotted aliases accepted. Selectors
such as `lavInspect()`'s `what` argument, fit-measure names, `type`, and
`method` accept dots or underscores and either case.
(2026-10-lavaan-and-confirmatory-factor-analysis-release-notes)

### List-valued configuration

Pass a list directly as `estimator`, `rotation`, or `bootstrap` in place
of its separate `*.args` argument. (0.7-2)

## Constructing models

### Default model parser

The `open` syntax parser is now the default. (0.7-2)

### Composing model syntax from character vectors

`cfa()` accepts a character vector as `model`. Pass separate model
fragments together with `c()` to reuse a measurement model across
specifications. (cfa-modeling)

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

Models using `<~` can drop the old `optim_gradient = "numerical"`
workaround. Composites now support a robust mean structure, higher-order
factors, and multilevel models, and have a new `composites_cov` option.
(0.7-2)

### Partial correlation structures

Pass a vector of variable names to `correlation` to specify a partial
correlation structure. This also works with `fixed_x = TRUE`. (0.7-2)

```r
fit <- lavaan::sem(model, data = dat, correlation = c("x1", "x2"), fixed_x = TRUE)
```

### Correlation-model defaults and support

With `correlation = TRUE`, ML replaces GLS as the default estimator.
Correlation models now support `conditional_x = TRUE`, mean structures,
`missing = "ml"`, and composites, and `lavPredict()` uses the fitted
model's metric.
(2026-10-lavaan-and-confirmatory-factor-analysis-release-notes)

### Latent–observed exogenous covariances

Set `auto_cov_x = TRUE` to freely estimate covariances between latent and
observed exogenous variables. It defaults to `FALSE`. (0.7-2)

### Exogenous covariates under EQS and LISREL emulation

`mimic = "EQS"` and `mimic = "LISREL"` now set `fixed_x = FALSE`, treating
observed exogenous covariates as random.
(2026-10-lavaan-and-confirmatory-factor-analysis-release-notes)

### Data-defined moderated parameters

Use `:~` to define a model parameter as a function of observed variables
wrapped in `data()`. lavaan parses the specification and an external
backend estimates the model.
(2026-10-lavaan-and-confirmatory-factor-analysis-release-notes)

```text
y ~ b*x
b :~ data(z)
```

## Estimator selection

### Model-implied instrumental variables

Use `lavaan::sem(model, data = dat, estimator = "IV")` for MIIV-2SLS.
It supports multiple groups, categorical data, simple equality constraints,
two-stage missing-data handling, and Sargan and Hansen overidentification
tests. The `|~` model operator declares external instruments. See
`?estimator_iv` for model specifications. (0.7-2)

With `estimator = "IV"`, choose `iv_method = "LIML"` or
`iv_method = "FULLER"`. The default remains `"2SLS"`.
(2026-10-lavaan-and-confirmatory-factor-analysis-release-notes)

### Mean- and variance-adjusted ML tests

With complete data, `estimator = "MLMVS"` uses the Satterthwaite adjustment
and `estimator = "MLMV"` uses a scaled and shifted test statistic. Both
return robust standard errors. (cfa-modeling)

### First-order derivative standard errors

`estimator = "MLF"` uses first-order derivatives for standard errors and
reports the conventional ML test statistic. It supports both complete and
incomplete data. (cfa-modeling)

### Additional robust least-squares estimators

Use `estimator = "WLSMVS"` for a robust DWLS variant, or
`estimator = "ULSM"` or `"ULSMVS"` for robust ULS variants. Robust WLS
variants use the diagonal weight matrix for estimation and the full
weight matrix for standard-error and test-statistic corrections.
(cfa-modeling)

### Noniterative James–Stein and multiple group estimators

The `"JS"`, `"JSA"`, and `"MGM"` estimators now support delta-method standard
errors, Browne's residual-based test, fit measures, multiple groups,
equality constraints, and two-stage missing-data handling. `"MGM"` also
supports cross-loadings and correlated residuals and can estimate
measurement blocks in `sam()`.
(2026-10-lavaan-and-confirmatory-factor-analysis-release-notes)

## Missing-data estimation

### Auxiliary variables

The new `aux` argument supplies auxiliary variables for missing-data
estimation. (0.7-2)

### Conditional covariates

Single-level continuous models fitted with `conditional_x = TRUE` now
support `missing = "ml"`, `"two.stage"`, and `"robust.two.stage"`, including
standard errors and the appropriate Gamma (NACOV) matrix. (0.7-2)

### Pairwise missing data with robust ML or GLS

With continuous data containing missing values, ML and GLS now raise an
error when `missing = "pairwise"` is combined with robust standard errors
or robust test statistics.
(2026-10-lavaan-and-confirmatory-factor-analysis-release-notes)

## Data handling and fitting behavior

### Automatic data rescaling

When observed variances differ substantially, lavaan now rescales the
variables internally by default and transforms the fitted solution back
to the original metric. The `rescale_data` option controls this behavior.
(2026-10-lavaan-and-confirmatory-factor-analysis-release-notes)

### Poor marker indicators

If the first indicator is a poor marker, lavaan now issues a warning and
retains it by default. Set `bad_marker_switch = TRUE` to let lavaan switch
to another marker automatically.
(2026-10-lavaan-and-confirmatory-factor-analysis-release-notes)

### Symmetry checks for a supplied covariance matrix

An asymmetric covariance matrix supplied through `sample_cov` now
triggers a warning.
(2026-10-lavaan-and-confirmatory-factor-analysis-release-notes)

### Runaway solutions

The optimizer now flags parameters that drift toward infinity as a
convergence failure.
(2026-10-lavaan-and-confirmatory-factor-analysis-release-notes)

## Optimizer and rotation controls

### Gauss–Newton optimizer controls

With `optim_method = "gn"`, pass optimizer controls in the `gn_args` list.
(0.7-2)

### ESEM rotation targets by block

Pass a named list of target matrices in `rotation_args$target` to use a
different target for each EFA block. Match the names to the blocks, for
example `rotation_args = list(target = list(block1 = target1, block2 = target2))`.
(0.7-2)

### Gradient projection for rotation

The gradient projection algorithm now uses a Barzilai–Borwein step size
by default. Set `rotation_args = list(gpa_algorithm = "legacy")` to use
the previous algorithm.
(2026-10-lavaan-and-confirmatory-factor-analysis-release-notes)
