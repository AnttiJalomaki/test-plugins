# Typing and introspection

## Types and annotations

### Deferred annotations in metaclasses

Version boundary: Added in 3.14.0b1

Use `annotationlib.get_annotate_from_class_namespace(namespace)` to retrieve the annotation function from the namespace passed to a metaclass. This replaces the prerelease helper `annotationlib.get_annotate_function()`.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Disjoint bases for typing

Version boundary: Added in 3.15

`@typing.disjoint_base` lets type checkers model multiple-inheritance restrictions, primarily for built-in or extension types. Descendants of a disjoint base cannot also inherit from another disjoint base unless one base descends from the other.

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

### Runtime checks on derived protocols

Version boundary: Deprecated in 3.15.0a6

Passing an undecorated `Protocol` subclass to `isinstance()` or `issubclass()` is deprecated even if its parent protocol has `@typing.runtime_checkable`. These checks will raise `TypeError` in Python 3.20.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Dataclasses with unresolved lazy imports in annotations

Version boundary: Changed in 3.15.1

`dataclasses.dataclass()` can process a class whose string annotation names an unresolvable lazy import, matching its behavior for non-string annotations.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## AST construction

### AST constructor defaults and validation

Version boundary: Changed in 3.13

Omitted optional, list, and `expr_context` fields default to `None`, `[]`, and `ast.Load()`, respectively. Missing required fields and unknown keyword arguments produce a `DeprecationWarning` and will raise an exception in 3.15. User-defined `ast.AST` subclasses opt in by defining `_field_types`.

Source: <https://docs.python.org/3/3.13.html>
