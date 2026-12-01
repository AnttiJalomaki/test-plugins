# Client Migration and Compatibility

## Removed APIs and commands

### Python API removals in 2.0

*Source: `2026-09-huggingface-hub-release-notes`.*

- Migrate `upload_large_folder` and `HfApi.upload_large_folder` calls to `upload_folder`.
- Use `duplicate_repo` to duplicate a Space. Pass `space_volumes` in place of `space_storage` to `create_repo` or `duplicate_repo`, and use `set_space_volumes` and `delete_space_volumes` in place of `request_space_storage` and `delete_space_storage`.
- Use `parse_hf_uri` in place of `repo_type_and_id_from_hf_id`.
- Use `InferenceEndpointType.AUTHENTICATED` in place of `InferenceEndpointType.PROTECTED`. `create_inference_endpoint(type="protected")` raises `ValueError`.
- Pass `search` in place of `model_name` to `list_models`.
- Pass `stop` in place of `stop_sequences` to `text_generation`.
- Pass a token string or `None` to `InferenceClient(token=...)`. Boolean token values were removed.

### CLI removals in 2.0

*Source: `2026-09-huggingface-hub-release-notes`.*

- Use `hf` in place of `huggingface-cli`, `hf repos` in place of `hf repo`, and `hf repos delete-files` in place of `hf repo-files delete`.
- Use `hf upload` in place of `hf upload-large-folder`. For `hf repos create` or `hf repos duplicate`, pass `--volume` in place of `--storage`.
- Use `hf jobs ls` in place of `hf jobs ps` and `hf jobs scheduled ls` with `--status` or `--label` in place of `hf jobs scheduled ps -f/--filter`.
- Drop `--claude` from `hf skills add` and `hf skills update`. Installation for that client is automatic.

### Download filenames

*Source: `huggingface-hub-v1-client`.*

v1 removed `force_filename`. Use the path returned by `hf_hub_download` when opening a downloaded file.

### Legacy inference API

*Source: `huggingface-hub-v1-client`.*

v1 removed `InferenceApi`. Migrate synchronous calls to `InferenceClient` and asynchronous calls to `AsyncInferenceClient`.

### TensorFlow and Keras utilities

*Source: `huggingface-hub-v1-client`.*

v1 removed the deprecated TensorFlow and Keras utilities from the Hub client. Handle serialization and callbacks in the framework, then publish the resulting files through `HfApi`.

### Removed endpoint image-key constant

*Source: `1.28.0`.*

Direct access to `huggingface_hub.constants.INFERENCE_ENDPOINT_IMAGE_KEYS` now raises `AttributeError`. Remove dependencies on that constant when building endpoint image payloads.

## HTTP client configuration and transport

### HTTPX client factories

*Source: `huggingface-hub-v1-client`.*

v1 replaced `configure_http_backend` with `set_client_factory` and `set_async_client_factory`. Move per-call `proxies=` settings to the HTTPX client configuration.

```python
import httpx
from huggingface_hub import set_async_client_factory, set_client_factory

proxy = "http://localhost:3128"
set_client_factory(lambda: httpx.Client(proxy=proxy))
set_async_client_factory(lambda: httpx.AsyncClient(proxy=proxy))
```

### HTTP exception handling

*Source: `huggingface-hub-v1-client`.*

v1 uses HTTPX for Hub requests. Replace `requests.HTTPError` handlers with the Hub exception appropriate to the operation, or catch `httpx.HTTPError` when handling HTTPX failures generally.

### HTTP transport in 2.0

*Source: `2026-09-huggingface-hub-release-notes`.*

Version 2.0 uses `httpx2` and `httpcore2` clients and transport exceptions. Import `httpx` from `huggingface_hub.utils` in custom client factories and HTTP exception handlers to support both late 1.x releases starting at 1.30.0 and 2.x.

```python
from huggingface_hub import set_async_client_factory, set_client_factory
from huggingface_hub.utils import httpx

set_client_factory(httpx.Client)
set_async_client_factory(httpx.AsyncClient)
```

### HTTP trust, logging, and OAuth in 2.0

*Source: `2026-09-huggingface-hub-release-notes`.*

`httpx2` uses the operating system certificate store by default and honors `SSL_CERT_FILE` and `SSL_CERT_DIR`. Configure logging for `httpx2` and `httpcore2`, and use `authlib>=1.8.0` with the `oauth` extra.

## Runtime, exceptions, and CLI input

### Python 3.15 support

*Source: `2026-10-huggingface-hub-release-notes`.*

Version 2.3.0 officially supports Python 3.15. The minimum version is Python 3.10.

### Checkpoint and model-index exceptions

*Source: `2026-10-huggingface-hub-release-notes`.*

In 2.2.0, catch `FileNotFoundError` when `load_torch_model` receives a missing checkpoint path. `model_index_to_eval_results` raises `ValueError` for an empty list.

### Inference timeout exceptions

*Source: `2026-10-huggingface-hub-release-notes`.*

In 2.3.0, handle inference request timeouts with `InferenceTimeoutError`.

### Egress limit exception

*Source: `2026-11-huggingface-hub-release-notes`.*

Catch `EgressLimitError` for HTTP 402 responses with the `EgressLimitReached` error code.

### CLI environment and secrets files

*Source: `2026-10-huggingface-hub-release-notes`.*

The CLI reads `--env-file` and `--secrets-file` as UTF-8 and strips a leading byte order mark (BOM).
