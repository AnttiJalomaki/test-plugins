# C API and extensions

## Building extensions and selecting an ABI

### Building free-threaded Windows extensions (3.13.0)

When compiling against a standard Windows installation of free-threaded CPython 3.13, pass `/DPy_GIL_DISABLED` to MSVC so `Python.h` exposes the matching configuration.

### Windows extension linking (3.14.0)

Define `Py_NO_LINK_LIB` before including `Python.h` to disable the Windows header's automatic `python3*.lib` linking directives when supplying the import library explicitly.

### Stable ABI for free-threaded extensions (3.15.0b3)

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

Python 3.15 introduces the `abi3t` stable ABI for free-threaded builds. On non-Windows free-threaded builds, using `Py_LIMITED_API` no longer requires separately defining `Py_GIL_DISABLED`.

### Targeting the free-threaded Stable ABI (whatsnew-3.15)

To target `abi3t` directly, set `Py_TARGET_ABI3T`, use a `PyModExport_*` entry point, and migrate extension instance storage to the type-data API using a negative `basicsize` and `PyObject_GetTypeData()`. Build a separate `cp315t` extension if the extension or its build tooling cannot target `abi3t`.

### Stable ABI extension filenames (changelog-3-15)

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

CPython recognizes stable ABI extension filenames that include a multiarch tuple, such as `foo.abi3-x86-64-linux-gnu.so`. On Windows, standard builds with the GIL can also load extensions linked to `python3t.dll`.

### Additional Stable and Limited API functions (changelog-3-15)

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

The Stable ABI now includes `PyCriticalSection` and its related functions, plus `Py_SIZE()`, `Py_IS_TYPE()`, and `Py_SET_SIZE()`. The integer digit APIs, including `PyLong_Export()` and the `PyLongWriter` functions, are available in the Limited API.

### Fast sequence macros in the Limited API (whatsnew-3.14)

The Limited API drops `PySequence_Fast_GET_SIZE`, `PySequence_Fast_GET_ITEM`, and `PySequence_Fast_ITEMS`. Use public sequence operations such as `PySequence_Size()` and `PySequence_GetItem()`, and account for the new reference returned by `PySequence_GetItem()`.

## Exporting modules and defining types

### Slot-based C extension exports (3.15.0b3)

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

Extensions can expose a `PyModExport_<modulename>` entry point using `PyMODEXPORT_FUNC`. Include the mandatory `Py_mod_abi` slot when using this export hook or constructing a module with `PyModule_FromSlotsAndSpec()`.

### Qualified names for single-phase C submodules (2026-10-python-release-notes-1)

`PyImport_CreateModuleFromInitfunc()` now sets the package context while invoking the init function. A single-phase extension submodule defined with its short name receives the fully qualified name from the spec.

### Slot-defined C types (whatsnew-3.15)

Use `PyType_FromSlots()` with `PySlot` entries such as `Py_tp_name` and a `PySlot_END` terminator. `Py_tp_bases` and `Py_tp_base` each accept a type or tuple of types, and `Py_tp_bases` takes precedence when both are supplied.

### Accessing static type dictionaries from C (3.13.0)

Use `PyType_GetDict(type)` to look up a type’s internal dictionary. Static built-in types now keep `tp_dict` set to `NULL`.

### Garbage collection in C extension types (whatsnew-3.15)

Types that set `Py_TPFLAGS_MANAGED_DICT` or `Py_TPFLAGS_MANAGED_WEAKREF` must also set `Py_TPFLAGS_HAVE_GC`. Use the `_DuringGC` accessors, such as `PyObject_GetTypeData_DuringGC()` and `PyType_GetModuleState_DuringGC()`, when accessing type data or module state in `tp_traverse`.

## Managing references and dictionary access

### Dictionary defaults with strong references (3.13.0)

`PyDict_SetDefaultRef(dict, key, fallback, &value)` returns `1` for an existing key and `0` for a new entry, with a strong reference in `value` in either case. A return of `-1` indicates an error.

### Module attribute ownership in C (3.13.0)

