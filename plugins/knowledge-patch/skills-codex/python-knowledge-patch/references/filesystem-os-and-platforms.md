# Filesystems, operating systems, and platforms

## Paths and package resources

### Nested package resource paths
Version boundary: Changed in 3.13

`importlib.resources` accepts multiple positional path components in `is_resource()`, `path()`, and the binary and text variants of `open_*` and `read_*`. These functions are supported again, and the text variants now take `encoding` and `errors` by keyword.

```python
from importlib.resources import read_text

text = read_text("importlib", "resources", "__init__.py", encoding="utf-8")
```

Source: <https://docs.python.org/3/3.13.html>

### Converting paths and complete file URLs
Version boundary: Added in 3.14.0b1

Use `add_scheme=True` with `urllib.request.pathname2url()` to produce a complete `file:` URL and `require_scheme=True` with `url2pathname()` to read it back.

```python
from urllib.request import pathname2url, url2pathname

url = pathname2url("/etc/hosts", add_scheme=True)  # On POSIX, file:///etc/hosts
assert url2pathname(url, require_scheme=True) == "/etc/hosts"
```

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Modes for intermediate directories

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

Version boundary: Added in 3.15.0b2

Set `parent_mode` on `os.makedirs()` or `pathlib.Path.mkdir()` to specify permissions for intermediate directories the call creates. For example, `os.makedirs("state/cache", mode=0o700, parent_mode=0o750)` gives the parent and leaf separate requested modes.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Path component prefixes
Version boundary: Deprecated in 3.15.0a6

`os.path.commonprefix()` is deprecated. Use `os.path.commonpath()` to find a shared prefix of whole path components.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## Memory maps

### Memory-map seek results
Version boundary: Changed in 3.13

`mmap.seek()` now returns the new absolute position, so code can use its return value directly.

Source: <https://docs.python.org/3/3.13.html>

### Detecting support for resizing memory maps
Version boundary: Removed in 3.15

On platforms without the underlying resize syscall, `mmap.mmap.resize()` is now absent. Calling it previously raised `SystemError`.

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

## Virtual environments

### POSIX virtual environment library layout
Version boundary: Changed in 3.15

On POSIX, `venv` creates a separate `platlib` directory as needed when `sys.platlibdir` differs from `lib`. This replaces the `lib64 -> lib` symlink and separates pure Python modules from platform-specific modules.

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

### Virtual environments with a separate base executable
Version boundary: Changed in 3.15.2

When the base executable resolves outside the installation specified by `home` in `pyvenv.cfg`, Python finds the standard library from `home` and extension modules from the resolved executable’s installation.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Permissions on virtual environment activation scripts
Version boundary: Changed in 3.15.3

`venv` now derives activation script permissions from the process umask and any default ACL, as it does for the other files it creates.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## Windows streams and subprocess pipes

### Legacy standard stream encoding on Windows
Version boundary: Changed in 3.15.1

With `PYTHONLEGACYWINDOWSSTDIO` set, the standard streams use the console code page in place of the ANSI code page.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Windows device encodings
Version boundary: Changed in 3.15.1

`os.device_encoding()` reports the code page for any Windows console file descriptor and returns `None` for other character devices such as `NUL`. The UTF-8 code page is reported as `"utf-8"` instead of `"cp65001"`.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Pipe read errors from Windows subprocesses
Version boundary: unversioned, documented as of 2026-12-21

On Windows, `subprocess.Popen.communicate()` now propagates read errors, such as `UnicodeDecodeError`, to the caller when a timeout is used or more than one stream is a pipe. On all platforms, a read failure closes the affected pipe.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>
