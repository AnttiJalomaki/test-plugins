# Groups, Multilevel Models, and Weights

## Multiple-group specifications

### Group-specific starting values

*Attribution: `cfa-groups-diagnostics`.*

Put the vector inside `start()` to set one starting value per group in group order.

```r
model <- "textual =~ x4 + start(c(1.2, 0.6))*x5 + x6"
fit <- lavaan::cfa(model, data = lavaan::HolzingerSwineford1939, group = "school")
```

### Equality constraints on covariances

*Attribution: `cfa-groups-diagnostics`.*

In `group.equal`, `"residuals"` constrains observed residual variances. Use `"residual.covariances"` for observed residual covariances and `"lv.covariances"` for latent (residual) covariances.

```r
model <- "
  visual =~ x1 + x2 + x3
  textual =~ x4 + x5 + x6
"
fit_cov <- lavaan::cfa(model, data = lavaan::HolzingerSwineford1939,
                       group = "school", group.equal = "lv.covariances")
```

## Two-level models

### Two-level least squares

*Attribution: `0.7-2`.*

Two-level models now support WLS and DWLS, including WLSMV for categorical data. Exogenous covariates are supported through `fixed_x` and `conditional_x`.

### Random slopes in two-level models

*Attribution: `0.7-2`.*

The new `rv()` model modifier specifies random slopes for continuous two-level models. These models support ML estimation through `nlminb` or EM, robust MLR standard errors, and empirical-Bayes predictions with complete data or `missing = "ml"`.

### Optimizer default for two-level models with missing data

*Attribution: `0.7-2`.*

Two-level models now default to `optim_method = "em"` when fitted with `missing = "ml"`.

### Fit measures by level

*Attribution: `0.7-2`.*

Multilevel summaries now show level-specific fit measures based on partially saturated models. Retrieve them with a call such as `lavaan::fitMeasures(fit, level = 1)`. The `fit_by_level` option controls this behavior.

## Sampling weights

### Sampling weights

*Attribution: `0.7-2`.*

Use `sampling_weights_type` to distinguish design weights from frequency weights. Weights now normalize within each group by default, and least-squares estimators use a weighted Gamma (NACOV) matrix.

### Sampling weights with two-stage missing-data estimation

*Attribution: `2026-10-lavaan-and-confirmatory-factor-analysis-release-notes`.*

Sampling weights are now supported with `missing = "two.stage"` and `missing = "robust.two.stage"`.
