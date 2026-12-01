# Python, ORM, and Typing

## Python runtimes and installation

### Python 3.14 compatibility

*Source batch: `2.0.51`.*

Automatic greenlet installation is available on Python 3.14, and ORM mapping supports deferred forward references in constructor annotations and dataclass relationships. The 2.0 series has initial support for free-threaded CPython 3.13t and 3.14t, with free-threaded wheels starting in 2.1.

### Python 3.15 compatibility

*Source batch: `2.0.52`.*

SQLAlchemy 2.0.52 adds tested support for Python 3.15.

### Free-threaded Python imports

*Source batch: `2026-09-sqlalchemy-sqlalchemy-release-notes`.*

Starting in 2.0.54, SQLAlchemy's compiled extensions declare free-threading compatibility on Python 3.13 and later, so importing SQLAlchemy on a free-threaded build keeps the GIL disabled.

### Python 3.7 source installs

*Source batch: `2026-09-sqlalchemy-sqlalchemy-release-notes`.*

SQLAlchemy 2.0.44 was the last release to publish Python 3.7 wheels. Versions 2.0.45 and later are available for Python 3.7 as source distributions, and 2.0.54 removes the wheel builds while retaining Python 3.7 support in the 2.0 series.

### Source installs and extra names in 2.1.1

*Source batch: `2026-09-sqlalchemy-sqlalchemy-release-notes`.*

SQLAlchemy 2.1.1 fixes source builds with installers such as uv by declaring extras only under their dash-separated names, such as `sqlalchemy[postgresql-psycopg]`. Installers normalize underscore spellings such as `sqlalchemy[postgresql_psycopg]`, so those still resolve.

### PyPI release attestations

*Source batch: `2026-11-sqlalchemy-sqlalchemy-release-notes`.*

Starting in 2.0.57 and 2.1.8, every PyPI artifact carries a PEP 740 provenance attestation, including the source distribution and every wheel.

## Declarative mappings and expression typing

### Declarative columns excluded from ORM mapping

*Source batch: `2026-10-sqlalchemy-sqlalchemy-release-notes`.*

In 2.1.5, use `Unmapped[T]` with `unmapped_column()` to declare a table column that the ORM excludes. Using `Mapper.include_properties` or `Mapper.exclude_properties` to exclude class-declared attributes is deprecated. For columns supplied only by the table, including reflected columns, use the mapper options.

```python
from sqlalchemy import String
from sqlalchemy.orm import DeclarativeBase, Mapped, Unmapped, mapped_column, unmapped_column

class Base(DeclarativeBase):
    pass

class User(Base):
    __tablename__ = "user_account"
    id: Mapped[int] = mapped_column(primary_key=True)
    internal_note: Unmapped[str] = unmapped_column(String(100))
```

### Annotated Declarative type resolution

*Source batch: `2.0.51`.*

Type-map unions match the full set of member types, and `A | B` and `Union[A, B]` are equivalent. A PEP 695 alias can resolve through an explicit map entry or its immediate target, while implicit lookup through multiple aliases or through `NewType` is deprecated in 2.0. Generic PEP 695 aliases can carry a reusable `mapped_column()` declaration.

```python
from typing import Annotated
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column

type PrimaryKey[T] = Annotated[T, mapped_column(primary_key=True)]

class Base(DeclarativeBase):
    pass

class Widget(Base):
    __tablename__ = "widget"
    id: Mapped[PrimaryKey[int]]
```

### `Annotated` around a PEP 695 alias

*Source batch: `2.0.52`.*

Declarative mappings can use a PEP 695 type alias as the base type of `Annotated` while declaring column options in the annotation.

```python
from typing import Annotated

from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column

type UserId = int

class Base(DeclarativeBase):
    pass

class User(Base):
    __tablename__ = "users"
    id: Mapped[Annotated[UserId, mapped_column(primary_key=True)]]
```

### Wider annotations for SQL expressions

*Source batch: `2026-11-sqlalchemy-sqlalchemy-release-notes`.*

In 2.1.7, an explicit annotation can widen a type inferred from a SQL type argument, as in `value: Column[int | None] = Column(Integer)`. This also works for `cast()`, `type_coerce()`, and similar expressions passed to `column_property()`, `deferred()`, or `query_expression()` with a wider `Mapped[...]` annotation. In a `TypedColumns` class, `Named` is covariant, so `value: Named[int | None] = Column(Integer)` also type-checks.

