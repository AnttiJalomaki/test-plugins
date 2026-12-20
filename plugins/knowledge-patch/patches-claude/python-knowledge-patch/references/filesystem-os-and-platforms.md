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

### Modes for intermediate directories

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

Version boundary: Added in 3.15.0b2

Set `parent_mode` on `os.makedirs()` or `pathlib.Path.mkdir()` to specify permissions for intermediate directories the call creates. For example, `os.makedirs("state/cache", mode=0o700, parent_mode=0o750)` gives the parent and leaf separate requested modes.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Path component prefixes
Version boundary: Deprecated in 3.15.0a6

`os.path.commonprefix()` is deprecated. Use `os.path.commonpath()` to find a shared prefix of whole path components.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## Archives

### Tar links at the extraction destination
Version boundary: Changed in 3.15.2

`tarfile.tar_filter()` rejects link members whose path resolves to the extraction destination directory itself, matching `tarfile.data_filter()`.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### String forms of ZIP paths
Version boundary: Changed in 3.15.2

`str()` on a `zipfile.Path` uses `:zipfile:` in place of the archive filename when the archive has none, as with a ZIP opened from `io.BytesIO`. The string form of the archive root omits the trailing slash.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## MIME types

### MIME-type command exit statuses
Version boundary: Changed in 3.14

`python -m mimetypes` now exits with status `1` on failure and `2` for incorrect command-line arguments. It sends error messages to stderr.

Source: <https://docs.python.org/3/3.14.html>

### Default MIME mappings on Windows
Version boundary: Changed in 3.15.1

By default on Windows, `mimetypes` reads system MIME mappings only from the registry. It skips the files in `mimetypes.knownfiles`.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

## Windows console and device encodings

### Legacy standard stream encoding on Windows
Version boundary: Changed in 3.15.1

With `PYTHONLEGACYWINDOWSSTDIO` set, the standard streams use the console code page in place of the ANSI code page.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>

### Windows device encodings
Version boundary: Changed in 3.15.1

`os.device_encoding()` reports the code page for any Windows console file descriptor and returns `None` for other character devices such as `NUL`. The UTF-8 code page is reported as `"utf-8"` instead of `"cp65001"`.

Source: <https://docs.python.org/3.15/whatsnew/changelog.html>
