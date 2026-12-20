---
name: lavaan-cfa-knowledge-patch
description: "lavaan and Confirmatory Factor Analysis"
---

# lavaan and Confirmatory Factor Analysis

## References

- [Groups, Multilevel Models, and Weights](references/groups-multilevel-and-weights.md)
- [Inference, Effects, and Diagnostics](references/inference-effects-and-diagnostics.md)
- [Model Syntax and Estimation](references/model-syntax-and-estimation.md)

## Breaking changes and deprecations

- [Deprecated dotted argument and option names](references/model-syntax-and-estimation.md#snake-case-arguments-and-options) and [list option names and selectors](references/model-syntax-and-estimation.md#list-option-names-and-selectors)
- [Default model parser](references/model-syntax-and-estimation.md#default-model-parser) and [default estimator for correlation structures](references/model-syntax-and-estimation.md#ml-by-default-for-correlation-structures)
- [Goodness-of-fit index names](references/inference-effects-and-diagnostics.md#goodness-of-fit-index-names) and [Browne's residual-based test with ML](references/inference-effects-and-diagnostics.md#brownes-residual-based-test-with-ml)
- [Sampling-weight semantics](references/groups-multilevel-and-weights.md#sampling-weight-semantics) and [optimizer default for incomplete two-level data](references/groups-multilevel-and-weights.md#optimizer-default-for-incomplete-two-level-data)
- [Robust standard errors for ordered and mixed data](references/inference-effects-and-diagnostics.md#robust-standard-errors-for-ordered-and-mixed-data) and [pairwise missing data with robust ML or GLS](references/model-syntax-and-estimation.md#pairwise-missing-data-with-robust-ml-or-gls)
- [Poor marker indicators](references/model-syntax-and-estimation.md#poor-marker-indicators) and [exogenous covariates under EQS and LISREL emulation](references/model-syntax-and-estimation.md#exogenous-covariates-under-eqs-and-lisrel-emulation)

## Common workflows

- Specify [CFA model syntax](references/model-syntax-and-estimation.md#composing-a-cfa-model-from-separate-strings) and choose [indicator and model structure options](references/model-syntax-and-estimation.md#indicators-and-model-structures).
- Choose [estimators](references/model-syntax-and-estimation.md#estimators) and handle [missing data and sample statistics](references/model-syntax-and-estimation.md#missing-data-and-sample-statistics).
- Fit [multiple-group CFA](references/groups-multilevel-and-weights.md#multiple-group-cfa) or [two-level models](references/groups-multilevel-and-weights.md#two-level-models), and work with [sampling weights](references/groups-multilevel-and-weights.md#sampling-weights).
- Review [model tests and fit measures](references/inference-effects-and-diagnostics.md#model-tests-and-fit-measures), [residuals and fit inspection](references/inference-effects-and-diagnostics.md#residuals-and-fit-inspection), and [factor scores and casewise distances](references/inference-effects-and-diagnostics.md#factor-scores-and-casewise-distances).
- Estimate [standard errors and effects](references/inference-effects-and-diagnostics.md#standard-errors-and-effects) and review [SAM inference and diagnostics](references/inference-effects-and-diagnostics.md#sam-inference-and-diagnostics).
