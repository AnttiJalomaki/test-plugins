# SQLModel

## Installation and compatibility

### End of sqlmodel-slim releases

Source: `sqlmodel-release-history`.

SQLModel 0.0.33 deprecated `sqlmodel-slim` and made it a package that only depends on `sqlmodel`. The project stopped publishing `sqlmodel-slim` starting with 0.0.36, so replace it with `sqlmodel` in dependency declarations. [Deprecation](https://sqlmodel.tiangolo.com/release-notes/#0033-2026-02-11) · [End of releases](https://sqlmodel.tiangolo.com/release-notes/#0036-2026-02-21)

### Python version requirements

Source: `sqlmodel-release-history`.

SQLModel 0.0.25 requires Python 3.8 or later, 0.0.30 raises the minimum to 3.9, and 0.0.35 raises it to 3.10. [0.0.25](https://sqlmodel.tiangolo.com/release-notes/#0025-2025-09-17) · [0.0.30](https://sqlmodel.tiangolo.com/release-notes/#0030-2025-12-26) · [0.0.35](https://sqlmodel.tiangolo.com/release-notes/#0035-2026-02-20)

### Python 3.13 and 3.14 support

Source: `sqlmodel-release-history`.

Official Python 3.13 support starts in SQLModel 0.0.24, and Python 3.14 support starts in 0.0.27. [Python 3.13](https://sqlmodel.tiangolo.com/release-notes/#0024-2025-03-07) · [Python 3.14](https://sqlmodel.tiangolo.com/release-notes/#0027-2025-10-08)

### Pydantic V2 requirement

Source: `sqlmodel-release-history`.

SQLModel versions 0.0.14 through 0.0.30 support both Pydantic major versions. SQLModel 0.0.31 requires Pydantic V2, so use `sqlmodel<0.0.31` if your app still depends on Pydantic V1. [V2 support](https://sqlmodel.tiangolo.com/release-notes/#0014-2023-12-04) · [V1 removal](https://sqlmodel.tiangolo.com/release-notes/#0031-2025-12-28)

### Annotated fields with Pydantic 2.12

Source: `sqlmodel-release-history`.

If your SQLModel fields use `typing.Annotated` with Pydantic 2.12 or later, use SQLModel 0.0.32 or newer for the compatibility fix. [Release notes](https://sqlmodel.tiangolo.com/release-notes/#0032-2026-02-01)

### SQLAlchemy 2.0 requirement

Source: `sqlmodel-release-history`.

SQLModel switched to SQLAlchemy 2.0 in 0.0.12 and raised the minimum SQLAlchemy version to 2.0.14 in 0.0.19. [SQLAlchemy 2.0 upgrade](https://sqlmodel.tiangolo.com/release-notes/#0012-2023-11-18) · [Minimum version](https://sqlmodel.tiangolo.com/release-notes/#0019-2024-06-04)

## Fields and database columns

### Field aliases with Pydantic V2

Source: `sqlmodel-release-history`.

SQLModel 0.0.29 fixes support for `Field(alias=...)` under Pydantic V2. Use that release or newer if your model depends on field aliases. [Release notes](https://sqlmodel.tiangolo.com/release-notes/#0029-2025-12-23)

### Optional fields with annotated types

Source: `sqlmodel-release-history`.

SQLModel 0.0.22 fixes support for wrapping an annotated type in `Optional[...]`, including `Optional[pydantic.UUID4]` in a model field. [Release notes](https://sqlmodel.tiangolo.com/release-notes/#0022-2024-08-31)

### VARCHAR lengths with Pydantic V2

Source: `sqlmodel-release-history`.

Starting in SQLModel 0.0.19, `Field(max_length=80)` on a string field also sets the generated `VARCHAR` length under Pydantic V2. Check the existing column definition if you need the database schema to enforce the new limit. [Release notes](https://sqlmodel.tiangolo.com/release-notes/#0019-2024-06-04)

### Column options with sa_column

Source: `sqlmodel-release-history`.

Starting in SQLModel 0.0.11, `Field(sa_column=...)` rejects combinations with options such as `primary_key`, `nullable`, and `sa_column_args` that older versions silently ignored. Put those options on the SQLAlchemy `Column`. [Release notes](https://sqlmodel.tiangolo.com/release-notes/#0011-2023-10-29)

```python
from sqlalchemy import Column, String
from sqlmodel import Field, SQLModel


class Widget(SQLModel, table=True):
    id: int = Field(primary_key=True)
    name: str = Field(sa_column=Column(String(80), nullable=False))
```

### Opt-in column indexes

Source: `sqlmodel-release-history`.

SQLModel 0.0.6 switches from automatic indexes on non-primary-key columns to explicit indexes declared with `Field(index=True)`. Indexes created by 0.0.5 or earlier still exist in the database until dropped. [Release notes](https://sqlmodel.tiangolo.com/release-notes/#006-2021-12-28)

## Executing typed write statements

### Typed write statements in Session.exec()

Source: `sqlmodel-release-history`.

SQLModel 0.0.25 adds typing overloads for SQLAlchemy `insert()`, `update()`, and `delete()` statements passed to `Session.exec()`. For an existing `session` and mapped `Widget` model, execute a delete and commit it as follows. [Release notes](https://sqlmodel.tiangolo.com/release-notes/#0025-2025-09-17)

```python
from sqlalchemy import delete

session.exec(delete(Widget).where(Widget.id == 42))
session.commit()
```
