# Python, Environments, and Platforms

## Interpreter selection and discovery

### Default Python downloads and free threading (0.9-0.10; 2026-10-uv-release-notes)

uv 0.13 defaults to Python 3.15 for unpinned installs and automatic downloads, while still reusing compatible installed interpreters. Use `uv python pin 3.14` to keep a project on Python 3.14.

In 0.9-0.10, unpinned `uv python install` defaults to 3.14, as do automatic downloads when no interpreter is installed and downloads are enabled. uv can discover free-threaded 3.14+ on `PATH` without opt-in, still prefers the GIL-enabled build for installation, and requires opt-in for free-threaded 3.13.

```sh
uv venv --python 3.14+gil
```

### Python version files and install requests (0.6-0.8)

`uv python install` reads `UV_PYTHON` ahead of `.python-version`. uv ignores arbitrary executable names in `.python-version`, but still accepts them in explicit `--python` requests.

### Python preference during discovery (0.6-0.8)

Managed and system interpreter restrictions apply to discovery on `PATH`, including symlinks, with exceptions for active virtual environments and explicitly requested interpreters. uv recreates an existing project environment if its interpreter fails the selected preference.

### Interpreter tie-breaking (0.12.5)

Among equally prioritized Python interpreters, uv prefers newer versions and standard variants.

### Interpreter requests in `uv pip compile` (0.6-0.8)

`-p` now aliases `--python`, and compile reads `UV_PYTHON`. If a numeric version is unavailable, compile can resolve with another interpreter using the requested version’s tags, while an unavailable explicit interpreter path or implementation is an error.

### Interpreter downloads in pip workflows (0.9-0.10)

`uv pip install --target` and `uv pip sync --target` can install Python when needed. `uv pip compile` can also download an interpreter when compilation would otherwise fail, including an attempt to download a version requested explicitly with `--python-version`.

### Python discovery and patch pins (0.11.32)

Set `UV_PYTHON_SEARCH_PATH` to supply uv's interpreter search path or `UV_PYTHON_NO_REGISTRY=1` to skip Windows registry discovery. Versioned executables can be discovered when `requires-python` pins a version, and a patch pin in `.python-version` disables transparent patch upgrades for the project environment.

## Managed Python installation and upgrades

### Managed Python executables and Windows registration (0.6-0.8)

`uv python install` places versioned executables such as `python3.13` in a bin directory that can be set with `UV_PYTHON_BIN_DIR`, and registers installations with the Windows Python launcher. Opt out with `--no-bin` or `UV_PYTHON_INSTALL_BIN=0` for executables and `--no-registry` or `UV_PYTHON_INSTALL_REGISTRY=0` for registration.

### Executable names for alternative Pythons (0.9-0.10)

In 0.10, `uv python install` exposes alternative interpreters in the bin directory under implementation-specific names such as `pypy3.10`, `graalpy3.10`, and `pyodide3.12`.

### Custom managed Python catalogs (0.6-0.8)

Use `python-downloads-json-url` in `uv.toml` or set `UV_PYTHON_DOWNLOADS_JSON_URL` to point uv at a custom JSON catalog of managed Python downloads.

### Managed Python patch upgrades (0.9-0.10)

`uv python upgrade` and `uv python install --upgrade` are stable in 0.10. Managed installs create a directory keyed by the minor version, so virtual environments using that directory automatically pick up newly installed patch releases.

### Managed interpreter versions, mirrors, and upgrades (2026-10-uv-release-notes)

Managed downloads include CPython 3.16.0a1 and PyPy 3.12.15, and custom installation mirrors now support GraalPy and Pyodide. Script environments honor exact managed Python patch pins, and `uv python upgrade` preserves free-threaded and other non-default variants.

### Managed GraalPy 3.13 (2026-09-uv-release-notes)

uv can install GraalPy 3.13.0 as a managed interpreter.

### Removing global Python pins (2026-09-uv-release-notes)

`uv python pin --rm` requires `--global` to remove a global `.python-versions` file.

