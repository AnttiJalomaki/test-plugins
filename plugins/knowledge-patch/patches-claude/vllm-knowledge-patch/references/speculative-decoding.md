# Speculative Decoding

Load the sections relevant to the task. Batch attributions identify the
scope of each claim, including defaults and interfaces that change over time.

## Configuration and proposer contracts

### Custom proposer class contract

**Source: speculative-decoding.**

Set `method` to `custom_class` and give `model` the fully qualified import path of the experimental proposer class. The class constructor must accept a `VllmConfig`, and the class must implement `propose`.

```sh
vllm serve "$MODEL" --speculative-config \
  '{"method":"custom_class","model":"my_module.MyProposer","num_speculative_tokens":4}'
```

### Draft execution settings

**Source: speculative-decoding.**

Inside `speculative_config`, use `draft_tensor_parallel_size` to set the drafter's tensor parallelism and `max_model_len` to limit the drafter's context length. `parallel_drafting` defaults to `false` and can be enabled for EAGLE and draft-model methods only.

### Runtime draft weight updates

**Source: 0.23-0.26.**

The speculative draft model's weights can be updated while the engine is running. [#46725](https://github.com/vllm-project/vllm/pull/46725)

### Separate draft KV-cache dtype

**Source: 0.23-0.26.**

Set `kv_cache_dtype` inside `speculative_config` to choose the draft model's cache dtype independently of the target model's cache dtype. [0.26 engine core](https://github.com/vllm-project/vllm/releases/tag/v0.26.0#engine-core)

### Speculative decoding shorthand

**Source: engine-and-openai-server.**

`--spec-method`, `--spec-model`, and `--spec-tokens` set `method`, `model`, and `num_speculative_tokens` respectively. Use each setting once across the shorthand flags and `--speculative-config`.

```sh
vllm serve "$MODEL" --spec-method ngram --spec-tokens 4
```

### Speculative drafter configuration

**Source: 0.19-0.22.**

Version 0.19 accepts `-sc` as shorthand for `--speculative-config` and allows a drafter-specific MoE backend. Version 0.21 adds independent attention-backend selection for the drafter, and 0.22 adds support for custom callable proposers.

## Draft methods and checkpoint compatibility

### Assistant checkpoints on the MTP path

**Source: speculative-decoding.**

For the assistant checkpoints listed in the MTP guide, set `method` to `mtp` and put the assistant checkpoint in `model`. If startup logs show `SpeculativeConfig(method='draft_model', ...)` for that checkpoint, upgrade to a build that supports its MTP path. [MTP setup guide](https://github.com/vllm-project/vllm/blob/main/docs/features/speculative_decoding/mtp.md#gemma-4-assistant-models)

### Causal DFlash drafting

**Source: 0.23.0.**

Speculative decoding with DFlash now supports causal drafters. [#43445](https://github.com/vllm-project/vllm/pull/43445)

### DFlash compatibility

**Source: 0.23-0.26.**

DFlash supports drafters that mix sliding-window and full attention. Its CPU path supports Gated DeltaNet models. [0.26 engine core](https://github.com/vllm-project/vllm/releases/tag/v0.26.0#engine-core), [#46090](https://github.com/vllm-project/vllm/pull/46090)

### DSpark and DFlash compatibility

**Source: 0.25.0.**

Speculative decoding can use DSpark drafters and their Speculators checkpoints. DFlash can run on CPU. [#46995](https://github.com/vllm-project/vllm/pull/46995), [#47093](https://github.com/vllm-project/vllm/pull/47093), [#44029](https://github.com/vllm-project/vllm/pull/44029)

### Draft checkpoint compatibility

**Source: 0.22.0.**

Speculative decoding accepts post-norm EAGLE-3 and PEAGLE speculators. [#42764](https://github.com/vllm-project/vllm/pull/42764), [#41826](https://github.com/vllm-project/vllm/pull/41826)

### Multi-layer MTP and DSpark checkpoint configuration

**Source: 0.27.0.**

Model Runner V2 supports multi-layer MTP speculation. The DSpark path reads `sample_from_anchor` from the Speculators checkpoint configuration. [#48892](https://github.com/vllm-project/vllm/pull/48892), [#48639](https://github.com/vllm-project/vllm/pull/48639)

### N-gram lookup bounds

**Source: speculative-decoding.**

`prompt_lookup_min` and `prompt_lookup_max` both default to 5 when omitted. If you supply just one bound, the other takes the same value, so set both to search a range of window sizes. Select `ngram_gpu` as the method for GPU prompt lookup.

```sh
vllm serve "$MODEL" --speculative-config \
  '{"method":"ngram","num_speculative_tokens":4,"prompt_lookup_min":2,"prompt_lookup_max":5}'
```

### Parallel drafting and GPU n-gram speculation

**Source: 0.15-0.18.**

Version 0.16 adds Unified Parallel Drafting, and 0.17 supports `min_tokens` with speculative decoding and EAGLE3 with disaggregated serving. Version 0.18 adds GPU n-gram speculative decoding that works with async scheduling.

### Quantized DSpark Markov heads

**Source: 0.27.1.**

You can use a DSpark drafter with a quantized Markov head for speculative decoding. [#50424](https://github.com/vllm-project/vllm/pull/50424)

### Speculative decoding methods

**Source: 0.28.0.**

DFlash2 supports drafters with local convolution and a candidate selector. DSpark supports confidence-scheduled verification, and the scheduler can adapt the budget for speculative input tokens. [#52816](https://github.com/vllm-project/vllm/pull/52816), [#47808](https://github.com/vllm-project/vllm/pull/47808), [#51725](https://github.com/vllm-project/vllm/pull/51725)

### Suffix decoding limits

**Source: speculative-decoding.**

Select `method: "suffix"` to draft without a separate model. The global suffix tree caches up to 10,000 requests by default. Set `suffix_decoding_max_cached_requests` to 0 to disable the global cache.

- `suffix_decoding_max_tree_depth` defaults to 24 and limits the combined prefix match and speculative continuation.
- `suffix_decoding_max_spec_factor` defaults to 1.0 and caps the speculative length as a multiple of the matched prefix length.
- `suffix_decoding_min_token_prob` defaults to 0.1 and sets the minimum estimated probability for proposing a token.

```sh
vllm serve "$MODEL" --speculative-config \
  '{"method":"suffix","num_speculative_tokens":8,"suffix_decoding_max_cached_requests":0}'
```

### TLI configuration and sampling limits

**Source: 0.25.0.**

TLI speculative decoding lets the draft and target models use different vocabularies. [#38174](https://github.com/vllm-project/vllm/pull/38174)

**Source: speculative-decoding.**

Enable `use_heterogeneous_vocab` with `method: "draft_model"`. The drafter proposes only tokens shared by both vocabularies and must use greedy draft sampling.

```python
from vllm import LLM

llm = LLM(
    model=target_model,
    speculative_config={
        "method": "draft_model",
        "model": draft_model,
        "num_speculative_tokens": 3,
        "use_heterogeneous_vocab": True,
    },
)
```

## Scheduling, sampling, and parallelism compatibility

### Async scheduling with draft models

**Source: 0.28.0.**

Speculative decoding with a draft model now enables async scheduling automatically. [#48341](https://github.com/vllm-project/vllm/pull/48341)

### LoRA with speculative decoding

**Source: engine-and-openai-server.**

When LoRA and speculative decoding are both enabled, `max_num_batched_tokens` must be at least `max_num_seqs * (num_speculative_tokens + 1)` or startup fails.

### Pipeline-parallel version requirement

**Source: speculative-decoding.**

Combining speculative decoding with pipeline parallelism requires a release newer than 0.15.0.

### Speculative decoding

**Source: 0.24.0.**

Dynamic speculative decoding can vary the draft length at runtime. DFlash can use FlashInfer and supports mixed KV page sizes. [#32374](https://github.com/vllm-project/vllm/pull/32374), [#43081](https://github.com/vllm-project/vllm/pull/43081), [#45181](https://github.com/vllm-project/vllm/pull/45181)

### Speculative decoding and sampling

**Source: 0.11-0.14.**

Version 0.12 adds logprobs for speculative decoding with async scheduling and enables EAGLE with data parallelism. Version 0.14 supports penalties and `bad_words` on the async speculative path and raises a validation error for unsupported sampling parameters.

### Speculative decoding compatibility

**Source: 2026-09-vllm-release-notes.**

Adaptive verification supports requests for logprobs. DFlash2 drafters can load checkpoints in the Speculators format. [#52242](https://github.com/vllm-project/vllm/pull/52242), [#53797](https://github.com/vllm-project/vllm/pull/53797)

### Stop-string precedence with speculative decoding

**Source: 0.27.0.**

If more than one stop string matches, speculative decoding selects the one that completes earliest in the generated text. [#49391](https://github.com/vllm-project/vllm/pull/49391)

### Structured outputs across reasoning boundaries

**Source: 0.27.0.**

With speculative decoding, structured-output grammar advances into the answer when draft tokens cross the end of reasoning. [#44993](https://github.com/vllm-project/vllm/pull/44993)

### Thinking budgets with speculation

**Source: 0.19-0.22.**

Version 0.21 makes speculative decoding honor the thinking budget. In 0.22, Completions requests accept `{"thinking_token_budget":128}` to cap thinking tokens, and `reasoning_effort` is mapped to `enable_thinking`.

## Verification, acceptance, and reproducibility

### Acceptance statistics

**Source: speculative-decoding-update-2.**

Speculative decoding supports acceptance metrics for individual requests. [Per-request acceptance metrics guide](https://github.com/vllm-project/vllm/blob/main/docs/features/speculative_decoding/acceptance_metrics.md)

**Source: 2026-09-vllm-release-notes.**

On a server configured for speculation, add `--per-request-spec-decode-metrics` to include acceptance stats in compatible API responses. [#48915](https://github.com/vllm-project/vllm/pull/48915)

### Adaptive verification compatibility

**Source: speculative-decoding-update-2.**

Adaptive verification currently requires a DSpark drafter. [Adaptive verification guide](https://github.com/vllm-project/vllm/blob/main/docs/features/speculative_decoding/adaptive_verification.md)

### Log probability reproducibility

**Source: speculative-decoding.**

Token log probabilities and generated output can vary across runs of the same request as batch size or numerical precision changes, including when comparing runs with and without speculation.

### Rejection sampling and synthetic acceptance

**Source: speculative-decoding-update-2.**

`rejection_sample_method` now defaults to `standard`. It supports `standard`, `synthetic`, and `block`.

**Source: speculative-decoding-update-2.**

With `rejection_sample_method` set to `synthetic`, use `synthetic_acceptance_rates` for unconditional acceptance probabilities by draft position. Supply one value in `[0, 1]` per speculative token in non-increasing order, or use `synthetic_acceptance_length` to target a mean length in the inclusive range `[1, num_speculative_tokens + 1]`. The two settings are mutually exclusive.

```sh
vllm serve "$MODEL" --spec-method draft_model --spec-model "$DRAFT_MODEL" \
  --speculative-config '{"num_speculative_tokens":3,"rejection_sample_method":"synthetic","synthetic_acceptance_rates":[0.8,0.5,0.2]}'
```
