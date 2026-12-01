# Configuration and CLI

Headings labeled “release notes” attribute guidance to `2026-10-pytest-dev-pytest-release-notes`.

## Configuration files and values

### Native TOML configuration (9.0.0)

Use `[tool.pytest]` in `pyproject.toml` or `[pytest]` in `pytest.toml` or `.pytest.toml` to use native TOML types. In `pyproject.toml`, choose one of `[tool.pytest]` and the INI-compatible `[tool.pytest.ini_options]`.

```toml
[tool.pytest]
addopts = ["-ra", "-q"]
testpaths = ["tests", "integration"]
```

### TOML tables in explicit configuration files (release notes)

With `pytest -c custom.toml`, use either `[pytest]` or one of the existing `[tool.pytest]` and `[tool.pytest.ini_options]` tables. In `pytest.toml` and `.pytest.toml`, top-level options without a `[pytest]` table now raise an error.

### Configuration file selection (9.0.0)

Pytest warns when configuration appears in multiple files and selects a single file. An empty `.pytest.ini` can now be selected as the configuration file.

### Explicit configuration paths (release notes)

`pytest -c PATH` raises a usage error for a missing path, a directory, or a format pytest cannot load. A non-regular configuration source such as `/dev/null` no longer sets `rootdir` from its location.

### Numeric and string values in native TOML (release notes)

Native TOML now accepts integers for `truncation_limit_lines`, `truncation_limit_chars`, `max_warnings`, `verbosity_assertions`, `verbosity_test_cases`, `verbosity_subtests`, `tmp_path_retention_count`, `log_level`, `log_cli_level`, `log_file_level`, `log_auto_indent`, and `faulthandler_timeout`. Existing string values still work, and `log_auto_indent` also accepts booleans.

```toml
[tool.pytest]
log_level = 20
log_auto_indent = true
```

Quoted numeric logging levels, verbosity settings, and the temporary-directory retention count remain valid string values. The two verbosity settings let you control assertion detail and per-test output independently.

```toml
[tool.pytest]
log_level = "20"
tmp_path_retention_count = "5"
verbosity_assertions = "2"
verbosity_test_cases = "1"
```

### String options in the INI-compatible TOML table (release notes)

In `[tool.pytest.ini_options]`, quote values for options registered as strings. A non-string value emits `pytest.PytestRemovedIn10Warning` in 9.2 and will raise `TypeError` in pytest 10.

### Strict mode and duplicate parameter IDs (9.0.0)

Set `strict = true` or pass `--strict` to enable `strict_config`, `strict_markers`, `strict_parametrization_ids`, and `strict_xfail`. Individual settings override the global setting, and future strictness checks are included automatically. `strict_parametrization_ids` makes duplicate parameter IDs an error and can be enabled on its own. `strict_xfail` is an alias for `xfail_strict`.

### Configuration value validation (release notes)

`config.getini()` raises `pytest.UsageError` for a configured value that fails its registered type and `ValueError` for an unregistered option name. `pytest --help` lists accepted values for `junit_family`, `junit_logging`, `junit_duration_report`, `console_output_style`, `empty_parameter_set_mark`, `assertion_text_diff_style`, and `tmp_path_retention_policy`, and an invalid value for any of these options or for `log_file_mode` now produces a usage error.

### Root directory fallback to pyproject.toml

Since pytest 8.1.1, a `pyproject.toml` without pytest settings can determine `rootdir` when no suitable pytest configuration file is found.

### Relative path overrides without a config file

With pytest 8.1.1, a relative path supplied through `--override-ini`, such as `pytest -o pythonpath=src`, resolves from the working directory when pytest finds no configuration file.

### Repeating configuration overrides

From pytest 3.4, each `-o` takes one setting, so use `pytest -o xfail_strict=True -o junit_suite_name=integration tests/`. Positional paths can follow the overrides.

### Conftest search cutoff without configuration

Since pytest 7.4, when pytest finds no configuration file, the default `--confcutdir` is `rootdir`. Set `--confcutdir` explicitly if pytest needs to load a `conftest.py` from a higher directory.

### Disabling conftest loading

Pytest 9.0.3 raises a usage error if you try to block a `conftest.py` with `-p no:...`. Use `pytest --noconftest` to disable conftest loading entirely.

## Registering plugin settings

### Numeric types and Python type expressions (8.4.0; release notes)

Register ini options with `type="int"` or `type="float"` in `pytest_addoption` so `config.getini()` returns numeric values.

