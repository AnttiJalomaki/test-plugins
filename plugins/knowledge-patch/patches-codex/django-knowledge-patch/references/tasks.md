# Tasks

## Execution and test backends

### Task execution backends (6.0-guide)

The default `django.tasks.backends.immediate.ImmediateBackend` runs each task during enqueue. For durable background execution, one option is to install `django-tasks`, add `django_tasks` and `django_tasks.backends.database` to `INSTALLED_APPS`, then run `python manage.py migrate` and start `python manage.py db_worker` as a separate process.

```python
TASKS = {
    "default": {"BACKEND": "django_tasks.backends.database.DatabaseBackend"},
}
```

### Inspecting enqueued tasks in tests (6.0-guide)

Set `TASKS["default"]["BACKEND"]` to `"django.tasks.backends.dummy.DummyBackend"` to record enqueued tasks without executing them. Import `default_task_backend` from `django.tasks`, inspect its `results` list in enqueue order, and call `clear()` to reset it between tests.

## Arguments, transactions, and scheduling

### Task arguments and transaction timing (6.0-guide)

Use `@task` on a module-level function and call `enqueue()` or await `aenqueue()` with arguments that preserve their types through a JSON round trip, even with the immediate backend. Return JSON-serializable values, and register the enqueue call with `transaction.on_commit()` when a worker on another connection needs rows written by the transaction.

```python
from functools import partial

from django.db import transaction
from django.tasks import task


@task
def count_characters(text):
    return len(text)


with transaction.atomic():
    transaction.on_commit(partial(count_characters.enqueue, "hello"))
```

### Task scheduling and queue validation (6.0-guide)

Set `run_after` with `Task.using()`, which returns a new task, and pass an aware datetime or a relative `timedelta` to a backend with `supports_defer`, for example `count_characters.using(run_after=timedelta(minutes=5)).enqueue("hello")`. Priorities range from -100 to 100 with higher values first on backends that order by priority, and `queue_name` must be listed in the backend's `QUEUES` unless that list is empty.

## Execution context and results

### Task execution context (6.0-guide)

Use `@task(takes_context=True)` to receive a `TaskContext` as the function's first argument. `context.task_result` identifies the current execution, and `context.attempt` gives the current attempt number starting at 1.

### Retrieving and refreshing task results (6.0-guide)

On a backend with `supports_get_result`, update the result snapshot with `result.refresh()` or `await result.arefresh()`, or retrieve it by ID with `task.get_result(result_id)` or `await task.aget_result(result_id)`. Both built-in backends raise `NotImplementedError` on lookup, and task-level lookup raises `TaskResultMismatch` for another task's ID, so use `task_backends[alias].get_result(result_id)` from `django.tasks` when the task function is unknown.

### Reading task return values and failures (6.0-guide)

Check for `TaskResultStatus.SUCCESSFUL` before reading `result.return_value`, which raises `ValueError` for unfinished or failed tasks. For failures, inspect the `TaskError` entries in `result.errors` for the `exception_class` and formatted `traceback`.
