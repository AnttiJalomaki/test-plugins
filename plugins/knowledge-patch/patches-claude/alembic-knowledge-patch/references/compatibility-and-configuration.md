# Compatibility and configuration

## Runtime and installation

### Runtime dependency requirements

Alembic 1.15 requires Python 3.9 or later and SQLAlchemy 1.4 or later.

Alembic 1.17.0 requires Python 3.10 or later.

Alembic 1.18.3 raises the minimum SQLAlchemy version to 1.4.23.

Alembic 1.20.0 requires SQLAlchemy 2.0.0 or later.

### Python 3.15 compatibility

Alembic 1.19.2 explicitly lists Python 3.15 in its PyPI compatibility classifiers.

### Source build requirement (Alembic 1.16.0)

Building Alembic from source requires setuptools 77.0.3 or later for PEP 639 license metadata.

### Yanked packages and corrected releases

The move to PEP 621 packaging omitted Alembic's migration templates from the 1.15.0 wheel, and the release was yanked. Use 1.15.1 or later in the 1.15 series to get the corrected wheel.

PyPI yanked Alembic 1.5.0 because the package failed to install its templates directory, leaving `alembic init` without its templates. For a pin in the 1.5 series, use 1.5.1 or a later 1.5.x release.

## Configuring migration environments

### Source configuration in `pyproject.toml` (Alembic 1.16.0)

Scaffold TOML configuration for migration paths and post-write hooks with `alembic init -t pyproject migrations`, where `%(here)s` expands to the directory containing `pyproject.toml`. Use `alembic.ini` for database and logging settings, or supply both in `env.py` to use TOML alone.

```toml
[tool.alembic]
script_location = "%(here)s/migrations"
version_locations = ["%(here)s/migrations/versions"]
prepend_sys_path = ["%(here)s"]
```

### Async TOML template

Starting in 1.16.3, `alembic init -t pyproject_async migrations` scaffolds an async migration environment with TOML source configuration.

### Boolean and integer TOML options

Use 1.16.4 or later to set `recursive_version_locations` and `sourceless` as TOML booleans. The integer `truncate_slug_length` setting requires 1.16.5 or later.

### Shared INI path separator (Alembic 1.16.0)

Set `path_separator = os` in `[alembic]` to split both `version_locations` and `prepend_sys_path` on `os.pathsep`, preserving Windows drive-letter colons. Omitting it triggers deprecated fallback parsing that uses `version_path_separator` for `version_locations` when present and splits `prepend_sys_path` on spaces, commas, and colons.

### Custom substitution variables in INI configuration

Starting in 0.7.0, pass `config_args` to `Config` to supply values for custom INI placeholders. For example, an `alembic.ini` can set its migration directory through a caller-provided variable.

```ini
[alembic]
script_location = %(migration_root)s
```

```python
from alembic.config import Config

config = Config("alembic.ini", config_args={"migration_root": "/srv/app/migrations"})
```

### Path-like inputs (Alembic 1.16.0)

Public path arguments in Alembic's command, config, and script APIs accept `os.PathLike` objects. For example, use `Config(Path("alembic.ini"))` to pass a `pathlib.Path` directly.

### Template lookup with custom configuration

Use 1.16.1 or later if a custom `Config` subclass overrides `get_template_directory()` for `alembic init`. The 1.16.0 command bypasses that override.

### Time zone data for revision timestamps

Alembic 1.13.0 switched revision timestamp time zones to `zoneinfo`, with the backport available through `alembic[tz]` on Python 3.8. Starting in 1.14.1, the extra includes `tzdata` for installations that need time zone data, such as on Windows.

### Accessing configuration from a migration context

Starting in 0.6.6, a `MigrationContext` created by an `EnvironmentContext` exposes the environment's `Config` as `MigrationContext.config`. A migration can access it through `op.get_context().config`.

## Revision files and templates

### Revision subdirectories in `file_template` (Alembic 1.18.0)

Alembic creates the subdirectories named in `file_template` when generating a revision. Enable recursive discovery so later migration commands find the generated files.

```ini
[alembic]
file_template = %%(year)d/%%(month).2d/%%(day).2d_%%(rev)s_%%(slug)s
recursive_version_locations = true
```

### Epoch timestamps in revision filenames

Starting in 1.8.0, the `epoch` token in `file_template` inserts the revision creation time as an integer Unix timestamp.

```ini
[alembic]
file_template = %%(epoch)d_%%(rev)s_%%(slug)s
```

### Bytecode-only migration files

Starting in 0.9.6, set `sourceless = true` in the `[alembic]` section of `alembic.ini` to discover bytecode-only copies of both `env.py` and revision scripts under `__pycache__`.

### Choosing a directory for a new revision lineage

Starting in 0.7.0, when several version directories are configured, creating a revision with no parent requires choosing its starting directory. Subsequent revisions in that lineage default to the same directory.

### Custom variables in revision templates

Starting in 0.3.3, call `context.configure(connection=connection, template_args={"team": "billing"})` in `env.py` to make `${team}` available in `script.py.mako`. Set `revision_environment = true` for a plain `alembic revision`, or generate the revision with `--autogenerate`.

## Post-write hooks

### Module post-write hooks

Starting in 1.16.3, a `module` post-write hook runs a tool with `python -m` using Alembic's interpreter. This INI hook runs Black on each generated revision.

```ini
[post_write_hooks]
hooks = black
black.type = module
black.module = black
black.options = REVISION_SCRIPT_FILENAME
```

### Working directory for post-write hooks

Starting in 1.6.0, set `<hook>.cwd` for a `console_scripts` post-write hook that needs to find configuration in a particular directory.

```ini
[post_write_hooks]
hooks = pre_commit
pre_commit.type = console_scripts
pre_commit.entrypoint = pre-commit
pre_commit.options = run --files REVISION_SCRIPT_FILENAME
pre_commit.cwd = %(here)s
```

Release-note attribution: Alembic 1.20.0: `2026-09-alembic-release-notes`.
