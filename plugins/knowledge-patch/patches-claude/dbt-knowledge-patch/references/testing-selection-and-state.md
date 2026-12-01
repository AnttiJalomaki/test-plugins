# Testing, Selection, and State

## Data test configuration and documentation

### Generic data test arguments

(1.10) From 1.10.5, top-level test arguments are deprecated. From 1.10.8, `require_generic_test_arguments_property` defaults to `true`, so dbt passes keys under `arguments` as keyword arguments to the test.

```yaml
models:
  - name: orders
    columns:
      - name: status
        data_tests:
          - accepted_values:
              arguments:
                values: [paid, shipped]
```

### Data test YAML key

(1.9.0) Core 1.9.0 accepts `tests:` as an alias for `data_tests:` and removes the deprecation warning for the alias.

### Adapter configuration for tests

(1.9) Data-test configs can carry adapter-specific keys. Both data and unit tests invoke the adapter's `pre_model` and `post_model` hooks, allowing the adapter to apply settings around test execution.

### Singular data test descriptions

(1.9.0) Document a singular SQL data test in a properties YAML file by naming the test after its SQL filename stem.

```yaml
data_tests:
  - name: assert_positive_order_totals
    description: Returns orders whose total is zero or negative.
```

### Generic data test instance descriptions

(1.9.0) A generic data test invocation can have its own description in the properties YAML that declares it.

```yaml
models:
  - name: orders
    columns:
      - name: order_id
        data_tests:
          - not_null:
              description: Every order must have an ID.
```

## Unit test selection, fixtures, and context

### Disabling unit tests in project configuration

(1.9.0) Set `+enabled: false` under `unit_tests` in `dbt_project.yml` to disable unit tests.

```yaml
unit_tests:
  +enabled: false
```

### Unit tests of disabled models

(1.11) Disabling a model also disables its unit tests.

### Test selection

(1.9) Use `dbt test --select unit_test:order_totals` to select a unit test by name. `dbt test` also accepts `--resource-type` and `--exclude-resource-type`, such as `dbt test --resource-type unit_test`.

### Empty values in unit-test fixtures

(1.9) An empty field in a CSV unit-test fixture is read as SQL `NULL`.

### Versioned references in unit test inputs

(1.9.0) A unit test fixture can target a specific model version. For example, set a `given` entry's input to `input: ref('orders', version=1)` to supply rows for version 1 of `orders`.

### Source fixtures in unit tests

(1.11.0) A unit test can provide separate fixtures for source tables with the same table name. Use each table's `source()` expression in the test's `given` list.

```yaml
given:
  - input: source('raw_a', 'orders')
    rows: [{id: 1}]
  - input: source('raw_b', 'orders')
    rows: [{id: 2}]
```

### Unit tests of versioned models

(1.11.0-update-2) Starting in Core 1.11.13, dbt resolves a unit test's versioned model independently of file parse order, preventing intermittent “references a model that does not exist” errors.

### Custom `ref()` keywords in tests

(1.12) Set `flags: {support_custom_ref_kwargs: true}` in `dbt_project.yml` to allow custom `ref()` keyword arguments in unit tests and generic data tests.

### Jinja in version-specific data tests

(1.12.0) Jinja in a model version's `data_tests` renders with the full context after schema parsing.

### Unit tests in the Jinja graph

(1.12) The Jinja `graph` object now includes unit-test nodes, so macros can inspect unit-test declarations alongside other resources.

### Build progress with unit tests

(1.12.1) When `dbt build` selects unit tests, it counts them once in the `Y` total shown in `X of Y` progress messages.

### Empty-run behavior

(1.9) Snapshots support `--empty`, and Jinja can read the option as `flags.EMPTY`. Unit-test fixture rendering for `ref()` and `source()` ignores the option.

## Partial parsing and cached resources

### Singular data tests in partial parsing

(1.10.0) Partial parsing picks up YAML configuration for singular data tests.

### Newly versioned models in partial parsing

(1.10.0) When a referenced model becomes versioned, partial parsing reparses the nodes that reference it.

### Disabled data tests in partial parsing

(1.11.0-update-2) Starting in Core 1.11.13, partial parsing clears stale disabled generic and singular tests when their schema file is reparsed, preventing false “found two data_tests” errors.

### New files in cached runs

(2026-11-dbt-labs-dbt-release-notes) In dbt 2.0.11, `--write-index` and `--dirty` runs load resource files added since the last parse. `--dirty` selects new SQL models and analyses, and `--no-partial-load` disables the cached-state shortcut.

## Selection expressions and state comparison

### Named selectors in selection expressions

(1.12) Use `selector:<name>` to compose a named selector with other selection methods. For example, `dbt build --select 'selector:nightly,tag:critical'` intersects the `nightly` selector with the `critical` tag.

### Wildcard selection across model folders

(2026-10-dbt-labs-dbt-release-notes) In Core 1.11.16 and 1.12.6, a bare wildcard selector matches models at any subfolder depth. For example, `dbt run --select 'f_*'` selects models whose names start with `f_`, including nested models.

### State comparison before Jinja rendering

(1.9) Set `flags: {state_modified_compare_more_unrendered_values: true}` in `dbt_project.yml` to compare unrendered config values and unrendered source `database` and `schema` properties in `state:modified`. A different Jinja rendering alone then does not mark those values as modified.

### Contracted model renames and removals

(1.9) Renaming or removing a contracted model can raise a breaking-change warning or error during state comparison. Core 1.9.2 runs the contract modification check for `state:modified`.

### State comparison across dbt versions

(1.10.0) Starting in 1.10.13, dbt can account for changes to the manifest format when comparing against older manifests, reducing false positives from `state:modified`.

### Removed tests in state-based runs

(1.12.0) When using `--state`, a reference to a removed test raises an exception.

## dbt State and shared manifests

### State mode CLI flag

(2026-11-dbt-labs-dbt-release-notes) Use `--state-mode` in dbt 2.0.11. The old name, `--run-cache-mode`, still works and emits a deprecation warning.

### External changes to model views

(2026-11-dbt-labs-dbt-release-notes) dbt 2.0.11 lets you configure dbt State to ignore external modifications to a model's target relation. This option currently applies only to views.

### Model types in dbt State

(2026-11-dbt-labs-dbt-release-notes) In dbt 2.0.11, materialized views submit as `VIEW` and full-refreshed snapshots as `FULL`. Adapter-specific materializations such as dynamic tables and metric views submit as `DBT_CUSTOM` and are ineligible for cloning. dbt omits semantic views from State submissions.

### State configuration on snapshots and tests

(2026-11-dbt-labs-dbt-release-notes) Core 1.11.17 and 1.12.7 recognize supported dbt State settings on snapshots and data tests during JSON Schema validation.

### Cache only selected schemas

(2026-11-dbt-labs-dbt-release-notes) In Core 1.12.7, `--cache-selected-only` also limits relation-cache population to schemas of selected nodes for `dbt compile`, `dbt show`, and `dbt docs generate`.

### Shared projects with dbt v2

(2026-11-dbt-labs-dbt-release-notes) Core 1.12.7 accepts the v2 project keys `info_schema`, `check-paths`, and `checks` and emits a note when it ignores them. When loading a manifest with `--state` or `--defer`, Core skips unsupported resource types such as v2 checks.
