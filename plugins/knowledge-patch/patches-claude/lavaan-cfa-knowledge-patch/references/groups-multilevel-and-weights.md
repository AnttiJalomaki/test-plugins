# Groups, Multilevel Models, and Weights

## Multiple-group CFA

### Group-specific starting values

Put the vector inside `start()` to set one starting value per group in
group order. (cfa-groups-diagnostics)

```r
model <- "textual =~ x4 + start(c(1.2, 0.6))*x5 + x6"
fit <- lavaan::cfa(model, data = lavaan::HolzingerSwineford1939, group = "school")
```

### Equality constraints on covariances

In `group.equal`, `"residuals"` constrains observed residual variances.
Use `"residual.covariances"` for observed residual covariances and
`"lv.covariances"` for latent (residual) covariances.
(cfa-groups-diagnostics)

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

Two-level models now support WLS and DWLS, including WLSMV for categorical
data. Exogenous covariates are supported through `fixed_x` and
`conditional_x`. (0.7-2)

### Random slopes

The new `rv()` model modifier specifies random slopes for continuous
two-level models. These models support ML estimation through `nlminb` or
EM, robust MLR standard errors, and empirical-Bayes predictions with
complete data or `missing = "ml"`. (0.7-2)

### Optimizer default with missing data

Two-level models now default to `optim_method = "em"` when fitted with
`missing = "ml"`. (0.7-2)

### Fit measures by level

Multilevel summaries now show level-specific fit measures based on
partially saturated models. Retrieve them with a call such as
`lavaan::fitMeasures(fit, level = 1)`. The `fit_by_level` option controls
this behavior. (0.7-2)

## Sampling weights

### Weight types, normalization, and least squares

Use `sampling_weights_type` to distinguish design weights from frequency
weights. Weights now normalize within each group by default, and
least-squares estimators use a weighted Gamma (NACOV) matrix. (0.7-2)

### Weights with two-stage missing-data estimation

Sampling weights are now supported with `missing = "two.stage"` and
`missing = "robust.two.stage"`.
(2026-10-lavaan-and-confirmatory-factor-analysis-release-notes)
