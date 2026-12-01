# Configuration and Execution

## Configuration files, values, and paths

### Native TOML configuration

*Attribution: `9.0.0`.*

Use `[tool.pytest]` in `pyproject.toml` or `[pytest]` in `pytest.toml` or `.pytest.toml` to use native TOML types. In `pyproject.toml`, choose one of `[tool.pytest]` and the INI-compatible `[tool.pytest.ini_options]`.

```toml
[tool.pytest]
addopts = ["-ra", "-q"]
testpaths = ["tests", "integration"]
```

### Configuration file selection

*Attribution: `9.0.0`.*

Pytest warns when configuration appears in multiple files and selects a single file. An empty `.pytest.ini` can now be selected as the configuration file.

### Explicit configuration paths

*Attribution: `2026-10-pytest-dev-pytest-release-notes`.*

`pytest -c PATH` raises a usage error for a missing path, a directory, or a format pytest cannot load. A non-regular configuration source such as `/dev/null` no longer sets `rootdir` from its location.

### TOML tables in explicit configuration files

*Attribution: `2026-10-pytest-dev-pytest-release-notes`.*

With `pytest -c custom.toml`, use either `[pytest]` or one of the existing `[tool.pytest]` and `[tool.pytest.ini_options]` tables. In `pytest.toml` and `.pytest.toml`, top-level options without a `[pytest]` table now raise an error.

### String options in the INI-compatible TOML table

*Attribution: `2026-10-pytest-dev-pytest-release-notes`.*

In `[tool.pytest.ini_options]`, quote values for options registered as strings. A non-string value emits `pytest.PytestRemovedIn10Warning` in 9.2 and will raise `TypeError` in pytest 10.

### String and numeric settings in native TOML

*Attribution: `changelog-part-001`.*

Numeric logging levels, verbosity settings, and the temporary-directory retention count can be written as strings in native TOML. The two verbosity settings let you control assertion detail and per-test output independently.

```toml
[tool.pytest]
log_level = "20"
tmp_path_retention_count = "5"
verbosity_assertions = "2"
verbosity_test_cases = "1"
```

*Attribution: `2026-10-pytest-dev-pytest-release-notes`.*

Native TOML now accepts integers for `truncation_limit_lines`, `truncation_limit_chars`, `max_warnings`, `verbosity_assertions`, `verbosity_test_cases`, `verbosity_subtests`, `tmp_path_retention_count`, `log_level`, `log_cli_level`, `log_file_level`, `log_auto_indent`, and `faulthandler_timeout`. Existing string values still work, and `log_auto_indent` also accepts booleans.

```toml
[tool.pytest]
log_level = 20
log_auto_indent = true
```

### Configuration value validation

*Attribution: `2026-10-pytest-dev-pytest-release-notes`.*

`config.getini()` raises `pytest.UsageError` for a configured value that fails its registered type and `ValueError` for an unregistered option name. `pytest --help` lists accepted values for `junit_family`, `junit_logging`, `junit_duration_report`, `console_output_style`, `empty_parameter_set_mark`, `assertion_text_diff_style`, and `tmp_path_retention_policy`, and an invalid value for any of these options or for `log_file_mode` now produces a usage error.

### Root directory fallback to pyproject.toml

*Attribution: `changelog-part-001`.*

Since pytest 8.1.1, a `pyproject.toml` without pytest settings can determine `rootdir` when no suitable pytest configuration file is found.

### Relative path overrides without a config file

*Attribution: `changelog-part-001`.*

With pytest 8.1.1, a relative path supplied through `--override-ini`, such as `pytest -o pythonpath=src`, resolves from the working directory when pytest finds no configuration file.

### Repeating configuration overrides

*Attribution: `changelog-part-003`.*

From pytest 3.4, each `-o` takes one setting, so use `pytest -o xfail_strict=True -o junit_suite_name=integration tests/`. Positional paths can follow the overrides.

### Conftest search cutoff without configuration

*Attribution: `changelog-part-001`.*

Since pytest 7.4, when pytest finds no configuration file, the default `--confcutdir` is `rootdir`. Set `--confcutdir` explicitly if pytest needs to load a `conftest.py` from a higher directory.

## Strictness and warning policy

### Strict mode and duplicate parameter IDs

*Attribution: `9.0.0`.*

Set `strict = true` or pass `--strict` to enable `strict_config`, `strict_markers`, `strict_parametrization_ids`, and `strict_xfail`. Individual settings override the global setting, and future strictness checks are included automatically. `strict_parametrization_ids` makes duplicate parameter IDs an error and can be enabled on its own. `strict_xfail` is an alias for `xfail_strict`.

