# Migration and configuration

## Upgrade preparation and metadata access

### Minimum upgrade version

*(3.0-upgrade)*

Upgrade to Airflow 2.7 or later before migrating to 3. Run `airflow dags reserialize` on the 2.x instance and resolve any DAG-processing errors before upgrading.

### Ruff checks for DAG compatibility

*(3.0-upgrade)*

Use Ruff 0.13.1 or newer for the upgrade guide's rules. `AIR301` and `AIR302` flag breaking changes, `AIR311` and `AIR312` flag recommended updates, and `F401` catches unused legacy imports left behind by a rewrite.

```bash
ruff check dags/ --select AIR301,AIR302
ruff check dags/ --select AIR311,AIR312,F401
```

### Ruff fixes for same-name import moves

*(airflow-3-upgrade)*

Ruff marks some Airflow import rewrites as unsafe when the imported name stays the same, such as moving `BaseSensorOperator` to the Task SDK. Enable unsafe fixes to apply those rewrites and review the resulting diff.

```bash
ruff check dags/ --select AIR301 --fix --unsafe-fixes
```

### Standard provider on Airflow 2.x

*(3.0-upgrade)*

Install `apache-airflow-providers-standard` on the 2.x deployment to migrate imports for operators and sensors such as `BashOperator`, `ExternalTaskSensor`, and `FileSensor` before upgrading core.

### Legacy imports in Airflow 3.1

*(airflow-3-upgrade)*

Airflow 3.1 still resolves legacy imports such as `airflow.models.variable.Variable` and `airflow.utils.context.Context` with deprecation warnings. Import both from `airflow.sdk` to prepare for removal of the old paths.

```python
from airflow.sdk import Context, Variable
```

### Custom DAG bundles during a 2.x upgrade

*(3.3.1)*

On startup, the DAG processor uses file paths to try to reassign legacy DAGs that the upgrade migration labeled `dags-folder`. If a DAG still fails to trigger because that bundle is absent, run `airflow dags reserialize` or wait for its next successful parse.

### Legacy DAGs without a bundle name

*(release-notes-part-001)*

During an upgrade from Airflow 2.x to 3.x, Airflow deactivates legacy DAGs whose `bundle_name` is null.

### Metadata access in the DAG processor and triggerer

*(airflow-3-upgrade)*

Worker task code is isolated from Airflow's metadata database sessions and models. DAG author code running in the DAG processor or triggerer can still have direct database access, so account for both processes when deciding which code to trust with metadata access.

### Read-only metadata queries during migration

*(airflow-3-upgrade)*

If the Python client lacks an operation, a task can temporarily query metadata through `PostgresHook` or `MySqlHook` with a separately configured Airflow Connection using read-only credentials. This requires worker access to the database, and the query must be maintained as the metadata schema changes.

```python
from airflow.providers.postgres.hooks.postgres import PostgresHook
from airflow.sdk import task

@task
def list_connection_types():
    hook = PostgresHook(postgres_conn_id="metadata_postgres")
    return hook.get_records("SELECT conn_id, conn_type FROM connection LIMIT 10")
```

## Configuration migration and lookup

### Configuration migration command

*(3.0-upgrade)*

Run `airflow config update` to check the configuration for upgrade changes. Use `--fix` to apply the updates.

```bash
airflow config update
airflow config update --fix
```

### Configuration update filters

*(release-notes-part-001)*

Use `--option` to include specific options or `--ignore-option` to skip them in `airflow config update`. Both filters match options as of Airflow 3.3.1.

### Deprecated configuration defaults stay explicit

*(3.0.0)*

Airflow no longer rewrites values that match deprecated defaults. Run `airflow config lint` to find obsolete configuration keys and set the values your deployment needs explicitly.

### Airflow Helm values

*(3.0-upgrade)*

Move settings under `webserver` to `apiServer` in the Helm chart values and check the nested keys for renames and removals.

### Kubernetes executor configuration

*(release-notes-part-006)*

Move executor settings from `[kubernetes]` to `[kubernetes_executor]`. Configure `KubernetesPodOperator` separately because the renamed section applies only to the executor.

### Scheduler parsing cleanup interval

*(release-notes-part-006)*

Set `[scheduler] parsing_cleanup_interval` in place of `deactivate_stale_dags_interval`. The old name still works with a deprecation warning and is scheduled for removal in Airflow 3.

### API server configuration

*(3.0.0)*

Move `workers` and `access_logfile` from `[webserver]` to `[api]`. Move `web_server_host`, `web_server_port`, `web_server_worker_timeout`, `web_server_ssl_cert`, and `web_server_ssl_key` there as `host`, `port`, `worker_timeout`, `ssl_cert`, and `ssl_key`. In 3.0.2, `secret_key` also moves to `[api]`.

### API server settings

*(3.1.0)*

Move `log_fetch_timeout_sec`, `hide_paused_dags_by_default`, `page_size`, `default_wrap`, `require_confirmation_dag_change`, and `auto_refresh_interval` from `[webserver]` to `[api]`. Remove `[webserver] instance_name_has_markup` and `warn_deployment_exposure`.

### DAG processor configuration

*(3.0.0)*

Move `dag_file_processor_timeout` from `[core]` and `parsing_processes`, `file_parsing_sort_mode`, `max_callbacks_per_loop`, `min_file_process_interval`, `stale_dag_threshold`, and `print_stats_interval` from `[scheduler]` to `[dag_processor]`. Remove the old `[scheduler] processor_poll_interval` and `[logging]` options `dag_processor_manager_log_location`, `dag_processor_manager_log_stdout`, and `log_processor_filename_template`.

### Removed scheduler and webserver settings

*(release-notes-part-004)*

