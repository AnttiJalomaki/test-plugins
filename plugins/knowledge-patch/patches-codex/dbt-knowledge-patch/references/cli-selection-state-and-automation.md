# CLI, Selection, State, and Automation

## Select and inspect resources

### CLI option deprecations (`1.10`)

Replace the deprecated model selection aliases `--models`, `--model`, and `-m` with `--select`. The `--output` and `-o` options for `dbt source freshness` are also deprecated.

### Test selection (`1.9`)

Use `dbt test --select unit_test:order_totals` to select a unit test by name. `dbt test` also accepts `--resource-type` and `--exclude-resource-type`, such as `dbt test --resource-type unit_test`.

### Named selectors in selection expressions (`1.12`)

Use `selector:<name>` to compose a named selector with other selection methods. For example, `dbt build --select 'selector:nightly,tag:critical'` intersects the `nightly` selector with the `critical` tag.

### Wildcard selection across model folders (`2026-10-dbt-labs-dbt-release-notes`)

In Core 1.11.16 and 1.12.6, a bare wildcard selector matches models at any subfolder depth. For example, `dbt run --select 'f_*'` selects models whose names start with `f_`, including nested models.

### Nested keys in JSON list output (`1.11`)

Use dot-separated paths in `--output-keys` to include specific nested fields in `dbt ls` JSON output.

```sh
dbt ls --resource-type model --output json --output-keys name config.materialized
```

### Direct model lineage (`1.12`)

Read `direct_parents` from model records in `dbt ls --resource-type model --output json` to get the nearest public ancestors as graph edges. The field is available in the runtime and CLI output only.

### Selection in show and compile output (`1.12.0`)

`dbt show` and `dbt compile` emit node events for the resolved selection, including graph expressions such as `+orders` and method expressions such as `tag:nightly`. Consumers can read the matching `ShowNode` or `CompiledNode` events for those selections.

## Execute inline SQL and operations

### Machine-readable quiet output (`1.9`)

Quiet mode provides parseable text and JSON for `dbt show` and `dbt compile`. For example, `dbt --quiet show --inline "select 1 as id" --output json` produces JSON suitable for a script to consume.

### Direct inline SQL and row limits (`1.9.0`, `1.10.0`)

The `--inline-direct` option on `dbt show` requests direct execution of inline SQL, bypassing the preview query wrapper.

Use `dbt show --inline "select 1 as id" --inline-direct --limit -1` to execute inline SQL without a row limit.

### Quiet inline compilation (`2026-09-dbt-labs-dbt-release-notes`)

In dbt 2.0.0, `dbt --quiet compile --inline 'select 1 as id'` still prints the compiled SQL, so scripts can capture it in quiet mode.

### Inline access to private models (`2026-11-dbt-labs-dbt-release-notes`)

In dbt 2.0.11, SQL passed to `dbt show --inline` or `dbt compile --inline` can `ref()` private and protected models.

### Ad hoc SQL operations (`1.12`)

Use `dbt run-operation --sql 'select 1'` to execute inline SQL. The statement can include Jinja.

### Model access from operations (`1.12`)

A macro invoked by `dbt run-operation` can use `ref()` to resolve private and protected models.

### Missing macros in run-operation (`1.10.0`)

`dbt run-operation` raises `UndefinedMacroError` when the requested macro does not exist.

### Retrying run-operation (`1.11.0`)

`dbt retry` skips a previous `dbt run-operation` invocation that succeeded.

## Compare state and configure State execution

### State comparison before Jinja rendering (`1.9`)

Set `flags: {state_modified_compare_more_unrendered_values: true}` in `dbt_project.yml` to compare unrendered config values and unrendered source `database` and `schema` properties in `state:modified`. A different Jinja rendering alone then does not mark those values as modified.

### State comparison across dbt versions (`1.10.0`)

Starting in 1.10.13, dbt can account for changes to the manifest format when comparing against older manifests, reducing false positives from `state:modified`.

