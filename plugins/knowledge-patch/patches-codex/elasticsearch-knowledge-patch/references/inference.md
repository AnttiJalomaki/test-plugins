# Inference API

## Endpoint lifecycle, licensing, and timeouts

### Inference licensing

Version 9.0.0 adds Enterprise license enforcement to Inference API actions, including inference for `semantic_text` fields. [Inference API](https://github.com/elastic/elasticsearch/pull/119893) · [Semantic field inference](https://github.com/elastic/elasticsearch/pull/122293)

### Hosted inference controls

*Attribution: 9.3.0.*

The hosted inference service requires a Basic license, supports the `completion` task, and accepts `max_batch_size` in its dense and sparse service settings. Custom sparse embedding endpoints accept `chunking_settings`.

### Inference endpoint creation timeout

In 9.1.0, inference endpoint creation accepts a request timeout, for example `PUT /_inference/text_embedding/my-endpoint?timeout=60s` with the endpoint configuration in the body. [Release note reference](https://github.com/elastic/elasticsearch/pull/126805)

### Updating an inference endpoint

Send endpoint updates with `PUT /_inference/<task_type>/<inference_id>/_update`. [Release note](https://github.com/elastic/elasticsearch/pull/121048)

### Inference timeout controls

In 9.5.0, the inference endpoint update API accepts a timeout, and ES|QL adds timeouts to `COMPLETION`, `RERANK`, and `TEXT_EMBEDDING`. Inference defaults can vary by task type.

### Inference credential rotation

*Attribution: 2026-09-elasticsearch-release-notes.*

Version 9.5.3 fixes credential rotation through the inference endpoint `_update` API. [Release note](https://github.com/elastic/elasticsearch/pull/157214)

### Inference IDs referenced by mappings

In 9.1.7 and 9.2.1, endpoint creation rejects an inference ID already referenced by an existing mapping. Create the inference endpoint before adding a mapping that references its ID. [Release note reference](https://github.com/elastic/elasticsearch/pull/137055)

### Force-deleting unusable inference endpoints

In 9.2.0, forced endpoint deletion can remove endpoints with invalid models and can proceed if stopping the model deployment fails. Use `DELETE /_inference/<id>?force=true`. [Release note reference](https://github.com/elastic/elasticsearch/pull/129090)

## Chunking, embeddings, and input validation

### Inference endpoint chunking

*Attribution: 9.1.0.*

Set `"chunking_settings": {"strategy": "none"}` when you need an inference endpoint to keep each input intact. A recursive chunking strategy is also available.

### Recursive chunking separator limit

*Attribution: 2026-10-elasticsearch-release-notes.*

Versions 9.4.8 and 9.5.5 cap the size of the separator list for recursive inference chunking. [Release note](https://github.com/elastic/elasticsearch/pull/158589)

### Inference embedding input type

*Attribution: 9.1.0.*

For a `text_embedding` inference request, set `input_type` at the root of the request body to select how the service treats the input.

### Query fields on embedding requests

In 9.2.0, the Inference API rejects embedding requests that contain `query`. Supply the text as `input`. [Release note reference](https://github.com/elastic/elasticsearch/pull/131641)

### Inference requests

*Attribution: 9.4.0.*

Chat completion integrations accept multimodal inputs, and chat completions with reasoning no longer accept `max_tokens`. Base64 embedding inputs must use data URIs, and inference timeouts return HTTP 504.

### Multimodal embeddings

In 9.5.0, the embedding task supports audio, video, and PDF inputs alongside its existing modalities. The ES|QL `EMBEDDING` function produces dense vectors from multimodal input.

## Multimodal reranking and chat providers

### Multimodal reranking

In 9.5.0, the hosted inference reranker supports images. Its rerank request format represents the query and documents as objects to carry multimodal content.

### Inference task and endpoint support

In 9.5.0, the `anthropic` service accepts `chat_completion`, the `openai` service supports the `embedding` task and OAuth2, and the `googlevertexai` service supports global endpoints.

### Reasoning effort in chat completions

*Attribution: 2026-10-elasticsearch-release-notes.*

In 9.4.8 and 9.5.5, the Inference API forwards the requested reasoning effort for chat completions through the `openai` service. [Release note](https://github.com/elastic/elasticsearch/pull/156505)

### Thought signatures in inference chat completions

*Attribution: 2026-11-elasticsearch-release-notes.*

In 9.4.9 and 9.5.6, the Inference API supports thought signatures for the 3.x model family identified in the release note. Thought signatures carry context across tool-call turns. [Release note](https://github.com/elastic/elasticsearch/pull/160167)

## Model loading and deployment allocations

### Inference scale-to-zero delay

*Attribution: 9.1.0.*

Adaptive allocations now use a configurable scale-to-zero delay that defaults to 24 hours.

### Trained model deployment validation

In 9.4.1 and 9.5.0, native inference validates TorchScript model graphs when loading models. The 9.4.5 and 9.5.1 releases reject model custom state hooks, and the 9.3.5 and 9.4.1 releases restrict model filesystem access.

### TorchScript model loading

*Attribution: 2026-09-elasticsearch-release-notes.*

In 9.4.6, 9.4.7, and 9.5.4, model loading fails if the pre-load scan for custom state hooks is incomplete. Models that use `inductor::_reinterpret_tensor` are also rejected. [Incomplete scans](https://github.com/elastic/ml-cpp/pull/3149) · [Rejected operator](https://github.com/elastic/ml-cpp/pull/3078)

### HTTP errors when machine-learning nodes are exhausted

*Attribution: 2026-09-elasticsearch-release-notes.*

Versions 9.4.7 and 9.5.4 return HTTP `4xx` status codes when machine-learning nodes are exhausted. [Release note](https://github.com/elastic/elasticsearch/pull/155310)
