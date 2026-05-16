# Odeon — Ω

A CLI for running local LLMs ergonomically from Termux on Android. Wraps `llama.cpp`'s OpenAI-compatible server with a manifest-driven model layout, a voice-friendly command surface, and a streaming chat UI tuned for thumb-typed input.

Named for the **Ὠιδεῖον** — the small Greek song-house, intimate-scale architecture sized for one voice and a close audience. That's the shape of a local model session.

---

## What it is

Odeon sits on top of `llama.cpp`'s `llama-server` and gives it:

- **A manifest-driven model layout.** Each model is a self-contained folder; one TOML file declares everything the engine needs.
- **Two faces, one substrate.** `odeon run` brings up the HTTP endpoint and stops there (agent face). `odeon chat` is the human face — input buffering, role-colored turns, streaming, transcript persistence. Both speak to the same OpenAI-compatible endpoint.
- **A voice-friendly CLI.** Long-form plain-English flags, compound names for modifiers (`--threads-draft`, not `-td`) — typing into a dictation tool stays unambiguous.
- **HuggingFace pull + auto-scaffolding.** Fetch a GGUF and Odeon writes the manifest by reading the file's header (architecture, context length, quantization, chat template, capabilities).

It does **not** ship the engine binary, weights, or any inference code of its own. It's glue — manifest → engine flags → HTTP, and a chat client on top.

---

## Repository layout

```
odeon/
├── bin/
│   ├── odeon            Python CLI (subcommands: run, chat, config, stop, pull, scaffold)
│   ├── llama-server     bash wrapper — sets LD_LIBRARY_PATH, execs the engine binary
│   └── pull             bash curl-with-retry HuggingFace fetcher (called by `odeon pull`)
├── models/              one folder per model — manifest.toml + weights.gguf (+ optional template.jinja, about.md)
├── presets/             reusable parameter bundles layered over a model's defaults
├── chats/               conversation transcripts (CSV; rendered back on resume)
├── notes/
│   ├── manifest-schema.md       full manifest reference
│   └── speculative-decoding.md  theory + flag table + Odeon wiring
├── config.toml          global defaults — engine binary path, host, default port
├── protocol.md          standing instructions for any agent working in this project
├── journal.md           anomalies, boundary breaks, novel↔conventional switches (gitignored — personal)
└── .keepignore          exclusions for the Bubble keep system (paired with .gitignore)
```

`models/`, `chats/`, `.runtime/`, and `journal.md` are gitignored. Weights are re-pullable from HuggingFace; chats and journal entries are personal.

---

## The engine

Upstream **llama.cpp build b9113**, native Android `aarch64`. The build distributes its CPU backend as `.so` files (`libggml-base.so`, `libggml-cpu-android_armv8.2_2.so`, …), so `bin/llama-server` is a tiny bash wrapper that sets `LD_LIBRARY_PATH` to the engine directory before exec'ing the real binary. It also normalizes `HOME` so the wrapper works identically from a normal Termux shell and from `su -c` (where the magisk shell drops Termux's `LD_PRELOAD`).

The engine itself lives **outside** this repo at `~/repos/llama-b9113/`. The wrapper expects it there.

### Why this engine

Odeon started on `ik_llama.cpp` — a fork with better quantization and KV-cache quant — but switched to upstream b9113 on 2026-05-14 when the first non-Llama-family model (LFM2 1.2B) failed to load: ik_llama's tree had been forked before LFM2's hybrid SSM+attention architecture landed upstream. Upstream b9113 has it. ik_llama may come back as a secondary engine once the manifest grows an `[engine]` section — its quant work is real leverage on a memory-bound device — but for now it's one engine to keep the surface small. See `journal.md` (2026-05-14).

---

## Design principles

These are load-bearing — they shape every decision in the codebase.

### 1. A model is a folder

Everything about a model lives together: weights, manifest, optional jinja template, optional `about.md` for provenance. The folder is the portable unit; moving it between hosts is `cp -r`. Paths inside the manifest are relative to the manifest itself.

### 2. Convergence at the HTTP boundary

`odeon run` is the agent-callable bridge. It brings up `llama-server` on a port, writes a state file under `.runtime/`, and exits. That's it — no interactivity, no streaming wrapper, no transcript. Anything that wants to consume the model — `odeon chat`, a curl one-liner, a future agent — speaks to the same OpenAI-compatible endpoint.

`odeon chat` is the human face above that boundary. It buffers input (Enter inserts a newline; double-Enter sends), streams responses with role-colored headers, paints a wave animation while the model is thinking, and persists transcripts as CSV.

The completion signal for a feature fires when the **human face works**, not when the substrate is up. A working HTTP endpoint with no usable chat client is not a finished feature.

