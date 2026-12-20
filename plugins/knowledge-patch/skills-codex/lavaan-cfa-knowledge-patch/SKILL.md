---
name: lavaan-cfa-knowledge-patch
description: "lavaan and Confirmatory Factor Analysis"
---

# lavaan and confirmatory factor analysis

## References

- [Groups, Multilevel Models, and Weights](references/groups-multilevel-and-weights.md)
- [Inference, Effects, and Diagnostics](references/inference-effects-and-diagnostics.md)
- [Model Syntax and Estimation](references/model-syntax-and-estimation.md)

## Breaking changes and deprecations

### Snake-case arguments and options
Version boundary: Changed in 0.7-2

Nearly all user-facing formal arguments now use snake case, for example `sampling_weights`, `sample_cov`, and `int_ov_free`, and lavaan options may be written in snake case or uppercase. Dotted names still work, are deprecated, and may be removed in a future release.

Source: <https://lavaan.ugent.be/history/dot7.html>

### List option names and selectors
Version boundary: Changed in 0.7-3

Elements of list-valued options such as `estimator_args`, `rotation_args`, and `fm_args` now also use snake case. Selectors such as `lavInspect()`'s `what`, fit measure names, `type`, and `method` accept dots or underscores and lower or upper case, and the old dotted names still work.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Default model parser
Version boundary: Changed in 0.7-2

The `open` syntax parser is now the default for lavaan models.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Open parser input handling
Version boundary: Changed in 0.7-4

The default open parser accepts look-alike characters such as smart quotes and en dashes. It now errors on previously misread input such as `1f =~ x1` and `y ~ 2`.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Minimum R version
Version boundary: unversioned, documented as of 2026-07-16

The CRAN package for lavaan 0.7-2 requires R 3.4 or later.

Source: <https://cran.r-project.org/package=lavaan>

## Other changes to check when upgrading

- Estimator and fitting defaults. [ML by default for correlation structures](references/model-syntax-and-estimation.md#ml-by-default-for-correlation-structures), [poor marker indicators](references/model-syntax-and-estimation.md#poor-marker-indicators), and [SAM standard-error default](references/inference-effects-and-diagnostics.md#sam-standard-error-default).
- Covariates and random slopes. [Exogenous covariates under EQS and LISREL emulation](references/model-syntax-and-estimation.md#exogenous-covariates-under-eqs-and-lisrel-emulation), [covariates in random-slope models](references/groups-multilevel-and-weights.md#covariates-in-random-slope-models), and [random-slope covariances and missing data](references/groups-multilevel-and-weights.md#random-slope-covariances-and-missing-data).
- Inference and reporting. [Goodness-of-fit index names](references/inference-effects-and-diagnostics.md#goodness-of-fit-index-names), [robust standard errors for ordered and mixed data](references/inference-effects-and-diagnostics.md#robust-standard-errors-for-ordered-and-mixed-data), [pairwise missing data with robust ML or GLS](references/model-syntax-and-estimation.md#pairwise-missing-data-with-robust-ml-or-gls), and [robust fit measures with restricted thresholds](references/inference-effects-and-diagnostics.md#robust-fit-measures-with-restricted-thresholds).

## Common workflows

- Specify and fit a CFA model. [Model specification](references/model-syntax-and-estimation.md#model-specification) and [estimation with ordered and continuous data](references/model-syntax-and-estimation.md#estimation-with-ordered-and-continuous-data).
- Fit models with incomplete data. [Missing data](references/model-syntax-and-estimation.md#missing-data) and [fit indices with full-information ML](references/inference-effects-and-diagnostics.md#fit-indices-with-full-information-ml).
- Fit models across groups or levels. [Multigroup CFA and ESEM](references/groups-multilevel-and-weights.md#multigroup-cfa-and-esem), [two-level estimation and fit](references/groups-multilevel-and-weights.md#two-level-estimation-and-fit), [panel data and random slopes](references/groups-multilevel-and-weights.md#panel-data-and-random-slopes), and [sampling weights](references/groups-multilevel-and-weights.md#sampling-weights).
- Evaluate and interpret a fitted model. [Model tests and comparisons](references/inference-effects-and-diagnostics.md#model-tests-and-comparisons), [fit measures and residuals](references/inference-effects-and-diagnostics.md#fit-measures-and-residuals), [factor scores and casewise distances](references/inference-effects-and-diagnostics.md#factor-scores-and-casewise-distances), and [model inspection and standardized results](references/inference-effects-and-diagnostics.md#model-inspection-and-standardized-results).
