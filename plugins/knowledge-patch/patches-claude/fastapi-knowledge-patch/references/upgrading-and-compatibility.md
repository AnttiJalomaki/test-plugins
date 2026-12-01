# Upgrading and compatibility

## Python runtimes

### Python version support

FastAPI 0.162.3 adds support for Python 3.15. Use `fastapi<0.162.6` on Python 3.10 because 0.162.6 raises the minimum to Python 3.11. [Python 3.15 support](https://github.com/fastapi/fastapi/pull/16727) · [Python 3.10 removal](https://github.com/fastapi/fastapi/pull/16737)

### Python 3.8 and 3.9 migration boundaries

FastAPI 0.125.0 requires Python 3.9 or later. FastAPI 0.124.4 is the last release installable on Python 3.8. [Release change](https://github.com/fastapi/fastapi/pull/14563)

FastAPI 0.129.0 requires Python 3.10 or later. For Python 3.9, constrain FastAPI to `<0.129`. [Release notes](https://fastapi.tiangolo.com/release-notes/#01290-2026-02-12)

### Python 3.6 and 3.7 support

For older runtimes, constrain FastAPI to `<0.84.0` on Python 3.6 or `<0.104.0` on Python 3.7. [0.84.0](https://fastapi.tiangolo.com/release-notes/#0840-2022-09-14) · [0.104.0](https://fastapi.tiangolo.com/release-notes/#01040-2023-10-18)

### Python 3.14 and free-threaded builds

FastAPI 0.118.3 adds support for Python 3.14.

Use FastAPI 0.136.0 or later with the free-threaded Python 3.14 build (`3.14t`). [Release notes](https://fastapi.tiangolo.com/release-notes/#01360-2026-04-16)

*Batch attribution: `2026-11-fastapi-fastapi-release-notes`, `2025-12`, `2026-02`, `fastapi-release-notes-part-003`, `2025-09`, `fastapi-release-notes-part-001`.*

## Pydantic migration and dependency pins

### Pydantic V1 migration and removal

FastAPI 0.119.0 temporarily supports models from `pydantic.v1` alongside V2 models in the same app, including a V1 request and a V2 response on one route. This release deprecates V1 support, and Pydantic V1 supports Python only through 3.13.

```python
from fastapi import FastAPI
from pydantic import BaseModel
from pydantic.v1 import BaseModel as BaseModelV1


class LegacyItem(BaseModelV1):
    name: str


class Item(BaseModel):
    title: str


app = FastAPI()


@app.post("/items", response_model=Item)
def create_item(item: LegacyItem) -> Item:
    return Item(title=item.name)
```

FastAPI 0.126.0 requires `pydantic>=2.7.0` and temporarily accepts legacy models from Pydantic V2's `pydantic.v1` namespace. FastAPI 0.127.0 adds warnings for that usage, 0.127.1 introduces the `FastAPIDeprecationWarning` category, and 0.128.0 requires V2 models even when the V1 namespace is importable. [0.126.0](https://fastapi.tiangolo.com/release-notes/#01260-2025-12-20) · [0.127.0](https://fastapi.tiangolo.com/release-notes/#01270-2025-12-21) · [0.127.1](https://fastapi.tiangolo.com/release-notes/#01271-2025-12-26) · [0.128.0](https://fastapi.tiangolo.com/release-notes/#01280-2025-12-27)

### Pydantic 2.9 minimum

FastAPI 0.135.2 requires `pydantic>=2.9.0`. If your application pins Pydantic below 2.9.0, update the pin before upgrading FastAPI. [Release notes](https://fastapi.tiangolo.com/release-notes/#01352-2026-03-01)

### Pydantic release compatibility

FastAPI 0.101.0 excludes Pydantic 2.1.0, so use 2.1.1 or later if pinning within the 2.1 series. FastAPI 0.103.2 updates compatibility with Pydantic 2.4, including generation of input and output schemas for models with default values. [0.101.0](https://fastapi.tiangolo.com/release-notes/#01010-2023-08-04) · [0.103.2](https://fastapi.tiangolo.com/release-notes/#01032-2023-09-28)

FastAPI 0.115.5 adds compatibility with Pydantic 2.10, with a follow-up in 0.115.6. FastAPI 0.115.10 adds compatibility with Pydantic 2.11. [2.10 support](https://fastapi.tiangolo.com/release-notes/#01155-2024-11-12) · [2.10 follow-up](https://fastapi.tiangolo.com/release-notes/#01156-2024-12-03) · [2.11 support](https://fastapi.tiangolo.com/release-notes/#011510-2025-02-28)

FastAPI 0.118.1 adds compatibility with Pydantic 2.12.0.

### Exact pydantic-core dependency pins

When pinning `pydantic-core` separately, pair Pydantic 2.11.2 with `pydantic-core==2.33.1`.

Pydantic 2.12 raises an explicit startup error if the installed `pydantic-core` differs from the exact version required by Pydantic. Update both pins together if you manage them separately.

### Bundled V1 version

Pydantic 2.11.3 updates the bundled `pydantic.v1` namespace to V1.10.21.

*Batch attribution: `2025-10`, `2025-12`, `2026-03`, `fastapi-release-notes-part-003`, `fastapi-release-notes-part-002`, `2025-09`, `pydantic-2.11.2`, `pydantic-2.12-guide`.*

## FastAPI installation and optional dependencies

### fastapi-slim deprecation and end of releases

The 0.128.8 release deprecates `fastapi-slim` and turns it into a package that depends only on `fastapi`. Use `fastapi` directly for a base installation. [Release change](https://github.com/fastapi/fastapi/pull/14894)

Starting with FastAPI 0.129.2, `fastapi-slim` stops receiving new releases. [Release notes](https://fastapi.tiangolo.com/release-notes/#01292-2026-02-21)

### Standard dependencies become opt-in

FastAPI 0.111.x installed the CLI and Uvicorn with the base package. Starting in 0.112.0, use the `standard` extra to install them, and invoke the CLI as a module with `python -m fastapi`. [Release notes](https://fastapi.tiangolo.com/release-notes/#01120-2024-08-02)

```sh
pip install "fastapi[standard]"
python -m fastapi --help
```

### FastAPI Cloud CLI installation

FastAPI 0.116.0 adds `fastapi-cloud-cli` to `fastapi[standard]`, enabling `fastapi deploy` for FastAPI Cloud. Use the `standard-no-fastapi-cloud-cli` extra to omit the Cloud CLI from a standard installation.

```sh
pip install "fastapi[standard-no-fastapi-cloud-cli]"
```

### New annotated-doc dependency

FastAPI 0.120.0 adds the `annotated-doc` installation dependency, which provides `annotated_doc.Doc`.

### Optional dependency requirements

Starting in 0.126.0, `fastapi[standard]` installs `pydantic-settings>=2.0.0` and `pydantic-extra-types>=2.0.0`. FastAPI 0.128.3 raises the `fastapi[all]` minimums for `ujson` to 5.8.0 and `orjson` to 3.9.3. [Standard extra](https://github.com/fastapi/fastapi/pull/14575) · [All extra](https://github.com/fastapi/fastapi/pull/14846)

### Optional JSON libraries

FastAPI 0.111.1 removes `orjson` and `ujson` from the default installation. The `fastapi[all]` extra still installs both. [Release notes](https://fastapi.tiangolo.com/release-notes/#01111-2024-07-14)

### Optional httpx2 dependency

FastAPI 0.143.4 adds `httpx2` as an optional dependency. [Release change](https://github.com/fastapi/fastapi/pull/16512)

### Graphene removed from optional dependencies

FastAPI 0.69.0 drops `graphene` from its optional dependencies. Declare it explicitly if your application still uses it. [Release notes](https://fastapi.tiangolo.com/release-notes/#0690-2021-10-07)

*Batch attribution: `2025-12`, `2026-02`, `fastapi-release-notes-part-002`, `2025-07`, `2025-10`, `2026-10-fastapi-fastapi-release-notes`, `fastapi-release-notes-part-004`.*

## Starlette, AnyIO, HTTPX, and multipart compatibility

### Starlette dependency constraints

FastAPI 0.115.2 allows Starlette `>=0.37.2,<0.41.0`, and 0.115.3 changes the range to `>=0.40.0,<0.42.0`. The upper bound rises to `<0.46.0` in 0.115.7 and `<0.47.0` in 0.115.10. [0.115.2](https://fastapi.tiangolo.com/release-notes/#01152-2024-10-12) · [0.115.3](https://fastapi.tiangolo.com/release-notes/#01153-2024-10-22) · [0.115.7](https://fastapi.tiangolo.com/release-notes/#01157-2025-01-22) · [0.115.10](https://fastapi.tiangolo.com/release-notes/#011510-2025-02-28)

FastAPI 0.116.1 supports Starlette `>=0.40.0,<0.48.0`. FastAPI 0.116.2 widens the range to `>=0.40.0,<0.49.0`.

FastAPI 0.120.1 raises the Starlette upper bound to `<0.50.0`, allowing Starlette 0.49.x.

FastAPI 0.121.3 raises the Starlette upper bound to `<0.51.0`, allowing Starlette 0.50.x.

FastAPI 0.128.3 widens its Starlette requirement to `starlette>=0.40.0,<1.0.0`. [Release change](https://github.com/fastapi/fastapi/pull/14853)

FastAPI 0.133.0 adds support for Starlette 1.x. FastAPI 0.134.0 raises the minimum Starlette version to 0.46.0. [Starlette 1.0 support](https://fastapi.tiangolo.com/release-notes/#01330-2026-02-24) · [Minimum version](https://fastapi.tiangolo.com/release-notes/#01340-2026-02-27)

### AnyIO compatibility and runtime minimum

FastAPI 0.103.1 constrains AnyIO to `<4.0.0`. FastAPI 0.108.0 removes that cap and supports AnyIO 4. [Pin](https://fastapi.tiangolo.com/release-notes/#01031-2023-09-02) · [AnyIO 4 support](https://fastapi.tiangolo.com/release-notes/#01080-2023-12-26)

Starting with FastAPI 0.162.4, use AnyIO 4.1.0 or later at runtime. [Release change](https://github.com/fastapi/fastapi/pull/16730)

### HTTPX version constraint

FastAPI 0.117.0 constrains `httpx` to `>=0.23.0,<1.0.0`.

### Multipart security and template dependencies

FastAPI 0.109.1 raises the `python-multipart` minimum to 0.0.7. If you have to keep an older FastAPI pin, upgrading `python-multipart` directly also applies this security fix for form parsing. [Release notes](https://fastapi.tiangolo.com/release-notes/#01091-2024-02-03)

FastAPI 0.115.4 adds compatibility with newer `python-multipart` releases. FastAPI 0.115.7 raises the optional dependency minimums to `python-multipart>=0.0.18` and `jinja2>=3.1.5`. [Multipart compatibility](https://fastapi.tiangolo.com/release-notes/#01154-2024-10-27) · [Dependency minimums](https://fastapi.tiangolo.com/release-notes/#01157-2025-01-22)

### Migrating TestClient calls to HTTPX

FastAPI 0.87.0 switches `TestClient` to HTTPX. Use `bump-testclient` to update existing Requests-style tests, and use FastAPI 0.88.0 or later for the follow-up fix to query parameter encoding. [Migration](https://fastapi.tiangolo.com/release-notes/#0870-2022-11-13) · [Encoding fix](https://fastapi.tiangolo.com/release-notes/#0880-2022-11-27)

*Batch attribution: `fastapi-release-notes-part-002`, `2025-07`, `2025-10`, `2025-11`, `2025-12`, `2026-02`, `fastapi-release-notes-part-003`, `2026-11-fastapi-fastapi-release-notes`, `2025-09`.*

## Proxy prefixes and application interfaces

### Proxy prefix configuration and OpenAPI servers

FastAPI 0.145.0 removes `openapi_prefix` and the `**extra` catch-all from `FastAPI()`. Version 0.146.0 deprecates the application's `root_path` argument, so configure the ASGI root path on the server with `fastapi run --root-path /api/v1`. [Constructor removal](https://github.com/fastapi/fastapi/releases/tag/0.145.0) · [Root path deprecation](https://github.com/fastapi/fastapi/releases/tag/0.146.0)

FastAPI 0.56.0 deprecates `openapi_prefix` in favor of ASGI `root_path` for deployments behind a path-stripping proxy, as in `FastAPI(root_path="/api/v1")`. Starting in 0.59.0, this prefix appears in OpenAPI `servers`, and operation paths stay relative to it. Pass `FastAPI(root_path="/api/v1", root_path_in_servers=False)` to suppress the automatic server entry. [Root path](https://fastapi.tiangolo.com/release-notes/#0560-2020-06-11) · [Server generation](https://fastapi.tiangolo.com/release-notes/#0590-2020-07-10)

### WSGI middleware import

Use `from a2wsgi import WSGIMiddleware` to mount a WSGI app. The 0.128.1 notes document this replacement for the deprecated `fastapi.middleware.wsgi.WSGIMiddleware`. [Release change](https://github.com/fastapi/fastapi/pull/14756)

### ASGI 3 support

FastAPI 0.23.0 adopts Starlette 0.12.0 and adds support for the ASGI 3 application interface, a single async callable taking `scope`, `receive`, and `send`. [Release notes](https://fastapi.tiangolo.com/release-notes/#0230-2019-05-21)

*Batch attribution: `2026-10-fastapi-fastapi-release-notes`, `fastapi-release-notes-part-004`, `2025-12`, `fastapi-release-notes-part-005`.*

## OpenTelemetry configuration

### Native OpenTelemetry and opt-in exporter setup

FastAPI 0.142.0 introduces native OpenTelemetry support for instrumenting FastAPI applications. [Release change](https://github.com/fastapi/fastapi/pull/16403)

Starting in FastAPI 0.142.2, applications can start even if automatic OpenTelemetry configuration fails. [Release change](https://github.com/fastapi/fastapi/pull/16418)

Starting in 0.143.0, FastAPI configures OpenTelemetry exporters from `OTEL_*` variables only when you opt in with `FASTAPI_OTEL_AUTO_CONFIGURE=true` or `FastAPI(telemetry={"auto_configure": True})`. FastAPI Cloud enables automatic setup. [Release notes](https://github.com/fastapi/fastapi/releases/tag/0.143.0)

*Batch attribution: `2026-09-fastapi-fastapi-release-notes`, `2026-10-fastapi-fastapi-release-notes`.*
