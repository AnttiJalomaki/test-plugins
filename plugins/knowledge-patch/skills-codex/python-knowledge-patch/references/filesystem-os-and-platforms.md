# Filesystems, operating systems, and platforms

## Probing and matching paths

### Cached path type queries (3.14.0)

`Path.info` caches file type queries and can already hold directory scan information on paths returned by `iterdir()`. Call `path.is_dir()` or `path.is_file()` directly when a fresh check matters.

### Path probing errors (3.14.0)

`Path.exists()` and the file-type predicates now return `False` for any `OSError`. Use `Path.stat()` when callers need to distinguish a missing path from an access failure.

### Directory-only recursive globs (whatsnew-3.13)

In `Path.glob()` and `Path.rglob()`, a pattern ending in `**` now matches files as well as directories. Use `root.glob("**/")` to retain directory-only results.

### Component-wise path prefixes (changelog-3-15)

> **Prerelease (`changelog-3-15`):** This guidance may change before stable release.

`os.path.commonprefix()` is deprecated. Use `os.path.commonpath()` for a shared prefix of whole path components.

## Creating, linking, moving, and deleting paths

### Private directories on Windows (3.13.0)

`os.mkdir(path, mode=0o700)` now applies restricted permissions when creating a directory on Windows.

### Permissions for intermediate directories (whatsnew-3.15)

`os.makedirs()` and `Path.mkdir(parents=True)` accept `parent_mode=` for directories created along the way. For example, `Path('cache/reports').mkdir(mode=0o700, parents=True, parent_mode=0o750)` requests different modes for `reports` and a newly created `cache`.

### Hard links to symlinks (3.14.0)

On Linux, `os.link()` now follows a source symlink by default. Pass `follow_symlinks=False` to link the symlink itself. Windows raises an error for an explicit `follow_symlinks=True`, and macOS can reject `False` when the runtime lacks `linkat()`.

### Symlink resolution during moves (3.15.0b3)

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

`shutil.move()` resolves symlinks before checking whether the destination is inside the source directory. A destination that resolves to a path inside the source is rejected even when its written path is outside it.

### Exceptions from recursive deletion (3.13.0)

`shutil.rmtree()` applies its error handling to `OSError` subclasses. Exceptions of other types propagate even with `ignore_errors=True`.

### Linux file status through `statx` (whatsnew-3.15)

`os.statx()` exposes Linux extended file status on builds with glibc 2.28 or later running Linux 4.11 or later.

## Spawning processes and querying the environment

### Inherited environments and descriptor ranges with `posix_spawn()` (whatsnew-3.13)

Pass `None` for `env` to inherit the current environment. On platforms with `os.POSIX_SPAWN_CLOSEFROM`, add a file action to close child descriptors starting at the specified number.

```python
import os

actions = [(os.POSIX_SPAWN_CLOSEFROM, 3)]
pid = os.posix_spawn("/bin/true", ["true"], None, file_actions=actions)
os.waitpid(pid, 0)
```

### Environment clearing audit event (3.15.0b3)

> **Prerelease (`3.15.0b3`):** This guidance may change before stable release.

Audit hooks can observe `os.environ.clear()` through the new `os._clearenv` event.

### Username lookup failures (whatsnew-3.13)

`getpass.getuser()` now raises `OSError` when it cannot retrieve the username. Update handlers that previously caught `ImportError` or `KeyError` for this failure.

## Memory-mapped files

### Memory-map seek results (whatsnew-3.13)

`mmap.seek()` now returns the resulting absolute position. Memory maps also expose `seekable()` for file-like consumers that check this capability.

### Memory-map handle ownership and resizing (whatsnew-3.15)

`mmap.mmap(..., trackfd=False)` on Windows leaves the supplied file handle unduplicated. `mmap.mmap.resize()` is now absent on platforms that lack support for the underlying operation.

## Locale queries

### Locale eras and alternate digits (3.14.0)

`locale.nl_langinfo(locale.ERA)` can now return several era definitions, and `locale.nl_langinfo(locale.ALT_DIGITS)` can return up to 100 digit symbols. Both use semicolon-delimited strings. Some lookups temporarily switch `LC_CTYPE` to the queried category's locale, which can affect other threads.

### Locale modifiers and default-locale lookup (whatsnew-3.15)

`locale.setlocale()` accepts language codes with `@` modifiers, which `locale.getlocale()` now preserves. The deprecation of `locale.getdefaultlocale()` has been reversed.

## Windows encodings and MIME mappings

### Legacy Windows standard stream encoding (2026-10-python-release-notes-1)

With `PYTHONLEGACYWINDOWSSTDIO` enabled, Windows console standard streams use the console code page.

### Encoding queries for Windows devices (2026-10-python-release-notes-1)

`os.device_encoding(fd)` returns the console code page for any Windows console file descriptor and `None` for other character devices such as `NUL`. For the UTF-8 code page it returns `'utf-8'`.

### Default MIME mappings on Windows (2026-10-python-release-notes-1)

Starting in 3.15.1, `mimetypes` uses the Windows registry as its only external source of MIME mappings during default initialization. Load custom MIME maps explicitly if they were previously discovered via `mimetypes.knownfiles`.

## Tkinter callbacks, counts, and signals

### Typed Tkinter callback arguments (3.13.0)

With the new default `tkinter.wantobjects = 2`, registered callbacks can receive integers, floats, bytes or tuples according to Tcl’s internal representation. Code that needs string callback arguments can set `tkinter.wantobjects = 1` before creating `Tk()`.

### Integer counts in Tkinter text widgets (3.13.0)

Use `text.count("1.0", "end", "chars", return_ints=True)` to get a single count as an integer, including `0` for an empty range.

### Tkinter signal handlers on macOS (2026-10-python-release-notes-1)

Creating a `tkinter.Tk()` instance on macOS now preserves Python's handlers for SIGINT, SIGHUP, and SIGTERM. With the default Python SIGINT handler, Ctrl-C raises `KeyboardInterrupt`.
