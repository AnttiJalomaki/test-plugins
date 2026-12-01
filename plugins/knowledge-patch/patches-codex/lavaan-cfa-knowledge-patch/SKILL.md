---
name: lavaan-cfa-knowledge-patch
description: lavaan / CFA
version: null
license: MIT
metadata:
  author: Nevaberry
---


# lavaan / CFA Knowledge Patch

Load this skill when writing or updating lavaan CFA and SEM models, selecting
estimators, working with groups or multilevel data, or inspecting inference and
diagnostics. The references contain the full guidance and examples by topic.

## Reference index

| Reference | Topics |
| --- | --- |
| [Model Syntax and Estimation](references/model-syntax-and-estimation.md) | Installation; arguments and options; model syntax; composites and correlations; estimators; missing data; optimization and rotation. |
| [Groups, Multilevel Models, and Weights](references/groups-multilevel-and-weights.md) | Group starting values and equality constraints; two-level estimation and random slopes; fit by level; sampling weights. |
| [Inference, Effects, and Diagnostics](references/inference-effects-and-diagnostics.md) | Model tests and fit indices; robust standard errors; effects; SAM; residuals and factor scores; inspection and refitting. |

## Changed defaults, deprecations, and errors

### Argument and selector spelling

Almost all user-facing formal arguments now use snake case, including
`sampling_weights`, `sample_cov`, and `int_ov_free`. Dotted argument names still
work and are deprecated. Option names also accept snake-case and uppercase forms.
The elements of list-valued options such as `estimator_args`, `rotation_args`,
and `fm_args` use snake case, with dotted aliases accepted. Selectors such as
`lavInspect()`'s `what`, fit-measure names, `type`, and `method` accept dots or
underscores and either case.

```r
fit <- lavaan::cfa(model, data = dat, sampling_weights = "weight")
```

### Parser and composite models

The `open` syntax parser is now the default. Models using `<~` can drop the old
`optim_gradient = "numerical"` workaround. Composites support a robust mean
structure, higher-order factors, and multilevel models, and have a new
`composites_cov` option.

### Correlation models, rescaling, and markers

With `correlation = TRUE`, ML replaces GLS as the default estimator. Correlation
models support `conditional_x = TRUE`, mean structures, `missing = "ml"`, and
composites; `lavPredict()` uses the fitted model's metric.
When observed variances differ substantially, variables are rescaled internally
by default and the fitted solution is transformed back to the original metric.
The `rescale_data` option controls this behavior.
If the first indicator is a poor marker, lavaan warns and retains it by default.
Set `bad_marker_switch = TRUE` to allow automatic switching to another marker.

### Weighting, multilevel optimization, and emulation

Sampling weights normalize within each group by default. Least-squares
estimators use a weighted Gamma (NACOV) matrix. Use `sampling_weights_type` to
distinguish design weights from frequency weights.
Two-level models fitted with `missing = "ml"` default to `optim_method = "em"`.
`mimic = "EQS"` and `mimic = "LISREL"` set `fixed_x = FALSE`, treating observed
exogenous covariates as random.

### Changed tests, fit names, and standard errors

With `estimator = "ML"`, the model-based normal-theory residual test
(`"browne.residual.nt.model"`) is computed by default and shown alongside the
conventional chi-square test in the summary.
`fitMeasures()` adds the Maydeu-Olivares et al. (2024) GFI. Retrieve the previous
GFI and AGFI with `lavaan::fitMeasures(fit, c("gfi_lisrel", "agfi_lisrel"))`.
WLSMV, ULSMV, and related estimators use observed information for the sandwich
bread with ordered data. Mixed ordered and continuous data also use observed
derivatives for the continuous variables. Set `information_bread = "expected"`
to reproduce the 0.7-2 standard errors.

### Errors and convergence checks

For continuous data containing missing values, ML and GLS raise an error when
`missing = "pairwise"` is combined with robust standard errors or robust test
statistics. An asymmetric covariance matrix supplied through `sample_cov`
triggers a warning. Parameters drifting toward infinity are flagged as a
convergence failure.

## Model specification and estimation

### Installation and reusable model syntax

The CRAN package requires R 3.4 or newer and does not require compilation.
`cfa()` accepts a character vector as `model`; combine model fragments with `c()`.

```r
measurement <- '
  visual =~ x1 + x2 + x3
  textual =~ x4 + x5 + x6
'
restriction <- 'visual ~~ 0*textual'
fit <- lavaan::cfa(model = c(measurement, restriction),
                   data = lavaan::HolzingerSwineford1939)
```

### Estimator choices

With complete data, `estimator = "MLMVS"` uses the Satterthwaite adjustment and
`estimator = "MLMV"` uses a scaled and shifted test statistic. Both return robust
standard errors. `estimator = "MLF"` uses first-order derivatives for standard
errors and reports the conventional ML test statistic; it supports complete
and incomplete data.
Use `estimator = "WLSMVS"` for a robust DWLS variant, or `estimator = "ULSM"` or
`"ULSMVS"` for robust ULS variants. Robust WLS variants use the diagonal weight
matrix for estimation and the full weight matrix for standard-error and
test-statistic corrections.

