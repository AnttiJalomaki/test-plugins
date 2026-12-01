# Migrations and Deprecations

## Test execution and fixture usage

### Invalid test functions now fail

*Attribution: `8.4.0`.*

Async tests fail without a suitable plugin, and tests that return a non-`None` value fail. A `yield` in a test function now produces an explicit error.

### Unresolved async fixtures are deprecated

*Attribution: `8.4.0`.*

Requesting an async fixture emits `DeprecationWarning` unless a `pytest_fixture_setup` hook resolves it. This can affect synchronous tests that request async fixtures and async autouse fixtures.

### `usefixtures` diagnostics

*Attribution: `8.4.0`.*

An empty `@pytest.mark.usefixtures()` emits a warning. A `usefixtures` mark passed to `pytest.param(..., marks=...)` raises an error.

### Fixture scopes and decorator order on classes

*Attribution: `9.1.0`.*

Defining a class-scoped fixture as an instance method now emits a deprecation warning. Use `@classmethod` to work with the test class, since the fixture's instance is separate from the instances used by the tests.

*Attribution: `2026-10-pytest-dev-pytest-release-notes`.*

The deprecation for class-scoped fixtures defined as instance methods now extends to `module`, `package`, and `session` scopes. Move these fixtures to module level or use a class or static method when they belong on a class.

*Attribution: `2026-10-pytest-dev-pytest-release-notes`.*

Place `@pytest.fixture` above `@classmethod` or `@staticmethod` in a test class. Pytest now warns when an outer decorator prevents it from discovering the fixture.

### Fixture requests during teardown

*Attribution: `9.1.0`.*

Calling `request.getfixturevalue()` during teardown for a fixture that has yet to be requested is deprecated and will raise an error in pytest 10. Declare it as a fixture dependency or request it during setup.

### Autouse fixtures under doctest collection

*Attribution: `9.1.0`.*

With `--doctest-modules`, module-, package-, or session-scoped autouse fixtures defined in a test module can run twice if pytest collects the module for both tests and doctests. Move the fixture to `conftest.py` if it needs to run once for both.

### TestCase constructors must accept runTest

*Attribution: `changelog-part-001`.*

From pytest 8.2, collection can instantiate a concrete `unittest.TestCase` subclass as `MyTestCase("runTest")`. If a custom constructor looks up the named test method, make it tolerate `"runTest"` or move test initialization into `setUp()`.

## Parametrization and keyword selection

### Keyword-only parametrization options

*Attribution: `2026-10-pytest-dev-pytest-release-notes`.*

`Metafunc.parametrize()` and `@pytest.mark.parametrize` now require `indirect`, `ids`, and `scope` to be passed by keyword. A positional argument in any of those slots raises `TypeError`.

```python
import pytest


@pytest.mark.parametrize("value", [1], ids=["one"], scope="module")
def test_positive(value):
    assert value > 0
```

### Parametrization requires a collection

*Attribution: `9.1.0`.*

Passing a generator, iterator, or other non-`Collection` iterable as `argvalues` to `@pytest.mark.parametrize` or `metafunc.parametrize` is deprecated. Use a collection such as a list, for example `@pytest.mark.parametrize("value", [n * n for n in range(3)])`.

### Incidental attributes in keyword selection

*Attribution: `2026-10-pytest-dev-pytest-release-notes`.*

`-k` no longer matches incidental attributes on test functions, including `pytestmark` and bookkeeping attributes from `functools.wraps` and `functools.lru_cache`. Select the test by its actual marker name or test name.

## Plugin APIs and hook migrations

### Reading plugin configuration

*Attribution: `9.1.0`.*

The private `config.inicfg` attribute is deprecated. Read registered options with `config.getini("option_name")`.

### Collection nodes for plugin fixture registration

*Attribution: `9.1.0`.*

Passing `baseid` to `FixtureDef` or a `nodeid` string to fixture registration APIs is deprecated and will be removed in pytest 10. Pass the collection node as `node=`, or pass `node=session` where you previously passed `nodeid=None`.

### Fixture location attribute

*Attribution: `9.1.0`.*

The private `FixtureDef.has_location` attribute is deprecated and will be removed in pytest 10.

### Hook configuration markers

*Attribution: `9.1.0`.*

Support for configuring hooks with pytest marks is scheduled for removal in pytest 10. Migrate implementation flags to `@pytest.hookimpl`, for example `@pytest.hookimpl(tryfirst=True)`.

### Renamed call specification type

*Attribution: `2026-10-pytest-dev-pytest-release-notes`.*

Plugins that import the private `_pytest.python.CallSpec2` type should switch to `_pytest.python.CallSpec`. The old name remains an alias until its removal in pytest 10 or 11.

