# Python, Environments, and Platforms

## Interpreter requests, discovery, and defaults

### Default Python downloads and free threading

uv 0.13 defaults to Python 3.15 for unpinned installs and automatic downloads, while still reusing compatible installed interpreters. Use `uv python pin 3.14` to keep a project on Python 3.14. (2026-10-uv-release-notes)

In 0.9-0.10, unpinned `uv python install` defaults to 3.14, as do automatic downloads when no interpreter is installed and downloads are enabled. uv can discover free-threaded 3.14+ on `PATH` without opt-in, still prefers the GIL-enabled build for installation, and requires opt-in for free-threaded 3.13. (0.9-0.10)

```sh
uv venv --python 3.14+gil
```

### Python version files and install requests

`uv python install` reads `UV_PYTHON` ahead of `.python-version`. uv ignores arbitrary executable names in `.python-version`, but still accepts them in explicit `--python` requests. (0.6-0.8)

### Interpreter requests in `uv pip compile`

`-p` now aliases `--python`, and compile reads `UV_PYTHON`. If a numeric version is unavailable, compile can resolve with another interpreter using the requested version’s tags, while an unavailable explicit interpreter path or implementation is an error. (0.6-0.8)

### Interpreter downloads in pip workflows

`uv pip install --target` and `uv pip sync --target` can install Python when needed. `uv pip compile` can also download an interpreter when compilation would otherwise fail, including an attempt to download a version requested explicitly with `--python-version`. (0.9-0.10)

### Python preference during discovery

Managed and system interpreter restrictions apply to discovery on `PATH`, including symlinks, with exceptions for active virtual environments and explicitly requested interpreters. uv recreates an existing project environment if its interpreter fails the selected preference. (0.6-0.8)

### Interpreter tie-breaking

Among equally prioritized Python interpreters, uv prefers newer versions and standard variants. (0.12.5)

### Python discovery and patch pins

Set `UV_PYTHON_SEARCH_PATH` to supply uv's interpreter search path or `UV_PYTHON_NO_REGISTRY=1` to skip Windows registry discovery. Versioned executables can be discovered when `requires-python` pins a version, and a patch pin in `.python-version` disables transparent patch upgrades for the project environment. (0.11.32)

## Managed installs, upgrades, and pins

### Managed Python executables and registration

`uv python install` places versioned executables such as `python3.13` in a bin directory that can be set with `UV_PYTHON_BIN_DIR`, and registers installations with the Windows Python launcher. Opt out with `--no-bin` or `UV_PYTHON_INSTALL_BIN=0` for executables and `--no-registry` or `UV_PYTHON_INSTALL_REGISTRY=0` for registration. (0.6-0.8)

In 0.10, `uv python install` exposes alternative interpreters in the bin directory under implementation-specific names such as `pypy3.10`, `graalpy3.10`, and `pyodide3.12`. (0.9-0.10)

### Custom managed Python catalogs

Use `python-downloads-json-url` in `uv.toml` or set `UV_PYTHON_DOWNLOADS_JSON_URL` to point uv at a custom JSON catalog of managed Python downloads. (0.6-0.8)

### Patch upgrades, managed versions, and mirrors

`uv python upgrade` and `uv python install --upgrade` are stable in 0.10. Managed installs create a directory keyed by the minor version, so virtual environments using that directory automatically pick up newly installed patch releases. (0.9-0.10)

Managed downloads include CPython 3.16.0a1 and PyPy 3.12.15, and custom installation mirrors now support GraalPy and Pyodide. Script environments honor exact managed Python patch pins, and `uv python upgrade` preserves free-threaded and other non-default variants. (2026-10-uv-release-notes)

### Managed GraalPy 3.13

uv can install GraalPy 3.13.0 as a managed interpreter. (2026-09-uv-release-notes)

### Global Python pins for tools

`uv tool run` and `uv tool install` use the pin set with `uv python pin --global` when there is no explicit Python request. An installed tool keeps its interpreter unless `--reinstall` or `--python` is supplied, and a saved explicit `--python` request takes precedence over the global pin. (0.9-0.10)

