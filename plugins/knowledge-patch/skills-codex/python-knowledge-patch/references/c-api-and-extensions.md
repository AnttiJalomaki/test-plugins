# C API and extensions

## Limited C API and Stable ABI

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

### Multiarch filenames for Stable ABI extensions
Version boundary: Changed in 3.15.0rc1

The import system accepts Stable ABI extension filenames containing a multiarch tuple, such as `foo.abi3-x86-64-linux-gnu.so`.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### `python3t.dll` on Windows builds with the GIL
Version boundary: Added in 3.15.0b1

Normal Windows installs of non-free-threaded builds include a `python3t.dll` that refers to the non-free-threaded runtime. Those builds can now load extensions linked to that DLL.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Reference counting in the Limited C API
Version boundary: Changed in 3.15.3

`Py_INCREF()`, `Py_XINCREF()`, `Py_DECREF()`, and `Py_XDECREF()` now use function calls for all Limited C API target versions, including targets older than 3.12.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Critical sections in Stable ABI extensions
Version boundary: Added in 3.15

The Stable ABI now includes `PyCriticalSection` and its related functions.

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

## Extension types and modules

### Garbage collection of managed instance dictionaries
Version boundary: Added in 3.13

A C extension type using `Py_TPFLAGS_MANAGED_DICT` must call `PyObject_VisitManagedDict()` from its traverse function and `PyObject_ClearManagedDict()` from its clear function.

Source: <https://docs.python.org/3/3.13.html>

### Qualified names for single-phase C submodules
Version boundary: Changed in 3.15.1

`PyImport_CreateModuleFromInitfunc()` sets the package context during the initialization call. A single-phase initializer that supplies only the last component of the submodule's name gets the full name from the spec.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Managed dictionaries inherited by C extension types
Version boundary: unversioned, documented as of 2026-12-21

`PyType_FromMetaclass()` and related functions now raise `TypeError` if the type would inherit a managed `__dict__` from a base other than the best base. Set `Py_TPFLAGS_MANAGED_DICT` explicitly in this case.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Unified C API definition slots
Version boundary: Added in 3.15

PEP 820 introduces `PyType_FromSlots()` for creating a type from a `PySlot` array. Both `Py_tp_base` and `Py_tp_bases` accept a single type or a tuple of types, and `Py_tp_bases` takes precedence when both are set.

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

### Legacy C type and module definition APIs
Version boundary: Deprecated in 3.15

PEP 820 soft deprecates `PyType_FromSpec()`, `PyType_FromSpecWithBases()`, `PyType_FromModuleAndSpec()`, `PyType_FromMetaclass()`, `PyModule_FromDefAndSpec()`, `PyModule_FromDefAndSpec2()`, and `PyModule_ExecDef()`.

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

### Metaclass selection for PyType_FromSpec
Version boundary: Changed in 3.12.0a1

`PyType_FromSpec()` selects a metaclass from the supplied bases and raises an error if their metaclasses conflict.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Unnamed struct sequence fields in the Stable ABI
Version boundary: Added in 3.11.0a2

Stable ABI extensions can use `PyStructSequence_UnnamedField` to mark an unnamed field in a struct sequence.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### C module callbacks before state allocation
Version boundary: Changed in 3.9.0a5

Python skips a C module’s `m_traverse`, `m_clear`, and `m_free` callbacks while `m_size > 0` and `PyModule_GetState()` returns `NULL`. This includes the interval between module creation and execution of `Py_mod_exec`.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## Function calls, values, and files

### Qualified C API type names
Version boundary: Added in 3.13.0a6

`PyType_GetFullyQualifiedName()` returns the module-qualified type name. It returns just the qualified name when the module name is `"builtins"` or is not a string. In `PyUnicode_FromFormat()`, use `%T` for an object’s type or `%N` when passing the type itself.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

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

### Unicode case mappings in the C API
Version boundary: unversioned, documented as of 2026-12-21

`Py_UNICODE_TOUPPER()`, `Py_UNICODE_TOLOWER()`, and `Py_UNICODE_TOTITLE()` now return Unicode simple case mappings. For example, `Py_UNICODE_TOUPPER(0x00DF)` returns `0x00DF` (`ß`).

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Qualified-name changes in C function watchers
Version boundary: Added in 3.15.0a1

Function watcher callbacks can receive `PyFunction_EVENT_MODIFY_QUALNAME` when the watched function’s `__qualname__` changes.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Custom vectorcall on Python functions
Version boundary: Added in 3.12.0a1

`PyFunction_SetVectorcall()` replaces the vectorcall implementation of a `PyFunctionObject`. Extensions that use it must preserve the behavior of the original function.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## Interpreter initialization and finalization

### Interpreter startup configuration by name
Version boundary: Added in 3.14.0a1

Embedders can create a `PyInitConfig`, set named options with `PyInitConfig_SetInt()`, `PyInitConfig_SetStr()`, or `PyInitConfig_SetStrList()`, and pass it to `Py_InitializeFromInitConfig()`. Use `PyInitConfig_GetError()` or `PyInitConfig_GetExitCode()` to retrieve initialization results and `PyInitConfig_Free()` to release the configuration.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### System logging defaults for embedded Python on Apple platforms
Version boundary: Changed in 3.14.0a6

`PyConfig.use_system_logger` redirects Python's standard output and standard error to the system log. It defaults to enabled on iOS and remains disabled by default on macOS.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Interned strings across interpreter restarts
Version boundary: Changed in 3.14

`Py_Finalize()` now deletes all interned strings. C extensions that retain them across interpreter restarts can crash and should release them during module shutdown.

Source: <https://docs.python.org/3/3.14.html>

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

## Frame locals and object references

### Frame locals in C extensions
Version boundary: Changed in 3.13

In optimized scopes, `PyFrame_GetLocals()` returns a write-through proxy. Use `PyEval_GetFrameLocals()` for a snapshot of the current frame, and drop calls to `PyFrame_FastToLocals()`, `PyFrame_FastToLocalsWithError()`, and `PyFrame_LocalsToFast()`, which now have no effect.

Source: <https://docs.python.org/3/3.13.html>

### Object uniqueness checks in C extensions
Version boundary: Added in 3.14

On free-threaded builds, use `PyUnstable_Object_IsUniquelyReferenced()` in place of `Py_REFCNT(op) == 1` to check for a unique reference. When checking a C API argument, `PyUnstable_Object_IsUniqueReferencedTemporary()` can replace the refcount test in some cases by checking for a unique temporary on the interpreter’s operand stack.

Source: <https://docs.python.org/3/3.14.html>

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
