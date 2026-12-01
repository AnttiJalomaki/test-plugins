# OpenAPI and Pydantic

## Pydantic deprecations and serialization changes

### After-model validators

Source: `pydantic-2.12-guide`, `pydantic-2.12.0`.

Classmethod after-model validators can raise during model construction in 2.12.0 through 2.12.2. The deprecation warning starts in 2.12.3. Define an after-model validator as an instance method and return `self`.

```python
from pydantic import BaseModel, model_validator

class Bounds(BaseModel):
    low: int
    high: int

    @model_validator(mode="after")
    def check_bounds(self):
        if self.low > self.high:
            raise ValueError("low must not exceed high")
        return self
```

### `FieldInfo.merge_field_infos()` is deprecated

Source: `pydantic-2.12-guide`.

Code calling `FieldInfo.merge_field_infos()` directly uses a deprecated API as of 2.12.

### Misplaced field metadata emits a warning

Source: `pydantic-2.12-guide`.

Put field-specific options such as `alias` on the model field when using a named type alias. For a union, attach options such as `exclude` to the whole annotation.

```python
from typing import Annotated

from pydantic import BaseModel, Field

class Record(BaseModel):
    internal: Annotated[int | None, Field(exclude=True)]
```

### Global duck-typed serialization can raise new errors

Source: `pydantic-2.12-guide`.

`model_dump(serialize_as_any=True)` now uses the same runtime-type serialization behavior as `SerializeAsAny[T]` for every value, so a dump can fail where it previously succeeded. Annotate only the fields that need duck typing with `SerializeAsAny[T]` to keep annotation-based serialization elsewhere.

### Shared temporal JSON serialization setting

Source: `pydantic-2.12-guide`.

`ConfigDict.ser_json_temporal` controls JSON output for temporal types. It generalizes the timedelta-specific `ser_json_timedelta` setting.

### Experimental imports are quiet

Source: `pydantic-2.12-guide`.

Importing `pydantic.experimental` no longer emits `PydanticExperimentalWarning`, so code can drop warning filters around the import.

### Virtual subclass registration emits a warning

Source: `pydantic-2.12-guide`.

Pydantic models restore standard `isinstance()` and `issubclass()` behavior. Calling `Model.register(...)` to register a virtual subclass now emits a warning.

### Credential encoding in URL builders

Source: `pydantic-2.12.0`.

Pydantic 2.12.4 reverts automatic percent-encoding of credentials in `AnyUrl.build()` and DSN builders. Percent-encode reserved characters in usernames and passwords before passing them to these builders.

## Model construction, rebuilding, and field definitions

### Private attribute assignment during initialization

Source: `pydantic-2.11.2`.

Pydantic 2.11.2 creates the private-attribute storage if it is missing when a `PrivateAttr` is assigned. This lets initialization code assign the attribute before that storage has been set up.

### Dynamic models accept both a base and configuration

Source: `pydantic-2.11.2`.

Pydantic 2.11.4 allows `create_model()` to take `__base__` and `__config__` together. This gives a dynamic model its base class's fields and lets it set its own configuration.

```python
from pydantic import BaseModel, ConfigDict, create_model

class Record(BaseModel):
    name: str

StrictRecord = create_model(
    "StrictRecord", __base__=Record, __config__=ConfigDict(extra="forbid")
)
```

### Qualified names for dynamic models

Source: `pydantic-2.12.0`.

Set a dynamic model's qualified name at creation with `create_model("Record", __qualname__="Container.Record")`.

### Model completion hook

Source: `pydantic-2.12.0`.

Override the `__pydantic_on_complete__()` class method to run code when a model's fields are ready. If unresolved forward references prevent completion at class creation, the hook runs when a rebuild completes the model.

```python
from pydantic import BaseModel

registry: dict[str, type[BaseModel]] = {}

class Record(BaseModel):
    count: int

    @classmethod
    def __pydantic_on_complete__(cls) -> None:
        registry[cls.__name__] = cls
```

### Exporting field definitions for dynamic models

Source: `pydantic-2.12.0`.

Pydantic 2.12.3 adds `FieldInfo.asdict()`, which returns the annotation, metadata, and field attributes separately. Use these pieces to rebuild a field definition for `create_model()`.

```python
from typing import Annotated
from pydantic import BaseModel, Field, create_model

class Record(BaseModel):
    count: int = Field(gt=0, description="Item count")

parts = Record.model_fields["count"].asdict()
annotation = Annotated[parts["annotation"], *parts["metadata"], Field(**parts["attributes"])]
ClonedRecord = create_model("ClonedRecord", count=(annotation, ...))
```

### Field descriptions and metadata during rebuilds

Source: `pydantic-2.11.2`.

Pydantic 2.11.3 preserves field descriptions when model fields are rebuilt, keeping those descriptions available for generated JSON Schema.

Pydantic 2.11.5 fixes duplicate field metadata during `model_rebuild()`, so code reading `Model.model_fields[name].metadata` sees the original entries after rebuilding.