`PyModule_Add(module, name, value)` consumes the caller’s reference to `value` even when the call fails.

### Free-threaded C dictionary iteration (3.14.0)

Hold a dictionary's critical section from `Py_BEGIN_CRITICAL_SECTION(dict)` through `Py_END_CRITICAL_SECTION()` around the entire `PyDict_Next()` loop on a free-threaded build. Acquire strong references to keys or values before releasing the section if they need to outlive it.

### Object uniqueness checks in C (whatsnew-3.14)

On free-threaded builds, use `PyUnstable_Object_IsUniquelyReferenced()` in place of `Py_REFCNT(obj) == 1` to test for a unique reference. When checking whether an incoming Python argument is a unique temporary on the interpreter stack, use `PyUnstable_Object_IsUniqueReferencedTemporary()`.

### Deferred reference counting (3.15.0b3)

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

`PyUnstable_Object_EnableDeferredRefcount()` returns `0` for an object outside garbage collector tracking. Check its return value before assuming deferred reference counting is active.

## Accessing frame locals and checking lookup errors

### Frame locals in C extensions (whatsnew-3.13)

In optimized scopes, `PyFrame_GetLocals(frame)` now returns a write-through proxy. Use `PyEval_GetFrameLocals()` for a snapshot of the current optimized frame, and remove calls to `PyFrame_FastToLocals()`, `PyFrame_FastToLocalsWithError()`, or `PyFrame_LocalsToFast()`, which now have no effect.

### Checking C attribute and mapping lookup failures (whatsnew-3.13)

Legacy C helpers such as `PyObject_HasAttr()` and `PyMapping_HasKey()` now report suppressed exceptions through `sys.unraisablehook()`. Use `PyObject_HasAttrWithError()` or `PyMapping_HasKeyWithError()` to handle the error in the caller, checking for `-1` before using the `0` or `1` result.

## Working with buffers and writers

### Buffer flags for C extensions (3.13.0)

`PyObject_GetBuffer()` and `PyBuffer_FillInfo()` raise `SystemError` for `PyBUF_READ` and `PyBUF_WRITE`. Reserve those flags for memoryview APIs and use `PyBUF_WRITABLE` when requesting a writable buffer.

### Building bytes in C (3.15.0b3)

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

Create a `PyBytesWriter` with `PyBytesWriter_Create()`, append with `PyBytesWriter_WriteBytes()`, and produce a `bytes` object with `PyBytesWriter_Finish()`. If you abandon the write before finishing, release the writer with `PyBytesWriter_Discard()`.

### C bytes writer allocation failures (2026-10-python-release-notes-1)

`PyBytesWriter_Resize()` preserves the writer's previous state if allocation fails.

### Public Unicode writer in C (whatsnew-3.14)

Migrate `_PyUnicodeWriter_Init()` to `PyUnicodeWriter_Create()` and `_PyUnicodeWriter_Dealloc()` to `PyUnicodeWriter_Discard()`. Append with public functions such as `PyUnicodeWriter_WriteStr()` and produce the `str` with `PyUnicodeWriter_Finish()`.

### C file handles from Python paths (3.14.0)

Open a C stream from a Python path object with `Py_fopen(path, mode)`, which sets a Python exception on failure. Pair it with `Py_fclose()` so the stream is closed by the matching runtime on Windows.

## Parsing arguments and converting numbers

### Keyword arrays for C and C++ argument parsers (whatsnew-3.13)

`PyArg_ParseTupleAndKeywords()` and `PyArg_VaParseTupleAndKeywords()` now take `char *const *` in C and `const char *const *` in C++. In C++ a declaration such as `static const char *const keywords[] = {"value", nullptr};` now works without a cast.

### C argument parsing (3.14.0)

The `k` and `K` formats in `PyArg_Parse()` now accept objects implementing `__index__()`. Pass a tuple to a grouped `(items)` format when its members yield borrowed references or buffers, since other sequence types are deprecated in that case.

### Parsing fast-call arguments from C (whatsnew-3.15)

