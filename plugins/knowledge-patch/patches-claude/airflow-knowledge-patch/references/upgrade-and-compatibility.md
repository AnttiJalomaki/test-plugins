# Upgrade and Compatibility

## Migration procedure and import checks

### Minimum upgrade version (3.0-upgrade)

Upgrade to Airflow 2.7 or later before migrating to 3. Run `airflow dags reserialize` on the 2.x instance and resolve any DAG-processing errors before upgrading.

### Ruff checks for DAG compatibility (3.0-upgrade)

Use Ruff 0.13.1 or newer for the upgrade guide's rules. `AIR301` and `AIR302` flag breaking changes, `AIR311` and `AIR312` flag recommended updates, and `F401` catches unused legacy imports left behind by a rewrite.

```bash
ruff check dags/ --select AIR301,AIR302
ruff check dags/ --select AIR311,AIR312,F401
```

### Ruff fixes for same-name import moves (airflow-3-upgrade)

Ruff marks some Airflow import rewrites as unsafe when the imported name stays the same, such as moving `BaseSensorOperator` to the Task SDK. Enable unsafe fixes to apply those rewrites and review the resulting diff.

```bash
ruff check dags/ --select AIR301 --fix --unsafe-fixes
```

### Standard provider on Airflow 2.x (3.0-upgrade)

Install `apache-airflow-providers-standard` on the 2.x deployment to migrate imports for operators and sensors such as `BashOperator`, `ExternalTaskSensor`, and `FileSensor` before upgrading core.

### Legacy imports in Airflow 3.1 (airflow-3-upgrade)

Airflow 3.1 still resolves legacy imports such as `airflow.models.variable.Variable` and `airflow.utils.context.Context` with deprecation warnings. Import both from `airflow.sdk` to prepare for removal of the old paths.

```python
from airflow.sdk import Context, Variable
```

### Configuration migration command (3.0-upgrade)

Run `airflow config update` to check the configuration for upgrade changes. Use `--fix` to apply the updates.

```bash
airflow config update
airflow config update --fix
```

### Configuration update filters (release-notes-part-001)

Use `--option` to include specific options or `--ignore-option` to skip them in `airflow config update`. Both filters match options as of Airflow 3.3.1.

### Deprecated configuration defaults stay explicit (3.0.0)

Airflow no longer rewrites values that match deprecated defaults. Run `airflow config lint` to find obsolete configuration keys and set the values your deployment needs explicitly.

### Airflow Helm values (3.0-upgrade)

Move settings under `webserver` to `apiServer` in the Helm chart values and check the nested keys for renames and removals.

### Separate DAG processor (3.0-upgrade)

When launching Airflow components individually, start `airflow dag-processor` as its own process even in local development. Use `airflow api-server` in place of `airflow webserver`.

### SQLite with LocalExecutor (3.0-upgrade)

Airflow 3 removes SequentialExecutor. Use LocalExecutor with SQLite for local development.

### DAG selection in CLI scripts (3.0-upgrade)

Airflow 3 replaces the `--subdir` (`-S`) option on DAG commands with DAG bundles.

### CLI migrations (3.0.0)

Use `airflowctl` for remote operations such as triggering DAGs and managing Connections. Replace `--ignore-depends-on-past` with `--depends-on-past ignore`, pass the DAG ID positionally to `airflow dags list-runs`, and replace `airflow tasks list --tree` with `airflow dags show`. Use `airflow db migrate` to initialize or upgrade the database and `airflow connections create-default-connections` to populate default Connections.

## Public interfaces and import migrations

### Task SDK imports for extensions (3.0-upgrade)

Move imports of `BaseNotifier`, `BaseOperatorLink`, and `ParamsDict` to `airflow.sdk`, and move imports under `airflow.io` to `airflow.sdk.io`.

```python
from airflow.sdk import BaseNotifier, BaseOperatorLink, ParamsDict
```

### Operator extension compatibility (3.0-upgrade)

Extend `airflow.sdk.BaseOperator` or `airflow.sdk.BaseSensorOperator` for a public base class. Airflow applies semantic versioning to concrete operators' parameters and behavior and may change their methods between releases.

### SDK imports for dependency labels (public-interface)