Remove `[scheduler] use_job_schedule` and `use_local_tz` when upgrading to Airflow 3.0. The API server also drops the old `[webserver]` settings `allow_raw_html_descriptions`, `cookie_samesite`, `error_logfile`, `access_logformat`, and `web_server_master_timeout`.

### Removed stale-DAG setting

*(release-notes-part-003)*

Remove `dag_stale_not_seen_duration` from Airflow 3.1.0 configurations. The option has been removed.

### API fallback page limit

*(3.2.0)*

Use `[api] fallback_page_limit` in place of the deprecated `[api] page_size`.

### Programmatic configuration keys

*(release-notes-part-005)*

In 2.7.1, `conf.set()` lowercases section and key names just as `conf.get()` does. `conf.get()` now requires both names to be strings, so use `conf.get("section", "123")` for a numeric-looking key.

### Task SDK configuration file

*(release-notes-part-002)*

From 3.2.1, the Task SDK reads the configuration file selected by `AIRFLOW_CONFIG`. Component environments that set this variable now also affect the SDK.

### Execution API URL configuration alias

*(release-notes-part-002)*

Airflow 3.3.0 restores `[core] execution_api_server_url` as a deprecated alias for `[workers] execution_api_server_url`.

## Python, database, and dependency compatibility

### Python minimum

*(2026-11-apache-airflow-release-notes)*

Airflow 3.4, the Task SDK, and `airflowctl` require Python 3.11 or later.

### Python and PostgreSQL driver support

*(3.1.0)*

Airflow 3.1 supports Python 3.10 through 3.13. Upgrade any Python 3.9 environments before upgrading Airflow. PostgreSQL deployments can use the `psycopg` 3 driver.

### Python 3.14 support

*(3.2.0)*

Airflow 3.2.0 adds support for Python 3.14.

### Python support in Airflow 2.11

*(release-notes-part-004)*

Airflow 2.11.0 drops Python 3.8, and 2.11.1 drops Python 3.9. Move deployments using Python 3.9 to Python 3.10, 3.11, or 3.12 before installing 2.11.1.

### Python support in Airflow 2.6 and 2.7

*(release-notes-part-005)*

Airflow 2.6.2 adds Python 3.11 support. Airflow 2.7.0 drops Python 3.7 and supports Python 3.8 through 3.11.

### PostgreSQL support

*(release-notes-part-006)*

PostgreSQL 15 is supported, and support for PostgreSQL 10 has been dropped.

### PostgreSQL metadata driver

*(2026-11-apache-airflow-release-notes)*

Airflow defaults to psycopg 3, rewrites bare or legacy PostgreSQL metadata URLs to `postgresql+psycopg://`, and derives a `postgresql+psycopg_async://` async URL when psycopg is installed. Airflow sets `prepare_threshold = None` by default for transaction-mode PgBouncer, and deployments that retain psycopg2 or asyncpg should install `apache-airflow-providers-postgres[psycopg2]` or `apache-airflow-providers-postgres[asyncpg]` and configure the driver explicitly.

### Migration from a SQL Server metadata database

*(release-notes-part-004)*

SQL Server metadata deployments must migrate to a supported database before upgrading to 2.9.0. The `airflow-mssql-migration` script can help migrate the metadata. DAGs can continue to access SQL Server through the provider's hooks and operators.

### Celery provider compatibility

*(release-notes-part-004)*

Airflow 2.11.2 excludes Celery provider 3.17.0 because that provider release breaks Airflow 2.11.

### GitPython is no longer a core dependency

*(3.0.0)*

From 3.0.1, declare GitPython separately if your DAGs import it directly.

### Core dependency changes

*(3.2.0)*

Airflow requires SQLAlchemy 2.0 with a minimum of `sqlalchemy[asyncio]>=2.0.48`. Core no longer installs PyOpenSSL, so declare it explicitly if your code imports it.

### API server dependency minimums

*(release-notes-part-002)*

Airflow 3.2.2 requires `starlette>=1.0.1` and `cadwyn>=6.1.1`. Update any lower dependency pins when upgrading.

### API server dependencies

*(2026-11-apache-airflow-release-notes)*

Core now requires `httpx2`, and the Cadwyn minimum is 8.1 for compatibility with FastAPI 0.137 and later.

### Installation constraints omit development dependencies

*(release-notes-part-003)*

Airflow 3.1.0's release constraint file omits development dependencies. Pin development tools separately if your environment needs reproducible versions.

### Airflow package extras

*(release-notes-part-005)*

In 2.8.1, use hyphens in extra names such as `dbt-core` and `all-dbs`. The released package omits `devel`, `devel-*`, `doc`, and `docs-gen`. Install an editable source checkout to use these extras, for example `pip install -e '.[devel]'`.

## Database initialization and downgrade

### Database initialization via migration files

*(3.2.0)*

`airflow db init --use-migration-files` is available again for initialization through migration files.

### Database downgrade to 2.11

*(3.0.0)*

Database downgrade from Airflow 3.x to 2.11 was added in 3.0.5. The 3.0.5 release was yanked.

### MySQL XCom downgrade limit

*(release-notes-part-004)*

Airflow 2.9.0 migrates the MySQL XCom `value` column from `BLOB` to `LONGBLOB`. Before downgrading past migration `b4078ac230a1`, remove any XCom rows whose values exceed 65,535 bytes.

### XCom downgrade recovery

*(2026-11-apache-airflow-release-notes)*

Downgrading below 3.4 copies new rows from `xcom_v2` back to the old table and stops if it cannot map them safely. Back up MySQL before downgrading because a DDL failure can leave a partly downgraded schema, and if the migration stops on unmappable data, fix it and retry or run `airflow db migrate` to return to 3.4.
