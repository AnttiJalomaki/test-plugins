# Groups, Multilevel Models, and Weights

## Sampling weights

### Sampling weights: weighting type and per-group normalization
Version boundary: Changed in 0.7-2

- The new `sampling.weights.type=` argument selects design or frequency weighting.
- Weights are now normalized per group by default.
- The least-squares estimators now use a properly weighted Gamma (NACOV).

Source: <https://lavaan.ugent.be/history/dot7.html>

## Two-level estimation

### EM is the default optimizer for two-level FIML
Version boundary: Changed in 0.7-2

`optim.method = "em"` is now the default for two-level models with `missing = "ml"`. EM is accelerated with SQUAREM and quasi-Newton. Analytic (Louis) observed information gives standard errors.

Source: <https://lavaan.ugent.be/history/dot7.html>

### Two-level (D)WLS, including WLSMV for categorical data
Version boundary: Added in 0.7-2

Two-level models can now be estimated with (D)WLS, including WLSMV for categorical data. Exogenous covariates (`fixed_x`/`conditional_x`) are also supported.

```r
model <- '
  level: 1
    fw =~ y1 + y2 + y3
  level: 2
    fb =~ y1 + y2 + y3
'
fit <- cfa(model, data = d, cluster = "school",
           ordered = c("y1", "y2", "y3"), estimator = "WLSMV")
```

Source: <https://lavaan.ugent.be/history/dot7.html>

### Two-level random slopes: rv() modifier
Version boundary: Added in 0.7-2

The new `rv()` modifier specifies random slopes in two-level models. Supported features:
- ML estimation (nlminb and EM) with robust (MLR) standard errors
- empirical-Bayes predictions
- complete data and `missing = "ml"`

Random slopes support continuous data only. The Multilevel section of the tutorial has an example.

Source: <https://lavaan.ugent.be/history/dot7.html>

## Multilevel fit measures

### Multilevel level-specific fit measures
Version boundary: Added in 0.7-2

Level-specific fit measures, based on partially saturated models, are shown in the summary. They can also be requested with `fitMeasures(fit, level = …)`. The new `fit_by_level` option controls this.

Source: <https://lavaan.ugent.be/history/dot7.html>