Import `Label` and `EdgeModifier` from the Task SDK when adding labels or defining custom edge modifiers for task dependencies.

```python
from airflow.sdk import EdgeModifier, Label
```

### SDK import for DAG parsing context (public-interface)

Import `get_parsing_context` from the Task SDK in dynamic DAG factories that inspect the current parsing context.

```python
from airflow.sdk import get_parsing_context
```

### Task SDK task-group helpers (3.1.0)

Remove imports of `get_task_group_children_getter` and `task_group_to_dict` from `airflow.sdk.definitions.taskgroup`. Both helpers are now internal to the server API.

### Task exceptions move into the Task SDK (3.2.0)

Import task-facing exceptions such as `AirflowSkipException` and `TaskDeferred` from `airflow.sdk.exceptions`. The old `airflow.exceptions` imports emit `DeprecatedImportWarning`, and providers spanning Airflow versions can use `airflow.providers.common.compat.sdk`.

### Serialization imports move into the Task SDK (3.2.0)

Use `from airflow.sdk.serde import deserialize, serialize` and import individual serializer modules through `airflow.sdk.serde.serializers`. The old `airflow.serialization.serde` and `airflow.serialization.serializers` paths warn and are scheduled for removal in Airflow 4.

### Legacy modules removed (3.2.0)

Imports from `airflow.datasets`, `airflow.timetables.datasets`, and `airflow.utils.dag_parsing_context` must be migrated because these modules were removed.

### Top-level Dataset alias removed (2026-11-apache-airflow-release-notes)

Replace `from airflow import Dataset` with `from airflow.sdk import Asset`.

### ORM TaskInstance methods removed (3.2.0)

Update extensions that call `TaskInstance.run()`, `render_templates()`, or `get_template_context()` on the core ORM class. These methods have been removed.

### Import extension classes directly (3.0.0)

Remove operator, sensor, hook, and executor registrations from `AirflowPlugin` classes. Import the extension from its own package, for example `from my_plugin import MyHook` for a hook formerly exposed under `airflow.hooks.my_plugin`.

### Compatibility of executor subclasses (public-interface)

Build custom executors against `BaseExecutor`. If you need to modify a shipped executor, keep a copy of its implementation in your project since classes such as `KubernetesExecutor` and `LocalExecutor` can change in minor or patch releases.

### Compatibility of auth manager subclasses (public-interface)

Subclasses of concrete auth managers such as `FabAuthManager` can break when Airflow changes those implementations.

### Subclassing secrets backends (public-interface)

Concrete secrets backend implementations are public and can be subclassed. Implement a new Connection or Variable lookup backend by deriving from `airflow.secrets.base_secrets.BaseSecretsBackend`.

### Versioned DAG serialization contract (release-notes-part-003)

Airflow 3.1.0 versions the serialized DAG contract between the Task SDK and Core. Separately deployed components can upgrade independently within the versions supported by that contract.

## Metadata access boundaries

### Task-context replacements for metadata queries (3.0-upgrade)

Replace task-side ORM queries with methods such as `get_dr_count`, `get_dagrun_state`, or `get_task_states` on the runtime task instance. `airflow.sdk.types.DagRunProtocol` describes the run object available through the task context.

```python
from airflow.sdk import get_current_context, task

@task
def read_run_state():
    context = get_current_context()
    ti = context["ti"]
    return ti.get_dagrun_state(dag_id=ti.dag_id, run_id=context["dag_run"].run_id)
```

### Metadata REST API and client (3.0-upgrade)

Migrate callers of `/api/v1` to `/api/v2`. For metadata operations outside the task context, install `apache-airflow-client` to call the REST API from Python and obtain an access token from `/auth/token`.

### Metadata access in the DAG processor and triggerer (airflow-3-upgrade)

Worker task code is isolated from Airflow's metadata database sessions and models. DAG author code running in the DAG processor or triggerer can still have direct database access, so account for both processes when deciding which code to trust with metadata access.

### Read-only metadata queries during migration (airflow-3-upgrade)

If the Python client lacks an operation, a task can temporarily query metadata through `PostgresHook` or `MySqlHook` with a separately configured Airflow Connection using read-only credentials. This requires worker access to the database, and the query must be maintained as the metadata schema changes.