### Strict marker selection

*Attribution: `2026-10-pytest-dev-pytest-release-notes`.*

With `strict_markers` enabled, register every marker name used in a `-m` expression. For example, `pytest --strict-markers -m 'not slow'` requires `slow` to be registered even if no test uses it.

### Warning count limits

*Attribution: `9.1.0`.*

Run `pytest --max-warnings=5` or set `max_warnings = 5` in pytest configuration to fail the run when it emits more than five warnings.

### Warning filters cover more of the run

*Attribution: `8.4.0`.*

Filters from `filterwarnings` and `-W` take effect earlier and stay active through late cleanup. Pytest can collect multiple unraisable or unhandled thread exceptions per test phase, and late exceptions in either category can fail the run when their warnings are treated as errors.

### Warning filters during startup

*Attribution: `2026-10-pytest-dev-pytest-release-notes`.*

Warnings from plugin imports through `-p`, `PYTEST_PLUGINS`, or entry point autoloading are captured and filtered. Configured warning filters also apply to warnings from `pytest_configure` hooks.

### Unimportable warning categories

*Attribution: `9.0.0`.*

If a warning filter names a category pytest cannot import, pytest reports the problem and continues the run.

### Command-line warning filter precedence

*Attribution: `changelog-part-003`.*

In the pytest 3.9 series, a matching command-line `-W` filter takes precedence over a matching `filterwarnings` entry in the configuration. For example, `pytest -W 'error::DeprecationWarning'` can make deprecations fail a run that normally ignores them.

### Regular expressions in marked warning filters

*Attribution: `changelog-part-003`.*

Pytest 3.8 interprets the message field of `pytest.mark.filterwarnings` as a regular expression. A test can match numbered warnings with `@pytest.mark.filterwarnings(r"ignore:^legacy\.[0-9]+:DeprecationWarning")`.

## Collection, selection, and imports

### Namespace packages as collection targets

*Attribution: `9.0.0`.*

Set `consider_namespace_packages = true` to collect tests from an implicit namespace package with `pytest --pyargs my_namespace`.

### Overlapping and repeated collection paths

*Attribution: `9.0.0`.*

`pytest a/ a/b` and `pytest a/b a/` both collect the entire `a/` tree. `pytest x.py x.py` collects the file once. Pass `--keep-duplicates` to request repeated file runs.

### Parameter selectors on file arguments

*Attribution: `9.0.0`.*

A file argument with a parameter suffix, such as `pytest x.py[a]`, now raises a usage error. Attach the suffix to a parametrized test node, as in `pytest 'x.py::test_case[a]'`.

### Keyword matching and collection paths

*Attribution: `changelog-part-002`.*

Since pytest 6.0, `-k` ignores directory names outside the session root. Pytest 7.0 also allows literal forward slashes and backslashes in identifiers used with `-k` and `-m`.

### Keyword expressions for parametrized tests

*Attribution: `pytest-8.4.2-changelog-part-004`.*

Pytest 2.3.4 accepts `pytest -k 'TestClass and test_method'` to select a method in a class. Pytest 2.5 accepts parameter ID fragments such as `pytest -k '1.3'` and negated terms such as `pytest -k 'not None'`.

### Collection order for inherited tests

*Attribution: `changelog-part-002`.*

Since pytest 7.0, when collecting tests for a class, pytest orders inherited test methods before methods defined on that class, following reverse method resolution order.

### Inherited tests in verbose output

*Attribution: `pytest-8.4.2-changelog-part-004`.*

From pytest 2.7, verbose output shows the collected node ID and appends the source file when the test was defined elsewhere, as with a test inherited from a base class in another file. Use the collected node ID to rerun the test.

### Class test node IDs

*Attribution: `changelog-part-003`.*

Pytest 4.0 drops the `::()` segment from class test node IDs. For example, use `pytest --deselect=test_api.py::TestAPI::test_read test_api.py` to exclude that test from the file run.

### Opting out of test collection

*Attribution: `changelog-part-004`.*

Pytest 2.6 recognizes `__test__ = False` on modules, classes, and functions, including `unittest.TestCase` subclasses. Set it on a base test class to prevent pytest from collecting that class.

### Test counts per file

*Attribution: `changelog-part-004`.*

Use `pytest --collect-only -qq` to list file paths with their test counts. A single `-q` lists individual test node IDs. The per-file count mode was added in pytest 2.2.2.

### Canonical module names in importlib mode

*Attribution: `changelog-part-001`.*

