# sukurooru (スクロール)

A production-grade **Rust + Tauri v2** desktop and mobile application that replaces passive social-media scrolling with a **user-controlled daily feed of authentic native Japanese reading material** tailored to your interests and vocabulary level.

> **Status:** Specification & Master Orchestration Plan finalized — ready for end-to-end implementation via [PLAN.md](./PLAN.md).

## Visual Concept: 35mm Contact Sheet (`コマ送り`)

- **Desktop:** Horizontal text (`横書き` / `yokogaki`) on a vertical 35mm filmstrip with left sprocket perforations, grease-pencil feedback marks, and a right-hand contact-sheet index.
- **Mobile:** Vertical Japanese text (`縦書き` / `tategaki`, `writing-mode: vertical-rl`) on a horizontal right-to-left 35mm filmstrip with top and bottom thumb-scrubbable sprocket rails.

| Desktop (`yokogaki`) & Vertical Preview | Mobile (`tategaki` RTL Filmstrip) |
| :---: | :---: |
| ![Desktop mockup](./interface_example.webp) | ![Mobile mockup](./mobile_example.webp) |

## Key Capabilities

- **PC Batch Worker (`sukurooru-worker`):** Ingests native Japanese RSS/Atom feeds, deduplicates via SQLite, classifies relevance/difficulty/cognitive load with any BYOK OpenAI-compatible model, outputs `raw` (intact short articles) or `digest` (condensed long articles), analyzes tokens & `unknown_ratio` via `sudachi.rs` + Anki/CSV/TSV exports, optionally synthesizes cached batch TTS (CLI or HTTP), and runs isolated external subprocess plugins (`plugin.toml` + JSON stdio).
- **Dynamic Ranking & Difficulty Calibration:** Learns from lightweight grease-pencil thematic feedback (like/dislike, 1–5 stars, source/category reduce/mute), explicit difficulty feedback (`too easy` / `just right` / `too hard`), and configurable implicit signals with exponential time decay, Bayesian neutral smoothing, and explore/exploit slot allocation.
- **Autonomous Source Discovery (`discover`):** AI agent backed by a pluggable `WebSearchProvider` discovers and validates native Japanese RSS/Atom feeds through a configurable `candidate → trial → active → throttled/retired` lifecycle.
- **Thin Offline-First Tauri v2 Client:** Never compiles `sudachi.rs` or worker dependencies on mobile. Syncs incrementally via Dropbox (default) or local directory with 1-step QR/code pairing, zero volatile DHCP IP dependency, full `i18n` starting with English (`en`), Lightbox ("mesa de luz") archive, precomputed furigana & word inspection, and a contextual BYOK chatbot (`clarify` tutor & target-language-only `debate` with optional end-of-session reformulations).

## Project Documentation

| Document | Purpose |
| --- | --- |
| [SPEC.md](./SPEC.md) | Consolidated product & technical specification (single source of truth). |
| [PLAN.md](./PLAN.md) | Wave-by-wave Master Implementation Plan & Orchestrator Playbook (workspace layout, SQLite schema, sync/manifest format, ranking math, pairing security, plugin contracts, and verification matrix). |
| [AGENTS.md](./AGENTS.md) | Guardrails, dependency boundaries, security rules, and verification commands for coding/orchestrator agents. |

## Planned Quickstarts & Extension Guide

As part of **Wave 7** in [PLAN.md](./PLAN.md), this `README.md` will be populated with verified, copy-pasteable guides once the workspace builds:

1. **Quickstart 1 — External API without GPU:** minimal BYOK setup using an OpenAI-compatible cloud endpoint with no dedicated GPU or local TTS.
2. **Quickstart 2 — Local GPU Profile (Linux/CachyOS, NVIDIA RTX 3090 24 GB VRAM):** local OpenAI-compatible inference server, scheduled batch TTS (`piper-plus` / HTTP) via `systemd` timer, and optional TLS tunnel/bridge for live mobile chat.
3. **Extension Guide:** implementing custom `LlmClient`, `TtsEngine`, `LanguageAnalyzer`, `WebSearchProvider`, and `SyncBackend` providers; adding UI `i18n` locales and new target-language profiles; authoring external subprocess plugins.
