# Plugin and Fixture APIs

## Registering plugin settings and CLI options

### Typed plugin configuration values

*Attribution: `8.4.0`.*

Register ini options with `type="int"` or `type="float"` in `pytest_addoption` so `config.getini()` returns numeric values.

```python
def pytest_addoption(parser):
    parser.addini("retry_count", help="Retry count", type="int", default=2)
    parser.addini("retry_delay", help="Retry delay in seconds", type="float", default=0.5)
```

*Attribution: `2026-10-pytest-dev-pytest-release-notes`.*

`parser.addini()` accepts `str`, `bool`, `int`, `float`, `Literal` of strings, and unions of these as `type=`. The existing string tags remain supported.

```python
from typing import Literal


def pytest_addoption(parser):
    parser.addini("workers", "Worker count or auto", type=int | Literal["auto"], default="auto")
```

### Plugin configuration aliases

*Attribution: `9.0.0`.*

Pass `aliases=` to `parser.addini()` when renaming a plugin setting. If a configuration file sets both names, the canonical name wins.

```python
def pytest_addoption(parser):
    parser.addini("service_url", "Service URL", aliases=["legacy_service_url"])
```

### Explicit None defaults for plugin configuration

*Attribution: `changelog-part-001`.*

From pytest 8, an explicit `default=None` in `parser.addini()` makes `config.getini()` return `None` if the setting is absent. Omitting `default` gives the type's default, such as `False` for `type="bool"` and `""` for a string.

```python
def pytest_addoption(parser):
    parser.addini("service_name", "Service to test", type="string", default=None)
```

### Path-valued plugin settings

*Attribution: `changelog-part-002`.*

Register a list of paths with `parser.addini("data_dirs", "Data directories", type="paths")`. Pytest 7.0 added this type so that `config.getini("data_dirs")` can return a list of `pathlib.Path` objects.

### Implicit destinations for custom CLI options

*Attribution: `2026-10-pytest-dev-pytest-release-notes`.*

Pytest now rejects custom options whose implicit destination conflicts with an existing option, such as `-k`. Give the custom option a distinct destination when registering it.

## Plugin loading and startup

### Configured import paths for explicit plugins

*Attribution: `8.4.0`.*

Pytest applies `pythonpath` early enough for modules loaded with `-p` to use it. For example, with `pythonpath = plugins`, `pytest -p my_plugin` can load `plugins/my_plugin.py`.

### Entry point names in plugin declarations

*Attribution: `2026-10-pytest-dev-pytest-release-notes`.*

`pytest_plugins` and `PYTEST_PLUGINS` now also accept installed plugin entry point names, as `-p` does. For example, set `pytest_plugins = ["xdist"]` to load the installed plugin by its entry point name.

### Plugin import failure exit codes

*Attribution: `2026-10-pytest-dev-pytest-release-notes`.*

The CLI and `pytest.main()` now return `pytest.ExitCode.USAGE_ERROR` (`4`) when a plugin specified via `-p`, `pytest_plugins`, or `PYTEST_PLUGINS` cannot be found. A plugin that fails while importing, including one with a missing dependency or a broken `pytest11` entry point, produces a traceback and `pytest.ExitCode.INTERNAL_ERROR` (`3`).

### Hook order for explicitly loaded plugins

*Attribution: `changelog-part-002`.*

Since pytest 5.4, plugins loaded with `-p` register after internal plugins and their ordinary hooks run before the corresponding internal hooks. This matches the order for plugins loaded through `PYTEST_PLUGINS`.

### Re-enabling a blocked plugin

*Attribution: `changelog-part-002`.*

A later `-p NAME` can override an earlier `-p no:NAME`. For example, `pytest -p pytest_cov` can re-enable the coverage plugin when `addopts` contains `-p no:pytest_cov`.

### Startup hooks in test directories

*Attribution: `changelog-part-001`.*

Pytest 9.1.1 restores early loading of `conftest.py` files in `test*` directories directly under the invocation directory when you run pytest without explicit test arguments. Startup hooks such as `pytest_addoption` in those files can run again.

### Command-line argument processing in conftest

*Attribution: `pytest-9.0.2-changelog-part-004`.*

Pytest 2.0.1 added `pytest_cmdline_processargs(args)` so a `conftest.py` could modify the command-line arguments before parsing.

```python
# conftest.py, pytest 2.0.1
def pytest_cmdline_processargs(args):
    args.append("-q")
```

### Discovering legacy configuration names

*Attribution: `pytest-9.0.2-changelog-part-004`.*