### Instrumental variables and moderated parameters

Use `lavaan::sem(model, data = dat, estimator = "IV")` for MIIV-2SLS. It supports
multiple groups, categorical data, simple equality constraints, two-stage
missing-data handling, and Sargan and Hansen overidentification tests.
The `|~` operator declares external instruments; see `?estimator_iv`.
With `estimator = "IV"`, `iv_method = "LIML"` or `iv_method = "FULLER"` selects
those methods; the default remains `"2SLS"`.
Use `:~` to define a model parameter as a function of observed variables wrapped
in `data()`. lavaan parses the specification and an external backend estimates
the model.

### Missing data, correlations, and configuration

The `aux` argument supplies auxiliary variables for missing-data estimation.
Single-level continuous models with `conditional_x = TRUE` support
`missing = "ml"`, `"two.stage"`, and `"robust.two.stage"`, including standard
errors and the appropriate Gamma (NACOV) matrix.
Pass a vector of variable names to `correlation` for a partial correlation
structure; this also works with `fixed_x = TRUE`.
Set `auto_cov_x = TRUE` to freely estimate covariances between latent and observed
exogenous variables; it defaults to `FALSE`.
Pass a list directly as `estimator`, `rotation`, or `bootstrap` in place of its
separate `*.args` argument.

## Groups, multilevel models, and weights

### Group starting values and constraints

Put the vector inside `start()` to set starting values in group order:

```r
model <- "textual =~ x4 + start(c(1.2, 0.6))*x5 + x6"
fit <- lavaan::cfa(model, data = lavaan::HolzingerSwineford1939, group = "school")
```

In `group.equal`, `"residuals"` constrains observed residual variances.
Use `"residual.covariances"` for observed residual covariances and
`"lv.covariances"` for latent (residual) covariances.

### Two-level estimation and fit

Two-level models support WLS and DWLS, including WLSMV for categorical data,
with exogenous covariates through `fixed_x` and `conditional_x`.
The `rv()` modifier specifies random slopes for continuous two-level models.
These models support ML through `nlminb` or EM, robust MLR standard errors, and
empirical-Bayes predictions with complete data or `missing = "ml"`.
Multilevel summaries show level-specific fit measures based on partially
saturated models; retrieve them with `lavaan::fitMeasures(fit, level = 1)`.
The `fit_by_level` option controls this behavior.
Sampling weights are supported with `missing = "two.stage"` and
`missing = "robust.two.stage"`.

## Inference, effects, and diagnostics

### Tests, effects, and uncertainty

Foldnes–Moss–Grønneberg tests are available. Select a Hayakawa test with
`test = "mean.var.adjusted.corrected"` or `test = "scaled.shifted.corrected"`;
see `?lavTest` and `?lavTestLRT`.
With a robust estimator, `lavTestScore()` and `lavTestWald()` also report scaled,
adjusted, and robust versions of their test statistics.
`lavTestNET()` tests nesting and equivalence. `lavTestLRT()` checks nesting with
`check_nested = TRUE` and warns when models were fitted to different data.
`lavEffects()` estimates total, indirect, and direct effects with delta-method,
Monte Carlo, or bootstrap standard errors.
For parameters defined with `:=`, use `se_def = "mc"` for Monte Carlo standard
errors and confidence intervals. `se_delta_second_order` enables the
second-order delta method.

### Structured-after-measurement inference

`sam()` supports cluster-robust standard errors for single-level clustered data
and local standard errors and a corrected structural test for two-level models.
`sam_method = "global"` gains the Yuan–Chan rescaled test.
For `sam()`, `conditional_x = TRUE` works with continuous and categorical data,
including ordinal indicators and ordered outcomes, with a corrected structural
test and robust standard errors. `se = "twostep.huber.white"` is experimental;
`se = "local"` also works with `estimator = "PML"`.
Local `sam()` models with latent interactions accept `missing = "ml"`.
Adjusted Hayakawa tests are available for the structural part of local `sam()`
models; with `se = "local"`, the structural sandwich uses observed information
for its bread. Pass SAM fits to `fitMeasures()`, `lavResiduals()`, or `modindices()`.

### Residuals, scores, and inspection

`lavaan::lavResiduals(fit, output = "text")` shows tables of the largest
residuals. It provides individual residual standard errors and z-tests, supports
conditional-x and multilevel models, and accepts a user-supplied saturated model
through `h1`.
`lavPredict()` can return categorical factor-score standard errors and accepts
`newdata` for two-level models. `lavPredict(fit, transform = TRUE)` also works
for categorical fits and fits using `missing = "ml"`.
The `mdist` diagnostics in `lavPredict()` and `lavInspect()` support categorical
and ordered data.
Use `lavaan::lavInspect(fit, what = "list")` for the parameter table, equivalent
to `parTable(fit)`, with free-parameter indices, labels, starting values,
estimates, and standard errors.
