# Groups, Multilevel Models, and Weights

## Multiple-group CFA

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

## Two-level models

### Two-level least-squares estimation
Version boundary: Added in 0.7-2

Two-level models support WLS and DWLS, including WLSMV for categorical data. These models also support exogenous covariates through `fixed_x` and `conditional_x`.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Random slopes in two-level models
Version boundary: Added in 0.7-2

Use the `rv()` modifier to specify random slopes in continuous two-level models. These models support ML with `nlminb` or EM, robust MLR standard errors, empirical Bayes predictions, and both complete data and `missing = "ml"`.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Optimizer default for incomplete two-level data
Version boundary: Changed in 0.7-2

With a two-level model and `missing = "ml"`, lavaan now defaults to `optim_method = "em"`.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Level-specific model fit
Version boundary: Added in 0.7-2

Multilevel summaries can show fit measures based on partially saturated models for each level. The `fit_by_level` option controls this, and `fitMeasures(fit, level = ...)` requests measures for a specific level.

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