### Path parameters for collection and reporting hooks

*Attribution: `changelog-part-001`.*

Pytest 8.2 warns when a hook implementation requests a legacy `py.path.local` argument. Use the replacement `pathlib.Path` argument names, which are available from pytest 7.0.

- `pytest_ignore_collect` uses `collection_path`.
- `pytest_collect_file` uses `file_path`.
- `pytest_pycollect_makemodule` uses `module_path`.
- `pytest_report_header` and `pytest_report_collectionfinish` use `start_path`.

### Legacy option declarations in plugins

*Attribution: `changelog-part-002`.*

Use callable types and argparse-style help interpolation when declaring options. Pytest 7.0 scheduled the string type names and the old `%default` placeholder for removal in 8.0.

```python
def pytest_addoption(parser):
    parser.addoption("--retries", type=int, default=3, help="Retry limit (default: %(default)s)")
```

### Early command-line processing hook

*Attribution: `changelog-part-002`.*

Use `pytest_load_initial_conftests` in an early-loaded plugin to adjust command-line arguments before conftest discovery. Pytest 7.0 removed `pytest_cmdline_preparse`.

### Standard warnings for plugins

*Attribution: `changelog-part-003`.*

Pytest 3.8 switched internal warnings to the standard warnings system and exposed `pytest.PytestWarning` and `pytest.PytestDeprecationWarning`. Pytest 4.1 removed the old `Config.warn` and `Node.warn` APIs, and implementing `pytest_logwarning` emits a warning.

### Hook wrappers for legacy plugins

*Attribution: `pytest-9.0.2-changelog-part-004`.*

Pytest 2.7 introduced hook wrappers to replace `__multicall__` in plugin hooks. Use a hook wrapper when porting code that runs before and after the other implementations of a hook.

## Optional imports and namespace packages

### Legacy namespace packages in monkeypatch

*Attribution: `9.0.0`.*

`monkeypatch.syspath_prepend()` emits a deprecation warning when the prepended path contains a legacy namespace package declared with `pkg_resources.declare_namespace()`. Migrate those packages to implicit namespace packages.

### Import errors from optional dependencies

*Attribution: `changelog-part-001`.*

Pytest 8.2 warns when `pytest.importorskip()` skips because importing a module raised an `ImportError` other than `ModuleNotFoundError`. Pass `exc_type=ImportError` to explicitly allow skips for any import error, or use `exc_type=ModuleNotFoundError` to let other import failures surface.

## Reporting and programmatic entry points

### Pastebin reporting

*Attribution: `9.1.0`.*

The built-in `--pastebin` option is deprecated. The `pytest-pastebin` plugin provides the same functionality.

### Programmatic pytest entry point

*Attribution: `9.1.0`.*

`pytest.console_main()` is deprecated and will be removed in pytest 10. Use `pytest.main(["-q"])` to run pytest from Python.

## Fixture declaration migrations

### Removal schedule for `yield_fixture`

*Attribution: `2026-10-pytest-dev-pytest-release-notes`.*

`@pytest.yield_fixture` is scheduled for removal in pytest 10 or 11. Use `@pytest.fixture` with `yield` for generator fixtures.

### Legacy fixture declarations

*Attribution: `changelog-part-003`.*

Pytest 4.1 removed `request.cached_setup` and the `pytest_funcarg__` fixture declaration prefix. Use `@pytest.fixture` with the desired scope and put cleanup after `yield`.

### Generator fixtures in pytest 2.4

*Attribution: `pytest-8.4.2-changelog-part-004`.*

Pytest 2.4 requires `@pytest.yield_fixture` for generator fixtures. The fixture yields its value and resumes for cleanup.

```python
import tempfile

import pytest


@pytest.yield_fixture
def scratch_file():
    with tempfile.TemporaryFile() as file:
        yield file
```

## Version-specific removal warnings

### Removal warnings are errors by default

*Attribution: `9.0.0`.*

`pytest.PytestRemovedIn9Warning` is an error by default in 9.0. The affected features are scheduled for removal in 9.1. To suppress this category temporarily on 9.0.x, add this setting to `pytest.ini`.

```ini
[pytest]
filterwarnings =
    ignore::pytest.PytestRemovedIn9Warning
```

### Legacy removal warnings in pytest 4.0

*Attribution: `changelog-part-003`.*

Pytest 4.0 treats `pytest.RemovedInPytest4Warning` as an error by default. On 4.0.x, `ignore::pytest.RemovedInPytest4Warning` under `filterwarnings` can temporarily suppress that category while migrating affected code before its removal in 4.1.
