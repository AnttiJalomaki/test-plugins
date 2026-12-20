# Filesystems, operating systems, and platforms

## Paths and directories

### Converting paths and complete file URLs

Version boundary: Added in 3.14.0b1

Use `add_scheme=True` with `urllib.request.pathname2url()` to produce a complete `file:` URL and `require_scheme=True` with `url2pathname()` to read it back.

```python
from urllib.request import pathname2url, url2pathname

url = pathname2url("/etc/hosts", add_scheme=True)  # On POSIX, file:///etc/hosts
assert url2pathname(url, require_scheme=True) == "/etc/hosts"
```

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Path component prefixes

Version boundary: Deprecated in 3.15.0a6

`os.path.commonprefix()` is deprecated. Use `os.path.commonpath()` to find a shared prefix of whole path components.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Modes for intermediate directories

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

Version boundary: Added in 3.15.0b2

Set `parent_mode` on `os.makedirs()` or `pathlib.Path.mkdir()` to specify permissions for intermediate directories the call creates. For example, `os.makedirs("state/cache", mode=0o700, parent_mode=0o750)` gives the parent and leaf separate requested modes.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## Archives and package resources

### Nested package resource paths

Version boundary: Changed in 3.13

`importlib.resources` accepts multiple positional path components in `is_resource()`, `path()`, and the binary and text variants of `open_*` and `read_*`. These functions are supported again, and the text variants now take `encoding` and `errors` by keyword.

```python
from importlib.resources import read_text

text = read_text("importlib", "resources", "__init__.py", encoding="utf-8")
```

Source: <https://docs.python.org/3/3.13.html>

### Tar links at the extraction destination

Version boundary: Changed in 3.15.2

`tarfile.tar_filter()` rejects link members whose path resolves to the extraction destination directory itself, matching `tarfile.data_filter()`.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### String forms of ZIP paths

Version boundary: Changed in 3.15.2

`str()` on a `zipfile.Path` uses `:zipfile:` in place of the archive filename when the archive has none, as with a ZIP opened from `io.BytesIO`. The string form of the archive root omits the trailing slash.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## Console encodings and readline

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
