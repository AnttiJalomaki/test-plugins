# Assertions, exceptions, and logging

Headings labeled “release notes” attribute guidance to `2026-10-pytest-dev-pytest-release-notes`.

## Exception matching and expected failures

### Exception-group types and xfail matchers (8.4.0)

Pytest 8.4 accepts `ExceptionGroup[Exception]` and `BaseExceptionGroup[BaseException]` in `pytest.raises()` to preserve the type of `excinfo.value`. Use `pytest.RaisesGroup` to check the types of member exceptions. Other type arguments, such as `ExceptionGroup[ValueError]`, raise an error.

```python
import pytest

with pytest.raises(ExceptionGroup[Exception]) as excinfo:
    raise ExceptionGroup("failed checks", [ValueError("invalid input")])
assert excinfo.value.message == "failed checks"
```

Use `@pytest.mark.xfail(raises=pytest.RaisesGroup(ValueError))` to expect a group containing one `ValueError`. The `raises=` argument also accepts `pytest.RaisesExc`, which can apply a `check=` predicate to an individual exception.

### Empty and exact-message patterns in raises

Pytest 8.4 warns on `pytest.raises(..., match="")` because the pattern matches every message. Use `match="^$"` for an empty message. An anchored pattern such as `"^" + re.escape(expected) + "$"` produces a string diff on mismatch.

### Callable assertion helpers (9.1.0)

The callable forms of `pytest.raises`, `pytest.warns`, and `pytest.deprecated_call` now type-check arguments against the target callable and accept the callable as `func=`.

### Running through imperative expected failures

Since pytest 2.5, `pytest --runxfail` makes calls to `pytest.xfail()` no-ops, so execution continues past the call. The flag also ignores `xfail` marks.

### Expected failures during setup and teardown

In pytest 2.0.1, a failure in setup or teardown directly associated with an `xfail`-marked test is reported as XFAIL. The rule applies to phases tied to the individual test.

## Assertion output

### Configurable assertion truncation (8.4.0)

Set line and character thresholds for truncating assertion output in `pytest.ini`.

```ini
[pytest]
truncation_limit_lines = 20
truncation_limit_chars = 1500
```

### String assertion diff style (9.1.0)

The `assertion_text_diff_style` setting can display failed string equality comparisons as separate `Left:` and `Right:` blocks.

### Full function arguments in assertion output

Use `pytest -vvv` to show untruncated function arguments in assertion explanations.

## Approximate comparisons

### Approximate dates and durations (9.1.0)

`pytest.approx` accepts `datetime` and `timedelta` values. Supply an explicit tolerance as a `timedelta`, using `abs=` for datetimes and either `abs=` or `rel=` for durations.

```python
from datetime import datetime, timedelta

import pytest

expected = datetime(2026, 6, 13, 12)
actual = expected + timedelta(milliseconds=2)
assert actual == pytest.approx(expected, abs=timedelta(milliseconds=5))
```

### Boolean values in approximate comparisons

`pytest.approx()` treats booleans as unequal to numeric zero and one. Pytest 8.4 restores equality between matching Python `bool` and NumPy `bool_` values after a regression in 8.3.4 and 8.3.5.

### Nested values in approximate comparisons (release notes)

`pytest.approx()` now raises `TypeError` for mixed-type nested containers too, such as a list of dictionaries. Compare individual rows or fields to apply tolerances to nested values.

### Decimal tolerances in approximate comparisons (release notes)

For a `Decimal` comparison, a float passed as `rel=` or `abs=` can emit `pytest.PytestApproxDecimalToleranceWarning` when the tolerance is widened to the exact binary value of an inexact float. Pass an exact decimal tolerance, such as `abs=Decimal("0.1")`.

### Public approximate comparison type (release notes)

Use `pytest.Approx` for annotations and `isinstance()` checks on values returned by `pytest.approx()`.

## Capturing output and logs

### Capture output while forwarding it (8.4.0)

The `capteesys` fixture captures Python stdout and stderr while forwarding them to the handler selected by `--capture=`. Run this test with `pytest --capture=tee-sys` to see the printed line live and assert on it in the test.

```python
def test_output(capteesys):
    print("ready")
    assert capteesys.readouterr().out == "ready\n"
```

### Capture from non-propagating loggers (9.1.0)

Pytest now captures records from loggers with `propagate = False` in `caplog` and in captured-log test reports.

### Capture globally disabled logs

Since pytest 7.4, `caplog.set_level()` and `caplog.at_level()` temporarily lift the `logging.disable()` threshold if it blocks the requested capture level.

### Capture and report log levels

`caplog.set_level()` can override the configured `log_level` for fixture assertions. The captured log section in a failure report still uses the configured report threshold when `caplog.set_level()` or `caplog.at_level()` changes the fixture's level.

### Logging format errors propagate

Since pytest 6.0, errors formatting a captured log message can fail the test, such as a log call that supplies too few arguments for its format string. Setting `logging.raiseExceptions = False` suppresses that propagation.

### Appending to the log file

Use `pytest --log-file=tests.log --log-file-mode=a` to retain logs from earlier runs. The default mode `w` truncates the file.

### Indenting multiline log messages

Multiline log indentation is off by default from pytest 5.3. Enable automatic indentation with `pytest --log-auto-indent=on` or set `log_auto_indent = on` under `[pytest]` in `pytest.ini`.