### DML result typing in Session.execute()

*Source batch: `2.0.51`.*

The return type of `Session.execute()` for DML is now annotated as `Result`. If a particular execution is known to produce a `CursorResult`, use `cast(CursorResult, session.execute(stmt)).rowcount` to access its row count in typed code.

### Equality and ordering operator classes

*Source batch: `2026-11-sqlalchemy-sqlalchemy-release-notes`.*

In 2.1.9, code declaring supported operators uses `OperatorClass.EQUALITY` and `OperatorClass.ORDERING` in place of `OperatorClass.COMPARISON`. `HSTORE` and the type produced by `FunctionElement.table_valued()` support `EQUALITY`. Since 2.1.7, `is_()` and `is_not()` belong to `OperatorClass.BASE` and work for every SQL datatype.

## Dataclasses and composites

### Reusing dataclass composites with column name templates

*Source batch: `2026-09-sqlalchemy-sqlalchemy-release-notes`.*

In 2.1, `composite(column_template=...)` generates column names for dataclass fields without explicit column names. The template must contain exactly one `%s`, which SQLAlchemy replaces with the field name.

```python
from dataclasses import dataclass

from sqlalchemy.orm import DeclarativeBase, Mapped, composite, mapped_column

@dataclass
class Point:
    x: int
    y: int

class Base(DeclarativeBase):
    pass

class Segment(Base):
    __tablename__ = "segment"
    id: Mapped[int] = mapped_column(primary_key=True)
    start: Mapped[Point] = composite(Point, column_template="start_%s")
    end: Mapped[Point] = composite(Point, column_template="end_%s")
```

### Composite attribute loader options

*Source batch: `2.0.51`.*

`defer()`, `undefer()`, and `load_only()` now accept mapped composite attributes. For example, `select(Vertex).options(load_only(Vertex.start))` selects the component columns of the `start` composite.

### Dataclass factories for custom relationship collections

*Source batch: `2026-11-sqlalchemy-sqlalchemy-release-notes`.*

In 2.1.7, a mapped dataclass relationship accepts the plain `dict`, `list`, or `set` underlying a custom collection class as its `default_factory`. For example, use `relationship(collection_class=attribute_keyed_dict("name"), default_factory=dict)` for a dictionary keyed by each related object's name.

### Dataclass defaults on reused columns

*Source batch: `2026-11-sqlalchemy-sqlalchemy-release-notes`.*

In 2.1.7, an ORM dataclass subclass using `mapped_column(use_existing_column=True, default=...)` supplies its own default to INSERT when the shared column would supply a different default. This also applies when the attribute is explicitly assigned `None` and the ORM treats it as a request for the default.

### SQL defaults in mapped dataclasses

*Source batch: `2026-11-sqlalchemy-sqlalchemy-release-notes`.*

In 2.1.9, `ColumnDefault` and `Sequence` objects supplied as `mapped_column(default=...)`, as well as the default supplied by `orm_insert_sentinel()`, apply at the column level. The Python attribute remains `None` until flush.

## ORM aliases and relationship targets

### Explicit subqueries for `aliased()`

*Source batch: `2.0.52`.*

Passing a `Select` or `CompoundSelect` directly to `aliased()` now produces a deprecation warning and implicit subquery conversion in 2.0, and raises in 2.1. Call `.subquery()` explicitly, as in `aliased(select(User).subquery())` or `aliased(User, select(User).subquery())` for an ORM-mapped alias.

### Preserving a selectable when aliasing an ORM alias

*Source batch: `2026-09-sqlalchemy-sqlalchemy-release-notes`.*

Calling `aliased()` on an existing ORM alias without supplying a new selectable now retains its underlying selectable. For example, `aliased(with_polymorphic(Employee, [Engineer]))` keeps the polymorphic selectable and subclass mappings, so subclass filters and eager loading of subclass columns still work.

### Loading several subclasses through one relationship

*Source batch: `2026-11-sqlalchemy-sqlalchemy-release-notes`.*

In 2.0.56 and 2.1.7, applying multiple `of_type()` loader options with different subclass targets to the same relationship raises `InvalidRequestError`. Pass a single `with_polymorphic()` target that includes all the subclasses.

