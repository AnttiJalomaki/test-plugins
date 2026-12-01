# Collection, parametrization, and subtests

Headings labeled “release notes” attribute guidance to `2026-10-pytest-dev-pytest-release-notes`.

## Subtests

### Built-in subtests and distributed contexts (9.0.0; 9.1.0)

Use the `subtests` fixture for cases discovered during test execution. Each `subtests.test(...)` block reports its own failure or error and lets the surrounding test continue. Pytest also supports `unittest.TestCase.subTest`, and the failure-report format is experimental.

```python
import pytest


def test_names(subtests: pytest.Subtests):
    for name in ("alpha", "beta"):
        with subtests.test(name=name):
            assert name.isalpha()
```

Subtests can now run under `pytest-xdist` when their context values include objects that cannot be JSON-serialized.

## Collection targets and import paths

### Namespace packages as collection targets (9.0.0)

Set `consider_namespace_packages = true` to collect tests from an implicit namespace package with `pytest --pyargs my_namespace`.

### Overlapping and repeated collection paths (9.0.0)

`pytest a/ a/b` and `pytest a/b a/` both collect the entire `a/` tree. `pytest x.py x.py` collects the file once. Pass `--keep-duplicates` to request repeated file runs.

### Parameter selectors on file arguments (9.0.0)

A file argument with a parameter suffix, such as `pytest x.py[a]`, now raises a usage error. Attach the suffix to a parametrized test node, as in `pytest 'x.py::test_case[a]'`.

### Canonical module names in importlib mode

In pytest 8.1.1, `--import-mode=importlib` first tries to resolve a module using the standard import mechanism without modifying `sys.path`. An importable package module keeps its canonical name, such as `app.core.models`. Pytest falls back to importing directly from the file when normal resolution fails.

### Symlinked test trees keep separate collection paths

Pytest 6.0 stopped resolving symlinks during collection, and 7.1 made conftest loading follow the same rule. If `tests/link` points to `tests/real`, collecting `tests` imports the shared conftest once through each path. Link the whole test tree when tests depend on its conftest files.

### Collection order for inherited tests

Since pytest 7.0, when collecting tests for a class, pytest orders inherited test methods before methods defined on that class, following reverse method resolution order.

### Opting out of test collection

Pytest 2.6 recognizes `__test__ = False` on modules, classes, and functions, including `unittest.TestCase` subclasses. Set it on a base test class to prevent pytest from collecting that class.

### Class test node IDs

Pytest 4.0 drops the `::()` segment from class test node IDs. For example, use `pytest --deselect=test_api.py::TestAPI::test_read test_api.py` to exclude that test from the file run.

### Inherited tests in verbose output

From pytest 2.7, verbose output shows the collected node ID and appends the source file when the test was defined elsewhere, as with a test inherited from a base class in another file. Use the collected node ID to rerun the test.

### Test counts per file

Use `pytest --collect-only -qq` to list file paths with their test counts. A single `-q` lists individual test node IDs. The per-file count mode was added in pytest 2.2.2.

### Skipping during collection with unittest

Pytest 7.1 restored support for raising `unittest.SkipTest` during collection after temporarily deprecating that use in 7.0. This can skip a module as it is imported.

## Custom collection nodes

### Directory nodes and custom directory collection

In pytest 8, `pytest.Package` represents a directory containing `__init__.py`, and its `path` points to that directory. Both `pytest.Package` and `pytest.Dir` derive from `pytest.Directory`, and subdirectories have their own collection nodes. Run `pytest pkg` to collect the package tree. Passing `pkg/__init__.py` selects just that file.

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

Create custom nodes with `MyItem.from_parent(parent, name="example")`. When overriding `__init__`, accept `**kwargs` and forward them to `super().__init__(**kwargs)` so pytest can pass through its constructor arguments. Use separate collector and item classes for file formats that produce test items.

### Path objects on collection nodes

Use `path=` for custom file-node construction and read the `pathlib.Path` from `node.path`. The first component of `reportinfo()` can now be an `os.PathLike[str]` or a string, so callers that need path methods can wrap it in `Path`.

### Ignore hooks and norecursedirs

From pytest 7.4, a `pytest_ignore_collect` hook returning `False` can bypass `norecursedirs`. Return `None` for paths your hook leaves to pytest's configured ignore rules.

### Where directory collection is configured

In pytest 2.0, place a directory-collector customization in a `conftest.py` above the directory being collected. That makes the customization available when pytest chooses the directory's collector.

## Parameter values, IDs, and grouping

### IDs for long string and bytes parameters (release notes)

For auto-generated IDs of `str` and `bytes` values over 100 characters, `parametrize_long_str_id_strategy` defaults to `short`, which uses the argument name plus parameter index. Choose `legacy` to keep the full value, `sha256` to use a SHA-256 hex digest, or `disallow` to require an explicit ID via `ids=[...]` or `pytest.param(..., id=...)`.

```toml
[tool.pytest]
parametrize_long_str_id_strategy = "legacy"
```

### Keyword-only parametrization options (release notes)

`Metafunc.parametrize()` and `@pytest.mark.parametrize` now require `indirect`, `ids`, and `scope` to be passed by keyword. A positional argument in any of those slots raises `TypeError`.