## Validation, typing, and dataclasses

### Parameterized mapping validation

Source: `pydantic-2.11.2`.

Pydantic 2.11.2 fixes validation of parameterized mappings so their declared key and value types are checked. For example, `Mapping[str, int]` validates its keys as strings and its values as integers.

### Decimal constraints keep their supplied values

Source: `pydantic-2.11.2`.

Pydantic 2.11.4 removes coercion of decimal constraints. Use a `Decimal` bound when the comparison needs an exact decimal value.

### Validation aliases for function arguments

Source: `pydantic-2.12.0`.

`@validate_call` honors `Field(validation_alias=...)`, so a caller can supply a keyword with a different spelling from the parameter name.

```python
from typing import Annotated
from pydantic import Field, validate_call

@validate_call
def read(*, item_id: Annotated[int, Field(validation_alias="itemId")]) -> int:
    return item_id

assert read(itemId="42") == 42
```

### Field names when validating defaults

Source: `pydantic-2.12.0`.

Pydantic 2.12.1 populates `ValidationInfo.field_name` when a field validator runs on a default value, such as with `Field(default=0, validate_default=True)`.

### Callable discriminators on PEP 695 aliases

Source: `pydantic-2.12.0`.

Callable `Discriminator` objects work with PEP 695 type aliases. Give each alternative a `Tag(...)` and attach the discriminator to the union.

### Discriminated unions resolve references to variant schemas

Source: `pydantic-2.11.2`.

Pydantic 2.11.2 resolves references to existing model schemas when building a discriminated union. A model used elsewhere in the enclosing schema can also be used as a variant in a union declared with `Field(discriminator=...)`.

### Dataclass property setters with assignment validation

Source: `pydantic-2.12.0`.

Pydantic dataclasses configured with `ConfigDict(validate_assignment=True)` now support assignment through property setters. Writes to declared fields inside the setter still undergo assignment validation.

### Dataclass field documentation

Source: `pydantic-2.12.0`.

On Python 3.14, Pydantic uses `dataclasses.field(doc=...)` as the field description in generated JSON Schema.

```python
from dataclasses import field

from pydantic.dataclasses import dataclass

@dataclass
class Item:
    name: str = field(doc="Display name")
```

### Covariant secret types

Source: `pydantic-2.12.0`.

`Secret[T]` is covariant, so a `Secret[Derived]` can be passed where `Secret[Base]` is required when `Derived` subclasses `Base`.

### Mypy preserves root-model field types

Source: `pydantic-2.11.2`.

In Pydantic 2.11.2, the mypy plugin preserves the wrapper type when a field annotated with a `RootModel` subclass is read. Access the wrapped value through the field's `.root` attribute.

### Mypy plugin support tracks the latest release

Source: `pydantic-2.12-guide`.

Pydantic now explicitly supports only the latest mypy release for its plugin.

## JSON Schema generation

### TypedDict extra items appear in JSON Schema

Source: `pydantic-2.12-guide`.

Use `typing_extensions.TypedDict` for PEP 728 support in Pydantic 2.12. The generated `additionalProperties` is `false` for `closed=True`, `true` for `extra_items=Any` or `object`, and the extra item's schema for a concrete type.

```python
from pydantic import TypeAdapter
from typing_extensions import TypedDict

class Record(TypedDict, extra_items=int):
    name: str

adapter = TypeAdapter(Record)
assert adapter.validate_python({"name": "test", "count": 1})["count"] == 1
assert adapter.json_schema()["additionalProperties"] == {"type": "integer"}
```

### Generated JSON Schema changes

Source: `pydantic-2.12-guide`.

`Decimal` schemas gain regex patterns, and schemas for functions honor custom titles. When building a `TypedDict` core schema manually, `extra_behavior` now controls the generated `additionalProperties`.

### Conditionally excluded fields in serialization schemas

Source: `pydantic-2.12.0`.

Starting in 2.12.4, a field with `Field(exclude_if=...)` is omitted from the serialization schema's `required` list because the output may omit that field.

### Pydantic field deprecation

Source: `fastapi-release-notes-part-002`.

FastAPI 0.110.2 supports Pydantic 2.7's deprecation marker on model fields, such as `Field(deprecated=True)` or `Field(deprecated="Use the new field")`. [Release notes](https://fastapi.tiangolo.com/release-notes/#01102-2024-04-19)

### Multiple types in OpenAPI schemas

Source: `2025-09`.

FastAPI 0.117.0 lets the OpenAPI `Schema` model accept a list of strings in its `type` field, for example to describe a nullable string.

```python
from fastapi.openapi.models import Schema

schema = Schema(type=["string", "null"])
```

### Literal `$ref` schema attributes

Source: `2025-11`.

FastAPI 0.121.2 fixes schema handling when an attribute is literally named `$ref`, such as a model field exposed under that alias.

### Byte schemas use a media type

Source: `2026-02`.

