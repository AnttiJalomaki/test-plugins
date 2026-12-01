# Components and CLI

## Project installation and scaffolding

### Installing dg per project

*Attribution: 1.10.0.*

From 1.10.18, add `dagster-dg-cli` to each existing project's dependencies. Remove the former global installation with `uv tool uninstall dagster-dg` or `pip uninstall dagster-dg`, according to how it was installed.

### Project and workspace creation

*Attribution: 1.10.0.*

From 1.10.18, use `create-dagster` for project and workspace scaffolding. From 1.10.19, both commands require a path argument.

```sh
uvx create-dagster project my-project
uvx create-dagster workspace my-workspace
```

### Project CLI migrations

*Attribution: 1.12.0.*

From 1.12.6, use `create-dagster` in place of the removed `dagster project` commands. From 1.12.7, use `dg utils integrations` in place of `dg docs integrations`.

### Integration-listing command removed

*Attribution: 1.13.0.*

The `dg utils integrations` command was removed in 1.13.2.

### Installing scaffolded example projects

*Attribution: 2026-09-dagster-io-dagster-release-notes.*

From 1.13.23, `dagster project from-example` creates a component-layout project. Run `uv sync` in the generated project to install it outside the Dagster repository.

### CLI help with Typer 0.26

*Attribution: 2026-11-dagster-io-dagster-release-notes.*

From 1.13.29, `dg --help` lists commands and options with `typer` 0.26 or later installed.

## Configuration and Python environments

### dg configuration files and Python environments

*Attribution: 1.10.0.*

Place project or workspace settings under `tool.dg` in `pyproject.toml`, or at the root of `dg.toml`. From 1.10.12, Unix user settings live at `$XDG_CONFIG_HOME/dg.toml` (default `~/.config/dg.toml`), and the scaffolded project environment defaults to `{active = true}`, using the active Python environment.

```toml
# pyproject.toml
[tool.dg.project]
python_environment = { uv_managed = true }
```

### Active virtual environment

*Attribution: 1.12.0.*

From 1.12.3, supported `dg` commands take `--use-active-venv` to use the active virtual environment for that invocation.

### Project Python executable in .env files

*Attribution: 1.13.0.*

From 1.13.9, `dg` accepts dotenv syntax when reading `DG_PROJECT_PYTHON_EXECUTABLE` from a project's `.env`, including `export`, quoted values, and trailing comments.

### Date-like YAML values

*Attribution: 1.13.0.*

From 1.13.9, date-like YAML config values such as `2021-10-30` arrive as strings. Convert them explicitly in code that needs a date or datetime.

### YAML filename extensions

*Attribution: 2026-09-dagster-io-dagster-release-notes.*

From 1.13.23, component definitions can use `defs.yml`, and instance and workspace files can use `dagster.yml` and `workspace.yml`. If both extensions exist for a file, Dagster loads the `.yaml` version.

## Component discovery, imports, and instances

### Component package and imports

*Attribution: 1.10.0.*

The standalone `dagster-components` package was folded into `dagster`. Import from `dagster.components` or use the top-level exports added in 1.10.18, and import the integration components from `dagster_dbt.DbtProjectComponent` and `dagster_sling.SlingReplicationCollectionComponent`.

### Component discovery

*Attribution: 1.10.0.*

From 1.10.19, shared libraries register modules with the `dagster_dg_cli.registry_modules` entry-point group. A project's own components can live anywhere in its module hierarchy and use `project.registry_modules`, which accepts patterns such as `"my_project.components.*"` from 1.10.20.

### Component files and definitions loading

*Attribution: 1.10.0.*

From 1.10.18, use `defs.yaml` for a YAML component instance. In 1.10.21, replace `load_defs` with `load_from_defs_folder` and pass a path to the folder.

### Multiple definitions and instances in Python

*Attribution: 1.10.0.*

Use `@component_instance` in place of `@component` to define multiple instances in a file. From 1.10.19, multiple `@definitions` functions in one module under the `defs` hierarchy are merged into the project.

### Folder-level customization and partitions

*Attribution: 1.10.0.*

