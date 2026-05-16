# Odeon manifest schema

Each `models/<name>/manifest.toml` is a self-contained description of a model — enough for Odeon to spawn `llama-server` correctly and for the chat layer to know the model's capabilities. Hand-editable; TOML so comments survive.

Paths in the manifest are **relative to the manifest's own directory** unless absolute. This keeps the model folder portable.

## Sections

### `[model]`
Identity and weight pointer.

| key | type | purpose |
|---|---|---|
| `name` | string | Human-readable display name |
| `family` | string | `llama` \| `qwen` \| `gemma` \| `lfm2` \| ... — used to pick a default template if none specified |
| `quantization` | string | `F16` \| `Q4_K_M` \| `Q8_0` \| ... — informational |
| `weights` | string (path) | GGUF file, relative to this directory |

### `[template]`
Chat template — either a named preset or an inline jinja file.

| key | type | purpose |
|---|---|---|
| `preset` | string | `chatml` \| `llama3` \| `gemma` \| `qwen` — use a known-good built-in |
| `jinja` | string (path) | OR: point at a `template.jinja` sibling file with a custom template |
| `system_default` | string | Default system prompt if the session doesn't override |

Exactly one of `preset` or `jinja` should be set.

### `[runtime]`
What gets passed to `llama-server` on launch.

| key | flag | purpose |
|---|---|---|
| `context_size` | `-c` | Token context window |
| `n_gpu_layers` | `-ngl` | Layers offloaded to GPU; 99 = all |
| `kv_cache_type_k` | `-ctk` | KV cache quant for keys (e.g. `q8_0`) |
| `kv_cache_type_v` | `-ctv` | KV cache quant for values |
| `flash_attention` | `-fa` | bool; on/off |
| `threads` | `-t` | CPU threads |
| `port` | `--port` | Bind port; default from `config.toml` |

### `[sampling]`
Default sampler settings; presets in `~/odeon/presets/` can override these per-session.

| key | purpose |
|---|---|
| `temperature` | |
| `top_p` | |
| `top_k` | |
| `repeat_penalty` | |
| `min_p` | optional |

### `[capabilities]`
What this model can do beyond plain chat. The chat layer reads these to decide which UI affordances to expose.

| key | type | purpose |
|---|---|---|
| `tool_calling` | bool | Model supports function calling |
| `tool_format` | string | `qwen` \| `llama3` \| `hermes` \| `none` |
| `thinking_blocks` | bool | Model emits visible reasoning |
| `thinking_tags` | array | e.g. `["<think>", "</think>"]` |
| `vision` | bool | Multimodal image input supported |

### `[docs]`
Provenance for the weights and the about.md.

| key | purpose |
|---|---|
| `source` | Original HF/source URL |
| `fetched` | ISO date when weights were downloaded |

### `[speculative]`
Speculative decoding — see `notes/speculative-decoding.md` for theory and a worked example. The `draft` field names a sibling Odeon model folder (`models/<draft>/`); Odeon resolves its weights from the draft's own manifest.

| key | flag | purpose |
|---|---|---|
| `draft` | `-md` | name of sibling Odeon model folder used as draft (required) |
| `n_max` | `--spec-draft-n-max` | max tokens to draft per round |
| `n_min` | `--spec-draft-n-min` | min tokens to draft |
| `p_min` | `--spec-draft-p-min` | reject draft tokens below this probability |
| `n_gpu_layers` | `-ngld` | GPU layers for draft model |
| `threads` | `-td` | CPU threads for draft model |
| `kv_cache_type_k` | `-ctkd` | KV cache quant for K (draft) |
| `kv_cache_type_v` | `-ctvd` | KV cache quant for V (draft) |

## Open schema notes

- The schema is **additive**: adding a new section or key shouldn't break existing manifests. Loader treats unknown keys as forward-compatible metadata.
- Validation happens at load time. A manifest that names a non-existent weights file should fail with a clear pointer at the missing path, not a low-level llama-server error.