### 3. Voice-friendly CLI surface

Odeon's user-typed flags are long-form plain English; modifiers compound from the base (`--threads-draft`, not `-td`; `--no-autostart`, not `-N`). Subprocess argv that Odeon assembles for `llama-server` keeps upstream's short form — the user never types it. New Odeon flags default to no short alias.

### 4. Read from the GGUF, don't guess

Every manifest field that *can* be read from the GGUF header *should* be — context length, quantization, architecture, chat template, tool-call format, thinking-block tags. `odeon scaffold` does this end-to-end: point it at a model folder containing weights and it writes the manifest by parsing the header. Hand-tuning is for things the file can't tell you (system prompt, RAM strategy).

---

## Commands

```
odeon                           dashboard — recent chats + available models
odeon run    <model> [opts]     launch model as background HTTP service
odeon chat   [<arg>] [opts]     no arg: list saved chats; N: resume #N; <model>: new chat; "rename N \"title\"": rename
odeon config [<model>]          no model: list; with model: interactive pre-chat REPL (tweak sampling + prompt, then chat)
odeon stop   [<model>]          no model: list running; with model: stop its server
odeon pull   <hf-url> [--into]  fetch GGUF from HuggingFace into models/<name>/weights.gguf
odeon scaffold [<model>] [--overwrite]   write manifest.toml from GGUF header
```

### `odeon run`

```
odeon run <model> [--port N] [--foreground] [--json]
```

Loads `models/<name>/manifest.toml`, translates it into `llama-server` flags, spawns the engine as a background process, waits for `/health` to go green, writes a state file to `.runtime/<model>.json`. `--foreground` execs the engine in place (no detach, no state file) — useful for debugging. `--json` emits machine-readable output for agent callers.

### `odeon chat`

```
odeon chat                                  list saved chats (numbered)
odeon chat <N>                              resume chat #N
odeon chat <model>                          start a new chat
odeon chat <model> --continue               start new chat, replay most recent transcript first
odeon chat rename <N> "Better title"        rename chat #N
odeon chat <...> --no-autostart             don't start a server; require one already running
```

Input buffering means the Enter key inserts newlines. To send, hit Enter twice on an empty line (or paste a draft and press Ctrl-D). External editor with `$EDITOR` on demand. Streaming output renders thinking blocks (`<think>…</think>`) folded into a header with a wave animation; final assistant text streams under a colored role banner.

### `odeon pull`

```
odeon pull https://huggingface.co/<owner>/<repo>/resolve/main/<file>.gguf [--into <name>]
```

Wraps `curl` with `--retry 50 --retry-delay 5 --retry-all-errors -C -` (resume on partial). Writes to `models/<name>/weights.gguf`, then automatically runs `odeon scaffold` to generate the manifest from the header. Name defaults to a lowercased repo with `-gguf` stripped.

### `odeon scaffold`

Reads the GGUF header (architecture, context length, embedded chat template, tokenizer model, file type) and writes `manifest.toml` with:
- `family`, `quantization`, `context_size` filled from the header
- A sampling block populated from per-family defaults (qwen35, llama, gemma, lfm2, …) sourced from each model's generation config
- Capability detection from the embedded chat template: tool-calling format (`hermes` / `llama3` / `qwen` / `none`), thinking-block support and tags
- `preset = "embedded"` if the GGUF has a chat template — Odeon passes `--jinja` and the engine uses what's baked in

If a manifest already exists, you need `--overwrite` (which moves the old one to `.toml.bak`).

---

## Manifest schema

Full reference in `notes/manifest-schema.md`. The sections, briefly:

- **`[model]`** — name, family, quantization, weights path (relative to manifest dir).
- **`[template]`** — `preset` (one of `chatml` / `llama3` / `gemma` / `qwen` / `embedded`) **or** `jinja` (path to a custom template); plus `system_default`.
- **`[runtime]`** — what gets passed to `llama-server`: `context_size`, `n_gpu_layers`, `kv_cache_type_k/v`, `flash_attention`, `threads`, `port`, `mmap`, `lock_in_ram` (bool or `"auto"` — auto-fits against `/proc/meminfo` with a configurable inference + reserve headroom).
- **`[sampling]`** — `temperature`, `top_p`, `top_k`, `min_p`, `repeat_penalty`, `presence_penalty`, `frequency_penalty`.
- **`[capabilities]`** — `tool_calling`, `tool_format`, `thinking_blocks`, `thinking_tags`, `vision`. Read by the chat layer to decide which affordances to expose.
- **`[docs]`** — `source` URL, `fetched` date.
- **`[speculative]`** — names a sibling Odeon model folder as the draft (`draft = "qwen2.5-0.5b"`); Odeon resolves its weights from the draft's own manifest. See `notes/speculative-decoding.md`.

