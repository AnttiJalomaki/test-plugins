# Typing and introspection

## Annotations and type forms

### Deferred annotations in metaclasses
Version boundary: Added in 3.14.0b1

Use `annotationlib.get_annotate_from_class_namespace(namespace)` to retrieve the annotation function from the namespace passed to a metaclass. This replaces the prerelease helper `annotationlib.get_annotate_function()`.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Dataclasses with unresolved lazy imports in annotations
Version boundary: Changed in 3.15.1

`dataclasses.dataclass()` can process a class whose string annotation names an unresolvable lazy import, matching its behavior for non-string annotations.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Forward references to lazy imports
Version boundary: Changed in 3.15.0rc3

`annotationlib.ForwardRef.evaluate()` resolves lazy import proxies found in the namespace. If an import fails, `Format.FORWARDREF` yields a `ForwardRef` and `Format.VALUE` propagates the import’s exception.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Typing values that describe types
Version boundary: Added in 3.15

Use `typing.TypeForm[T]` for values that describe `T` or a type assignable to `T`, including expressions such as unions and parameterized generics. At runtime, `TypeForm(expr)` returns `expr` unchanged.

```python
from typing import TypeForm

schema: TypeForm[str | None] = str | None
assert TypeForm(schema) is schema
```

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

## Typing APIs and runtime checks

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

## AST and bytecode introspection

### Optional arguments to `dis.stack_effect()`
Version boundary: Changed in 3.13.0a1

When an opcode takes an argument, omitting `oparg` computes the stack effect for `oparg=0`. An argument supplied for an opcode that takes none is ignored.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### AST constructor defaults and validation
Version boundary: Changed in 3.13

Omitted optional, list, and `expr_context` fields default to `None`, `[]`, and `ast.Load()`, respectively. Missing required fields and unknown keyword arguments produce a `DeprecationWarning` and will raise an exception in 3.15. User-defined `ast.AST` subclasses opt in by defining `_field_types`.

Source: <https://docs.python.org/3/3.13.html>

### Inline caches in disassembled instructions
Version boundary: Changed in 3.13

`dis.get_instructions()` now exposes cache entries through `Instruction.cache_info`. Consumers of the iterator no longer receive separate cache instructions, and the deprecated `show_caches` argument to this function has no effect.

Source: <https://docs.python.org/3/3.13.html>

### Legacy code-object line tables
Version boundary: Removed in 3.15.0b1

Code objects no longer expose the deprecated `co_lnotab` attribute. `co_lines()` provides bytecode ranges and their source line numbers.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>