In pytest 1.0.1, `py.test --help-config` lists the `conftest.py` settings and environment variables associated with long command-line options. The same release renamed the capture setting from `conf_capture` to `option_capture`.

### Optional dependencies at plugin import time

*Attribution: `pytest-9.0.2-changelog-part-004`.*

In pytest 1.0.0b8, when a plugin uses `py.test.importorskip("optional_dependency")` during import and the dependency is missing, pytest warns and lets the run continue.

## Fixture registration, visibility, and scope

### Imperative fixture registration

*Attribution: `9.1.0`.*

Plugins can use the new public `pytest.register_fixture()` API to register fixtures programmatically when declarative fixture discovery is impractical.

### Fixture override precedence

*Attribution: `9.1.0`.*

For programmatically registered fixtures with the same name, a fixture visible from a more specific collection node takes precedence, even if a more general definition was registered later. The last registration wins when visibility is equal or incomparable.

### Public fixture scope type

*Attribution: `9.1.0`.*

Use `pytest.ScopeName` in type annotations for fixture scope names.

### Positional-only `self` in test methods

*Attribution: `8.4.0`.*

Class-based tests can declare `self` as positional-only and accept fixtures as keyword-only parameters.

```python
class TestOutput:
    def test_empty_directory(self, /, *, tmp_path):
        assert list(tmp_path.iterdir()) == []
```

### Fixture visibility outside the root directory

*Attribution: `changelog-part-001`.*

When `testpaths` points outside `rootdir`, pytest 9.1 scopes fixtures from a nested `conftest.py` to its own directory tree. Move fixtures shared by sibling directories to a common ancestor's `conftest.py`.

### Classic xUnit setup follows fixture scopes

*Attribution: `changelog-part-003`.*

From pytest 4.2, classic xUnit setup and teardown follow autouse fixture scopes. A session-scoped autouse fixture now sets up before `setup_method` runs.

### xUnit teardown after a setup error

*Attribution: `pytest-8.4.2-changelog-part-004`.*

Pytest 1.2 called Python-level teardown even when setup raised. In pytest 2.4, the corresponding xUnit teardown runs only after successful setup.

### Shared, resolved temporary paths

*Attribution: `changelog-part-003`.*

From pytest 4.2, `tmpdir` and `tmp_path` refer to the same directory when requested in one test. `tmp_path` gives the resolved path, which matters when the temporary base directory is reached through a symlink.

### Session-scoped pytest configuration fixture

*Attribution: `changelog-part-004`.*

Since pytest 2.5, `pytestconfig` is session-scoped, so a session-scoped fixture can declare it as a dependency to read command-line options.

### Finding private fixtures

*Attribution: `changelog-part-003`.*

Use `pytest --fixtures -v` to include fixtures whose names begin with `_`. Adding `-v` to `--fixtures-per-test` also shows where the fixtures are defined.

## Fixture parameters, caching, and finalization

### Overriding a fixture's parametrization

*Attribution: `changelog-part-004`.*

Starting in pytest 2.7, fixture overrides can change whether a fixture is parametrized. A local `backend` fixture declared without `params=` can replace a shared parametrized `backend`, and an override can also add parameters to an unparametrized fixture.

### Parameters are captured when a fixture is declared

*Attribution: `changelog-part-003`.*

From pytest 3.3, `@pytest.fixture(params=cases)` freezes the parameter list when the decorator is called. Mutating `cases` after fixture declaration leaves the collected fixture parameters unchanged.

### Parametrized fixtures requested during execution

*Attribution: `changelog-part-003`.*

Declare a parametrized fixture as a test argument or fixture dependency so pytest can generate its cases during collection. If `request.getfixturevalue()` first requests a parametrized fixture during execution, pytest reports a missing parameter, and successfully resolved dynamic fixtures appear in `request.fixturenames` in the pytest 3.9 series.

### Equality-based fixture parameter caching

*Attribution: `changelog-part-001`.*

Pytest 8.3 reuses a cached fixture value for equal parameters, including distinct lists with equal contents. It falls back to object identity if equality cannot be evaluated.

### Cached fixture setup failures

*Attribution: `changelog-part-004`.*

Since pytest 2.6, a fixture setup exception is cached for the fixture's scope. If a module-scoped fixture fails to set up, other tests sharing that fixture instance receive the cached exception.

### Test ordering by fixture resource

*Attribution: `pytest-8.4.2-changelog-part-004`.*

From pytest 2.3, grouping tests by shared parametrized fixture resources can take precedence over file order.

### Multiple fixture finalizer failures

*Attribution: `changelog-part-001`.*

Since pytest 8.1.1, pytest reports multiple exceptions from the finalizers of a single fixture together in an exception group.

