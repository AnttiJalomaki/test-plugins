# Fixtures, plugins, and hooks

Headings labeled “release notes” attribute guidance to `2026-10-pytest-dev-pytest-release-notes`.

## Fixture discovery and scope

### Positional-only `self` in test methods (8.4.0)

Class-based tests can declare `self` as positional-only and accept fixtures as keyword-only parameters.

```python
class TestOutput:
    def test_empty_directory(self, /, *, tmp_path):
        assert list(tmp_path.iterdir()) == []
```

### Autouse fixtures under doctest collection (9.1.0)

With `--doctest-modules`, module-, package-, or session-scoped autouse fixtures defined in a test module can run twice if pytest collects the module for both tests and doctests. Move the fixture to `conftest.py` if it needs to run once for both.

### Fixture visibility outside the root directory

When `testpaths` points outside `rootdir`, pytest 9.1 scopes fixtures from a nested `conftest.py` to its own directory tree. Move fixtures shared by sibling directories to a common ancestor's `conftest.py`.

### Session-scoped pytest configuration fixture

Since pytest 2.5, `pytestconfig` is session-scoped, so a session-scoped fixture can declare it as a dependency to read command-line options.

### Public fixture scope type (9.1.0)

Use `pytest.ScopeName` in type annotations for fixture scope names.

### Finding private fixtures

Use `pytest --fixtures -v` to include fixtures whose names begin with `_`. Adding `-v` to `--fixtures-per-test` also shows where the fixtures are defined.

## Fixture caching, teardown, and temporary paths

### Equality-based fixture parameter caching

Pytest 8.3 reuses a cached fixture value for equal parameters, including distinct lists with equal contents. It falls back to object identity if equality cannot be evaluated.

### Cached fixture setup failures

Since pytest 2.6, a fixture setup exception is cached for the fixture's scope. If a module-scoped fixture fails to set up, other tests sharing that fixture instance receive the cached exception.

### Multiple fixture finalizer failures

Since pytest 8.1.1, pytest reports multiple exceptions from the finalizers of a single fixture together in an exception group.

### Parametrized fixtures requested during execution

Declare a parametrized fixture as a test argument or fixture dependency so pytest can generate its cases during collection. If `request.getfixturevalue()` first requests a parametrized fixture during execution, pytest reports a missing parameter, and successfully resolved dynamic fixtures appear in `request.fixturenames` in the pytest 3.9 series.

### Fixture post-finalizer hooks

From pytest 3.3, `pytest_fixture_post_finalizer(fixturedef, request)` can receive the fixture request. The hook runs after fixture finalization while the fixture's result cache is still available.

### Finalizer timing for parametrized fixtures

In pytest 2.5, finalization for parametrized fixtures can run during setup for the next parameter. A plugin that implements `pytest_runtest_teardown` can observe the previous fixture instance before its finalizer runs.

### Finalizer registration on collection nodes

Pytest 2.4 added `node.addfinalizer(callback)` for custom nodes. Register the callback during the node's setup phase.

### Classic xUnit setup follows fixture scopes

From pytest 4.2, classic xUnit setup and teardown follow autouse fixture scopes. A session-scoped autouse fixture now sets up before `setup_method` runs.

### xUnit teardown after a setup error

Pytest 1.2 called Python-level teardown even when setup raised. In pytest 2.4, the corresponding xUnit teardown runs only after successful setup.

### Shared, resolved temporary paths

From pytest 4.2, `tmpdir` and `tmp_path` refer to the same directory when requested in one test. `tmp_path` gives the resolved path, which matters when the temporary base directory is reached through a symlink.

### Temporary base directory validation

Pytest 6.0 rejects an empty `--basetemp` path, the working directory, and any of its parents. Use a dedicated path such as `pytest --basetemp=.test-tmp` because pytest clears that directory before using it.

### Marking one test invocation from a fixture

Use `request.applymarker()`, introduced in pytest 1.3.2, to attach a mark to the test invocation that requested a fixture. A parametrized fixture can mark only the cases that use a particular value.

```python
import pytest


@pytest.fixture(params=["current", "legacy"])
def backend(request):
    if request.param == "legacy":
        request.applymarker(pytest.mark.xfail(reason="legacy backend"))
    return request.param
```

## Programmatic fixture registration

### Registering fixtures and resolving overrides (9.1.0)

Plugins can use the new public `pytest.register_fixture()` API to register fixtures programmatically when declarative fixture discovery is impractical.

For programmatically registered fixtures with the same name, a fixture visible from a more specific collection node takes precedence, even if a more general definition was registered later. The last registration wins when visibility is equal or incomparable.

## Plugin loading and startup

### Configured import paths for explicit plugins (8.4.0)

Pytest applies `pythonpath` early enough for modules loaded with `-p` to use it. For example, with `pythonpath = plugins`, `pytest -p my_plugin` can load `plugins/my_plugin.py`.

### Entry point names in plugin declarations (release notes)

`pytest_plugins` and `PYTEST_PLUGINS` now also accept installed plugin entry point names, as `-p` does. For example, set `pytest_plugins = ["xdist"]` to load the installed plugin by its entry point name.

### Plugin import failure exit codes (release notes)

