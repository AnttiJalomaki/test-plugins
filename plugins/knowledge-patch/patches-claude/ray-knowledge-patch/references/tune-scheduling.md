# Ray Tune Scheduling

## Logging API migration

### Removed Tune logging APIs (2.55.0)

Ray Tune removed the deprecated `Logger` interface and `logger_creator` argument.

## Function trainables and run budgets

### Yielding intermediate results from a function trainable

A function trainable can yield a metrics dictionary on each iteration to report progress to Tune. Reserve `tune.report()` for function trainables.

```python
def trainable(config):
    for step in range(1, 4):
        yield {"score": config["scale"] / step}
```

### Running trials on a time budget

Set `num_samples=-1` to leave the trial count open-ended and `time_budget_s` to cap the total tuning run.

```python
from ray import tune

tune.Tuner(
    trainable,
    param_space={"scale": tune.uniform(0.1, 1.0)},
    tune_config=tune.TuneConfig(num_samples=-1, time_budget_s=60),
).fit()
```

## Schedulers, checkpoints, and resource changes

### Scheduler checkpoint and search requirements

Checkpointing is optional for ASHA and Median Stopping Rule, and both support search algorithms. HyperBand supports search algorithms and requires checkpointing, BOHB requires checkpointing and pairs only with `TuneBOHB`, and PBT and PB2 require checkpointing with the default search.

### Changing resources during a trial

Use `ResourceChangingScheduler` to change trial resource requirements during tuning. It can wrap any other Tune scheduler.

## Search compatibility and concurrency

### Ax Platform compatibility (2.56.0)

Ray Tune's `AxSearch` supports Ax Platform 1.0.0 and later.

### Tune search compatibility (2.57.0)

`BayesOptSearch` can configure the floating-point hash precision it uses to detect duplicate suggestions. `OptunaSearch` requires `optuna>=3.0.0`.

### Tune concurrency with custom searchers (2.56.0-2.57.0)

Tune now honors `TuneConfig.max_concurrent_trials` when using a custom searcher.

### Constant dictionary choices in HyperOptSearch (2.58.0)

`HyperOptSearch` keeps constant dictionaries supplied as categories in `tune.choice()`, so those configurations participate in the search.
