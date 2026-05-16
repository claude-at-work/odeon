# Speculative decoding

A small **draft model** proposes tokens; the **target model** verifies them in parallel. When the draft's predictions agree with the target, the target accepts several tokens per forward pass instead of one — often **2–3× generation throughput** on the right hardware.

## When it helps (and when it doesn't)

- **Helps:** when you have a target and a much smaller draft *from the same family / tokenizer*, and the target is the bottleneck (large model, GPU-bound or memory-bandwidth-bound).
- **Doesn't help — actively hurts:** when there's no smaller sibling model to use as a draft. Running a 1.2B model speculatively against itself just doubles the work.
- LFM2 1.2B (Odeon's current model #1) has no smaller LFM2 published, so spec-decode is dormant for this model. The plumbing is in place for the first model pair that lands (e.g. a Qwen 2.5 7B target with a Qwen 2.5 0.5B draft, both as sibling Odeon model folders).

## Engine: upstream llama.cpp b9113 flag surface

The old atomic-fork snippet used `--mtp-head` / `--spec-type mtp` — those are gone. Upstream's flags (renamed and richer):

| flag | purpose |
|---|---|
| `--spec-draft-model`, `-md` | path to draft GGUF |
| `--spec-draft-n-max N` | max tokens to draft per round (default 16) |
| `--spec-draft-n-min N` | min tokens to draft |
| `--spec-draft-p-min P` | reject draft tokens below this probability (default 0.75) |
| `--spec-draft-ngl`, `-ngld N` | GPU layers for the draft model |
| `--spec-draft-threads`, `-td N` | CPU threads for the draft model |
| `--spec-draft-type-k`, `-ctkd TYPE` | KV cache quant for K (draft) |
| `--spec-draft-type-v`, `-ctvd TYPE` | KV cache quant for V (draft) |

## Odeon manifest wiring

The target model's manifest gets a `[speculative]` section that points at **another Odeon model folder** as the draft — so the draft is itself a self-contained `models/<draft-name>/` with its own `manifest.toml` + `weights.gguf`. Odeon resolves the draft's weights path automatically.

```toml
# in models/<target>/manifest.toml
[speculative]
draft           = "qwen2.5-0.5b"   # sibling Odeon model folder
n_max           = 8
n_min           = 0
p_min           = 0.75
n_gpu_layers    = 0                # CPU-only on Pixel
threads         = 2                # leave headroom for target's threads
kv_cache_type_k = "q8_0"
kv_cache_type_v = "q8_0"
```

Only `draft` is required; the rest fall back to engine defaults.

## Throughput notes

- On CPU-only Pixel, the win is smaller than on GPU but still real for a 7B target with a 0.5B draft — the draft is cheap and amortizes across accepted tokens.
- Watch `--spec-draft-p-min`: too high → most drafts rejected → overhead with no gain. Too low → wasted draft work. 0.5–0.75 is a sane sweep range.
- KV cache for the draft should be quantized aggressively (`q8_0` or `q4_0`) — the draft's cache eats memory you'd rather give the target.
