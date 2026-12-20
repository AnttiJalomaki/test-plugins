# C API and extensions

## Extension ABI and module initialization

### Standard headers in the Limited C API

Version boundary: Changed in 3.13.0a2

`Python.h` omits `<ctype.h>` and `<unistd.h>` when targeting Limited C API version 3.13 or newer. Include the relevant header directly when using declarations such as `isalpha()` or `getpid()`.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Stable ABI for free-threaded extensions

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

Version boundary: Added in 3.15.0b1

PEP 803 introduces the `abi3t` stable ABI for free-threaded builds. Starting in 3.15.0a8, extensions created from a slots array using `PyModule_FromSlotsAndSpec()` or a `PyModExport_<modulename>` hook must include a `Py_mod_abi` slot.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Targeting the free-threaded Stable ABI

Version boundary: Added in 3.15

When compiling directly or writing a build tool, select `abi3t` with `Py_TARGET_ABI3T`. Porting typically means using a negative `basicsize` with `PyObject_GetTypeData()` for instance storage and exporting through `PyModExport_*` with `PySlot`.

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

### `python3t.dll` on Windows builds with the GIL

Version boundary: Added in 3.15.0b1

Normal Windows installs of non-free-threaded builds include a `python3t.dll` that refers to the non-free-threaded runtime. Those builds can now load extensions linked to that DLL.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Multiarch filenames for Stable ABI extensions

Version boundary: Changed in 3.15.0rc1

The import system accepts Stable ABI extension filenames containing a multiarch tuple, such as `foo.abi3-x86-64-linux-gnu.so`.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Qualified names for single-phase C submodules

Version boundary: Changed in 3.15.1

`PyImport_CreateModuleFromInitfunc()` sets the package context during the initialization call. A single-phase initializer that supplies only the last component of the submodule's name gets the full name from the spec.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## Embedding and interpreter lifecycle

### Interned strings across interpreter restarts

Version boundary: Changed in 3.14

`Py_Finalize()` now deletes all interned strings. C extensions that retain them across interpreter restarts can crash and should release them during module shutdown.

Source: <https://docs.python.org/3/3.14.html>

### Interpreter startup configuration by name

Version boundary: Added in 3.14.0a1

Embedders can create a `PyInitConfig`, set named options with `PyInitConfig_SetInt()`, `PyInitConfig_SetStr()`, or `PyInitConfig_SetStrList()`, and pass it to `Py_InitializeFromInitConfig()`. Use `PyInitConfig_GetError()` or `PyInitConfig_GetExitCode()` to retrieve initialization results and `PyInitConfig_Free()` to release the configuration.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### System logging defaults for embedded Python on Apple platforms

Version boundary: Changed in 3.14.0a6

`PyConfig.use_system_logger` redirects Python's standard output and standard error to the system log. It defaults to enabled on iOS and remains disabled by default on macOS.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Finalization-safe C interpreter access

Version boundary: Added in 3.15

Interpreter guards prevent finalization, interpreter views provide thread-safe access when an interpreter may be finalizing or deleted, and new thread-state attachment and detachment APIs protect against finalization. The `PyGILState` family is soft deprecated and will continue to work, with no removal planned.

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

### Replacing removed C initialization getters

Version boundary: Removed in 3.15

Use `PyConfig_Get("module_search_paths")` for `Py_GetPath()`, `PyConfig_Get("executable")` for `Py_GetProgramFullPath()` and `Py_GetProgramName()`, and `PyConfig_Get("home")` for `Py_GetPythonHome()`. Replace `Py_GetPrefix()` and `Py_GetExecPrefix()` with `PyConfig_Get("base_prefix")` and `PyConfig_Get("base_exec_prefix")`, or use the `prefix` and `exec_prefix` keys for virtual-environment-aware values.

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

### Exit codes from `Py_RunMain()`

Version boundary: Changed in 3.15.0b4

`Py_RunMain()` returns an exit code to the embedder after running a script, a command, or the REPL, without calling `Py_Exit()`.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## Object access and lifetime

### Qualified C API type names

Version boundary: Added in 3.13.0a6

`PyType_GetFullyQualifiedName()` returns the module-qualified type name. It returns just the qualified name when the module name is `"builtins"` or is not a string. In `PyUnicode_FromFormat()`, use `%T` for an object’s type or `%N` when passing the type itself.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Frame locals in C extensions

Version boundary: Changed in 3.13

In optimized scopes, `PyFrame_GetLocals()` returns a write-through proxy. Use `PyEval_GetFrameLocals()` for a snapshot of the current frame, and drop calls to `PyFrame_FastToLocals()`, `PyFrame_FastToLocalsWithError()`, and `PyFrame_LocalsToFast()`, which now have no effect.

Source: <https://docs.python.org/3/3.13.html>

### Garbage collection of managed instance dictionaries

Version boundary: Added in 3.13

A C extension type using `Py_TPFLAGS_MANAGED_DICT` must call `PyObject_VisitManagedDict()` from its traverse function and `PyObject_ClearManagedDict()` from its clear function.

Source: <https://docs.python.org/3/3.13.html>

### Object uniqueness checks in C extensions

Version boundary: Added in 3.14

On free-threaded builds, use `PyUnstable_Object_IsUniquelyReferenced()` in place of `Py_REFCNT(op) == 1` to check for a unique reference. When checking a C API argument, `PyUnstable_Object_IsUniqueReferencedTemporary()` can replace the refcount test in some cases by checking for a unique temporary on the interpreter’s operand stack.

Source: <https://docs.python.org/3/3.14.html>

## Native values and file access

### Native integer import and export in the C API

Version boundary: Added in 3.14.0a3

C extensions can export a Python integer with `PyLong_Export()`, query the native digit layout with `PyLong_GetNativeLayout()`, and release the export with `PyLong_FreeExport()`. To construct an integer from native digits, use `PyLongWriter_Create()` and complete it with `PyLongWriter_Finish()` or abandon it with `PyLongWriter_Discard()`.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Opening files from Python path objects in C

Version boundary: Added in 3.14.0a4

`Py_fopen()` takes a Python path object and sets a Python exception on failure. Pair it with `Py_fclose()` for Windows compatibility.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Tuple arguments for borrowed C API values

Version boundary: Deprecated in 3.14.0b1

For the `(items)` format in `PyArg_ParseTuple()` and related parsers, passing a non-tuple sequence is deprecated when any item supplies a borrowed buffer or reference. For example, a group parsed with `(O)` should receive a tuple.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Building `bytes` in C

Version boundary: Added in 3.15

Use `PyBytesWriter_Create()` to start a writer, `PyBytesWriter_WriteBytes()` to fill it, and `PyBytesWriter_Finish()` to produce a `bytes` object or `PyBytesWriter_Discard()` to abandon it. `PyBytes_FromStringAndSize(NULL, len)` and `_PyBytes_Resize()` are soft deprecated in favor of the writer API.

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

## ctypes structures and metaclasses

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

## Argument Clinic

### Phasing in Argument Clinic calling conventions

Version boundary: Added in 3.13.0a1

Use `/ [from 3.15]` to phase in positional-only parameters before the marker, or `* [from 3.15]` to phase in keyword-only parameters after it. Clinic generates deprecation warnings for calls that use the old convention.

```c
/*[clinic input]
module example
example.render
    value: object
    * [from 3.15]
    compact: bool = False

Render a value.
[clinic start generated code]*/
```

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Previewing Argument Clinic changes

Version boundary: Added in 3.15.1

Argument Clinic's `--dry-run` lists the files it would change. Its `--diff` prints a unified diff to standard output. Neither option modifies files.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>
