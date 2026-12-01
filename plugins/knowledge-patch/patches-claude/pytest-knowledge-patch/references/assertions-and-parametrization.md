# Assertions, Parametrization, and Subtests

## Parameter values, IDs, and scopes

### IDs for long string and bytes parameters

*Attribution: `2026-10-pytest-dev-pytest-release-notes`.*

For auto-generated IDs of `str` and `bytes` values over 100 characters, `parametrize_long_str_id_strategy` defaults to `short`, which uses the argument name plus parameter index. Choose `legacy` to keep the full value, `sha256` to use a SHA-256 hex digest, or `disallow` to require an explicit ID via `ids=[...]` or `pytest.param(..., id=...)`.

```toml
[tool.pytest]
parametrize_long_str_id_strategy = "legacy"
```

### Single-argument parametrization with a trailing comma

*Attribution: `9.1.0`.*

`@pytest.mark.parametrize("arg,", [(1,), (2,)])` now unpacks each tuple into `arg`, passing `1` and `2` to the two cases. This follows the same rules as passing `("arg",)` as the argument names.

### Additional types for explicit parameter IDs

*Attribution: `changelog-part-002`.*

Pytest 7.1 accepts bytes, complex numbers, compiled regular expressions, enum members, and objects with a `__name__` in explicit `ids` lists. For example, with `from re import compile` and `import pytest`, use `@pytest.mark.parametrize("value", [1, 2], ids=[compile("one"), compile("two")])` to use the pattern text as the IDs.

### Errors in parametrization ID functions

*Attribution: `changelog-part-003`.*

In pytest 4.1, exceptions from a callable passed as `ids=` fail collection. The error identifies the test node, the parameter value, and its index.

### Empty parameter sets can fail collection

*Attribution: `changelog-part-003`.*

Set `empty_parameter_set_mark = fail_at_collect` under `[pytest]` to make an empty parametrization a collection error in the pytest 3.9 series. The other choices are `skip` (the default) and `xfail`.

### Indirect parametrization scope

*Attribution: `changelog-part-003`.*

Since pytest 3.8.1, indirect parametrization infers scope from the fixtures being parametrized. An unrelated function-scoped dependency therefore leaves the inferred scope of an indirect session-scoped parameter intact.

### Grouping of higher-scoped parameters

*Attribution: `2026-10-pytest-dev-pytest-release-notes`.*

Above function scope, pytest groups equal hashable parameter values even across separate parametrization calls, which can change test order and reduce fixture setups and teardowns. Unhashable values still group by parameter index.

### Marks on callable parameter values

*Attribution: `pytest-8.4.2-changelog-part-004`.*

In pytest 2.7, use `pytest.mark.xfail(callback, reason="known failure")` as a parametrized value when `callback` is a callable. The `reason=` keyword disambiguates marking the parameter from decorating the callable.

### Public parameter set type

*Attribution: `2026-10-pytest-dev-pytest-release-notes`.*

Use `pytest.ParameterSet` for annotations and `isinstance()` checks on values returned by `pytest.param()`.

## Subtests and expected failures

### Built-in subtests

*Attribution: `9.0.0`.*

Use the `subtests` fixture for cases discovered during test execution. Each `subtests.test(...)` block reports its own failure or error and lets the surrounding test continue. Pytest also supports `unittest.TestCase.subTest`, and the failure-report format is experimental.

```python
import pytest


def test_names(subtests: pytest.Subtests):
    for name in ("alpha", "beta"):
        with subtests.test(name=name):
            assert name.isalpha()
```

### Subtest contexts with pytest-xdist

*Attribution: `9.1.0`.*

Subtests can now run under `pytest-xdist` when their context values include objects that cannot be JSON-serialized.

### Exception matchers for expected failures

*Attribution: `8.4.0`.*

Use `@pytest.mark.xfail(raises=pytest.RaisesGroup(ValueError))` to expect a group containing one `ValueError`. The `raises=` argument also accepts `pytest.RaisesExc`, which can apply a `check=` predicate to an individual exception.

### Running through imperative expected failures

*Attribution: `changelog-part-004`.*

Since pytest 2.5, `pytest --runxfail` makes calls to `pytest.xfail()` no-ops, so execution continues past the call. The flag also ignores `xfail` marks.

### Expected failures during setup and teardown

*Attribution: `pytest-9.0.2-changelog-part-004`.*