### Finalizer timing for parametrized fixtures

*Attribution: `pytest-9.0.2-changelog-part-004`.*

In pytest 2.5, finalization for parametrized fixtures can run during setup for the next parameter. A plugin that implements `pytest_runtest_teardown` can observe the previous fixture instance before its finalizer runs.

### Fixture post-finalizer hooks

*Attribution: `changelog-part-003`.*

From pytest 3.3, `pytest_fixture_post_finalizer(fixturedef, request)` can receive the fixture request. The hook runs after fixture finalization while the fixture's result cache is still available.

### Marking one test invocation from a fixture

*Attribution: `pytest-8.4.2-changelog-part-004`.*

Use `request.applymarker()`, introduced in pytest 1.3.2, to attach a mark to the test invocation that requested a fixture. A parametrized fixture can mark only the cases that use a particular value.

```python
import pytest


@pytest.fixture(params=["current", "legacy"])
def backend(request):
    if request.param == "legacy":
        request.applymarker(pytest.mark.xfail(reason="legacy backend"))
    return request.param
```

### Fixtures in doctest text files

*Attribution: `changelog-part-004`.*

Pytest 2.3.5 made the `getfixture()` helper available in doctests, so a doctest can request a value with `>>> config = getfixture("pytestconfig")`. Since 2.5, autouse fixtures and configured `usefixtures` also apply to doctest text files.

## Custom collection nodes and directories

### Directory nodes in the collection tree

*Attribution: `changelog-part-001`.*

In pytest 8, `pytest.Package` represents a directory containing `__init__.py`, and its `path` points to that directory. Both `pytest.Package` and `pytest.Dir` derive from `pytest.Directory`, and subdirectories have their own collection nodes. Run `pytest pkg` to collect the package tree. Passing `pkg/__init__.py` selects just that file.

### Custom directory collection

*Attribution: `changelog-part-001`.*

Implement `pytest_collect_directory(path, parent)` to return a `pytest.Directory` subclass for paths your plugin handles. This example collects a directory named `reverse_tests` using pytest's normal directory collector with its child order reversed.

```python
# conftest.py
import pytest


class ReverseDirectory(pytest.Dir):
    def collect(self):
        return reversed(list(super().collect()))


def pytest_collect_directory(path, parent):
    if path.name == "reverse_tests":
        return ReverseDirectory.from_parent(parent, path=path)
    return None
```

### Constructors for custom collection nodes

*Attribution: `changelog-part-002`.*

Create custom nodes with `MyItem.from_parent(parent, name="example")`. When overriding `__init__`, accept `**kwargs` and forward them to `super().__init__(**kwargs)` so pytest can pass through its constructor arguments. Use separate collector and item classes for file formats that produce test items.

### Path objects on collection nodes

*Attribution: `changelog-part-002`.*

Use `path=` for custom file-node construction and read the `pathlib.Path` from `node.path`. The first component of `reportinfo()` can now be an `os.PathLike[str]` or a string, so callers that need path methods can wrap it in `Path`.

### Ignore hooks and norecursedirs

*Attribution: `changelog-part-001`.*

From pytest 7.4, a `pytest_ignore_collect` hook returning `False` can bypass `norecursedirs`. Return `None` for paths your hook leaves to pytest's configured ignore rules.

### Where directory collection is configured

*Attribution: `pytest-9.0.2-changelog-part-004`.*

In pytest 2.0, place a directory-collector customization in a `conftest.py` above the directory being collected. That makes the customization available when pytest chooses the directory's collector.

### Finalizer registration on collection nodes

*Attribution: `pytest-9.0.2-changelog-part-004`.*

Pytest 2.4 added `node.addfinalizer(callback)` for custom nodes. Register the callback during the node's setup phase.

## Markers and node keywords

### Marker lookup and insertion order

*Attribution: `changelog-part-003`.*

Pytest 4.1 removed `node.get_marker(name)` and marker attributes such as `testfunction.markername`. Use `node.get_closest_marker(name)` for the nearest match, `node.iter_markers(name)` for all matches, or `node.add_marker(pytest.mark.priority, append=False)` to prepend a mark on that node.

### Default marker objects

*Attribution: `2026-10-pytest-dev-pytest-release-notes`.*

`item.get_closest_marker("priority", default=pytest.mark.priority(1))` accepts a marker decorator as the fallback and returns its wrapped `pytest.Mark` when no matching marker is present.

### Marker type in node keywords

*Attribution: `2026-10-pytest-dev-pytest-release-notes`.*