FastAPI 0.129.1 generates `"contentMediaType": "application/octet-stream"` for `bytes` schemas. Update tooling that identifies byte fields by `"format": "binary"` to recognize the media type. [Release notes](https://fastapi.tiangolo.com/release-notes/#01291-2026-02-21)

### Boolean JSON Schemas

Source: `fastapi-release-notes-part-003`.

FastAPI 0.99.1 fixes OpenAPI generation when a model's JSON Schema includes a boolean subschema such as `additionalProperties: false`. [Release notes](https://fastapi.tiangolo.com/release-notes/#0991-2023-07-02)

## OpenAPI input and output models

### Separate schemas for nested models

Source: `2025-10`.

FastAPI 0.120.2 restores separate OpenAPI input and output schemas for nested models whose schemas differ. The regression began in 0.119.0.

### Computed fields in shared and nested schemas

Source: `2025-11`, `2026-11-fastapi-fastapi-release-notes`.

FastAPI 0.123.4 fixes OpenAPI generation for models with Pydantic `@computed_field` when `FastAPI(separate_input_output_schemas=False)` is set. FastAPI 0.123.10 includes a follow-up fix for that combination.

FastAPI 0.163.1 fixes OpenAPI generation for response models that contain a nested model with a Pydantic computed field. [Release change](https://github.com/fastapi/fastapi/pull/14490)

### Union references in shared response schemas

Source: `2025-12`.

FastAPI 0.128.1 removes duplicated OpenAPI `anyOf` references when an application-level response specifies both `content` and a union as its `model`. [Release change](https://github.com/fastapi/fastapi/pull/14463)

### Route paths in generated schema names

Source: `fastapi-release-notes-part-005`.

FastAPI 0.32.0 uses the route path to distinguish generated schemas for composite request bodies and response models, including routes whose handlers share a function name. Schema IDs and titles can change when upgrading. [Release notes](https://fastapi.tiangolo.com/release-notes/#0320-2019-07-12)

### Model description form-feed cutoffs

Source: `2025-06`, `2025-09`.

FastAPI 0.115.13 truncates Pydantic V2 model descriptions at the first form-feed character (`\f`) in generated OpenAPI schemas. Put internal notes after the marker in the model docstring.

FastAPI 0.117.0 makes the first form-feed character (`\f`) the cutoff for Pydantic V1 model docstrings in generated OpenAPI descriptions.

## Documenting parameters, examples, errors, and responses

### Named OpenAPI examples and JSON Schema examples

Source: `fastapi-release-notes-part-003`.

FastAPI 0.99.0 changes parameter `examples` to a list embedded in JSON Schema, as in `Query(examples=["red"])`. Starting in 0.103.0, use `Query(openapi_examples={"primary": {"summary": "Primary color", "value": "red"}})` for a named OpenAPI example. [0.99.0](https://fastapi.tiangolo.com/release-notes/#0990-2023-06-30) · [0.103.0](https://fastapi.tiangolo.com/release-notes/#01030-2023-08-26)

### Required parameters shared by dependencies

Source: `fastapi-release-notes-part-004`.

FastAPI 0.82.0 keeps a request parameter marked as required in OpenAPI when one dependency requires it and another declares the same parameter optional. [Release notes](https://fastapi.tiangolo.com/release-notes/#0820-2022-09-04)

### GET request bodies in OpenAPI

Source: `fastapi-release-notes-part-004`.

FastAPI 0.60.0 adds the OpenAPI `requestBody` schema for GET operations declared with body parameters. [Release notes](https://fastapi.tiangolo.com/release-notes/#0600-2020-07-20)

### Validation error schema fields

Source: `2025-12`.

FastAPI 0.128.1 adds `input` and `ctx` to the OpenAPI `ValidationError` schema used for request validation errors. Clients generated from the schema can account for the original input and error context. [Release change](https://github.com/fastapi/fastapi/pull/14791)

### Validation error URLs

Source: `fastapi-release-notes-part-002`.

Starting in FastAPI 0.110.2, request validation error responses omit Pydantic's per-error `url` field. [Release notes](https://fastapi.tiangolo.com/release-notes/#01102-2024-04-19)

### Response status ranges in OpenAPI

Source: `fastapi-release-notes-part-003`.

FastAPI 0.85.1 fixes support for the string keys `default` and `1XX` through `5XX` in OpenAPI response declarations. Use `responses={"4XX": {"description": "Client error"}}` on a route to document a response for that status range. [Release notes](https://fastapi.tiangolo.com/release-notes/#0851-2022-10-14)

### Custom OpenAPI validation responses

Source: `fastapi-release-notes-part-005`.

FastAPI 0.37.0 lets a route supply its own OpenAPI `422` response schema through `responses`. Starting in 0.40.0, declaring a `4XX` response also suppresses the automatically generated `422` entry. [Custom `422`](https://fastapi.tiangolo.com/release-notes/#0370-2019-08-31) · [`4XX` handling](https://fastapi.tiangolo.com/release-notes/#0400-2019-10-04)
