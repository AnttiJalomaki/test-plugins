---
name: lavaan-cfa-knowledge-patch
description: >-
  Use for lavaan and confirmatory factor analysis (CFA) in R, including
  changes in 0.7-2 through 0.7-4 and documented CFA workflows.
---

# lavaan and confirmatory factor analysis

## References

- [Model Syntax and Estimation](references/model-syntax-and-estimation.md)
- [Groups, Multilevel Models, and Weights](references/groups-multilevel-and-weights.md)
- [Inference, Effects, and Diagnostics](references/inference-effects-and-diagnostics.md)

## Compatibility and deprecations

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

### Default model parser
Version boundary: Changed in 0.7-2

The `open` syntax parser is now the default for lavaan models.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Open parser input handling
Version boundary: Changed in 0.7-4

The default open parser accepts look-alike characters such as smart quotes and en dashes. It now errors on previously misread input such as `1f =~ x1` and `y ~ 2`.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Other changes to check when upgrading

- [Pairwise missing data with robust ML or GLS](references/model-syntax-and-estimation.md#pairwise-missing-data-with-robust-ml-or-gls)
- [Covariates in random-slope models](references/groups-multilevel-and-weights.md#covariates-in-random-slope-models)
- [Goodness-of-fit index names](references/inference-effects-and-diagnostics.md#goodness-of-fit-index-names)
- [Robust fit measures with restricted thresholds](references/inference-effects-and-diagnostics.md#robust-fit-measures-with-restricted-thresholds)
- [SAM standard-error default](references/groups-multilevel-and-weights.md#sam-standard-error-default)

## Common workflows

- Specify [CFA models and ordered variables](references/model-syntax-and-estimation.md#model-syntax-and-ordered-variables).
- Fit [multigroup CFA and ESEM](references/groups-multilevel-and-weights.md#multigroup-cfa-and-esem).
- Work with [two-level models and panel data](references/groups-multilevel-and-weights.md#two-level-estimation-and-panel-data).
- [Choose an estimator](references/model-syntax-and-estimation.md#estimator-selection) and handle [missing data and conditional covariates](references/model-syntax-and-estimation.md#missing-data-and-conditional-covariates).
- Run [model tests](references/inference-effects-and-diagnostics.md#model-tests) and examine [fit measures and residuals](references/inference-effects-and-diagnostics.md#fit-measures-and-residuals).