The schema is **additive** — unknown keys are forward-compatible metadata. Validation runs at load time; a manifest naming a missing weights file fails with a pointer at the missing path, not a low-level engine error.

---

## Setup

Odeon assumes Termux on a rooted Pixel-class Android device. Adjust paths if running elsewhere.

```bash
# 1. Clone next to where the engine lives
git clone <this-repo-url> ~/odeon

# 2. Make the CLI reachable
ln -s ~/odeon/bin/odeon ~/.local/bin/odeon   # or add ~/odeon/bin to PATH

# 3. Build or stage the engine at ~/repos/llama-b9113/
#    (upstream llama.cpp b9113, native aarch64, CPU backend as .so siblings of llama-server)

# 4. First model
odeon pull https://huggingface.co/<owner>/<repo>/resolve/main/<file>.gguf --into <name>
odeon chat <name>
```

The first `odeon chat <name>` autostarts the server, drops you at the prompt, and the model's manifest decides everything else.

---

## Current state — where we left off

The most recent activity is in `journal.md`. Highlights as of **2026-05-16**:

- **Model #1 on disk:** `qwen3.5-2b-claude-4.6-opus-reasoning-distilled` — Qwen 3.5 2B Q8_0, thinking blocks (`<think>…</think>`), hermes-format tool calling, 16K context (model supports 262K — bumped deliberately, KV grows linearly).
- **Engine:** upstream b9113. ik_llama.cpp is parked as a candidate secondary engine.
- **Sampling vocabulary:** `presence_penalty` + `frequency_penalty` are now first-class manifest fields and engine-flag plumbing, kept from the Ollama-import work even though the import itself was abandoned.

### Open threads

- **Per-model engine selection.** A future `[engine]` section in the manifest would let some models route to ik_llama (its quant + KV-cache-quant work is real), others to upstream, others potentially to a Vulkan-backend build. Premature until a second model actually benefits.
- **Vulkan on Mali-G710.** Reachable from Termux (the Android Vulkan loader symlinks `/system/lib64/libvulkan.so` into the prefix; `vulkaninfo` enumerates Mali). The apt-shipped llama.cpp at b9131 with `llama-cpp-backend-vulkan` runs a small `-ngl` smoke test, but `llama-bench` and full offload abort with descriptor-pool exhaustion at `ggml-vulkan.cpp:6765`. Parked. Three realistic resumes: walk `-ngl` empirically to find the stable ceiling; patch the descriptor-pool growth and rebuild just `libggml-vulkan.so`; or wait on `apt list --upgradable`.
- **Speculative decoding.** Manifest schema + engine flag wiring is in place. Dormant on the current model because LFM2 1.2B (and the current Qwen 2B) have no smaller-sibling draft. The first qualifying target/draft pair (e.g. a Qwen 2.5 7B with a Qwen 2.5 0.5B) drops in as two sibling model folders, no code changes.
- **Ollama GGUFs are a dead end as a source.** Ollama ships GGUFs encoded against its vendor fork — divergent RoPE section counts, missing tensor norms, omitted epsilon keys. Treat Ollama as a sibling runtime if it ever earns its keep, not as a model registry to pull from.

### Recent lessons (from `journal.md`)

- GGUF compatibility is two-layered — container format **and** per-arch schema the engine expects. A file passing `gguf-dump` is not the same as a file an engine can load. Smoke-test one file end-to-end before scaffolding a port from a new source.
- "GPU offload works" is not the same as "GPU is faster." Smoke tests prove the binary doesn't crash; only timing numbers prove offload is a win.

---

## Project conventions

`protocol.md` is read by any agent (Claude, etc.) entering this project. It encodes four invitations:

1. **Keep-eligibility.** Odeon is keep-eligible under Bubble's vault at `~/.bubble/vault/keep/odeon/`. When a body of work crosses a load-bearing threshold (feature ships end-to-end, structural decision lands, new model added and validated), the agent may suggest a snapshot — one line, no preamble, never run unprompted.
2. **Journal practice.** Anomalies, boundary breaks, and novel↔conventional switches land in `journal.md` — not in chat, not in commit messages alone.
3. **Voice-friendly CLI surface.** Long-form plain-English flags, compound modifiers, no short aliases on new flags.
4. **Convergence at the HTTP boundary.** Don't bake interactivity into `run`; don't build agent-only affordances into `chat`. Completion fires at the human face.

These are **invitations**, not directives — standing offers to exercise judgment, evaluated turn-by-turn.

---

## License

Personal project; no license set yet.
