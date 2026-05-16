# Odeon — Project Protocol

Standing instructions for any agent working in this project. Read on entering the project; apply in addition to `~/.claude/CLAUDE.md` and the user's memory index.

Protocol entries are **invitations** — standing offers to exercise judgment about when their threshold is crossed. They are not directives that fire on every commit, and not permission slips to ignore. They are open evaluative postures. (See `feedback_invitations_are_judgment.md` in memory.)

---

## 1. Keep-eligibility (Bubble vault)

**This project is keep-eligible.** Its hand-authored surface — `bin/odeon`, `config.toml`, `journal.md`, `protocol.md`, every `models/<name>/manifest.toml`, every file in `notes/` — is worth preserving in Bubble's vault under `~/.bubble/vault/keep/odeon/`. Weights, runtime state (`.runtime/`), and chat transcripts are *not* keep-eligible (weights are re-pullable from HF; runtime/transcripts are ephemeral or large).

**Standing invitation:** suggest a keep snapshot when the body of work crosses a **load-bearing threshold**. Examples of what tips:

- A feature ships end-to-end with both faces working (e.g., the `odeon chat` UX shaped up to where the user would actually use it).
- A structural decision lands that would be expensive to recreate (manifest schema gaining a new section, engine swap, a new model folder added and validated).
- A subsystem reaches a stable shape after meaningful iteration.

Examples of what does *not* tip:

- Typo fixes, comment-only edits, dead-code removal.
- Transient debug aids, scratch scripts.
- Half-finished work that doesn't yet stand on its own.

**How to suggest:** one line at end-of-turn, optional, no preamble — e.g.

> *Worth a keep snapshot? — last keep: 2026-05-12.*

Let the user accept or skip. **Never run `bubble keep` without explicit go-ahead.** If the user has just said "do not suggest right now" or similar in-session, honor that for the rest of the session.

---

## 2. Journal practice

Anomalies, boundary breaks, and novel↔conventional switches land in `journal.md` at the project root — not in chat, not in commit messages alone. See `feedback_journal.md` in memory.

---

## 3. Voice-friendly CLI surface

Odeon's user-typed CLI uses **long-form plain-English flags**, with compound names for modifiers (e.g. `--threads-draft`, not `-td`). Subprocess argv that Odeon assembles for `llama-server` stays in upstream's short form — the user never types it directly. When adding a new Odeon flag, default to no short alias. See `feedback_flag_naming.md` in memory.

---

## 4. Convergence at the HTTP boundary

`odeon run` is the agent-callable bridge: it brings up `llama-server` and stops there. `odeon chat` is the human face: input buffering, role colors, transcript persistence, double-Enter send. Both consumers speak to the same HTTP endpoint. Don't bake interactivity into `run`. Don't build agent-only affordances into `chat`. The completion signal for a feature fires when the **human face** works, not when the substrate is up. See `feedback_completion_asymmetry.md` in memory.

---

## Future: this file will be emitted as a template

When Bubble gains `bubble project init` or `bubble keep init`, it should drop a starter `protocol.md` into the project root automatically — with section 1 (keep-eligibility) pre-filled and the rest as commented-out scaffolding the user can fill in. This file is the prototype.