`PyArg_ParseArray()` and `PyArg_ParseArrayAndKeywords()` parse arguments from the array used by `METH_FASTCALL`.

### Index conversion for C native-byte integers (3.14.0)

Pass `Py_ASNATIVEBYTES_ALLOW_INDEX` to `PyLong_AsNativeBytes()` when the caller should accept an object that converts to an integer through `__index__()`. The default flags require an integer object.

### Importing and exporting integer digits from C (whatsnew-3.14)

Use `PyLong_GetNativeLayout()` to obtain the digit layout, `PyLong_Export()` to export an integer, and `PyLong_FreeExport()` to release the export. For the reverse direction, write digits through `PyLongWriter_Create()` and finish with `PyLongWriter_Finish()`, or use `PyLongWriter_Discard()` to abandon the conversion.

### Float packing failure in C (changelog-3-15)

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

Check `PyFloat_Pack8()` and the `PyFloat_Unpack*()` functions for errors. For unpacking, use `PyErr_Occurred()` to distinguish a failure from the valid result `-1.0`.

## Embedding, configuration, and finalization

### Embedding configuration API (3.14.0)

Create a `PyInitConfig` with `PyInitConfig_Create()`, set named options with `PyInitConfig_SetInt()`, `PyInitConfig_SetStr()` or `PyInitConfig_SetStrList()`, then call `Py_InitializeFromInitConfig()`. Read failures with `PyInitConfig_GetError()` before freeing the configuration with `PyInitConfig_Free()`. An initialized interpreter exposes configuration through `PyConfig_Get()` and `PyConfig_Set()`.

### Legacy globals in embedding configuration (changelog-3-15)

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

`PyConfig_Set()` also updates corresponding global configuration variables. For example, setting `"inspect"` updates `Py_InspectFlag`.

### Replacing removed C initialization getters (whatsnew-3.15)

Use `PyConfig_Get("module_search_paths")` for `Py_GetPath()` and `PyConfig_Get("executable")` for `Py_GetProgramFullPath()` or `Py_GetProgramName()`. Replace `Py_GetPrefix()` and `Py_GetExecPrefix()` with `base_prefix` and `base_exec_prefix` lookups (`prefix` and `exec_prefix` for virtual environments), and replace `Py_GetPythonHome()` with a `home` lookup.

### C interpreter initialization status (3.15.0b3)

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

`Py_IsInitialized()` becomes true only after initialization finishes, including the import of `site`. Startup callbacks can run while it still returns false.

### Exit status from embedded execution (changelog-3-15)

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

`Py_RunMain()` now returns an exit status to the embedder when running a script, command, or REPL. Use that result to decide the host process's exit status.

### Finalization-safe C interpreter access (whatsnew-3.15)

Interpreter guards prevent finalization while held, and interpreter views let native code access an interpreter safely when it might be finalizing or deleted. New thread-state attachment APIs provide finalization protection, and the `PyGILState_*` family is soft-deprecated.

## Defining ctypes types and accessing memory

### Initialization of ctypes metaclasses (whatsnew-3.13)

For subclasses of ctypes’ internal metaclasses, move setup that depends on ctypes initialization from after `super().__new__()` into `__init__()` after `super().__init__()`. Call the metaclass itself when constructing a class so both hooks run.

### Explicit ctypes structure layout (3.14.0)

On non-Windows platforms, using `_pack_` alone to request the Microsoft layout is deprecated. Set `_layout_ = "ms"` before assigning `_fields_` when the structure must match the Microsoft ABI.

### Forward declarations for ctypes pointers (whatsnew-3.14)

Passing a string to `ctypes.POINTER()` is deprecated. Define the structure first, then assign `_fields_` using the class itself for any self-referential pointer.

```python
import ctypes

class Node(ctypes.Structure):
    pass

Node._fields_ = [("next", ctypes.POINTER(Node))]
```

### Views over ctypes pointers (whatsnew-3.14)

Use `ctypes.memoryview_at(ptr, size)` to access an existing C buffer through a zero-copy view. Keep the pointed-to storage alive for as long as the view is in use.