```python
def pytest_addoption(parser):
    parser.addini("retry_count", help="Retry count", type="int", default=2)
    parser.addini("retry_delay", help="Retry delay in seconds", type="float", default=0.5)
```

`parser.addini()` accepts `str`, `bool`, `int`, `float`, `Literal` of strings, and unions of these as `type=`. The existing string tags remain supported.

```python
from typing import Literal


def pytest_addoption(parser):
    parser.addini("workers", "Worker count or auto", type=int | Literal["auto"], default="auto")
```

### Plugin configuration aliases (9.0.0)

Pass `aliases=` to `parser.addini()` when renaming a plugin setting. If a configuration file sets both names, the canonical name wins.

```python
def pytest_addoption(parser):
    parser.addini("service_url", "Service URL", aliases=["legacy_service_url"])
```

### Explicit None defaults for plugin configuration

From pytest 8, an explicit `default=None` in `parser.addini()` makes `config.getini()` return `None` if the setting is absent. Omitting `default` gives the type's default, such as `False` for `type="bool"` and `""` for a string.

```python
def pytest_addoption(parser):
    parser.addini("service_name", "Service to test", type="string", default=None)
```

### Path-valued plugin settings

Register a list of paths with `parser.addini("data_dirs", "Data directories", type="paths")`. Pytest 7.0 added this type so that `config.getini("data_dirs")` can return a list of `pathlib.Path` objects.

## Terminal output and startup

### Terminal-tab progress defaults (9.0.0)

In 9.0.0, pytest automatically reports progress in supported terminal tabs when running in a TTY. Disable it with `pytest -p no:terminalprogress` or put `-p no:terminalprogress` in `addopts`.

Starting in pytest 9.0.2, terminal-tab progress is enabled by default only on Windows. Use `pytest -p terminalprogress` to enable it elsewhere. With `TERM=dumb`, pytest suppresses the progress escape codes even if the plugin is enabled.

### Condensed summaries at high verbosity (8.4.0)

Use `pytest -vv --force-short-summary` to keep the end-of-run short test summary condensed at high verbosity.

### Per-test timings in terminal output (8.4.0)

Set `console_output_style = times` under `[pytest]` in `pytest.ini` to show the execution time of each test.

### Plugin output with `--no-summary` (release notes)

`--no-summary` suppresses pytest's own summary and still runs `pytest_terminal_summary`. Plugins such as coverage can continue printing their own summaries.

### Source highlighting is installed by default (8.4.0)

Pygments is now a required dependency. Use `pytest --code-highlight=no` to disable source highlighting.

### Early version handling (9.0.0)

A single `pytest --version` prints the pytest version before loading plugins. Use `pytest --version --version` to include plugin information. `--version` must be passed on the command line.

### CI environment variables (9.0.0)

Pytest activates CI mode when at least one of `CI` and `BUILD_NUMBER` has a non-empty value.

### Session-wide pytest detection

Pytest 8.2 sets `PYTEST_VERSION` to `pytest.__version__` for the session and removes it afterward. Read `os.environ.get("PYTEST_VERSION")` to detect a pytest run outside an individual test's execution.

## Resuming runs and inspecting the cache

### Stepwise state and skipping one failure (8.4.0)

A run without `--stepwise` preserves the remembered failure, so an isolated rerun can be followed by `pytest --stepwise` to resume there. A change in the collected test count resets the state automatically, and `pytest --stepwise-reset` (alias `--sw-reset`) resets it explicitly.

From pytest 7.0, `pytest --stepwise-skip` enables stepwise mode on its own and lets the run continue past the first failure. `--sw-skip` is an alias.

### Running only cached failures

Pytest 3.2 retains a cached failure across runs that omit the test and clears it when the test passes. In pytest 3.5, `pytest --last-failed --last-failed-no-failures=none` runs zero tests when no failures are cached, where the default `all` runs the selected suite.

### Filtering cache inspection

Pass a quoted glob to `--cache-show` to limit the displayed entries. For example, `pytest --cache-show 'cache/lastfailed'` displays the cached last-failure entry.

### Cache paths under tox

Pytest 4.0 puts the default `.pytest_cache` under `$TOX_ENV_DIR` when that variable is set. Custom `cache_dir` values expand environment variables, and relative paths resolve from `rootdir`.

### Cache keys stay within the cache directory (release notes)

`Cache.get()`, `Cache.set()`, and `Cache.mkdir()` reject keys that resolve outside the cache directory. `--cache-show` also skips matches outside that directory.
