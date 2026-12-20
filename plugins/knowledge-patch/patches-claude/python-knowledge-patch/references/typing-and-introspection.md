# Typing and introspection

## Annotations, protocols, and sentinels

### Deferred annotations in metaclasses
Version boundary: Added in 3.14.0b1

Use `annotationlib.get_annotate_from_class_namespace(namespace)` to retrieve the annotation function from the namespace passed to a metaclass. This replaces the prerelease helper `annotationlib.get_annotate_function()`.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Dataclasses with unresolved lazy imports in annotations
Version boundary: Changed in 3.15.1

`dataclasses.dataclass()` can process a class whose string annotation names an unresolvable lazy import, matching its behavior for non-string annotations.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Disjoint bases for typing
Version boundary: Added in 3.15

`@typing.disjoint_base` lets type checkers model multiple-inheritance restrictions, primarily for built-in or extension types. Descendants of a disjoint base cannot also inherit from another disjoint base unless one base descends from the other.

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

### Runtime checks on derived protocols
Version boundary: Deprecated in 3.15.0a6

Passing an undecorated `Protocol` subclass to `isinstance()` or `issubclass()` is deprecated even if its parent protocol has `@typing.runtime_checkable`. These checks will raise `TypeError` in Python 3.20.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Built-in named sentinels
Version boundary: Added in 3.15

`sentinel` creates unique values that preserve identity when copied and can appear directly in union annotations. A sentinel can be pickled when it is importable by module and name.

```python
MISSING = sentinel("MISSING")
value: str | MISSING = MISSING
```

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

## Bytecode inspection

### Optional arguments to `dis.stack_effect()`
Version boundary: Changed in 3.13.0a1

When an opcode takes an argument, omitting `oparg` computes the stack effect for `oparg=0`. An argument supplied for an opcode that takes none is ignored.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Inline caches in disassembled instructions
Version boundary: Changed in 3.13

`dis.get_instructions()` now exposes cache entries through `Instruction.cache_info`. Consumers of the iterator no longer receive separate cache instructions, and the deprecated `show_caches` argument to this function has no effect.

Source: <https://docs.python.org/3/3.13.html>

### Legacy code-object line tables
Version boundary: Removed in 3.15.0b1

Code objects no longer expose the deprecated `co_lnotab` attribute. `co_lines()` provides bytecode ranges and their source line numbers.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>
