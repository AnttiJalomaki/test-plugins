# Typing and introspection

## Annotation evaluation

### Deferred annotations in metaclasses
Version boundary: Added in 3.14.0b1

Use `annotationlib.get_annotate_from_class_namespace(namespace)` to retrieve the annotation function from the namespace passed to a metaclass. This replaces the prerelease helper `annotationlib.get_annotate_function()`.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Forward references to lazy imports
Version boundary: Changed in 3.15.0rc3

`annotationlib.ForwardRef.evaluate()` resolves lazy import proxies found in the namespace. If an import fails, `Format.FORWARDREF` yields a `ForwardRef` and `Format.VALUE` propagates the import’s exception.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Dataclasses with unresolved lazy imports in annotations
Version boundary: Changed in 3.15.1

`dataclasses.dataclass()` can process a class whose string annotation names an unresolvable lazy import, matching its behavior for non-string annotations.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## Type expressions and runtime checks

### Typing values that describe types
Version boundary: Added in 3.15

Use `typing.TypeForm[T]` for values that describe `T` or a type assignable to `T`, including expressions such as unions and parameterized generics. At runtime, `TypeForm(expr)` returns `expr` unchanged.

```python
from typing import TypeForm

schema: TypeForm[str | None] = str | None
assert TypeForm(schema) is schema
```

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

### Disjoint bases for typing
Version boundary: Added in 3.15

`@typing.disjoint_base` lets type checkers model multiple-inheritance restrictions, primarily for built-in or extension types. Descendants of a disjoint base cannot also inherit from another disjoint base unless one base descends from the other.

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

### Runtime checks on derived protocols
Version boundary: Deprecated in 3.15.0a6

Passing an undecorated `Protocol` subclass to `isinstance()` or `issubclass()` is deprecated even if its parent protocol has `@typing.runtime_checkable`. These checks will raise `TypeError` in Python 3.20.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Wildcard imports of `ByteString`
Version boundary: Removed in 3.15.0a1

Python removed `ByteString` from `typing.__all__` and `collections.abc.__all__`, so wildcard imports omit it. Both deprecated classes are scheduled for removal in Python 3.17.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## ctypes structure layout and initialization

### Explicit alignment for ctypes structures
Version boundary: Added in 3.13.0a5

Set `_align_` on a `ctypes.Structure` subclass to force its alignment, for example `_align_ = 16` for a 16-byte alignment.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Initialization of ctypes metaclasses
Version boundary: Changed in 3.13

Internal ctypes metaclasses now initialize in `__init__`. Subclasses should move custom work that ran after `super().__new__()` into `__init__`, and code creating a class should call the metaclass itself to run initialization.

Source: <https://docs.python.org/3/3.13.html>

### Forward declarations for ctypes pointers
Version boundary: Deprecated in 3.14

Passing a type name as a string to `ctypes.POINTER()` and using the internal `ctypes._pointer_type_cache` are deprecated. For a self-referential structure, create the type first and assign `_fields_` afterwards.

```python
import ctypes

class Node(ctypes.Structure):
    pass

Node._fields_ = [("next", ctypes.POINTER(Node))]
```

Source: <https://docs.python.org/3/3.14.html>

### Implicit MSVC layout for packed ctypes structures
Version boundary: Deprecated in 3.14

On non-Windows platforms, relying on `ctypes.Structure._pack_` to select the MSVC layout is deprecated and will stop working in Python 3.19. Set `_layout_ = "ms"` explicitly when you need that layout.

Source: <https://docs.python.org/3/3.14.html>