```python
from sqlalchemy import select
from sqlalchemy.orm import selectinload, with_polymorphic

staff = with_polymorphic(Employee, [Engineer, Manager])
stmt = select(Company).options(selectinload(Company.employees.of_type(staff)))
```

### Filters on polymorphic eager loads

*Source batch: `2.0.51`.*

`subqueryload(Parent.children.of_type(SubChild).and_(SubChild.active.is_(True)))` now applies the filter to the specified subtype. With `joinedload()`, the same pattern can reference columns declared on a joined-table subclass.

### Correlated LATERAL relationship targets

*Source batch: `2026-11-sqlalchemy-sqlalchemy-release-notes`.*

In 2.1.9, a relationship to an `aliased()` class backed by a correlated LATERAL subquery preserves its parent correlation with `selectinload()`, `subqueryload()`, `lazyload()`, and `immediateload()`. Correlation is also preserved when joining or joined eager loading from an aliased parent, and when `joinedload()` wraps a DISTINCT or GROUP BY query.

## Relationship loader options and criteria

### Loader-option wildcard validation

*Source batch: `2.0.52`.*

`Load(User).joinedload("addresses.*")` now raises `ArgumentError`. Use a mapped attribute to select a relationship (`Load(User).joinedload(User.addresses)`) or a bare `"*"` to apply a wildcard strategy (`Load(User).lazyload("*")`).

### Unpickling ORM objects with wildcard loader options

*Source batch: `2.0.52`.*

An ORM object loaded with a wildcard option such as `raiseload("*")` can now be unpickled in a fresh process before it has used the same loader option. This applies to workers started with `spawn` or `forkserver`.

### Many-to-many filters with `selectinload()`

*Source batch: `2026-10-sqlalchemy-sqlalchemy-release-notes`.*

In 2.1.2, `selectinload()` honors additional criteria in a many-to-many relationship's `primaryjoin`, such as a filter on the association table. The loader uses its join-omitting optimization only when `primaryjoin` consists solely of comparisons between the parent's primary key and association-table columns.

### Cached relationship loader criteria

*Source batch: `2026-11-sqlalchemy-sqlalchemy-release-notes`.*

In 2.0.56 and 2.1.7, `selectinload()` and `lazyload()` keep an `or_()` passed through the relationship's `and_()` grouped with the relationship join condition on cache hits. In 2.0.58 and 2.1.9, when the criteria refer to the same subquery-backed alias that is the loader's parent, the load uses the current execution's bound values from that subquery.

### Mutually referring loader criteria

*Source batch: `2026-11-sqlalchemy-sqlalchemy-release-notes`.*

In 2.1.7, `with_loader_criteria()` skips applying an option to any SELECT nested within that option's own criteria. This lets options for different entities refer to each other through `any()`, `has()`, or explicit subqueries without recursing during compilation.

### Query expressions on secondary relationship loads

*Source batch: `2026-09-sqlalchemy-sqlalchemy-release-notes`.*

A `with_expression()` value containing a subquery, such as a correlated `EXISTS`, now populates its `query_expression()` attribute on repeated executions when `selectinload()`, `lazyload()`, or `immediateload()` loads the relationship.

## ORM object state and persistence

### Expiration after ORM UPDATE

*Source batch: `2026-10-sqlalchemy-sqlalchemy-release-notes`.*

In 2.0.55 and 2.1.5, a synchronized ORM `update()` with WHERE criteria expires server-side `onupdate` attributes and attributes assigned SQL expressions on every matched object already in the session. Accessing those attributes reloads their database values.

### In-place changes to ORM mutable containers

*Source batch: `2026-10-sqlalchemy-sqlalchemy-release-notes`.*

In 2.0.55 and 2.1.4, `MutableDict` with `|=` and `MutableList` with `*=` emit change events, so the ORM persists those in-place changes on flush.

### Deleting parents with post-update relationships

*Source batch: `2026-11-sqlalchemy-sqlalchemy-release-notes`.*

In 2.0.58 and 2.1.9, deleting the parent of a one-to-many relationship configured with `post_update=True` issues a single UPDATE to clear the surviving children's foreign keys. That UPDATE runs before the parent DELETE.
