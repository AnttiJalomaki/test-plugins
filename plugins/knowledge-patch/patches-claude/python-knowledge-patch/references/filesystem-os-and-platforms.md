# Filesystems, operating systems, and platforms

## Path queries and matching

### Cached path type queries

*(3.14.0)*

`Path.info` caches file type queries and can already hold directory scan information on paths returned by `iterdir()`. Call `path.is_dir()` or `path.is_file()` directly when a fresh check matters.

### Path probing errors

*(3.14.0)*

`Path.exists()` and the file-type predicates now return `False` for any `OSError`. Use `Path.stat()` when callers need to distinguish a missing path from an access failure.

### Directory-only recursive globs

*(whatsnew-3.13)*

In `Path.glob()` and `Path.rglob()`, a pattern ending in `**` now matches files as well as directories. Use `root.glob("**/")` to retain directory-only results.

### Component-wise path prefixes

*(changelog-3-15)*

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

`os.path.commonprefix()` is deprecated. Use `os.path.commonpath()` for a shared prefix of whole path components.

### File URL conversion

*(3.14.0)*

Use `urllib.request.pathname2url(path, add_scheme=True)` to produce a complete file URL and `urllib.request.url2pathname(url, require_scheme=True)` to require its scheme on input. `url2pathname()` also accepts `resolve_host=True` to check the URL's host by name resolution.

## Directory creation, links, moves, and deletion

### Private directories on Windows

*(3.13.0)*

`os.mkdir(path, mode=0o700)` now applies restricted permissions when creating a directory on Windows.

### Permissions for intermediate directories

*(whatsnew-3.15)*

`os.makedirs()` and `Path.mkdir(parents=True)` accept `parent_mode=` for directories created along the way. For example, `Path('cache/reports').mkdir(mode=0o700, parents=True, parent_mode=0o750)` requests different modes for `reports` and a newly created `cache`.

### Hard links to symlinks

*(3.14.0)*

On Linux, `os.link()` now follows a source symlink by default. Pass `follow_symlinks=False` to link the symlink itself. Windows raises an error for an explicit `follow_symlinks=True`, and macOS can reject `False` when the runtime lacks `linkat()`.

### Symlink resolution during moves

*(3.15.0b3)*

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

`shutil.move()` resolves symlinks before checking whether the destination is inside the source directory. A destination that resolves to a path inside the source is rejected even when its written path is outside it.

### Exceptions from recursive deletion

*(3.13.0)*

`shutil.rmtree()` applies its error handling to `OSError` subclasses. Exceptions of other types propagate even with `ignore_errors=True`.

## Processes and environment

### Inherited environments and descriptor ranges with `posix_spawn()`

*(whatsnew-3.13)*

Pass `None` for `env` to inherit the current environment. On platforms with `os.POSIX_SPAWN_CLOSEFROM`, add a file action to close child descriptors starting at the specified number.

```python
import os

actions = [(os.POSIX_SPAWN_CLOSEFROM, 3)]
pid = os.posix_spawn("/bin/true", ["true"], None, file_actions=actions)
os.waitpid(pid, 0)
```

### Username lookup failures

*(whatsnew-3.13)*

`getpass.getuser()` now raises `OSError` when it cannot retrieve the username. Update handlers that previously caught `ImportError` or `KeyError` for this failure.

### Environment clearing audit event

*(3.15.0b3)*

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

Audit hooks can observe `os.environ.clear()` through the new `os._clearenv` event.

## Platform-specific file and encoding behavior

### Linux file status through `statx`

*(whatsnew-3.15)*

`os.statx()` exposes Linux extended file status on builds with glibc 2.28 or later running Linux 4.11 or later.

### Legacy Windows standard stream encoding

*(2026-10-python-release-notes-1)*

With `PYTHONLEGACYWINDOWSSTDIO` enabled, Windows console standard streams use the console code page.

### Encoding queries for Windows devices

*(2026-10-python-release-notes-1)*

`os.device_encoding(fd)` returns the console code page for any Windows console file descriptor and `None` for other character devices such as `NUL`. For the UTF-8 code page it returns `'utf-8'`.

### Default MIME mappings on Windows

*(2026-10-python-release-notes-1)*

Starting in 3.15.1, `mimetypes` uses the Windows registry as its only external source of MIME mappings during default initialization. Load custom MIME maps explicitly if they were previously discovered via `mimetypes.knownfiles`.

## Tkinter callbacks, counts, and signals

### Typed Tkinter callback arguments

*(3.13.0)*

With the new default `tkinter.wantobjects = 2`, registered callbacks can receive integers, floats, bytes or tuples according to Tcl’s internal representation. Code that needs string callback arguments can set `tkinter.wantobjects = 1` before creating `Tk()`.

### Integer counts in Tkinter text widgets

*(3.13.0)*

Use `text.count("1.0", "end", "chars", return_ints=True)` to get a single count as an integer, including `0` for an empty range.

### Tkinter signal handlers on macOS

*(2026-10-python-release-notes-1)*

Creating a `tkinter.Tk()` instance on macOS now preserves Python's handlers for SIGINT, SIGHUP, and SIGTERM. With the default Python SIGINT handler, Ctrl-C raises `KeyboardInterrupt`.
