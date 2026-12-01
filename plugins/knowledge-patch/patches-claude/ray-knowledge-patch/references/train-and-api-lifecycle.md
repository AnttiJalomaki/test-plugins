# Ray Train and API Lifecycle

## API lifecycle and Train migration

### Public API deprecation windows

Stable public APIs require warnings and a deadline of six months or 25 Ray minor versions for deprecation or parameter changes, while beta public APIs use three months or 12 Ray minor versions. Both old and new parameter forms must work during the transition when a parameter is removed or changed.

### Train V2 opt-in

Starting in Ray 2.43, the environment variable below enables Train V2. The deprecated V1 reference covers legacy entries such as `ray.air.config.ScalingConfig` and `ray.train._internal.session.report`. [Ray Train V2 migration guide](https://github.com/ray-project/ray/issues/49454)

```bash
export RAY_TRAIN_V2_ENABLED=1
```

### Predictor deprecation and removal

**Predictor deprecation (2.54.0).**

Ray Train deprecated its `Predictor` API.

**Ray Train Predictor removal (2.56.0).**

Ray Train V1 removes the previously deprecated `Predictor` API.

## Worker placement, scaling, and accelerators

### Label-based Train worker placement (2.53.0)

Set `ScalingConfig.label_selector` to schedule training workers on nodes with matching labels.

```python
from ray.train import ScalingConfig

scaling_config = ScalingConfig(num_workers=2, label_selector={"pool": "training"})
```

### Train worker startup timeout (2.54.0)

A training worker group now has a default startup timeout of 60 seconds.

### Elastic Ray Train worker groups (2.55.0)

Ray Train can change the size of a training worker group over the course of a run, including for multi-host TPU training.

### JAX GPU and TPU training

**Multi-host JAX GPU training (2.53.0).**

`JaxTrainer` now supports multi-host training on GPU machines.

**Multi-slice TPU training (2.54.0).**

`JaxTrainer` supports training across multiple TPU slices.

### TorchTPU in Ray Train (2.58.0)

Ray Train supports the TorchTPU backend for PyTorch training on TPUs.

## Dataset configuration and ingestion

### Per-dataset Train execution options (2.53.0)

`DataConfig.execution_options` can map dataset names to separate execution options.

```python
from ray.data import ExecutionOptions
from ray.train import DataConfig

config = DataConfig(execution_options={"train": ExecutionOptions(preserve_order=True)})
```

### Custom Train dataset splitting

A serializable `DataConfig` subclass can run shared setup in `configure()` on the Trainer's main actor at the start of each run. Return one dictionary of named data iterators per worker, and pass the subclass instance to the Trainer as `dataset_config=TrainShards()`.

```python
from ray.train import DataConfig


class TrainShards(DataConfig):
    def configure(self, datasets, world_size, worker_handles, worker_node_ids, **kwargs):
        shards = datasets["train"].streaming_split(
            world_size, equal=True, locality_hints=worker_node_ids
        )
        return [{"train": shard} for shard in shards]
```

### Data subcluster selection during Train ingestion

Train replaces the dataset's execution options for ingestion. To keep file listing, schema inference, and ingestion on the same subcluster, set the selector in the construction context and pass it again through the Trainer's `dataset_config`.

```python
import ray
from ray.data import ExecutionOptions
from ray.train import DataConfig

selector = {"ray-subcluster": "data"}
ctx = ray.data.DataContext.get_current().copy()
ctx.execution_options.label_selector = selector
with ray.data.DataContext.current(ctx):
    train_ds = ray.data.read_parquet("s3://bucket/train")

dataset_config = DataConfig(
    execution_options={"train": ExecutionOptions(label_selector=selector)}
)
```

### Per-dataset object-store limits

Set an object-store memory budget in bytes to make Ray Data slow production when the dataset reaches that budget. Pass the options through the Trainer's `dataset_config` to apply the limit during ingestion.

```python
from ray.data import ExecutionResources
from ray.train import DataConfig

options = DataConfig.default_ingest_options()
options.resource_limits = ExecutionResources(object_store_memory=50 * 1024**3)
dataset_config = DataConfig(execution_options={"train": options})
```

### Deterministic file shuffling in Train (2.54.0)

Train supports shuffling input files between dataset executions for deterministic multi-epoch training.

### Train dashboard data ingest metrics

The Ray Train dashboard in 2.58.0 includes data ingest metrics for monitoring how data reaches the training workers. [Dashboard metrics](https://github.com/ray-project/ray/pull/64523)

## Checkpoints, validation, and results

### Checkpoint retrieval and status

**Train checkpoint retrieval (2.53.0).**

`get_all_reported_checkpoints()` supports `CheckpointConsistencyMode` to select checkpoint retrieval consistency. A report containing only metrics no longer blocks checkpoint retrieval.

**Ray Train checkpoint controls (2.56.0).**

Pass `timeout_s` to `ray.train.get_all_reported_checkpoints()` to bound the wait for checkpoint metadata. With `delete_local_checkpoint_after_upload=True`, storing the local checkpoint inside the experiment directory raises an error.

**Reported checkpoint status (2.55.0).**

Read `ReportedCheckpoint.status` to inspect the state of a reported Ray Train checkpoint.

### Checkpoint selection by nested metrics (2.53.0)

`Result.get_best_checkpoint()` can rank checkpoints by a metric nested inside the reported metrics dictionary.

### Checkpoint upload callback return values

Ray Train 2.53.0 raises `ValueError` when `checkpoint_upload_fn` fails to return a valid checkpoint. [Return value validation](https://github.com/ray-project/ray/pull/58863)

### In-band Train checkpoints (2.57.0)

`ray.train.report(..., checkpoint=...)` now accepts only in-band checkpoints.

### Asynchronous validation and Lightning

**Train asynchronous checkpoint validation (2.54.0).**

Asynchronous validation requires a checkpoint and accepts Ray remote arguments for the validation task. Validations resume when the training driver is restored.

**Lightning checkpoints and validation (2.56.0).**

Ray Train supports asynchronous checkpointing and validation with Torch Lightning.

### Fitted preprocessors in checkpoints

Workers can read Trainer `metadata` with `train.get_context().get_metadata()`, and the Trainer includes it in saved checkpoints. Encode the fitted preprocessor's serialized bytes as a base64 string for JSON compatibility, then recover it from the checkpoint reported by the training loop.

```python
import base64

from ray.data.preprocessors import StandardScaler
from ray.train.torch import TorchTrainer

scaler = StandardScaler(columns=["feature"])
train_ds = scaler.fit_transform(train_ds)
trainer = TorchTrainer(
    train_loop_per_worker,
    datasets={"train": train_ds},
    metadata={"preprocessor": base64.b64encode(scaler.serialize()).decode("ascii")},
)
encoded = trainer.fit().checkpoint.get_metadata()["preprocessor"]
scaler = StandardScaler.deserialize(base64.b64decode(encoded))
```

### Training function return values

**Ray Train function return values (2.56.0).**

The training function passed to `DataParallelTrainer` can return data.

**Ray Train result serialization (2.58.0).**

Ray Train validates that a training function's return value is serializable.

### Read-only Train result loading (2.57.0)

Use `Result.from_path()` to inspect saved results. The call now reads the experiment directory without modifying it.

## Preemption, cleanup, and logging

### Preemption notifications and public API

**Train preemption notifications (2.57.0).**

Ray Train watches for node drain and propagates the preemption signal to training workers.

**Ray Train preemption API (2.58.0).**

Ray Train exposes a public API for initiating preemption and a controller state called `PreemptingState`. [Preemption API](https://github.com/ray-project/ray/pull/64360)

### Ray Train cleanup after failures

Ray Train 2.53.0 eagerly releases data resources and placement groups when a training run fails or is aborted. [Cleanup changes](https://github.com/ray-project/ray/pull/58325) · [Additional cleanup](https://github.com/ray-project/ray/pull/58515)

### Ray Train logging (2.56.0)

Use Ray Train's `LoggingConfig` to configure the `ray.train` logger across the controller and workers.

### Capturing Train stdout (2.56.0-2.57.0)

Inside a training function, `contextlib.redirect_stdout()` can capture prints before Ray Train redirects them to logs.

```python
import io
from contextlib import redirect_stdout

output = io.StringIO()
with redirect_stdout(output):
    print("worker output")
```

### MLflow setup in Ray Train V2

In Ray 2.53.0, `setup_mlflow()` supports Ray Train V2. [MLflow compatibility](https://github.com/ray-project/ray/pull/58705)

## RLlib algorithms and API lifecycle

### Distributed DreamerV3 environment sampling (2.53.0)

DreamerV3 now accepts `num_env_runners > 0`.

### RLlib Truncated Quantile Critics (2.54.0)

RLlib includes an implementation of Truncated Quantile Critics (TQC).

### Learning-rate schedules for BC and MARWIL (2.54.0)

RLlib's `BC` and `MARWIL` algorithms support learning-rate schedules.

### Learner group state-loading deprecation (2.54.0)

RLlib deprecated `LearnerGroup.load_module_state()`.

### RLlib resource requests (2.56.0)

Use `AlgorithmConfig.custom_resources_per_learner` to reserve custom resources for each learner and `AlgorithmConfig.custom_resources_for_main_process` to reserve them for the main algorithm process.

### RLlib multi-module spec validation (2.57.0)

`MultiRLModuleSpec.rl_module_specs` must be a dictionary keyed by module ID.

### RLlib inference observation filters (2.56.0-2.57.0)

On RLlib's old API stack, `compute_single_action()` now applies the configured observation filters to its input.
