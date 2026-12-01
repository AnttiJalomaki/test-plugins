# Execution and deployment

## Process topology and API server workers

### Separate DAG processor

*(3.0-upgrade)*

When launching Airflow components individually, start `airflow dag-processor` as its own process even in local development. Use `airflow api-server` in place of `airflow webserver`.

### SQLite with LocalExecutor

*(3.0-upgrade)*

Airflow 3 removes SequentialExecutor. Use LocalExecutor with SQLite for local development.

### API server worker default

*(3.1.0)*

`[api] workers` now defaults to `1`, down from `4`. Set it explicitly if your deployment expects four workers per API server.

### Gunicorn for rolling API server worker restarts

*(3.2.0)*

Install `apache-airflow-core[gunicorn]` and configure the API server as shown to recycle one worker at a time every 12 hours. The default server type is Uvicorn.

```ini
[api]
server_type = gunicorn
worker_refresh_interval = 43200
worker_refresh_batch_size = 1
```

### Separate Execution API deployment

*(release-notes-part-003)*

From 3.0.1, the default Execution API server URL is relative to the API base URL. Airflow 3.0.4 honors the API server's `--apps` selection when the Execution API is deployed separately.

```bash
airflow api-server --apps execution
```

### API server database connections

*(2026-11-apache-airflow-release-notes)*

Each API server worker has separate sync and async pools, sized by the same `[database] sql_alchemy_pool_size` and `sql_alchemy_max_overflow` settings. Budget for up to 30 connections per worker with the defaults, including when `airflow api-server --apps` serves only `core` or only `execution`.

### API server DAG cache expiration

*(2026-09-apache-airflow-release-notes)*

The API server honors the configured DAG cache TTL even when the cache has no size limit.

### Multiprocessing settings by component

*(3.3.0)*

Configure the startup method with `[core] mp_start_method` and forkserver preloads with `[core] mp_forkserver_preload`. Override either setting per component in `[scheduler]`, `[triggerer]`, or `[dag_processor]`.

```ini
[dag_processor]
mp_start_method = forkserver
```

### Fresh task interpreters

*(2026-11-apache-airflow-release-notes)*

Setting `[core] execute_tasks_new_python_interpreter = True` now starts a fresh interpreter for each Airflow 3 task, including when the setting carries over from Airflow 2. Set the global option to `False` to keep running task processes in forked interpreters.

## Executors and task routing

### Multiple executors in one DAG

*(release-notes-part-004)*

In 2.10.0, experimental multi-executor support lets tasks in one DAG select different executors. List the installed executors in `[core]`, for example `executor = LocalExecutor,CeleryExecutor`, then select one on a task with `executor="CeleryExecutor"`.

### Executor provider installs

*(release-notes-part-005)*

On 2.7.0, install `apache-airflow-providers-celery>=3.3.0` for Celery executors, `apache-airflow-providers-cncf-kubernetes>=7.4.0` for Kubernetes executors, or `apache-airflow-providers-daskexecutor` for Dask. The full reference image for 2.7.0 includes these providers.

### Celery application path

*(release-notes-part-005)*

In 2.7.0, use the provider path in `[celery]` and point Celery health checks at `airflow.providers.celery.executors.celery_executor.app`.

```ini
[celery]
celery_app_name = airflow.providers.celery.executors.celery_executor
```

### Scheduler task-instance query limit

*(release-notes-part-005)*

Airflow 2.7.0 lowers `[scheduler] max_tis_per_query` from 512 to 16. Set it to `0` to use `[core] parallelism` as the limit.

### Queued task timeout

*(release-notes-part-005)*

Airflow 2.6.0 consolidates queued-task timeouts under `[scheduler] task_queued_timeout`. Migrate `[kubernetes] worker_pods_pending_timeout` and `[celery] stalled_task_timeout` or `task_adoption_timeout`. While old values are present, Airflow uses the longest configured timeout.

### Task impersonation

*(3.0.0)*