In pytest 8.1.1, `--import-mode=importlib` first tries to resolve a module using the standard import mechanism without modifying `sys.path`. An importable package module keeps its canonical name, such as `app.core.models`. Pytest falls back to importing directly from the file when normal resolution fails.

### Symlinked test trees keep separate collection paths

*Attribution: `changelog-part-002`.*

Pytest 6.0 stopped resolving symlinks during collection, and 7.1 made conftest loading follow the same rule. If `tests/link` points to `tests/real`, collecting `tests` imports the shared conftest once through each path. Link the whole test tree when tests depend on its conftest files.

### Disabling conftest loading

*Attribution: `changelog-part-001`.*

Pytest 9.0.3 raises a usage error if you try to block a `conftest.py` with `-p no:...`. Use `pytest --noconftest` to disable conftest loading entirely.

## Resuming runs, cache paths, and temporary directories

### Stepwise state persists between runs

*Attribution: `8.4.0`.*

A run without `--stepwise` preserves the remembered failure, so an isolated rerun can be followed by `pytest --stepwise` to resume there. A change in the collected test count resets the state automatically, and `pytest --stepwise-reset` (alias `--sw-reset`) resets it explicitly.

### Stepwise mode with one failure skipped

*Attribution: `changelog-part-002`.*

From pytest 7.0, `pytest --stepwise-skip` enables stepwise mode on its own and lets the run continue past the first failure. `--sw-skip` is an alias.

### Running only cached failures

*Attribution: `changelog-part-003`.*

Pytest 3.2 retains a cached failure across runs that omit the test and clears it when the test passes. In pytest 3.5, `pytest --last-failed --last-failed-no-failures=none` runs zero tests when no failures are cached, where the default `all` runs the selected suite.

### Exit status at the failure limit

*Attribution: `changelog-part-003`.*

Since pytest 3.0, `-x` is equivalent to `--maxfail=1`, and a later `--maxfail=N` overrides it. From 3.3, reaching the failure limit produces exit status `1` for a failed run.

### Filtering cache inspection

*Attribution: `changelog-part-002`.*

Pass a quoted glob to `--cache-show` to limit the displayed entries. For example, `pytest --cache-show 'cache/lastfailed'` displays the cached last-failure entry.

### Cache keys stay within the cache directory

*Attribution: `2026-10-pytest-dev-pytest-release-notes`.*

`Cache.get()`, `Cache.set()`, and `Cache.mkdir()` reject keys that resolve outside the cache directory. `--cache-show` also skips matches outside that directory.

### Cache paths under tox

*Attribution: `changelog-part-003`.*

Pytest 4.0 puts the default `.pytest_cache` under `$TOX_ENV_DIR` when that variable is set. Custom `cache_dir` values expand environment variables, and relative paths resolve from `rootdir`.

### Temporary base directory validation

*Attribution: `changelog-part-002`.*

Pytest 6.0 rejects an empty `--basetemp` path, the working directory, and any of its parents. Use a dedicated path such as `pytest --basetemp=.test-tmp` because pytest clears that directory before using it.

## Terminal output and stream capture

### Capture output while forwarding it

*Attribution: `8.4.0`.*

The `capteesys` fixture captures Python stdout and stderr while forwarding them to the handler selected by `--capture=`. Run this test with `pytest --capture=tee-sys` to see the printed line live and assert on it in the test.

```python
def test_output(capteesys):
    print("ready")
    assert capteesys.readouterr().out == "ready\n"
```

### Condensed summaries at high verbosity

*Attribution: `8.4.0`.*

Use `pytest -vv --force-short-summary` to keep the end-of-run short test summary condensed at high verbosity.

### Per-test timings in terminal output

*Attribution: `8.4.0`.*

Set `console_output_style = times` under `[pytest]` in `pytest.ini` to show the execution time of each test.

### Terminal-tab progress defaults and controls

*Attribution: `9.0.0`.*

In 9.0.0, pytest automatically reports progress in supported terminal tabs when running in a TTY. Disable it with `pytest -p no:terminalprogress` or put `-p no:terminalprogress` in `addopts`.

*Attribution: `changelog-part-001`.*

Starting in pytest 9.0.2, terminal-tab progress is enabled by default only on Windows. Use `pytest -p terminalprogress` to enable it elsewhere. With `TERM=dumb`, pytest suppresses the progress escape codes even if the plugin is enabled.

### Individual skipped-test summaries

*Attribution: `changelog-part-001`.*

Use `pytest -rs --no-fold-skipped` to list each skipped test by node ID in the short summary. The default groups skipped tests by reason.

### Opt-in XFAIL tracebacks

*Attribution: `changelog-part-001`.*