## Virtual environment creation and activation

### Replacing existing virtual environments (0.6-0.8; 0.9-0.10)

In 0.10, `uv venv` requires `--clear` or `UV_VENV_CLEAR=1` to remove an existing environment in both interactive and unattended runs.

In 0.8, `uv venv` prompts before replacing an existing virtual environment interactively and still replaces it by default in noninteractive sessions. Use `--clear` or `UV_VENV_CLEAR=1` to request replacement without prompting, or `--no-clear` from 0.8.18 to disable the removal prompt without requesting replacement.

### Relocatable virtual environments (0.9-0.10)

Relocatable environments support Nushell activation, and C shell users need a standard environment for `activate.csh`. Relocation by default is a preview feature, and 0.10.9 adds an explicit environment setting.

```sh
UV_VENV_RELOCATABLE=1 uv venv
```

### Xonsh virtual environment activation (0.12.5)

uv creates an `activate.xsh` script for Xonsh virtual environment activation.

```xonsh
source .venv/bin/activate.xsh
```

### Virtual environment startup files (2026-10-uv-release-notes)

New environments on Python 3.10 and later omit the distutils startup files `_virtualenv.py` and `_virtualenv.pth`. Recreate an existing environment on Python 3.10 or later to remove the patch.

### Preview centralized project environments (0.11.32)

Project environments can be stored centrally, including when created with `uv venv`. A `.venv` file can contain the path to the environment, and symlinked paths to a workspace resolve to the same centralized environment.

### Preview PEP 832 project environment redirects (2026-11-uv-release-notes)

uv supports the PEP 832 format for `.venv` project environment redirect files.

### Environment deletion safeguards (2026-10-uv-release-notes)

`uv run --active --script` and `uv sync --active --script` protect directories that are not virtual environments from deletion. Tool and managed Python uninstalls preserve unrelated files beside their storage directories.

## Platform targeting and installation

### Linux platform target (0.6-0.8)

`--python-platform linux` targets `manylinux_2_28` in 0.8. Use `--python-platform x86_64-manylinux_2_17` when compiling or syncing for the older glibc baseline.

### Linux installation link mode (0.9-0.10)

Starting in 0.10.5, Linux installs try reflinks first, then hardlinks, then copies. `--link-mode reflink` is an alias for `--link-mode clone`.

### Native Python on Windows ARM64 (2026-10-uv-release-notes)

On Windows, ARM64 builds of uv prefer native ARM64 Python, then fall back to x86-64 and finally 32-bit x86. `UV_PYTHON_ARCH` selects an architecture independently of the Python version, for example `UV_PYTHON_ARCH=x86_64` for emulation. Resolutions targeting x86-64 Windows use `AMD64` for `platform_machine`.

### Windows wheel installation paths (2026-09-uv-release-notes)

On Windows, uv can install packages with paths longer than `MAX_PATH` without enabling system long-path support. Version 0.12.18 fixes a Windows wheel-installation path traversal issue (`GHSA-2cv4-cqwr-gwf7`) and rejects archive entries that normalize to absolute Windows paths.

## Container images and tool directories

### Docker tool installation directory (0.6-0.8)

Derived uv images set `UV_TOOL_BIN_DIR=/usr/local/bin`. When running `uv tool install` as a non-root user, set `UV_TOOL_BIN_DIR` to a writable directory on that user’s `PATH`.

### Container tag removals (0.9-0.10)

The default Debian and Alpine images moved to Trixie and Alpine 3.22 in 0.9. In 0.10, switch from `uv:bookworm` and `uv:bookworm-slim` to the corresponding Trixie or Debian tags, from `uv:alpine3.21` to `uv:alpine3.22`, and from `uv:python3.8-*` to a newer Python tag.

### Python versions in container tags (2026-10-uv-release-notes)

Python 3.15-based uv images have stable tags, and uv stopped publishing new Python 3.9- and 3.10-based images. The pip versions bundled upstream with CPython 3.9 and 3.10 still trust the affected eMudhra/emSign root.