```python
from airflow.providers.postgres.hooks.postgres import PostgresHook
from airflow.sdk import task

@task
def list_connection_types():
    hook = PostgresHook(postgres_conn_id="metadata_postgres")
    return hook.get_records("SELECT conn_id, conn_type FROM connection LIMIT 10")
```

## Runtime and dependency compatibility

### Python minimum (2026-11-apache-airflow-release-notes)

Airflow 3.4, the Task SDK, and `airflowctl` require Python 3.11 or later.

### Python 3.14 support (3.2.0)

Airflow 3.2.0 adds support for Python 3.14.

### Python and PostgreSQL driver support (3.1.0)

Airflow 3.1 supports Python 3.10 through 3.13. Upgrade any Python 3.9 environments before upgrading Airflow. PostgreSQL deployments can use the `psycopg` 3 driver.

### Python support in Airflow 2.11 (release-notes-part-004)

Airflow 2.11.0 drops Python 3.8, and 2.11.1 drops Python 3.9. Move deployments using Python 3.9 to Python 3.10, 3.11, or 3.12 before installing 2.11.1.

### Python support in Airflow 2.6 and 2.7 (release-notes-part-005)

Airflow 2.6.2 adds Python 3.11 support. Airflow 2.7.0 drops Python 3.7 and supports Python 3.8 through 3.11.

### PostgreSQL support (release-notes-part-006)

PostgreSQL 15 is supported, and support for PostgreSQL 10 has been dropped.

### Migration from a SQL Server metadata database (release-notes-part-004)

SQL Server metadata deployments must migrate to a supported database before upgrading to 2.9.0. The `airflow-mssql-migration` script can help migrate the metadata. DAGs can continue to access SQL Server through the provider's hooks and operators.

### PostgreSQL metadata driver (2026-11-apache-airflow-release-notes)

Airflow defaults to psycopg 3, rewrites bare or legacy PostgreSQL metadata URLs to `postgresql+psycopg://`, and derives a `postgresql+psycopg_async://` async URL when psycopg is installed. Airflow sets `prepare_threshold = None` by default for transaction-mode PgBouncer, and deployments that retain psycopg2 or asyncpg should install `apache-airflow-providers-postgres[psycopg2]` or `apache-airflow-providers-postgres[asyncpg]` and configure the driver explicitly.

### API server dependencies (2026-11-apache-airflow-release-notes)

Core now requires `httpx2`, and the Cadwyn minimum is 8.1 for compatibility with FastAPI 0.137 and later.

### API server dependency minimums (release-notes-part-002)

Airflow 3.2.2 requires `starlette>=1.0.1` and `cadwyn>=6.1.1`. Update any lower dependency pins when upgrading.

### Core dependency changes (3.2.0)

Airflow requires SQLAlchemy 2.0 with a minimum of `sqlalchemy[asyncio]>=2.0.48`. Core no longer installs PyOpenSSL, so declare it explicitly if your code imports it.

### GitPython is no longer a core dependency (3.0.0)

From 3.0.1, declare GitPython separately if your DAGs import it directly.

### Installation constraints omit development dependencies (release-notes-part-003)

Airflow 3.1.0's release constraint file omits development dependencies. Pin development tools separately if your environment needs reproducible versions.

### Airflow package extras (release-notes-part-005)

In 2.8.1, use hyphens in extra names such as `dbt-core` and `all-dbs`. The released package omits `devel`, `devel-*`, `doc`, and `docs-gen`. Install an editable source checkout to use these extras, for example `pip install -e '.[devel]'`.

### Pendulum 3 and timestamp strings (release-notes-part-005)

Airflow 2.8.1 targets Pendulum 3 while still supporting 2.1.2. Use `value.isoformat()` when DAG code requires a `T` separator, since Pendulum 3's default datetime string uses a space.

### Celery provider compatibility (release-notes-part-004)

Airflow 2.11.2 excludes Celery provider 3.17.0 because that provider release breaks Airflow 2.11.

### Executor provider installs (release-notes-part-005)