Use `pytest -rx --xfail-tb --tb=short` to show XFAIL tracebacks and list expected failures in the summary on pytest 8.3 and later. The `-rx` and `-ra` summary flags no longer turn on XFAIL tracebacks by themselves, and `--tb=no` suppresses them even with `--xfail-tb`.

### Source highlighting is installed by default

*Attribution: `8.4.0`.*

Pygments is now a required dependency. Use `pytest --code-highlight=no` to disable source highlighting.

### Plugin output with `--no-summary`

*Attribution: `2026-10-pytest-dev-pytest-release-notes`.*

`--no-summary` suppresses pytest's own summary and still runs `pytest_terminal_summary`. Plugins such as coverage can continue printing their own summaries.

## Log capture and files

### Capture from non-propagating loggers

*Attribution: `9.1.0`.*

Pytest now captures records from loggers with `propagate = False` in `caplog` and in captured-log test reports.

### Capture globally disabled logs

*Attribution: `changelog-part-001`.*

Since pytest 7.4, `caplog.set_level()` and `caplog.at_level()` temporarily lift the `logging.disable()` threshold if it blocks the requested capture level.

### Capture and report log levels

*Attribution: `changelog-part-002`.*

`caplog.set_level()` can override the configured `log_level` for fixture assertions. The captured log section in a failure report still uses the configured report threshold when `caplog.set_level()` or `caplog.at_level()` changes the fixture's level.

### Logging format errors propagate

*Attribution: `changelog-part-002`.*

Since pytest 6.0, errors formatting a captured log message can fail the test, such as a log call that supplies too few arguments for its format string. Setting `logging.raiseExceptions = False` suppresses that propagation.

### Appending to the log file

*Attribution: `changelog-part-001`.*

Use `pytest --log-file=tests.log --log-file-mode=a` to retain logs from earlier runs. The default mode `w` truncates the file.

### Indenting multiline log messages

*Attribution: `changelog-part-002`.*

Multiline log indentation is off by default from pytest 5.3. Enable automatic indentation with `pytest --log-auto-indent=on` or set `log_auto_indent = on` under `[pytest]` in `pytest.ini`.

## Timeouts and debugging

### Exit on a faulthandler timeout

*Attribution: `9.0.0`.*

Set `faulthandler_exit_on_timeout = true` to exit pytest after dumping thread tracebacks when the faulthandler timeout expires. The option defaults to `false`.

### Debug log destination

*Attribution: `changelog-part-002`.*

Use `pytest --debug=debug.log` to route internal debug output to a chosen file. A bare `--debug` writes to `pytestdebug.log`.

### Selecting a debugger class

*Attribution: `changelog-part-003`.*

From pytest 3.1, `--pdbcls` selects the debugger class independently of automatic entry on failure. Set `addopts = --pdbcls=debugger:Debugger` in `pytest.ini` and pass `--pdb` on runs that should enter the debugger on failure.

### Unittest cleanup during post-mortem debugging

*Attribution: `changelog-part-003`.*

Pytest 3.0.2 skips `unittest.TestCase` teardown and cleanups when run with `--pdb`, preserving the test state for post-mortem inspection.

### Post-mortem debugging after a test failure

*Attribution: `changelog-part-004`.*

Pytest 2.7 populates `sys.last_value`, `sys.last_type`, and `sys.last_traceback` on a test failure. In the same Python process, pass the saved traceback to `pdb.post_mortem(sys.last_traceback)` to inspect the failure.

### Debugging collection errors

*Attribution: `pytest-8.4.2-changelog-part-004`.*

From pytest 2.4, `pytest --pdb` can enter the debugger on collection and internal errors.

## Doctest collection and representation

### Skipping doctest module import errors

*Attribution: `changelog-part-004`.*

Run `pytest --doctest-modules --doctest-ignore-import-errors` to skip modules that raise an import error during doctest collection. The option was added in pytest 2.7.

### Doctest string representation flags

*Attribution: `changelog-part-003`.*

Pytest 2.8 adds `ALLOW_UNICODE` for ignoring the `u` prefix in doctest string representations, and 2.9 adds `ALLOW_BYTES` for the `b` prefix. A doctest can enable both with `# doctest: +ALLOW_UNICODE, +ALLOW_BYTES`.

## JUnit XML reports

### JUnit XML root name

*Attribution: `8.4.0`.*

The root element of reports produced with `--junitxml` is now emitted as `<testsuites name="pytest tests">`.

### JUnit XML timestamp offsets

*Attribution: `changelog-part-001`.*

The `<testsuite>` timestamp in JUnit XML output includes timezone information starting in pytest 8.3.