Version 3.0.3 restores task execution with `run_as_user`. From 3.0.6, impersonated tasks no longer inherit the `KRB5CCNAME` environment variable.

### Experimental Java and native task execution

*(3.3.0)*

Workers can route task stubs by queue to `JavaCoordinator` for JVM tasks or `ExecutableCoordinator` for native binaries such as Go executables. Author the DAG in Python and use the language SDK to access Variables, Connections, and XComs through the Execution API.

### Language SDK handler bundles

*(2026-11-apache-airflow-release-notes)*

Replace Java's `jars_root` and Go's `executables_root` coordinator arguments with a bundle registered in `[dag_processor] dag_bundle_config_list`. Set `task_handler_bundle_name` in the coordinator's `kwargs` or omit it to use the task's own DAG bundle.

### Go Edge Worker removed

*(2026-11-apache-airflow-release-notes)*

Airflow 3.4 removes the Go Edge Worker.

## DAG bundles, discovery, and serialized contracts

### DAG file discovery uses glob patterns

*(3.0.0)*

Update regular expressions in existing `.airflowignore` files for the new default glob syntax.

### Pattern precedence in .airflowignore

*(release-notes-part-003)*

Airflow 3.1.1 restores pattern-order precedence in `.airflowignore`. From 3.1.6, negated glob patterns also work in subfolders.

### DagBag file paths and bundle metadata

*(3.2.0)*

`FileLoadStat` now carries nullable `bundle_path` and `bundle_name` fields. Relative file paths no longer start with `/`, so update code that relied on a leading slash to identify a path relative to the DAG folder.

### Git DAG bundle support

*(3.2.0)*

`GitDagBundle` can use repositories with submodules. `GitHook` supports HTTP URL authentication for DAG bundles.

### Provider example DAG bundle names

*(3.3.0)*

Provider example DAGs load in dedicated bundles when `[core] load_examples` is enabled. Update REST `bundle_name` filters to use `apache-airflow-providers-<distribution>-example-dags` for Airflow providers or `<distribution>-example-dags` for third-party providers.

### Removed DAG bundles

*(release-notes-part-002)*

Starting in 3.2.2, removing a bundle from the configuration causes Airflow to mark the DAGs in that bundle stale.

### Bundle ownership across DAG processors

*(release-notes-part-001)*

Each DAG processor leaves bundles owned by other DAG processors active when deactivating its own bundles.

### Versioned DAG serialization contract

*(release-notes-part-003)*

Airflow 3.1.0 versions the serialized DAG contract between the Task SDK and Core. Separately deployed components can upgrade independently within the versions supported by that contract.

## Triggers, deferral, and external jobs

### Trigger code lives outside DAG bundles

*(3.0.0)*

The triggerer does not initialize DAG bundles. Install custom triggers in a package on the triggerer's Python path so it can import them when resuming deferred tasks.

### Starting directly from a trigger

*(3.0.0)*

Version 3.0.4 disables `start_from_trigger` unconditionally. Use ordinary task execution and defer from the task when it needs to wait on a trigger.

*(3.3.0)*

`start_from_trigger` is available again, with rendering support for templated trigger fields.

### Trigger routing by task queue

*(3.2.0)*

Start triggerers with `--queues` to route triggers to specific hosts according to their tasks’ queues. In triggerer HA deployments, `max_trigger_to_select_per_loop` controls how many triggers are selected per loop.

### Triggerer subprocess watchdog

*(release-notes-part-002)*

In 3.2.2, `[triggerer] runner_health_check_threshold` defaults to 30 seconds. When the trigger runner goes silent for longer than that, the parent stops heartbeating so the scheduler can reassign triggers. Set the value to `0` to disable the watchdog.

### Shared-stream trigger restart grace period

*(3.3.0)*

Tune `[triggerer] shared_stream_cohort_grace_period` to reduce missed shared-stream events during triggerer restarts.

### Deferred task failures and retries

*(3.3.1)*

A deferred task whose saved state cannot be resumed now fails. A trigger-emitted `TaskFailedEvent` now honors the task's retries.

### Deferred tasks across SDK versions

