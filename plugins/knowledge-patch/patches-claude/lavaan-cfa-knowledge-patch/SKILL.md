---
name: lavaan-cfa-knowledge-patch
description: Use for lavaan confirmatory factor analysis and related models involving syntax, estimation, and diagnostic changes in 0.7-2 and 0.7-3 or the documented GFI confidence interval.
---

# lavaan and Confirmatory Factor Analysis

## Reference files

- [Groups, Multilevel Models, and Weights](references/groups-multilevel-and-weights.md)
- [Inference, Effects, and Diagnostics](references/inference-effects-and-diagnostics.md)
- [Model Syntax and Estimation](references/model-syntax-and-estimation.md)

## Deprecations, renamed indices, and changed defaults

- [Dotted names and the snake_case transition](references/model-syntax-and-estimation.md#argument-and-option-names)
- [Default syntax parser and poor-marker handling](references/model-syntax-and-estimation.md#model-syntax-and-markers)
- [New GFI and renamed LISREL indices](references/inference-effects-and-diagnostics.md#goodness-of-fit-indices)
- [Per-group normalization of sampling weights](references/groups-multilevel-and-weights.md#sampling-weights)
- [EM optimizer for two-level FIML](references/groups-multilevel-and-weights.md#em-is-the-default-optimizer-for-two-level-fiml)
- [Browne's residual-based test for ML](references/inference-effects-and-diagnostics.md#brownes-residual-based-test-shown-by-default-for-ml)
- [Robust standard error changes for categorical WLSMV and ULSMV](references/inference-effects-and-diagnostics.md#robust-standard-errors)
- [ML default for correlation structures](references/model-syntax-and-estimation.md#correlation-structures-ml-default-and-wider-support)

## Common workflows

- [Handle missing data and check inputs](references/model-syntax-and-estimation.md#missing-data-and-input-checks)
- [Fit two-level models](references/groups-multilevel-and-weights.md#two-level-estimation) and [inspect level-specific fit](references/groups-multilevel-and-weights.md#multilevel-fit-measures)
- [Choose an estimator](references/model-syntax-and-estimation.md#estimators) or [a rotation method](references/model-syntax-and-estimation.md#rotation)
- [Compare models and select test statistics](references/inference-effects-and-diagnostics.md#test-statistics-and-model-comparisons)
- [Request the GFI confidence interval](references/inference-effects-and-diagnostics.md#new-gfi-reported-with-a-confidence-interval)
- [Inspect residuals and factor scores](references/inference-effects-and-diagnostics.md#residuals-factor-scores-and-inspection) and [compute effects](references/inference-effects-and-diagnostics.md#defined-parameters-and-effects)
