# Typing and introspection

## Annotations, signatures, and forward references

### Annotations in metaclasses

*(3.14.0)*

Use `annotationlib.get_annotate_from_class_namespace(namespace)` to retrieve the annotation function from the namespace passed to a metaclass before the class exists. This helper supersedes the earlier `annotationlib.get_annotate_function()` name.

### Forward-reference reevaluation

*(3.14.0)*

`annotationlib.ForwardRef.evaluate()` reevaluates the reference on each call, so a change in the namespace can change the result. Pass `format=annotationlib.Format.FORWARDREF` to preserve references that are still unresolved.

### Annotation formats in function signatures

*(whatsnew-3.14)*

Use `inspect.signature(func, annotation_format=annotationlib.Format.FORWARDREF)` to inspect a signature while retaining unresolved annotations as forward references. With `Format.STRING`, call `sig.format(unquote_annotations=True)` to display the annotation text without surrounding quotes.

### Signatures of type evaluators

*(3.15.0b3)*

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

`inspect.signature()` now works on lazy evaluators for type aliases and type parameters. Introspection tools can obtain their signatures without evaluating the alias or type parameter.

### Dataclass annotations referring to lazy imports

*(2026-10-python-release-notes-1)*

`@dataclass` can decorate a class whose string annotation names an unresolved lazy import, even when the import cannot be resolved during decoration.

## Type relationships and dictionary policies

### Union identity and introspection

*(whatsnew-3.14)*

`typing.Union` and `types.UnionType` are aliases, so `isinstance(int | str, typing.Union)` works in 3.14. Compare unions with `==`, since repeated `typing.Union[int, str]` constructions can produce distinct objects, and use `typing.get_origin()` and `typing.get_args()` to inspect them.

### Disjoint bases for typing

*(3.15.0b3)*

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

Decorate classes with `@typing.disjoint_base` so type checkers can rule out a common subclass of unrelated disjoint bases.

### Type expressions as arguments

*(3.15.0b3)*

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

Annotate a parameter with `typing.TypeForm[T]` when it accepts a runtime expression representing a type, such as `int | str`. It can express the relationship between that type expression and a result annotated with `T`.

### Variance and bounds for type variable tuples

*(3.15.0b3)*

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

`typing.TypeVarTuple()` now accepts `bound`, `covariant`, `contravariant`, and `infer_variance` keyword arguments.

### Typed dictionaries with explicit extra-key policies

*(whatsnew-3.15)*

Use `closed=True` to forbid undeclared keys, or specify `extra_items` to give undeclared keys a value type.

```python
from typing import TypedDict

class Metrics(TypedDict, extra_items=float):
    name: str
```

### Runtime checks on derived protocols

*(changelog-3-15)*

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

Apply `@typing.runtime_checkable` directly to a derived protocol used in `isinstance()` or `issubclass()`. Relying on the decorator from a parent protocol is deprecated and will raise `TypeError` in Python 3.20.

## ASTs, symbols, and runtime inspection

### AST constructor defaults and validation

*(whatsnew-3.13)*

AST node constructors now default omitted optional fields to `None`, list fields to `[]`, and expression contexts to `ast.Load()`. Omitting other required fields or supplying unknown keywords emits `DeprecationWarning`. Custom `ast.AST` subclasses opt into these rules by defining `_field_types`.

*(3.15.0b3)*

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

AST constructors now raise `TypeError` when you omit a required field or supply an unknown keyword. Instantiating abstract nodes such as `ast.expr` is deprecated for removal in 3.20.

### Compiler-recorded instance attributes

*(whatsnew-3.13)*

`cls.__static_attributes__` is a tuple of names assigned via `self.name` in functions defined in the class body. Introspection tools can read it before any instance is created.

### References inside inlined comprehensions

*(2026-10-python-release-notes-2)*

`symtable.Symbol.is_referenced()` now reports local and nonlocal symbols in function scopes as referenced when their only uses are in inlined comprehensions.

### Generator and coroutine states

*(changelog-3-15)*

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

Generators, coroutines, and async generators expose `gi_state`, `cr_state`, and `ag_state`, respectively. These attributes return the same state strings as the corresponding `inspect` helpers, such as `GEN_RUNNING`.