### Removed tests in state-based runs (`1.12.0`)

When using `--state`, a reference to a removed test raises an exception.

### State mode CLI flag (`2026-11-dbt-labs-dbt-release-notes`)

Use `--state-mode` in dbt 2.0.11. The old name, `--run-cache-mode`, still works and emits a deprecation warning.

### External changes to model views (`2026-11-dbt-labs-dbt-release-notes`)

dbt 2.0.11 lets you configure dbt State to ignore external modifications to a model's target relation. This option currently applies only to views.

### Model types in dbt State (`2026-11-dbt-labs-dbt-release-notes`)

In dbt 2.0.11, materialized views submit as `VIEW` and full-refreshed snapshots as `FULL`. Adapter-specific materializations such as dynamic tables and metric views submit as `DBT_CUSTOM` and are ineligible for cloning. dbt omits semantic views from State submissions.

## Consume execution results and automate commands

### Thread count on retry (`1.9.0-update-2`)

Starting in Core 1.9.4, `dbt retry` honors `--threads` when rerunning failed work.

### Runner callback errors (`1.11`)

`dbtRunner` propagates exceptions raised by callbacks handling `NodeFinished` events.

### Reused execution status (`1.12`)

Execution result consumers can receive `Reused` in `NodeStatus` and `RunStatus`. Include it when handling result statuses or aggregating run summaries.

### Execution after a parent error (`1.12.0`)

A child node can continue running after its parent errors. Execution result consumers can receive a child result alongside the parent error.

### Build progress with unit tests (`1.12.1`)

When `dbt build` selects unit tests, it counts them once in the `Y` total shown in `X of Y` progress messages.

### Cache only selected schemas (`2026-11-dbt-labs-dbt-release-notes`)

In Core 1.12.7, `--cache-selected-only` also limits relation-cache population to schemas of selected nodes for `dbt compile`, `dbt show`, and `dbt docs generate`.

## Initialize projects and serve documentation

### Project initialization checks (`1.12.0`)

After creating a project, `dbt init` runs the `dbt debug` checks and prints instructions for changing into the new project directory.

### Docs server bind address (`1.9.0`)

`dbt docs serve` binds to `127.0.0.1` by default. To expose the server on all interfaces, for example when running it in a container, use `dbt docs serve --host 0.0.0.0`.

### Docs assets outside the project directory (`1.10.0`)

`dbt docs generate` copies configured assets when you run it from outside the project directory with `--project-dir`.

### Docs server Docker builds (`2026-09-dbt-labs-dbt-release-notes`)

The `dbt-docs-server` image build selects the newest release with a Linux binary by default and verifies the download against the release's `SHA256SUMS`. Pin a release with `--build-arg DBT_VERSION=<version>` when building the image, which runs as an unprivileged user and has a health check.

### Docs UI in Python wheels (`2026-09-dbt-labs-dbt-release-notes`)

dbt 2.0.2 bundles the docs UI in its Python wheels, restoring a working site from `dbt docs generate` for pip installations.

### v2 CLI branding (`2026-09-dbt-labs-dbt-release-notes`)

The v2 CLI reports the proprietary edition as `dbt` and the open-source edition as `dbt-oss` in `--version` and `--help` output. Some diagnostics previously branded `Fusion` now say `dbt`.

## Authenticate and enable unstable features

### Account-host SSO login (`2026-11-dbt-labs-dbt-release-notes`)

For SSO accounts that the registration page cannot route, set `DBT_CLOUD_LOGIN_HOST` and optionally `DBT_CLOUD_LOGIN_ACCOUNT_ID` before running `dbt login` in dbt 2.0.11. The CLI uses the account host's `/oauth/authorize` endpoint.

### Unstable feature flags (`2026-11-dbt-labs-dbt-release-notes`)

In dbt 2.0.11, set registered unstable features using `--feature NAME[=VALUE]` or the `DBT_ENGINE_FEATURES` environment variable.