`DefsFolderComponent` replaces `DefsModuleComponent` and applies asset attributes at or below its folder in the `defs/` hierarchy. From 1.10.21, component asset customization can set `partitions_def`, including weekly and arbitrary time-window definitions.

### Code location component inventory

*Attribution: 1.13.16.*

A code location's **Components** tab now lists every component instance in that location, including instances managed outside the app.

## Component loading and template scope

### Building definitions from components

*Attribution: 1.11.0.*

Use `build_defs_for_component` to build definitions from a component instance outside a `defs` folder. From 1.11.3, use `load_component_at_path` to reference another component in the same project from YAML or `build_defs_at_path` to build its definitions.

```yaml
type: dagster.PythonScriptComponent
attributes:
  execution:
    path: my_script.py
  assets:
    - key: customers_export
      deps:
        - "{{ load_component_at_path('dbt_ingest').asset_key_for_model('customers') }}"
```

### Component loading methods

*Attribution: 1.12.0.*

From 1.12.3, use `ComponentLoadContext.build_defs` and `ComponentLoadContext.load_component` in place of `build_defs_at_path` and `load_component_at_path`.

### Removed component loading aliases

*Attribution: 1.13-upgrade.*

`ComponentLoadContext.load_component_at_path` and `ComponentLoadContext.build_defs_at_path` were removed in 1.13.

### Source-relative paths in components

*Attribution: 1.10.0.*

From 1.10.14, component loading preserves the process working directory, so use `context.resolve_source_relative_path("config.yaml")` for files alongside the component. `ComponentLoadContext` is frozen from 1.10.21.

### Context-aware component templates

*Attribution: 1.11.0.*

Use `@template_var` to make values or helpers available in component YAML. From 1.11.5, static template helpers on a class can accept a `ComponentLoadContext` argument.

### Component template scope

*Attribution: 1.12.0.*

From 1.12.3, templates can access `context.project_root`, `context.build_defs(...)`, `context.load_component(...)`, and the automation condition and partition definition constructors under `dg`. From 1.12.7, use `dg.FreshnessPolicy`, `datetime.datetime`, and `datetime.timedelta` in templates.

```yaml
partitions_def: "{{ dg.DailyPartitionsDefinition('2025-01-01') }}"
automation_condition: "{{ dg.AutomationCondition.on_missing() & dg.AutomationCondition.in_latest_time_window() }}"
```

### Required environment variables in component YAML

*Attribution: 1.10.0.*

From 1.10.20, the YAML `env` helper errors for an unset variable. Supply a fallback as a second argument when the variable is optional.

```yaml
value: "{{ env('MY_ENV_VAR', 'default') }}"
```

## Schemas, scaffolding, and persisted state

### Component schemas and scaffold requests

*Attribution: 1.10.0.*

Use `Resolvable` to derive a YAML model from class annotations, or override `Component.get_model_cls` to customize the model exposed by a component. From 1.10.15, custom `Scaffolder.scaffold` implementations read the parameter object from `ScaffoldRequest.params`.

### Mapping fields in component schemas

*Attribution: 1.11.0.*

From 1.11.9, subclasses of `Resolved` support fields annotated as `dict[str, T]`.

### State-backed components

*Attribution: 1.12.0.*

Subclass `StateBackedComponent` to persist state separately from YAML or Python configuration. It supports local state, versioned storage, or code-server snapshots, and is now the base for `AirbyteWorkspaceComponent`, `FivetranAccountComponent`, `PowerBIWorkspaceComponent`, `AirflowInstanceComponent`, and `DbtProjectComponent`.

### Local state for integration components

*Attribution: 1.13.0.*

From 1.13.1, state-backed integration components default to `LOCAL_FILESYSTEM` storage for their persisted metadata. This changes the default state source for integrations that previously used `legacy_code_server_snapshots`.

## Inspecting and validating projects

### dg command changes

*Attribution: 1.10.0.*

Use `dg scaffold component` for a component class and `dg scaffold defs <scaffolder>` for definitions or an instance. Use `dg list component` for component types, `dg list registry-modules` for registered modules from 1.10.19, and `dg list env` or `dg plus pull env` for environment management.

### dg project scope

*Attribution: 1.10.0.*