```python
import pytest


@pytest.mark.parametrize("value", [1], ids=["one"], scope="module")
def test_positive(value):
    assert value > 0
```

### Single-argument parametrization with a trailing comma (9.1.0)

`@pytest.mark.parametrize("arg,", [(1,), (2,)])` now unpacks each tuple into `arg`, passing `1` and `2` to the two cases. This follows the same rules as passing `("arg",)` as the argument names.

### Additional types for explicit parameter IDs

Pytest 7.1 accepts bytes, complex numbers, compiled regular expressions, enum members, and objects with a `__name__` in explicit `ids` lists. For example, with `from re import compile` and `import pytest`, use `@pytest.mark.parametrize("value", [1, 2], ids=[compile("one"), compile("two")])` to use the pattern text as the IDs.

### Errors in parametrization ID functions

In pytest 4.1, exceptions from a callable passed as `ids=` fail collection. The error identifies the test node, the parameter value, and its index.

### Empty parameter sets can fail collection

Set `empty_parameter_set_mark = fail_at_collect` under `[pytest]` to make an empty parametrization a collection error in the pytest 3.9 series. The other choices are `skip` (the default) and `xfail`.

### Indirect parametrization scope

Since pytest 3.8.1, indirect parametrization infers scope from the fixtures being parametrized. An unrelated function-scoped dependency therefore leaves the inferred scope of an indirect session-scoped parameter intact.

### Parameters are captured when a fixture is declared

From pytest 3.3, `@pytest.fixture(params=cases)` freezes the parameter list when the decorator is called. Mutating `cases` after fixture declaration leaves the collected fixture parameters unchanged.

### Overriding a fixture's parametrization

Starting in pytest 2.7, fixture overrides can change whether a fixture is parametrized. A local `backend` fixture declared without `params=` can replace a shared parametrized `backend`, and an override can also add parameters to an unparametrized fixture.

### Grouping tests by fixture resources and parameter values (release notes)

From pytest 2.3, grouping tests by shared parametrized fixture resources can take precedence over file order.

Above function scope, pytest groups equal hashable parameter values even across separate parametrization calls, which can change test order and reduce fixture setups and teardowns. Unhashable values still group by parameter index.

### Public parameter set type (release notes)

Use `pytest.ParameterSet` for annotations and `isinstance()` checks on values returned by `pytest.param()`.

## Selection and markers

### Strict marker selection (release notes)

With `strict_markers` enabled, register every marker name used in a `-m` expression. For example, `pytest --strict-markers -m 'not slow'` requires `slow` to be registered even if no test uses it.

### Incidental attributes in keyword selection (release notes)

`-k` no longer matches incidental attributes on test functions, including `pytestmark` and bookkeeping attributes from `functools.wraps` and `functools.lru_cache`. Select the test by its actual marker name or test name.

### Keyword expressions and collection paths

Since pytest 6.0, `-k` ignores directory names outside the session root. Pytest 7.0 also allows literal forward slashes and backslashes in identifiers used with `-k` and `-m`.

Pytest 2.3.4 accepts `pytest -k 'TestClass and test_method'` to select a method in a class. Pytest 2.5 accepts parameter ID fragments such as `pytest -k '1.3'` and negated terms such as `pytest -k 'not None'`.

### Marks on callable parameter values

In pytest 2.7, use `pytest.mark.xfail(callback, reason="known failure")` as a parametrized value when `callback` is a callable. The `reason=` keyword disambiguates marking the parameter from decorating the callable.

### Skip and xfail on custom items

Pytest 2.6.3 applies skip and xfail marks to custom test items, such as tests a plugin collects from a non-Python file.

### Dynamic marker selection through item keywords

In pytest 2.3.4, assign `item.keywords["integration"] = True` during collection to make an item selectable with `py.test -m integration`. Keyword assignments on a parent node are visible to its descendants starting in pytest 2.3.0.

### Default marker objects (release notes)

`item.get_closest_marker("priority", default=pytest.mark.priority(1))` accepts a marker decorator as the fallback and returns its wrapped `pytest.Mark` when no matching marker is present.

### Marker type in node keywords (release notes)

`node.add_marker()` now stores a `pytest.Mark` in `node.keywords`, matching marks applied during collection. Plugins inspecting those entries receive the mark directly.

## Doctests

### Doctest string representation flags

Pytest 2.8 adds `ALLOW_UNICODE` for ignoring the `u` prefix in doctest string representations, and 2.9 adds `ALLOW_BYTES` for the `b` prefix. A doctest can enable both with `# doctest: +ALLOW_UNICODE, +ALLOW_BYTES`.

### Skipping doctest module import errors

Run `pytest --doctest-modules --doctest-ignore-import-errors` to skip modules that raise an import error during doctest collection. The option was added in pytest 2.7.

### Fixtures in doctest text files

Pytest 2.3.5 made the `getfixture()` helper available in doctests, so a doctest can request a value with `>>> config = getfixture("pytestconfig")`. Since 2.5, autouse fixtures and configured `usefixtures` also apply to doctest text files.