*(2026-11-apache-airflow-release-notes)*

Workers running Task SDK 1.1.x or earlier cannot resume deferred tasks with custom class instances in `next_kwargs`. Upgrade those workers to 1.2.0 or later, or pass only built-in values, assets, and asset aliases through defer kwargs and trigger events.

### Resumable external jobs

*(3.3.0)*

`SparkSubmitOperator` uses `ResumableJobMixin` to resume monitoring a submitted job after a worker failure. Set `durable=False` to opt out of resumable execution.

## Images and runtime dependencies

### MySQL client removed from official images

*(3.2.0)*

Install the MySQL client in your derived image if your deployment needs it.

### FIPS builds and image bases

*(3.2.0)*

Use the Docker build argument `PYTHON_LTO` to control Python link-time optimization for FIPS builds.

*(2026-11-apache-airflow-release-notes)*

The production images move to Debian 13 and a hardened Python base, so custom `BASE_IMAGE` values must supply Python and custom APT dependencies may need package names such as `libssl3t64`. Airflow 3.4 still supports `AIRFLOW_IMAGE_FLAVOR=legacy` for Debian 12 builds, and FIPS builds should select a hardened FIPS `BASE_IMAGE` now that `PYTHON_LTO` is removed.

### Graphviz for DAG rendering

*(release-notes-part-005)*

On a fresh 2.8.1 installation, install `apache-airflow[graphviz]` or supply Graphviz separately to use the DAG rendering commands. The Airflow image includes the extra.

### Early gevent monkey patching

*(release-notes-part-005)*

Starting in 2.5.1, set `_AIRFLOW_PATCH_GEVENT=1` in the gevent webserver environment to apply monkey patching early in startup.

## Worker health and task mail

### Worker heartbeat failure budget

*(2026-11-apache-airflow-release-notes)*

`[workers] max_failed_heartbeats` is now the sole failure budget for task heartbeats and defaults to 30, up from 3. At the default 5-second interval, a worker tolerates roughly `5 × max_failed_heartbeats` seconds before terminating a task, so review explicit overrides against `[scheduler] task_instance_heartbeat_timeout`.

### Email notifications run in the DAG processor

*(3.1.0)*

Configure the email backend and any credentials it needs on the DAG processor, which takes over email notifications from the scheduler.

### Custom task alert email backend

*(3.3.1)*

Task alerts from `email_on_failure` and `email_on_retry` use the configured `[email] email_backend`. An unimportable backend now raises an error.

### SMTP provider installation

*(release-notes-part-004)*

Starting in 2.8.3, a standard Airflow installation includes the SMTP provider.

### SMTP helper imports

*(2026-11-apache-airflow-release-notes)*

Import email helpers from `airflow.providers.smtp.utils.emailer` and update mocks to patch that module, with `apache-airflow-providers-smtp>=3.2.0`. Keep `[email] email_backend = airflow.utils.email.send_email_smtp` for Connection-based task mail, because the provider path as an email backend uses `[smtp]` settings.

### SMTP helpers in standalone scripts

*(2026-11-apache-airflow-release-notes)*

When calling SMTP helpers outside Airflow processes, expose the SMTP Connection through an environment variable or secrets backend. Configure the helpers via `airflow.cfg` or environment variables, since runtime calls to `airflow.configuration.conf.set()` do not reach the Task SDK configuration they read.

## Team isolation and administration

### Experimental multi-team deployments

*(3.2.0)*

A single deployment can isolate DAGs, Connections, Variables, pools, and executors by team. Multi-team support is experimental in 3.2.0.

### Team-scoped execution and administration

*(3.3.0)*

Use `--team-name` on pool commands and when starting a triggerer for a specific team, and use `airflow teams sync` to synchronize team definitions. In multi-team mode the scheduler enforces pool ownership, trigger assignment and the XCom Execution API are team-scoped, and task context includes `team_name`.

### Team-scoped environment secrets

*(release-notes-part-001)*

A team-namespaced environment secret resolves only for its own team.