### JUnit XML failure and error messages

*Attribution: `2026-10-pytest-dev-pytest-release-notes`.*

In `--junitxml` output, the `message` attribute on `<failure>` and `<error>` is shortened at whole-line boundaries within 500 characters. Read the element text for the full report.

### JUnit XML with per-test properties

*Attribution: `changelog-part-002`.*

Pytest 6.1 defaults to `junit_family = xunit2`. Set `junit_family = xunit1` under `[pytest]` in `pytest.ini` if you need per-test properties from `record_property`, which emits a warning under xunit2 because its output is outside that schema.

### JUnit test duration

*Attribution: `changelog-part-003`.*

In pytest 4.1, `junit_duration_report = call` under `[pytest]` records only the call phase in JUnit XML. The default includes setup and teardown time.

### Testcase attributes in JUnit XML

*Attribution: `changelog-part-003`.*

Pytest 3.4 adds the `record_xml_attribute` fixture for setting attributes on the `<testcase>` element. For example, request the fixture and call `record_xml_attribute("classname", "integration")` to set the class name.

### JUnit records for failures during call and teardown

*Attribution: `changelog-part-003`.*

Starting in pytest 3.1, a test with both a call failure and a teardown error produces two JUnit `<testcase>` elements, one for each outcome. Report consumers can encounter two entries for a single test execution.

### JUnit XML output paths

*Attribution: `changelog-part-004`.*

Pytest 2.1 added environment-variable and home-directory expansion for the JUnit XML path. From 2.3, a relative path resolves from the working directory where pytest started, even if tests change directories.

```sh
REPORT_DIR=artifacts pytest --junitxml='$REPORT_DIR/junit.xml'
```

### JUnit class-name prefixes

*Attribution: `changelog-part-004`.*

Use `pytest --junitxml=results.xml --junitprefix=integration` to prefix the test class names in the report.

### Collection errors in JUnit XML

*Attribution: `pytest-9.0.2-changelog-part-004`.*

Pytest 2.6.3 records collection problems as `<error>` entries in reports produced with `--junitxml`.

### Captured output for passing tests in JUnit XML

*Attribution: `pytest-9.0.2-changelog-part-004`.*

Pytest 2.3.5 includes captured stdout and stderr for passing tests in `--junitxml` reports.

### JUnit XML in distributed runs

*Attribution: `pytest-9.0.2-changelog-part-004`.*

From pytest 2.3.5, the controller writes the JUnit XML report for a distributed run. Workers stop writing reports to the configured path.

## Runtime requirements, environments, and builds

### Python support and dependency requirements

*Attribution: `8.4.0`.*

Pytest 8.4 requires Python 3.9 or later and adds official support for Python 3.14.

*Attribution: `9.0.0`.*

Pytest 9.0 drops Python 3.9 support. The minimum versions of `iniconfig` and `packaging` are now `1.0.1` and `22.0.0`, respectively.

*Attribution: `9.1.0`.*

Pytest 9.1 adds official support for Python 3.15.

*Attribution: `2026-10-pytest-dev-pytest-release-notes`.*

Pytest now requires `pluggy>=1.6`.

### Building from source archives and checkouts

*Attribution: `2026-10-pytest-dev-pytest-release-notes`.*

Pytest source archives for arbitrary commits can now produce an sdist or wheel with the correct version. Building from a Git checkout requires `setuptools-scm>=10.1`.

### Freezing a pytest runner

*Attribution: `changelog-part-004`.*

Use `pytest.freeze_includes()`, added in pytest 2.6.2, to populate the module include list when packaging a pytest runner as a frozen executable.

### Generating a standalone test runner

*Attribution: `pytest-8.4.2-changelog-part-004`.*

Pytest 1.1.1 added `py.test --genscript=runner.py` to generate a standalone runner that needs no installed libraries. Under pytest 2.4, use Python 2.6 to generate a runner that can also run on Python 2.5.

### CI environment variables

*Attribution: `9.0.0`.*

Pytest activates CI mode when at least one of `CI` and `BUILD_NUMBER` has a non-empty value.

### Session-wide pytest detection

*Attribution: `changelog-part-001`.*

Pytest 8.2 sets `PYTEST_VERSION` to `pytest.__version__` for the session and removes it afterward. Read `os.environ.get("PYTEST_VERSION")` to detect a pytest run outside an individual test's execution.

### Early version handling

*Attribution: `9.0.0`.*

A single `pytest --version` prints the pytest version before loading plugins. Use `pytest --version --version` to include plugin information. `--version` must be passed on the command line.
