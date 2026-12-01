# Tasks, Workflows, and Scheduling

Parenthesized batch IDs attribute guidance to its source context.

## Validated task arguments and annotations

### Pydantic task arguments and results (5.5-guide)

With `@app.task(pydantic=True)`, callers send serializable values such as dictionaries, the worker validates annotated arguments into Pydantic models, and an annotated model result is serialized to a dictionary. Task options include `pydantic_strict` (default `False`), `pydantic_context` for validation context, and `pydantic_dump_kwargs` for model serialization.

```python
from celery import Celery
from pydantic import BaseModel

app = Celery("tasks")

class TaskInput(BaseModel):
    value: int

class TaskResult(BaseModel):
    doubled: int

@app.task(pydantic=True)
def double(arg: TaskInput) -> TaskResult:
    return TaskResult(doubled=arg.value * 2)

# A producer can publish with double.delay({"value": 4}).
```

### Optional Pydantic arguments and results (5.5.0)

With `pydantic=True`, an annotation such as `Optional[Payload]` preserves `None` and applies model validation or serialization when a value is present.

### Postponed annotations in Pydantic tasks (5.6.0b1)

> **Prerelease (`5.6.0b1`):** This guidance may change before stable release.

Tasks declared with `pydantic=True` can use `from __future__ import annotations` for their argument and return annotations.

### Pydantic model instances as task arguments (2026-11-celery-release-notes)

A task declared with `pydantic=True` accepts a model instance for an argument annotated with that Pydantic model type.

```python
from pydantic import BaseModel

class Payload(BaseModel):
    value: int

@app.task(pydantic=True)
def double(payload: Payload) -> int:
    return payload.value * 2

double.apply(args=(Payload(value=4),))
```

### Deferred task annotations on Python 3.14+ (5.6-7)

Celery accepts deferred task annotations (PEP 649) that reference names imported only inside an `if TYPE_CHECKING:` block on Python 3.14 and later.

## Task requests, acknowledgements, and signals

### Task lineage during eager execution (5.6.0b1)

> **Prerelease (`5.6.0b1`):** This guidance may change before stable release.

`Task.apply()` accepts `root_id` and `parent_id` and makes them available on the task request during synchronous execution.

```python
task.apply(root_id="workflow-id", parent_id="upstream-id")
```

### Rejection after a hard task timeout (5.5.0)

With late acknowledgments enabled, exceeding the hard time limit now rejects the task when `task_acks_on_failure_or_timeout = False`.

### Requeue control after worker process loss (2026-11-celery-release-notes)

Set `task_retry_on_worker_lost` to control whether a task is requeued when the worker process executing it is lost.

```python
app.conf.task_retry_on_worker_lost = True
```

### Separate failure and timeout acknowledgements (2026-11-celery-release-notes)

Configure `acks_on_failure` and `acks_on_timeout` independently for tasks with late acknowledgements.

```python
@app.task(acks_late=True, acks_on_failure=True, acks_on_timeout=False)
def divide(a, b):
    return a / b
```

### Runtime in task success signals (2026-11-celery-release-notes)

Handlers for `task_success` can read the task's runtime from the signal payload.

### Duplicate task-name warnings (2026-11-celery-release-notes)

Celery warns when different callables are registered under the same task name.

### Request-level `ignore_result` precedence (5.6-7)

When deciding whether to store a result, Celery gives the task request’s `ignore_result` value precedence over the task definition’s setting.

### Result suppression across retries (2026-11-celery-release-notes)

Task retries preserve the request's `ignore_result` override.

## Canvas chains, replacements, and callbacks

### Single-task groups in chains (5.5.0)

Chaining a one-task `group` with `|` unwraps it. The next task receives the result of the single task directly.

```python
workflow = group(add.s(1, 2)) | consume.s()  # consume receives 3
```

### Task replacement with a group in a chain (5.5.0)

A task that calls `self.replace()` with a chain containing a group now returns a result through the original task's result handle.

### Group order in task replacements (5.6.0b2)

> **Prerelease (`5.6.0b2`):** This guidance may change before stable release.

When a task uses `self.replace()` with a signature containing a `group`, the replacement preserves the order of the group's members.

### Callbacks on deduplicated redeliveries (5.6-7)

With `worker_deduplicate_successful_tasks` enabled, a task redelivery deduplicated as already successful still dispatches linked callbacks and the remaining tasks in its chain.

### Signature clone isolation (2026-11-celery-release-notes)

A cloned signature has independent task keyword arguments, so editing the clone's keyword arguments leaves the original signature's keyword arguments intact.

## Chord bodies and failures

### Error callbacks for nested chords (5.5.0)

With the default chord settings, a failure in the header of a nested chord now invokes the error callback when that chord is itself part of another chord's header.

### Chains used as chord bodies (5.6.0b1)

> **Prerelease (`5.6.0b1`):** This guidance may change before stable release.

A chord can use a `chain` as its body without triggering an empty task ID error.

### Header failures with group chord bodies (5.6.0b1)

> **Prerelease (`5.6.0b1`):** This guidance may change before stable release.

If a chord has a `group` as its body and a header task fails, waiting on the group result surfaces the failure instead of timing out.

### Nested chords with django-celery-results (5.6-3)

> **Prerelease (`5.6-3`):** This guidance may change before stable release.

Nested chords can complete when `django-celery-results` is used with a Redis backend.

### Chord callback placement (2026-11-celery-release-notes)

Celery applies a chord's `link` and `link_error` options to its body signature.

### Chord unlock routing (changelog)

Starting in Celery 5.2, the polling fallback task `celery.chord_unlock` follows the chord body’s queue. Workers consuming a dedicated queue for chord bodies also receive the unlock tasks there.

## Canvas stamping

### Duplicate Canvas stamps (changelog)

In Celery 5.3, `Signature.stamp()` defaults to `append_stamps=False`. Pass `append_stamps=True` to accumulate multiple values for the same stamp.

```python
sig.stamp(append_stamps=True, campaign="billing")
```

### Stamp keys returned by visitors (changelog)

A Canvas visitor’s `on_signature()` can return the stamp values directly in a dictionary. The `stamped_headers` key is optional.

```python
from celery.canvas import StampingVisitor

class CampaignStamp(StampingVisitor):
    def on_signature(self, sig, **headers):
        return {"campaign": "billing"}

sig.stamp(visitor=CampaignStamp())
```

## Scheduling and local time

### Crontab strings and month names (5.5.0)

`crontab.from_string()` accepts a five-field cron expression, and `month_of_year` accepts month names.

```python
from celery.schedules import crontab

daily_at_nine = crontab.from_string("0 9 * * *")
january_at_nine = crontab(minute=0, hour=9, month_of_year="jan")
```

### Local timezone resolution (5.6.0b2)

> **Prerelease (`5.6.0b2`):** This guidance may change before stable release.

When Celery needs the system's local timezone, it tries `tzlocal.get_localzone()` first and falls back to `LocalTimezone` if the lookup fails.

### Beat startup with a saved schedule (5.6-3)

> **Prerelease (`5.6-3`):** This guidance may change before stable release.

Celery Beat's persistent scheduler handles `UnpicklingError` from saved schedule data during initialization.

### Astronomical dusk schedules (5.6-7)

Celery Beat now computes `dusk_astronomical` using a solar elevation of −18°, correcting when entries using this event become due.

## Task signing

### Passphrase for a task-signing key (changelog)

Celery 5.3 adds the `security_key_password` setting for loading an encrypted private key used by the signing serializer.