### Removing global Python pins

`uv python pin --rm` requires `--global` to remove a global `.python-versions` file. (2026-09-uv-release-notes)

## Virtual environment lifecycle and activation

### Explicit replacement of existing environments

In 0.10, `uv venv` requires `--clear` or `UV_VENV_CLEAR=1` to remove an existing environment in both interactive and unattended runs. (0.9-0.10)

In 0.8, `uv venv` prompts before replacing an existing virtual environment interactively and still replaces it by default in noninteractive sessions. Use `--clear` or `UV_VENV_CLEAR=1` to request replacement without prompting, or `--no-clear` from 0.8.18 to disable the removal prompt without requesting replacement. (0.6-0.8)

### Relocatable virtual environments

Relocatable environments support Nushell activation, and C shell users need a standard environment for `activate.csh`. Relocation by default is a preview feature, and 0.10.9 adds an explicit environment setting. (0.9-0.10)

```sh
UV_VENV_RELOCATABLE=1 uv venv
```

### Preview centralized environments and redirect files

Project environments can be stored centrally, including when created with `uv venv`. A `.venv` file can contain the path to the environment, and symlinked paths to a workspace resolve to the same centralized environment. (0.11.32)

uv supports the PEP 832 format for `.venv` project environment redirect files. (2026-11-uv-release-notes)

### Virtual environment startup files

New environments on Python 3.10 and later omit the distutils startup files `_virtualenv.py` and `_virtualenv.pth`. Recreate an existing environment on Python 3.10 or later to remove the patch. (2026-10-uv-release-notes)

### Xonsh virtual environment activation

uv creates an `activate.xsh` script for Xonsh virtual environment activation. (0.12.5)

```xonsh
source .venv/bin/activate.xsh
```

### Environment deletion safeguards

`uv run --active --script` and `uv sync --active --script` protect directories that are not virtual environments from deletion. Tool and managed Python uninstalls preserve unrelated files beside their storage directories. (2026-10-uv-release-notes)

## Run environments and subprocess limits

### Temporary environments for `uv run --with`

`uv run --with` starts the process from an empty temporary virtual environment layered over the cached environment containing the added requirements. Runtime inspection such as `sys.prefix` therefore points at the temporary top layer. (0.6-0.8)

### Lockfiles during isolated runs

`uv run --isolated` leaves `uv.lock` untouched from 0.8.7 onward. (0.6-0.8)

### Open-file limit for child processes

Set `UV_RUN_RLIMIT_NOFILE` to control the open-file limit for commands launched by `uv run`. (0.12.5)

```sh
UV_RUN_RLIMIT_NOFILE=4096 uv run python -c 'import resource; print(resource.getrlimit(resource.RLIMIT_NOFILE))'
```

## Linux and Windows platforms

### Linux platform target

`--python-platform linux` targets `manylinux_2_28` in 0.8. Use `--python-platform x86_64-manylinux_2_17` when compiling or syncing for the older glibc baseline. (0.6-0.8)

### Linux installation link mode

Starting in 0.10.5, Linux installs try reflinks first, then hardlinks, then copies. `--link-mode reflink` is an alias for `--link-mode clone`. (0.9-0.10)

### Native Python on Windows ARM64

On Windows, ARM64 builds of uv prefer native ARM64 Python, then fall back to x86-64 and finally 32-bit x86. `UV_PYTHON_ARCH` selects an architecture independently of the Python version, for example `UV_PYTHON_ARCH=x86_64` for emulation. Resolutions targeting x86-64 Windows use `AMD64` for `platform_machine`. (2026-10-uv-release-notes)

### Windows wheel installation paths

On Windows, uv can install packages with paths longer than `MAX_PATH` without enabling system long-path support. Version 0.12.18 fixes a Windows wheel-installation path traversal issue (`GHSA-2cv4-cqwr-gwf7`) and rejects archive entries that normalize to absolute Windows paths. (2026-09-uv-release-notes)
