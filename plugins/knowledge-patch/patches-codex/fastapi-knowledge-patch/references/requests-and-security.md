# Requests and security

## Omitted values, defaults, and explicit null

### Defaults for omitted request values

Source: `2026-10-fastapi-fastapi-release-notes`.

From 0.148.0, omitted `Query`, `Header`, `Cookie`, and `Form` parameters and model fields use their defaults without validation unless `validate_default=True` is enabled, and default factories run once. Defaulted model fields stay out of `model_dump(exclude_unset=True)` and injected defaults are omitted from validation error `input`. [Release notes](https://github.com/fastapi/fastapi/releases/tag/0.148.0)

Set `Field(validate_default=True)` for model fields or use a parameter declaration such as `limit: Annotated[int, Query(ge=1, validate_default=True)] = 20`. `Body(validate_default=True)` is also honored starting in 0.148.0. [Release notes](https://github.com/fastapi/fastapi/releases/tag/0.148.0)

### Explicit JSON null in request bodies

Source: `2026-10-fastapi-fastapi-release-notes`.

From 0.151.0, explicit JSON `null` is validated as `None` for individual `Body` parameters, whether named or representing the whole body, so only nullable types accept it and defaults or factories apply on omission. If `Body(embed=True)` or multiple body parameters require an object, an entire body of `null` raises a validation error. [Release notes](https://github.com/fastapi/fastapi/releases/tag/0.151.0)

### Omitted boolean form fields

Source: `2026-10-fastapi-fastapi-release-notes`.

Versions 0.147.0 through 0.161.1 treated omitted `bool` and `bool | None` form fields as explicitly set `False`, including fields with defaults. Starting in 0.162.0, omitted booleans in individual form parameters, form models, and form unions use declared defaults or raise missing-field errors, and omitted model fields are excluded from `model_dump(exclude_unset=True)` and the submitted fields used for union selection. [Automatic False](https://github.com/fastapi/fastapi/releases/tag/0.147.0) · [Restored defaults](https://github.com/fastapi/fastapi/releases/tag/0.162.0)

Normal default factories and `validate_default` rules apply. To receive `False` for an unchecked HTML checkbox, declare `subscribed: Annotated[bool, Form()] = False`. [Release notes](https://github.com/fastapi/fastapi/releases/tag/0.162.0)

### Default factories for request parameters

Source: `fastapi-release-notes-part-003`.

FastAPI 0.100.0 adds Pydantic V2 field options to its request parameter declarations. Use `on: Annotated[date, Query(default_factory=date.today)]` to compute a default when the query parameter is omitted. [Release notes](https://fastapi.tiangolo.com/release-notes/#01000-2023-07-07)

## Combining parameter models and aliases

### Combining request parameter models

Source: `2026-10-fastapi-fastapi-release-notes`.

Declare multiple models for the same location as separate parameters, for example `page: Annotated[Page, Query()]` and `filters: Annotated[Filters, Query()]` in one handler. This is supported for query, header, and cookie models from 0.157.0, for form models from 0.158.0, and for unions of form models from 0.161.0. Version 0.158.1 also fixes preservation of form media types in OpenAPI. [Query, header, and cookie models](https://github.com/fastapi/fastapi/releases/tag/0.157.0) · [Form models](https://github.com/fastapi/fastapi/releases/tag/0.158.0) · [Form unions](https://github.com/fastapi/fastapi/releases/tag/0.161.0) · [Form media types](https://github.com/fastapi/fastapi/releases/tag/0.158.1)

### Optional request parameter models

Source: `2026-10-fastapi-fastapi-release-notes`.

Use a nullable annotation with a `None` default, such as `filters: Annotated[Filters | None, Query()] = None`. This works for form models from 0.158.2, for query, header, and cookie models from 0.159.0, and for unions of form models from 0.159.1. Version 0.161.1 fixes the generated OpenAPI schema for standalone nullable form unions. [Optional forms](https://github.com/fastapi/fastapi/releases/tag/0.158.2) · [Optional query, header, and cookie models](https://github.com/fastapi/fastapi/releases/tag/0.159.0) · [Optional form unions](https://github.com/fastapi/fastapi/releases/tag/0.159.1) · [Nullable union schemas](https://github.com/fastapi/fastapi/releases/tag/0.161.1)

### Extra fields shared by sibling parameters

Source: `2026-10-fastapi-fastapi-release-notes`.

From 0.160.0, each query, header, cookie, or form model applies its `extra` configuration to all submitted fields in that location, including fields declared by sibling models, individual parameters, or dependencies. `extra="forbid"` rejects fields outside that model, `extra="allow"` retains them as model extras, and `extra="ignore"` discards them. [Release notes](https://github.com/fastapi/fastapi/releases/tag/0.160.0)

### Aliases on parameter models

Source: `2025-11`.

FastAPI 0.123.3 honors field aliases on Pydantic models declared with `Query()`, `Header()`, or `Cookie()`.

### Multiple accepted names for request parameters

Source: `2026-10-fastapi-fastapi-release-notes`.

Use `validation_alias=AliasChoices(...)` from Pydantic to accept alternate input names, for example `term: Annotated[str, Query(validation_alias=AliasChoices("q", "query"))]`. Support was fixed for query, header, and cookie parameters in 0.156.3, named JSON body parameters and form models in 0.156.4, and path parameters in 0.156.5. [Query, headers, and cookies](https://github.com/fastapi/fastapi/pull/16555) · [Named JSON body parameters](https://github.com/fastapi/fastapi/pull/16559) · [Form models](https://github.com/fastapi/fastapi/pull/16557) · [Path parameters](https://github.com/fastapi/fastapi/pull/16560)

From 0.156.6, query, header, and cookie parameters respect model alias settings. Form and file error locations with `AliasChoices` are corrected in 0.156.7. [Model alias settings](https://github.com/fastapi/fastapi/pull/16562) · [Error locations](https://github.com/fastapi/fastapi/pull/16564)

### Header model error locations

Source: `2026-10-fastapi-fastapi-release-notes`.

As of 0.152.0, validation errors on header models use the HTTP name, such as `int-val` for `int_val`. Explicit aliases take precedence, `Header(convert_underscores=False)` retains underscores, and `loc_by_alias=False` uses Python field names. [Release notes](https://github.com/fastapi/fastapi/releases/tag/0.152.0)

## Forms and uploads

### Union-typed form parameters

Source: `2025-06`.

FastAPI 0.115.14 fixes support for union annotations on parameters declared with `Form()`.

### Empty values and extra lists in form data

Source: `2025-11`.

FastAPI 0.123.2 treats empty form strings as missing, so an optional `Form()` parameter with a default of `None` receives `None` for an empty HTML form control. It also fixes parsing list-valued extra fields in form data and other non-body parameters.

### Empty text fields in form models

Source: `2026-10-fastapi-fastapi-release-notes`.

Starting in 0.149.0, an empty scalar string in a form model counts as missing, so fields with defaults or factories use them and stay unset, and required fields fail validation. Empty strings inside lists are preserved, and 0.153.0 extends this behavior to unions of form models. [Form models](https://github.com/fastapi/fastapi/releases/tag/0.149.0) · [Form unions](https://github.com/fastapi/fastapi/releases/tag/0.153.0)

### Unselected browser file inputs

Source: `2026-10-fastapi-fastapi-release-notes`.

Starting in 0.150.0, file parts with an empty filename and empty content count as missing, so required fields fail validation, fields with defaults use them, and file lists skip those parts. Named zero-byte uploads are valid, and 0.153.0 extends browser file handling to unions of form models. [File inputs](https://github.com/fastapi/fastapi/releases/tag/0.150.0) · [Form unions](https://github.com/fastapi/fastapi/releases/tag/0.153.0)

### File parameters after form parameters

Source: `2025-09`.

FastAPI 0.117.1 accepts a multipart endpoint that declares a `File()` parameter after a `Form()` parameter. This order previously caused request validation to fail.

### Uploaded file positions

Source: `2026-10-fastapi-fastapi-release-notes`.

As of 0.156.8, FastAPI preserves the uploaded file's position when converting it to `bytes`, so another consumer can read from the same position. [Release change](https://github.com/fastapi/fastapi/pull/16566)

### Aliased form fields

Source: `fastapi-release-notes-part-002`.

FastAPI 0.114.2 restores support for aliased form fields, so clients can submit a field under its declared alias. [Release notes](https://fastapi.tiangolo.com/release-notes/#01142-2024-09-13)

## Parameter validation and annotation handling

### Pydantic metadata on request parameters

Source: `2026-10-fastapi-fastapi-release-notes`.

FastAPI 0.154.0 adds Pydantic validation options to request parameter declarations. Preservation of Pydantic `Field()` attributes starts in 0.156.0 and extends to omitted request options in 0.156.1 and inferred request parameters in 0.156.2. [Validation options](https://github.com/fastapi/fastapi/pull/16542) · [Field attributes](https://github.com/fastapi/fastapi/pull/16547) · [Omitted options](https://github.com/fastapi/fastapi/pull/16549) · [Inferred parameters](https://github.com/fastapi/fastapi/pull/16553)

### JSON Schema extras on request parameters

Source: `2026-10-fastapi-fastapi-release-notes`.

FastAPI 0.155.0 removes `**extra` from `Path`, `Query`, `Header`, `Cookie`, `Body`, `Form`, and `File`, so unknown keywords raise `TypeError`. Pass custom JSON Schema properties as `Query(json_schema_extra={"custom": "value"})`. [Release notes](https://github.com/fastapi/fastapi/releases/tag/0.155.0)

### Multiple metadata entries in Annotated parameters

Source: `fastapi-release-notes-part-003`.

FastAPI 0.105.0 accepts FastAPI parameter declarations alongside Pydantic field metadata in a single annotation, for example `name: Annotated[str, Field(), Query(min_length=1)]`. [Release notes](https://fastapi.tiangolo.com/release-notes/#01050-2023-12-12)

### Custom validators on query parameters

Source: `fastapi-release-notes-part-002`.

FastAPI 0.115.11 restores support for Pydantic validators such as `AfterValidator` in `Annotated` route parameters. The validator can enforce an application-specific constraint after the parameter has been parsed. [Release notes](https://fastapi.tiangolo.com/release-notes/#011511-2025-03-01)

```python
from typing import Annotated

from fastapi import FastAPI
from pydantic import AfterValidator

app = FastAPI()


def check_item_id(value: str) -> str:
    if not value.startswith("item-"):
        raise ValueError("ID must start with item-")
    return value


@app.get("/items")
def read_item(item_id: Annotated[str, AfterValidator(check_item_id)]):
    return {"item_id": item_id}
```

### Non-finite numbers in request parameters

Source: `fastapi-release-notes-part-002`.

FastAPI 0.112.2 fixes `allow_inf_nan=False` on parameter and body declarations. Use it on a float parameter, as in `value: Annotated[float, Query(allow_inf_nan=False)]`, to reject NaN and infinity. [Release notes](https://fastapi.tiangolo.com/release-notes/#01122-2024-08-24)

### Arbitrary types on single-parameter routes

Source: `2025-09`.

FastAPI 0.117.0 restores support for Pydantic's `arbitrary_types_allowed=True` when an endpoint has a single parameter.

### JSON-encoded list inputs

Source: `2025-12`.

FastAPI 0.128.2 fixes support for Pydantic's `Json[list[str]]` annotation. This type accepts a JSON string such as `'["red","blue"]'` and validates the decoded list. [Release change](https://github.com/fastapi/fastapi/pull/14616)

### Optional sequence parameters

Source: `2025-11`.

FastAPI 0.123.3 fixes handling of optional sequences with Pydantic V2. FastAPI 0.123.5 adds the corresponding fix for union syntax such as `list[str] | None`.

### Annotated elements in sequences

Source: `2026-08`.

FastAPI 0.140.10 fixes handling of sequence types with nested `Annotated` metadata, such as `list[Annotated[int, Field(gt=0)]]`.

### Tagged union request bodies

Source: `2025-09`, `2025-12`.

FastAPI 0.118.2 recognizes Pydantic tagged discriminated unions as request body fields, so they can be used directly as endpoint parameter types.

FastAPI 0.124.3 fixes the combination of a tagged discriminated union and an explicit `Body()` marker, as in `pet: Annotated[Pet, Body()]` where `Pet` carries the discriminator. [Release change](https://github.com/fastapi/fastapi/pull/14512)

### PEP 695 aliases in endpoint annotations

Source: `2025-12`.

FastAPI 0.128.2 supports `TypeAliasType`, including aliases declared with the `type` statement on Python 3.12 and later. [Release change](https://github.com/fastapi/fastapi/pull/13920)

```python
from fastapi import FastAPI

app = FastAPI()
type ItemId = int

@app.get("/items/{item_id}")
def read_item(item_id: ItemId):
    return {"item_id": item_id}
```

### Annotations guarded by TYPE_CHECKING

Source: `2025-12`.

FastAPI 0.124.2 fixes its inspection of unevaluated string annotations that refer to names guarded by `if TYPE_CHECKING`. FastAPI 0.128.1 fixes the corresponding deferred-annotation case on Python 3.14. [0.124.2 fix](https://github.com/fastapi/fastapi/pull/14485) · [0.128.1 fix](https://github.com/fastapi/fastapi/pull/14789)

### Stringified annotations on Python 3.10

Source: `2025-11`.

FastAPI 0.123.7 fixes the evaluation of stringified annotations on Python 3.10.

### Annotated parameters on multiply registered endpoints

Source: `fastapi-release-notes-part-003`.

FastAPI 0.95.1 fixes `Annotated` parameter declarations when an endpoint has multiple route decorators or is registered through a router. [Release notes](https://fastapi.tiangolo.com/release-notes/#0951-2023-04-13)

## JSON content types and parsing limits

### Strict JSON content types and private-network access

Source: `2026-02`, `frontend-cli-and-protocol`.

Starting in FastAPI 0.132.0, JSON request bodies require a valid JSON `Content-Type` such as `application/json` by default. To keep accepting JSON from clients that omit the header, disable the check on the application. [Release notes](https://fastapi.tiangolo.com/release-notes/#01320-2026-02-23)

```python
from fastapi import FastAPI

app = FastAPI(strict_content_type=False)
```

Keep strict checking enabled when network location is the only access control for a localhost or internal-network JSON API. It protects against cross-site browser requests that omit `Content-Type` and authentication credentials and can skip CORS preflight. [CSRF risk](https://fastapi.tiangolo.com/advanced/strict-content-type/#csrf-risk)

### JSON media types on FastAPI 0.65.x

Source: `fastapi-release-notes-part-004`.

FastAPI 0.65.2 begins checking the request media type before parsing JSON. Send a JSON media type such as `application/json` or `application/geo+json`, or use 0.65.3 if you maintain a legacy client that omits the header, since that patch restores JSON parsing for an absent `Content-Type`. [0.65.2](https://fastapi.tiangolo.com/release-notes/#0652-2021-06-09) · [0.65.3](https://fastapi.tiangolo.com/release-notes/#0653-2021-07-03)

### Request body size limits

Source: `2026-11-fastapi-fastapi-release-notes`.

Starting with FastAPI 0.164.0, you can configure a maximum request body size. [Release change](https://github.com/fastapi/fastapi/pull/16781)

### Form parsing limits

Source: `2026-11-fastapi-fastapi-release-notes`.

Starting with FastAPI 0.165.0, you can configure FastAPI's form parsing limits. [Release change](https://github.com/fastapi/fastapi/pull/16784)

### Causes of request body parsing errors

Source: `fastapi-release-notes-part-005`.

FastAPI 0.21.0 chains the underlying exception when it raises a request body parsing error. Custom error handlers can inspect `exc.__cause__` for the original failure. [Release notes](https://fastapi.tiangolo.com/release-notes/#0210-2019-05-15)

## Header binding and authentication

### Literal underscores in headers and header models

Source: `fastapi-release-notes-part-001`, `fastapi-release-notes-part-002`.

From FastAPI 0.136.3, the default `Header()` binding for `x_trace_id` accepts the hyphenated header `X-Trace-Id` only. If clients send `X_Trace_Id`, declare the parameter with `Header(convert_underscores=False)`. [Release notes](https://fastapi.tiangolo.com/release-notes/#01363-2026-05-23)

```python
from typing import Annotated

from fastapi import FastAPI, Header

app = FastAPI()


@app.get("/trace")
def trace(x_trace_id: Annotated[str, Header(convert_underscores=False)]):
    return {"trace_id": x_trace_id}
```

FastAPI 0.115.12 honors `Header(convert_underscores=False)` on a Pydantic header model, as in `headers: Annotated[ClientHeaders, Header(convert_underscores=False)]`. A field named `x_trace_id` can then bind to the literal header `X_Trace_Id`. [Release notes](https://fastapi.tiangolo.com/release-notes/#011512-2025-03-23)

### Authentication failures and legacy status codes

Source: `2025-11`, `frontend-cli-and-protocol`.

Starting in FastAPI 0.122.0, built-in security classes that returned `403 Forbidden` for missing credentials return `401 Unauthorized`. Applications that require the former response can override the security class. [FastAPI compatibility guide](https://fastapi.tiangolo.com/how-to/authentication-error-status-code/)

The default authentication failure includes a `WWW-Authenticate` header. If clients require the legacy `403` response, use a security subclass in `Depends()` whose `make_not_authenticated_error()` method returns an `HTTPException` instance. [Authentication error compatibility](https://fastapi.tiangolo.com/how-to/authentication-error-status-code/#use-old-403-authentication-error-status-codes)

```python
from fastapi import HTTPException
from fastapi.security import HTTPBearer


class LegacyHTTPBearer(HTTPBearer):
    def make_not_authenticated_error(self) -> HTTPException:
        return HTTPException(status_code=403, detail="Not authenticated")
```

### Optional Digest credentials

Source: `fastapi-release-notes-part-002`.

FastAPI 0.115.9 fixes `HTTPDigest(auto_error=False)` so an authentication failure returns `None` to the dependency caller. This allows a route to try another authentication scheme. [Release notes](https://fastapi.tiangolo.com/release-notes/#01159-2025-02-27)

### Password grant validation

Source: `fastapi-release-notes-part-002`.

Starting in FastAPI 0.115.8, a supplied `grant_type` must match `password` exactly in both `OAuth2PasswordRequestForm` and `OAuth2PasswordRequestFormStrict`. [Release notes](https://fastapi.tiangolo.com/release-notes/#01158-2025-01-30)

### Authorization credential whitespace

Source: `2025-12`.

Starting in FastAPI 0.128.1, authorization parsing strips surrounding whitespace from the credential portion of the `Authorization` header. [Release change](https://github.com/fastapi/fastapi/pull/14786)

### Security dependencies on WebSocket routes

Source: `2026-10-fastapi-fastapi-release-notes`.

Starting in 0.144.0, FastAPI security dependencies are supported on `@app.websocket(...)` endpoints. Declare them with `Depends(...)` or `Security(...)` on the handler to extract credentials from the opening handshake. [Release change](https://github.com/fastapi/fastapi/pull/10147)

## OAuth2 scopes and security documentation

### Scopes in nested security dependencies

Source: `2025-11`.

FastAPI 0.122.1 fixes propagation of security scopes through nested dependencies. FastAPI 0.123.8 fixes OAuth2 scope declarations and scheme deduplication in OpenAPI, and 0.123.9 covers additional cases such as a scoped parent with a child security scheme that declares no scopes.

### Refresh URL for OAuth2 password flows

Source: `2025-06`.

FastAPI 0.115.13 accepts `refreshUrl` on `OAuth2PasswordBearer` and includes it in the password flow in the generated OpenAPI document.

```python
from fastapi.security import OAuth2PasswordBearer

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token", refreshUrl="token/refresh")
```

### Password inputs in generated API docs

Source: `2025-06`.

FastAPI 0.115.13 marks the `password` and `client_secret` fields of `OAuth2PasswordRequestForm` with OpenAPI `format: password` so Swagger UI displays them as masked inputs.

### Application-level security schemes in OpenAPI

Source: `2025-10`.

FastAPI 0.120.4 includes OpenAPI security schemes declared through application-wide dependencies, for example `FastAPI(dependencies=[Depends(HTTPBearer())])`.