The CLI and `pytest.main()` now return `pytest.ExitCode.USAGE_ERROR` (`4`) when a plugin specified via `-p`, `pytest_plugins`, or `PYTEST_PLUGINS` cannot be found. A plugin that fails while importing, including one with a missing dependency or a broken `pytest11` entry point, produces a traceback and `pytest.ExitCode.INTERNAL_ERROR` (`3`).

### Startup hooks in test directories

Pytest 9.1.1 restores early loading of `conftest.py` files in `test*` directories directly under the invocation directory when you run pytest without explicit test arguments. Startup hooks such as `pytest_addoption` in those files can run again.

### Hook order for explicitly loaded plugins

Since pytest 5.4, plugins loaded with `-p` register after internal plugins and their ordinary hooks run before the corresponding internal hooks. This matches the order for plugins loaded through `PYTEST_PLUGINS`.

### Re-enabling a blocked plugin

A later `-p NAME` can override an earlier `-p no:NAME`. For example, `pytest -p pytest_cov` can re-enable the coverage plugin when `addopts` contains `-p no:pytest_cov`.

### Implicit destinations for custom CLI options (release notes)

Pytest now rejects custom options whose implicit destination conflicts with an existing option, such as `-k`. Give the custom option a distinct destination when registering it.

### Optional dependencies at plugin import time

In pytest 1.0.0b8, when a plugin uses `py.test.importorskip("optional_dependency")` during import and the dependency is missing, pytest warns and lets the run continue.

## Testing plugins with pytester

### Plugins in pytester subprocesses (9.0.0)

Pytester now loads all plugin names in `pytester.plugins` in subprocess mode and raises an error for non-string entries. Specify plugins by name or use `pytester.runpytest_inprocess()` for plugin objects.

### Environment isolation in pytester

Pytester points `HOME` and `USERPROFILE` at its temporary directory and clears inherited `PYTEST_ADDOPTS`. To pass options through the environment to an inner run, request `pytester` and `monkeypatch`, then call `monkeypatch.setenv("PYTEST_ADDOPTS", "-q")` before `pytester.runpytest()`.

### Warning and deselection counts in pytester

Pytest 7.0 added `warnings=` and `deselected=` to `RunResult.assert_outcomes()`. For example, use `result.assert_outcomes(passed=1, warnings=1, deselected=2)` after an inner pytest run with those outcomes.

### Consecutive output matching

Use `result.stdout.fnmatch_lines(["begin", "end"], consecutive=True)` to require adjacent lines in pytester output. `re_match_lines()` accepts the same keyword for regular-expression matching.

## Hooks and reports

### Terminal summary sections and reporter annotations (8.4.0)

Use `terminalreporter.section()` and `terminalreporter.line()` in `pytest_terminal_summary` to print a labeled section after the test run. Pytest 2.4 added these methods for summary hooks.

```python
def pytest_terminal_summary(terminalreporter):
    terminalreporter.section("Environment")
    terminalreporter.line("Profile: integration")
```

Use `pytest.TerminalReporter` to annotate the `terminalreporter` argument of `pytest_terminal_summary`.

### Configuration in reporting hooks

Pytest 4.2 lets `pytest_report_teststatus(report, config)` and `pytest_terminal_summary(terminalreporter, exitstatus, config)` request the active configuration. The terminal summary also uses the status text returned by `pytest_report_teststatus`.

### Test report timestamps

From pytest 7.3, `TestReport.start` and `TestReport.stop` give the start and end timestamps of the reported test phase.

### Session-finish working directory

Since pytest 2.4, `pytest_sessionfinish` runs from the session's starting working directory. Relative report paths used by the hook resolve there even if a test changed directories.

### Custom test report attributes in distributed runs

Since pytest 2.2.2, plugins can attach custom attributes to test reports on a worker and read them from the reports on the controller during distributed testing.

### Session startup and header hooks

From pytest 2.3, `pytest_sessionstart` runs before `pytest_report_header`, so a plugin can prepare session metadata in the first hook and display it in the second.

### The next item in runtest hooks

From pytest 2.2.1, both `pytest_runtest_protocol(item, nextitem)` and `pytest_runtest_teardown(item, nextitem)` receive the next test item. A value of `None` signals the last item in the run.

### Hook wrappers for legacy plugins

Pytest 2.7 introduced hook wrappers to replace `__multicall__` in plugin hooks. Use a hook wrapper when porting code that runs before and after the other implementations of a hook.

### Command-line argument processing in conftest

Pytest 2.0.1 added `pytest_cmdline_processargs(args)` so a `conftest.py` could modify the command-line arguments before parsing.

```python
# conftest.py, pytest 2.0.1
def pytest_cmdline_processargs(args):
    args.append("-q")
```

## Packaging and legacy runner tools

### Freezing a pytest runner

Use `pytest.freeze_includes()`, added in pytest 2.6.2, to populate the module include list when packaging a pytest runner as a frozen executable.

### Generating a standalone test runner

Pytest 1.1.1 added `py.test --genscript=runner.py` to generate a standalone runner that needs no installed libraries. Under pytest 2.4, use Python 2.6 to generate a runner that can also run on Python 2.5.

### Discovering legacy configuration names

In pytest 1.0.1, `py.test --help-config` lists the `conftest.py` settings and environment variables associated with long command-line options. The same release renamed the capture setting from `conf_capture` to `option_capture`.