From 1.10.19, running `dg check defs` or `dg dev` from a workspace's project directory targets that project. Use `dg list defs --assets <selection>` to filter assets or `dg list defs --path <path>` to limit the displayed definition files.

### Component CLI inspection and validation

*Attribution: 1.11.0.*

Use `dg list component-tree` from 1.11.3 to inspect a project's component hierarchy and `dg check toml` from 1.11.8 to validate TOML files. From 1.11.7, `dg check yaml` validates `requirements.env` only when explicitly requested.

### Definition queries from the CLI

*Attribution: 1.12.0.*

Use `dg api schedule list` and `dg api schedule get` from 1.12.2. From 1.12.22, use `dg api job list` or `dg api job get` for job metadata, and use `dg api asset-check list`, `dg api asset-check get-executions`, and `dg api asset get-partition-status` for check and partition status queries.

### Launching runs through dg

*Attribution: 1.13.0.*

From 1.13.6, use `dg api run launch` to launch a run through the Dagster+ API.

## Deployment and environment commands

### Deployment scaffolding

*Attribution: 1.12.0.*

Use `dg scaffold build-artifacts` to generate container build and deployment files and `dg scaffold github-actions` to generate a workflow with Serverless or Hybrid detection and guided secret setup. Generated workflows include component state refresh from 1.12.1, and `dg plus deploy configure` prepares existing projects for deployment from 1.12.2, with GitLab workflows from 1.12.4.

### Runner image for scaffolded GitHub Actions workflows

*Attribution: 2026-11-dagster-io-dagster-release-notes.*

From 1.13.31, `dg plus deploy configure` and `dg scaffold github-actions` generate GitHub Actions workflows that run on `ubuntu-24.04`.

### Deployment CLI migrations

*Attribution: 1.12.0.*

Use `dg plus deploy start` in place of the deprecated `dagster-cloud ci check` to validate configuration during deployment initialization. From 1.12.9, EU users can run `dg plus login --region eu`.

### Deployment metadata in project configuration

*Attribution: 1.12.0.*

From 1.12.22, `dg plus deploy` copies the project's `agent_queue` and `image` settings from `pyproject.toml` into the generated `dagster_cloud.yaml`.

```toml
[tool.dg.project]
agent_queue = "analytics"
image = "registry.example.com/analytics:1.0"
```

### Deployment CLI configuration

*Attribution: 1.12.0.*

From 1.12.19, `dg plus config view` shows the current CLI configuration. `dg plus pull env` now merges pulled secrets into the local `.env` and preserves local variables that are absent from the deployment.

### Selecting a deployment for environment commands

*Attribution: 2026-10-dagster-io-dagster-release-notes.*

From 1.13.26, `dg list envs`, `dg plus create env`, and `dg plus pull env` accept `--deployment` or `DAGSTER_CLOUD_DEPLOYMENT` to target a specific deployment.

```sh
dg list envs --deployment staging
```

## MCP access

### dg MCP server

*Attribution: 1.11.0.*

From 1.11.5, use the `dg mcp` command group to expose CLI capabilities to MCP clients. From 1.11.11, install `dagster-dg-cli[ai]` to include the optional MCP and AI dependencies.

### Dagster+ MCP run launch arguments

*Attribution: 2026-09-dagster-io-dagster-release-notes.*

From 1.13.22, callers of `launch_job_run` and `launch_asset_run` can omit the code location and repository name. Dagster+ looks up both from the job being launched.

### Schedules, sensors, and partitions over MCP

*Attribution: 2026-11-dagster-io-dagster-release-notes.*

From 1.13.30, the Dagster+ MCP server can read schedules, sensors, and their ticks, and start or stop schedules and sensors. It also provides tools for asset partitions, including adding and deleting dynamic partitions.

### Dagster+ MCP setup for the EU region

*Attribution: 2026-11-dagster-io-dagster-release-notes.*

From 1.13.31, the `dagster` plugin ignores `DAGSTER_CLOUD_MCP_URL`. EU organizations must register the EU MCP endpoint directly to avoid authentication failures against the default US server.

```sh
claude mcp add --transport http dagster-plus https://mcp.agent.eu.dagster.cloud/mcp
```