`node.add_marker()` now stores a `pytest.Mark` in `node.keywords`, matching marks applied during collection. Plugins inspecting those entries receive the mark directly.

### Dynamic marker selection through item keywords

*Attribution: `pytest-9.0.2-changelog-part-004`.*

In pytest 2.3.4, assign `item.keywords["integration"] = True` during collection to make an item selectable with `py.test -m integration`. Keyword assignments on a parent node are visible to its descendants starting in pytest 2.3.0.

### Skip and xfail on custom items

*Attribution: `pytest-9.0.2-changelog-part-004`.*

Pytest 2.6.3 applies skip and xfail marks to custom test items, such as tests a plugin collects from a non-Python file.

## Lifecycle and reporting hooks

### Interactive exception hook and unittest skips

*Attribution: `9.1.0`.*

Raising `unittest.SkipTest` no longer invokes `pytest_exception_interact`.

### Skipping during collection with unittest

*Attribution: `changelog-part-002`.*

Pytest 7.1 restored support for raising `unittest.SkipTest` during collection after temporarily deprecating that use in 7.0. This can skip a module as it is imported.

### Session startup and header hooks

*Attribution: `pytest-8.4.2-changelog-part-004`.*

From pytest 2.3, `pytest_sessionstart` runs before `pytest_report_header`, so a plugin can prepare session metadata in the first hook and display it in the second.

### Session-finish working directory

*Attribution: `changelog-part-004`.*

Since pytest 2.4, `pytest_sessionfinish` runs from the session's starting working directory. Relative report paths used by the hook resolve there even if a test changed directories.

### The next item in runtest hooks

*Attribution: `pytest-8.4.2-changelog-part-004`.*

From pytest 2.2.1, both `pytest_runtest_protocol(item, nextitem)` and `pytest_runtest_teardown(item, nextitem)` receive the next test item. A value of `None` signals the last item in the run.

### Hook for entering the debugger

*Attribution: `changelog-part-004`.*

Pytest 2.6.3 added `pytest_enter_pdb`. A timeout plugin can implement this hook to cancel its timer when pytest enters the interactive debugger.

### Public terminal reporter type

*Attribution: `8.4.0`.*

Use `pytest.TerminalReporter` to annotate the `terminalreporter` argument of `pytest_terminal_summary`.

### Configuration in reporting hooks

*Attribution: `changelog-part-003`.*

Pytest 4.2 lets `pytest_report_teststatus(report, config)` and `pytest_terminal_summary(terminalreporter, exitstatus, config)` request the active configuration. The terminal summary also uses the status text returned by `pytest_report_teststatus`.

### Writing terminal summary sections

*Attribution: `changelog-part-004`.*

Use `terminalreporter.section()` and `terminalreporter.line()` in `pytest_terminal_summary` to print a labeled section after the test run. Pytest 2.4 added these methods for summary hooks.

```python
def pytest_terminal_summary(terminalreporter):
    terminalreporter.section("Environment")
    terminalreporter.line("Profile: integration")
```

### Test report timestamps

*Attribution: `changelog-part-001`.*

From pytest 7.3, `TestReport.start` and `TestReport.stop` give the start and end timestamps of the reported test phase.

### Custom test report attributes in distributed runs

*Attribution: `changelog-part-004`.*

Since pytest 2.2.2, plugins can attach custom attributes to test reports on a worker and read them from the reports on the controller during distributed testing.

## Testing plugins with pytester

### Plugins in pytester subprocesses

*Attribution: `9.0.0`.*

Pytester now loads all plugin names in `pytester.plugins` in subprocess mode and raises an error for non-string entries. Specify plugins by name or use `pytester.runpytest_inprocess()` for plugin objects.

### Environment isolation in pytester

*Attribution: `changelog-part-002`.*

Pytester points `HOME` and `USERPROFILE` at its temporary directory and clears inherited `PYTEST_ADDOPTS`. To pass options through the environment to an inner run, request `pytester` and `monkeypatch`, then call `monkeypatch.setenv("PYTEST_ADDOPTS", "-q")` before `pytester.runpytest()`.

### Warning and deselection counts in pytester

*Attribution: `changelog-part-002`.*

Pytest 7.0 added `warnings=` and `deselected=` to `RunResult.assert_outcomes()`. For example, use `result.assert_outcomes(passed=1, warnings=1, deselected=2)` after an inner pytest run with those outcomes.

### Consecutive output matching

*Attribution: `changelog-part-002`.*

Use `result.stdout.fnmatch_lines(["begin", "end"], consecutive=True)` to require adjacent lines in pytester output. `re_match_lines()` accepts the same keyword for regular-expression matching.
