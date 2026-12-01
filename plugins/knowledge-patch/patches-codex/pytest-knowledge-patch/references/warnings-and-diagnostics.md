# Warnings and diagnostics

Headings labeled “release notes” attribute guidance to `2026-10-pytest-dev-pytest-release-notes`.

## Warning capture, filters, and limits

### Warning filters from startup through cleanup (8.4.0; release notes)

Filters from `filterwarnings` and `-W` take effect earlier and stay active through late cleanup. Pytest can collect multiple unraisable or unhandled thread exceptions per test phase, and late exceptions in either category can fail the run when their warnings are treated as errors.

Warnings from plugin imports through `-p`, `PYTEST_PLUGINS`, or entry point autoloading are captured and filtered. Configured warning filters also apply to warnings from `pytest_configure` hooks.

### Unimportable warning categories (9.0.0)

If a warning filter names a category pytest cannot import, pytest reports the problem and continues the run.

### Warning count limits (9.1.0)

Run `pytest --max-warnings=5` or set `max_warnings = 5` in pytest configuration to fail the run when it emits more than five warnings.

### `usefixtures` diagnostics (8.4.0)

An empty `@pytest.mark.usefixtures()` emits a warning. A `usefixtures` mark passed to `pytest.param(..., marks=...)` raises an error.

### Closest warning category in recwarn

In pytest 8, `recwarn.pop(UserWarning)` prefers a warning whose category is exactly `UserWarning` over an earlier warning from a subclass.

### Command-line warning filter precedence

In the pytest 3.9 series, a matching command-line `-W` filter takes precedence over a matching `filterwarnings` entry in the configuration. For example, `pytest -W 'error::DeprecationWarning'` can make deprecations fail a run that normally ignores them.

### Regular expressions in marked warning filters

Pytest 3.8 interprets the message field of `pytest.mark.filterwarnings` as a regular expression. A test can match numbered warnings with `@pytest.mark.filterwarnings(r"ignore:^legacy\.[0-9]+:DeprecationWarning")`.

### Matching deprecation warnings

The pytest 3.9 series accepts a message pattern in the context-manager form, such as `with pytest.deprecated_call(match="old API"):`. A missing matching warning now raises `pytest.fail.Exception`.

### Module filters for re-emitted warnings (release notes)

`pytest.warns()` now derives the module from the warning's filename when re-emitting an unmatched warning. Module-specific warning filters apply using that derived name.

## Debugging, timeouts, and exit status

### Exit on a faulthandler timeout (9.0.0)

Set `faulthandler_exit_on_timeout = true` to exit pytest after dumping thread tracebacks when the faulthandler timeout expires. The option defaults to `false`.

### Debug log destination

Use `pytest --debug=debug.log` to route internal debug output to a chosen file. A bare `--debug` writes to `pytestdebug.log`.

### Selecting a debugger class

From pytest 3.1, `--pdbcls` selects the debugger class independently of automatic entry on failure. Set `addopts = --pdbcls=debugger:Debugger` in `pytest.ini` and pass `--pdb` on runs that should enter the debugger on failure.

### Unittest cleanup during post-mortem debugging

Pytest 3.0.2 skips `unittest.TestCase` teardown and cleanups when run with `--pdb`, preserving the test state for post-mortem inspection.

### Post-mortem debugging after a test failure

Pytest 2.7 populates `sys.last_value`, `sys.last_type`, and `sys.last_traceback` on a test failure. In the same Python process, pass the saved traceback to `pdb.post_mortem(sys.last_traceback)` to inspect the failure.

### Hook for entering the debugger

Pytest 2.6.3 added `pytest_enter_pdb`. A timeout plugin can implement this hook to cancel its timer when pytest enters the interactive debugger.

### Debugging collection errors

From pytest 2.4, `pytest --pdb` can enter the debugger on collection and internal errors.

### Interactive exception hook and unittest skips (9.1.0)

Raising `unittest.SkipTest` no longer invokes `pytest_exception_interact`.

### Exit status at the failure limit

Since pytest 3.0, `-x` is equivalent to `--maxfail=1`, and a later `--maxfail=N` overrides it. From 3.3, reaching the failure limit produces exit status `1` for a failed run.

## Short test summaries

### Opt-in XFAIL tracebacks

Use `pytest -rx --xfail-tb --tb=short` to show XFAIL tracebacks and list expected failures in the summary on pytest 8.3 and later. The `-rx` and `-ra` summary flags no longer turn on XFAIL tracebacks by themselves, and `--tb=no` suppresses them even with `--xfail-tb`.

### Individual skipped-test summaries

Use `pytest -rs --no-fold-skipped` to list each skipped test by node ID in the short summary. The default groups skipped tests by reason.

## JUnit XML reports

### JUnit XML root name (8.4.0)

The root element of reports produced with `--junitxml` is now emitted as `<testsuites name="pytest tests">`.

### JUnit XML timestamp offsets

The `<testsuite>` timestamp in JUnit XML output includes timezone information starting in pytest 8.3.

### JUnit XML with per-test properties

Pytest 6.1 defaults to `junit_family = xunit2`. Set `junit_family = xunit1` under `[pytest]` in `pytest.ini` if you need per-test properties from `record_property`, which emits a warning under xunit2 because its output is outside that schema.

### JUnit test duration

In pytest 4.1, `junit_duration_report = call` under `[pytest]` records only the call phase in JUnit XML. The default includes setup and teardown time.

### Testcase attributes in JUnit XML

Pytest 3.4 adds the `record_xml_attribute` fixture for setting attributes on the `<testcase>` element. For example, request the fixture and call `record_xml_attribute("classname", "integration")` to set the class name.

### JUnit records for failures during call and teardown

Starting in pytest 3.1, a test with both a call failure and a teardown error produces two JUnit `<testcase>` elements, one for each outcome. Report consumers can encounter two entries for a single test execution.

### JUnit XML output paths

Pytest 2.1 added environment-variable and home-directory expansion for the JUnit XML path. From 2.3, a relative path resolves from the working directory where pytest started, even if tests change directories.

```sh
REPORT_DIR=artifacts pytest --junitxml='$REPORT_DIR/junit.xml'
```

### JUnit class-name prefixes

Use `pytest --junitxml=results.xml --junitprefix=integration` to prefix the test class names in the report.

### Collection errors in JUnit XML

Pytest 2.6.3 records collection problems as `<error>` entries in reports produced with `--junitxml`.

### Captured output for passing tests in JUnit XML

Pytest 2.3.5 includes captured stdout and stderr for passing tests in `--junitxml` reports.

### JUnit XML in distributed runs

From pytest 2.3.5, the controller writes the JUnit XML report for a distributed run. Workers stop writing reports to the configured path.

### JUnit XML failure and error messages (release notes)

In `--junitxml` output, the `message` attribute on `<failure>` and `<error>` is shortened at whole-line boundaries within 500 characters. Read the element text for the full report.