In pytest 2.0.1, a failure in setup or teardown directly associated with an `xfail`-marked test is reported as XFAIL. The rule applies to phases tied to the individual test.

## Exception and warning assertions

### Generic exception-group types in raises

*Attribution: `changelog-part-001`.*

Pytest 8.4 accepts `ExceptionGroup[Exception]` and `BaseExceptionGroup[BaseException]` in `pytest.raises()` to preserve the type of `excinfo.value`. Use `pytest.RaisesGroup` to check the types of member exceptions. Other type arguments, such as `ExceptionGroup[ValueError]`, raise an error.

```python
import pytest

with pytest.raises(ExceptionGroup[Exception]) as excinfo:
    raise ExceptionGroup("failed checks", [ValueError("invalid input")])
assert excinfo.value.message == "failed checks"
```

### Empty and exact-message patterns in raises

*Attribution: `changelog-part-001`.*

Pytest 8.4 warns on `pytest.raises(..., match="")` because the pattern matches every message. Use `match="^$"` for an empty message. An anchored pattern such as `"^" + re.escape(expected) + "$"` produces a string diff on mismatch.

### Callable assertion helpers

*Attribution: `9.1.0`.*

The callable forms of `pytest.raises`, `pytest.warns`, and `pytest.deprecated_call` now type-check arguments against the target callable and accept the callable as `func=`.

### Closest warning category in recwarn

*Attribution: `changelog-part-001`.*

In pytest 8, `recwarn.pop(UserWarning)` prefers a warning whose category is exactly `UserWarning` over an earlier warning from a subclass.

### Matching deprecation warnings

*Attribution: `changelog-part-003`.*

The pytest 3.9 series accepts a message pattern in the context-manager form, such as `with pytest.deprecated_call(match="old API"):`. A missing matching warning now raises `pytest.fail.Exception`.

### Module filters for re-emitted warnings

*Attribution: `2026-10-pytest-dev-pytest-release-notes`.*

`pytest.warns()` now derives the module from the warning's filename when re-emitting an unmatched warning. Module-specific warning filters apply using that derived name.

## Approximate comparisons

### Approximate dates and durations

*Attribution: `9.1.0`.*

`pytest.approx` accepts `datetime` and `timedelta` values. Supply an explicit tolerance as a `timedelta`, using `abs=` for datetimes and either `abs=` or `rel=` for durations.

```python
from datetime import datetime, timedelta

import pytest

expected = datetime(2026, 6, 13, 12)
actual = expected + timedelta(milliseconds=2)
assert actual == pytest.approx(expected, abs=timedelta(milliseconds=5))
```

### Boolean values in approximate comparisons

*Attribution: `changelog-part-001`.*

`pytest.approx()` treats booleans as unequal to numeric zero and one. Pytest 8.4 restores equality between matching Python `bool` and NumPy `bool_` values after a regression in 8.3.4 and 8.3.5.

### Nested values in approximate comparisons

*Attribution: `2026-10-pytest-dev-pytest-release-notes`.*

`pytest.approx()` now raises `TypeError` for mixed-type nested containers too, such as a list of dictionaries. Compare individual rows or fields to apply tolerances to nested values.

### Decimal tolerances in approximate comparisons

*Attribution: `2026-10-pytest-dev-pytest-release-notes`.*

For a `Decimal` comparison, a float passed as `rel=` or `abs=` can emit `pytest.PytestApproxDecimalToleranceWarning` when the tolerance is widened to the exact binary value of an inexact float. Pass an exact decimal tolerance, such as `abs=Decimal("0.1")`.

### Public approximate comparison type

*Attribution: `2026-10-pytest-dev-pytest-release-notes`.*

Use `pytest.Approx` for annotations and `isinstance()` checks on values returned by `pytest.approx()`.

## Assertion explanations and diffs

### Configurable assertion truncation

*Attribution: `8.4.0`.*

Set line and character thresholds for truncating assertion output in `pytest.ini`.

```ini
[pytest]
truncation_limit_lines = 20
truncation_limit_chars = 1500
```

### String assertion diff style

*Attribution: `9.1.0`.*

The `assertion_text_diff_style` setting can display failed string equality comparisons as separate `Left:` and `Right:` blocks.

### Full function arguments in assertion output

*Attribution: `changelog-part-001`.*

Use `pytest -vvv` to show untruncated function arguments in assertion explanations.
