# Filesystems, operating systems, and platforms

## Paths and archives

### Converting paths and complete file URLs
Version boundary: Added in 3.14.0b1

Use `add_scheme=True` with `urllib.request.pathname2url()` to produce a complete `file:` URL and `require_scheme=True` with `url2pathname()` to read it back.

```python
from urllib.request import pathname2url, url2pathname

url = pathname2url("/etc/hosts", add_scheme=True)  # On POSIX, file:///etc/hosts
assert url2pathname(url, require_scheme=True) == "/etc/hosts"
```

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Tar links at the extraction destination
Version boundary: Changed in 3.15.2

`tarfile.tar_filter()` rejects link members whose path resolves to the extraction destination directory itself, matching `tarfile.data_filter()`.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### String forms of ZIP paths
Version boundary: Changed in 3.15.2

`str()` on a `zipfile.Path` uses `:zipfile:` in place of the archive filename when the archive has none, as with a ZIP opened from `io.BytesIO`. The string form of the archive root omits the trailing slash.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## Virtual environments

### POSIX virtual environment library layout
Version boundary: Changed in 3.15

On POSIX, `venv` creates a separate `platlib` directory as needed when `sys.platlibdir` differs from `lib`. This replaces the `lib64 -> lib` symlink and separates pure Python modules from platform-specific modules.

Source: <https://docs.python.org/3.15/whatsnew/3.15.html>

### Virtual environments with a separate base executable
Version boundary: Changed in 3.15.2

When the base executable resolves outside the installation specified by `home` in `pyvenv.cfg`, Python finds the standard library from `home` and extension modules from the resolved executable’s installation.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## Terminal and device behavior

### Detecting the readline backend
Version boundary: Added in 3.13.0a3

Use `readline.backend` to select backend-specific configuration. Its value is `"editline"` for libedit or `"readline"` for GNU Readline.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Legacy standard stream encoding on Windows
Version boundary: Changed in 3.15.1

With `PYTHONLEGACYWINDOWSSTDIO` set, the standard streams use the console code page in place of the ANSI code page.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Windows device encodings
Version boundary: Changed in 3.15.1

`os.device_encoding()` reports the code page for any Windows console file descriptor and returns `None` for other character devices such as `NUL`. The UTF-8 code page is reported as `"utf-8"` instead of `"cp65001"`.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## MIME type lookup

### MIME-type command exit statuses
Version boundary: Changed in 3.14

`python -m mimetypes` now exits with status `1` on failure and `2` for incorrect command-line arguments. It sends error messages to stderr.

Source: <https://docs.python.org/3/3.14.html>

### Default MIME mappings on Windows
Version boundary: Changed in 3.15.1

By default on Windows, `mimetypes` reads system MIME mappings only from the registry. It skips the files in `mimetypes.knownfiles`.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## 3.15.0b3 (2026-06-23)

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

### Modes for intermediate directories
Version boundary: Added in 3.15.0b2

Set `parent_mode` on `os.makedirs()` or `pathlib.Path.mkdir()` to specify permissions for intermediate directories the call creates. For example, `os.makedirs("state/cache", mode=0o700, parent_mode=0o750)` gives the parent and leaf separate requested modes.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>