On 2.7.0, install `apache-airflow-providers-celery>=3.3.0` for Celery executors, `apache-airflow-providers-cncf-kubernetes>=7.4.0` for Kubernetes executors, or `apache-airflow-providers-daskexecutor` for Dask. The full reference image for 2.7.0 includes these providers.

### SMTP provider installation (release-notes-part-004)

Starting in 2.8.3, a standard Airflow installation includes the SMTP provider.

### Hive template macros (release-notes-part-005)

Starting in 2.6.0, install the Apache Hive provider at a version newer than 5.1.0 to use `hive.max_partition` and `hive.closest_ds_partition` in templates.

### Go Edge Worker removed (2026-11-apache-airflow-release-notes)

Airflow 3.4 removes the Go Edge Worker.

## Images and build dependencies

### Image base and build arguments (2026-11-apache-airflow-release-notes)

The production images move to Debian 13 and a hardened Python base, so custom `BASE_IMAGE` values must supply Python and custom APT dependencies may need package names such as `libssl3t64`. Airflow 3.4 still supports `AIRFLOW_IMAGE_FLAVOR=legacy` for Debian 12 builds, and FIPS builds should select a hardened FIPS `BASE_IMAGE` now that `PYTHON_LTO` is removed.

### FIPS image builds (3.2.0)

Use the Docker build argument `PYTHON_LTO` to control Python link-time optimization for FIPS builds.

### MySQL client removed from official images (3.2.0)

Install the MySQL client in your derived image if your deployment needs it.

### Graphviz for DAG rendering (release-notes-part-005)

On a fresh 2.8.1 installation, install `apache-airflow[graphviz]` or supply Graphviz separately to use the DAG rendering commands. The Airflow image includes the extra.

## Database migrations and downgrade constraints

### XCom downgrade recovery (2026-11-apache-airflow-release-notes)

Downgrading below 3.4 copies new rows from `xcom_v2` back to the old table and stops if it cannot map them safely. Back up MySQL before downgrading because a DDL failure can leave a partly downgraded schema, and if the migration stops on unmappable data, fix it and retry or run `airflow db migrate` to return to 3.4.

### MySQL XCom downgrade limit (release-notes-part-004)

Airflow 2.9.0 migrates the MySQL XCom `value` column from `BLOB` to `LONGBLOB`. Before downgrading past migration `b4078ac230a1`, remove any XCom rows whose values exceed 65,535 bytes.

### Database downgrade to 2.11 (3.0.0)

Database downgrade from Airflow 3.x to 2.11 was added in 3.0.5. The 3.0.5 release was yanked.

### Database initialization via migration files (3.2.0)

`airflow db init --use-migration-files` is available again for initialization through migration files.

## DAG bundle migration and ownership

### Custom DAG bundles during a 2.x upgrade (3.3.1)

On startup, the DAG processor uses file paths to try to reassign legacy DAGs that the upgrade migration labeled `dags-folder`. If a DAG still fails to trigger because that bundle is absent, run `airflow dags reserialize` or wait for its next successful parse.

### Legacy DAGs without a bundle name (release-notes-part-001)

During an upgrade from Airflow 2.x to 3.x, Airflow deactivates legacy DAGs whose `bundle_name` is null.

### Removed DAG bundles (release-notes-part-002)

Starting in 3.2.2, removing a bundle from the configuration causes Airflow to mark the DAGs in that bundle stale.

### Bundle ownership across DAG processors (release-notes-part-001)

Each DAG processor leaves bundles owned by other DAG processors active when deactivating its own bundles.

### Provider example DAG bundle names (3.3.0)

Provider example DAGs load in dedicated bundles when `[core] load_examples` is enabled. Update REST `bundle_name` filters to use `apache-airflow-providers-<distribution>-example-dags` for Airflow providers or `<distribution>-example-dags` for third-party providers.

### Git DAG bundle support (3.2.0)

`GitDagBundle` can use repositories with submodules. `GitHook` supports HTTP URL authentication for DAG bundles.

### DagBag file paths and bundle metadata (3.2.0)

`FileLoadStat` now carries nullable `bundle_path` and `bundle_name` fields. Relative file paths no longer start with `/`, so update code that relied on a leading slash to identify a path relative to the DAG folder.
