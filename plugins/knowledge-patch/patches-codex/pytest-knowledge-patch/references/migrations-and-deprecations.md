# Migrations and deprecations

Headings labeled “release notes” attribute guidance to `2026-10-pytest-dev-pytest-release-notes`.

## Runtime and dependencies

### Python and dependency requirements (8.4.0; 9.0.0; 9.1.0; release notes)

Pytest 8.4 requires Python 3.9 or later and adds official support for Python 3.14.

Pytest 9.0 drops Python 3.9 support. The minimum versions of `iniconfig` and `packaging` are now `1.0.1` and `22.0.0`, respectively.

Pytest 9.1 adds official support for Python 3.15.

Pytest now requires `pluggy>=1.6`.

### Building from source archives and checkouts (release notes)

Pytest source archives for arbitrary commits can now produce an sdist or wheel with the correct version. Building from a Git checkout requires `setuptools-scm>=10.1`.

## Test and fixture migrations

### Invalid test functions now fail (8.4.0)

Async tests fail without a suitable plugin, and tests that return a non-`None` value fail. A `yield` in a test function now produces an explicit error.

### Unresolved async fixtures are deprecated (8.4.0)

Requesting an async fixture emits `DeprecationWarning` unless a `pytest_fixture_setup` hook resolves it. This can affect synchronous tests that request async fixtures and async autouse fixtures.

### Fixture scopes and decorators on classes (9.1.0; release notes)

Defining a class-scoped fixture as an instance method now emits a deprecation warning. Use `@classmethod` to work with the test class, since the fixture's instance is separate from the instances used by the tests.

The deprecation for class-scoped fixtures defined as instance methods now extends to `module`, `package`, and `session` scopes. Move these fixtures to module level or use a class or static method when they belong on a class.

Place `@pytest.fixture` above `@classmethod` or `@staticmethod` in a test class. Pytest now warns when an outer decorator prevents it from discovering the fixture.

### Fixture requests during teardown (9.1.0)

Calling `request.getfixturevalue()` during teardown for a fixture that has yet to be requested is deprecated and will raise an error in pytest 10. Declare it as a fixture dependency or request it during setup.

### Parametrization requires a collection (9.1.0)

Passing a generator, iterator, or other non-`Collection` iterable as `argvalues` to `@pytest.mark.parametrize` or `metafunc.parametrize` is deprecated. Use a collection such as a list, for example `@pytest.mark.parametrize("value", [n * n for n in range(3)])`.

### Generator fixtures and legacy declarations (release notes)

`@pytest.yield_fixture` is scheduled for removal in pytest 10 or 11. Use `@pytest.fixture` with `yield` for generator fixtures.

Pytest 4.1 removed `request.cached_setup` and the `pytest_funcarg__` fixture declaration prefix. Use `@pytest.fixture` with the desired scope and put cleanup after `yield`.

Pytest 2.4 requires `@pytest.yield_fixture` for generator fixtures. The fixture yields its value and resumes for cleanup.

```python
import tempfile

import pytest


@pytest.yield_fixture
def scratch_file():
    with tempfile.TemporaryFile() as file:
        yield file
```

### Legacy namespace packages in monkeypatch (9.0.0)

`monkeypatch.syspath_prepend()` emits a deprecation warning when the prepended path contains a legacy namespace package declared with `pkg_resources.declare_namespace()`. Migrate those packages to implicit namespace packages.

### TestCase constructors must accept runTest

From pytest 8.2, collection can instantiate a concrete `unittest.TestCase` subclass as `MyTestCase("runTest")`. If a custom constructor looks up the named test method, make it tolerate `"runTest"` or move test initialization into `setUp()`.

## Plugin and API migrations

### Reading plugin configuration (9.1.0)

The private `config.inicfg` attribute is deprecated. Read registered options with `config.getini("option_name")`.

### Collection nodes for plugin fixture registration (9.1.0)

Passing `baseid` to `FixtureDef` or a `nodeid` string to fixture registration APIs is deprecated and will be removed in pytest 10. Pass the collection node as `node=`, or pass `node=session` where you previously passed `nodeid=None`.

### Fixture location attribute (9.1.0)

The private `FixtureDef.has_location` attribute is deprecated and will be removed in pytest 10.

### Hook configuration markers (9.1.0)

Support for configuring hooks with pytest marks is scheduled for removal in pytest 10. Migrate implementation flags to `@pytest.hookimpl`, for example `@pytest.hookimpl(tryfirst=True)`.

### Programmatic pytest entry point (9.1.0)

`pytest.console_main()` is deprecated and will be removed in pytest 10. Use `pytest.main(["-q"])` to run pytest from Python.

### Renamed call specification type (release notes)

Plugins that import the private `_pytest.python.CallSpec2` type should switch to `_pytest.python.CallSpec`. The old name remains an alias until its removal in pytest 10 or 11.

### Pastebin reporting (9.1.0)

The built-in `--pastebin` option is deprecated. The `pytest-pastebin` plugin provides the same functionality.

### Path parameters for collection and reporting hooks

Pytest 8.2 warns when a hook implementation requests a legacy `py.path.local` argument. Use the replacement `pathlib.Path` argument names, which are available from pytest 7.0.

- `pytest_ignore_collect` uses `collection_path`.
- `pytest_collect_file` uses `file_path`.
- `pytest_pycollect_makemodule` uses `module_path`.
- `pytest_report_header` and `pytest_report_collectionfinish` use `start_path`.

### Legacy option declarations in plugins

Use callable types and argparse-style help interpolation when declaring options. Pytest 7.0 scheduled the string type names and the old `%default` placeholder for removal in 8.0.

```python
def pytest_addoption(parser):
    parser.addoption("--retries", type=int, default=3, help="Retry limit (default: %(default)s)")
```

### Early command-line processing hook

Use `pytest_load_initial_conftests` in an early-loaded plugin to adjust command-line arguments before conftest discovery. Pytest 7.0 removed `pytest_cmdline_preparse`.

### Standard warnings for plugins

Pytest 3.8 switched internal warnings to the standard warnings system and exposed `pytest.PytestWarning` and `pytest.PytestDeprecationWarning`. Pytest 4.1 removed the old `Config.warn` and `Node.warn` APIs, and implementing `pytest_logwarning` emits a warning.

### Marker lookup and insertion order

Pytest 4.1 removed `node.get_marker(name)` and marker attributes such as `testfunction.markername`. Use `node.get_closest_marker(name)` for the nearest match, `node.iter_markers(name)` for all matches, or `node.add_marker(pytest.mark.priority, append=False)` to prepend a mark on that node.

### Import errors from optional dependencies

Pytest 8.2 warns when `pytest.importorskip()` skips because importing a module raised an `ImportError` other than `ModuleNotFoundError`. Pass `exc_type=ImportError` to explicitly allow skips for any import error, or use `exc_type=ModuleNotFoundError` to let other import failures surface.

## Version-specific removal warnings

### Removal warnings are errors by default (9.0.0)

`pytest.PytestRemovedIn9Warning` is an error by default in 9.0. The affected features are scheduled for removal in 9.1. To suppress this category temporarily on 9.0.x, add this setting to `pytest.ini`.

```ini
[pytest]
filterwarnings =
    ignore::pytest.PytestRemovedIn9Warning
```

### Legacy removal warnings in pytest 4.0

Pytest 4.0 treats `pytest.RemovedInPytest4Warning` as an error by default. On 4.0.x, `ignore::pytest.RemovedInPytest4Warning` under `filterwarnings` can temporarily suppress that category while migrating affected code before its removal in 4.1.
