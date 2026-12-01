# Tooling, Testing, and Serialization

## File storage and static files

### File names on save (5.1)

Saving a nameless file through `FileField` now raises `FieldError`, so supply a name when creating an in-memory upload, for example `ContentFile(b"report", name="report.txt")`.

### Image dimensions after storage resizing (5.1)

`ImageField` records the dimensions before storage saves the file. If a custom storage backend resizes the image, the width and height fields can differ from the stored image’s dimensions.

### File overwrite configuration (5.1)

Replace overrides of the deprecated `FileSystemStorage.OS_OPEN_FLAGS` attribute used for overwrites with `FileSystemStorage(allow_overwrite=True)`.

### Staticfiles finder keyword (5.2)

Use `find(path, find_all=True)` in `django.contrib.staticfiles.finders`. The `all` keyword is deprecated.

### Per-file static collection output (6.0)

Use `collectstatic --verbosity 2` to see skipped files and files deleted by `--clear`. Verbosity 1 now reports summaries for those files.

## Shell imports

### Custom shell imports (5.2-guide)

Override `get_auto_imports()` in a custom `shell` command and extend the default model imports with dotted paths. To import an alias, expose it as a module attribute and add that attribute’s dotted path.

```python
from pathlib import Path as FilePath

from django.core.management.commands import shell


class Command(shell.Command):
    def get_auto_imports(self):
        return [*super().get_auto_imports(), f"{__name__}.FilePath"]
```

### Additional automatic shell imports (6.0-guide)

In addition to project models, `manage.py shell` imports `settings`, `connection`, `models`, `reset_queries`, `functions`, and `timezone`. Run `python manage.py shell -v 2` to see the import paths.

## Management command customization

### Migration autodetector hook (5.2)

Set `Command.autodetector` on a subclass of the `makemigrations` or `migrate` command to use a custom autodetector class.

### Command system-check options (5.2)

Override `BaseCommand.get_check_kwargs()` to customize the options passed to system checks, for example to opt into database-dependent checks.

## Test execution and fixtures

### Threaded database access in simple tests (5.1)

`SimpleTestCase` now enforces its database-access restriction in threads, so threaded tests that need a database require a database-enabled test case.

### Transaction test fixtures in class setup (5.2)

`TransactionTestCase.setUpClass()` can access fixture data and data restored from migrations with `serialized_rollback=True`.

### Test debugger entry point (5.2-guide)

Django hides its custom assertion frames, so `manage.py test --pdb` enters the debugger at the failing assertion in the test method.

## Serialization

### Custom deserializers (5.2)

Each serialization format now exposes a `Deserializer` class that custom formats can subclass.

### YAML key sorting (2026-11-django-release-notes)

Django's YAML serializer accepts the `sort_keys` option again in 6.1.3.

```python
from django.core import serializers

yaml_data = serializers.serialize("yaml", queryset, sort_keys=False)
```

## Translation tooling

### Non-ASCII filenames in `makemessages` (2026-11-django-release-notes)

On Windows, `makemessages` can process files with non-ASCII names on Python 3.15 and later, or on older Python versions with UTF-8 mode enabled.
