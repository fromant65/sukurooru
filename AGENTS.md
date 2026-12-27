# AGENTS.md — Operational Rules for AI Coding & Orchestrator Agents

This repository implements **sukurooru** (スクロール), a production-grade Rust + Tauri v2 daily native-Japanese reading feed. Read [PLAN.md](./PLAN.md) and [SPEC.md](./SPEC.md) before making architectural or code changes.

## Core Architecture Boundaries

1. **Strict PC Worker vs. Thin Client Split:**
   - PC-only crates: `sukurooru-nlp`, `sukurooru-tts`, `sukurooru-search`, `sukurooru-plugins`, `sukurooru-store`, `sukurooru-worker`.
   - Shared PC + Mobile crates: `sukurooru-core`, `sukurooru-sync`, `sukurooru-llm`.
   - **`apps/client/src-tauri` MUST NEVER depend on any PC-only crate or `sudachi`.** Always verify after modifying `Cargo.toml` files:
     ```bash
     cargo tree -p sukurooru-client --edges normal | grep -E 'sudachi|sukurooru-(nlp|tts|store|plugins|search)' && exit 1 || true
     ```
2. **Externalized Language & Config Logic:**
   - Never hardcode Japanese prompts, JLPT scales, or Sudachi dictionary paths in core Rust code. Load them from `config/languages/*.toml` and `config/prompts/<lang>/*.md`.
   - Never commit AI model weights, TTS models, or Sudachi dictionaries into Git or embed them via `include_bytes!`.
3. **Visual Design & Platform Orientation:**
   - Reference mockups live at [interface_example.webp](./interface_example.webp) and [mobile_example.webp](./mobile_example.webp).
   - **Desktop default:** horizontal text (`横書き` / `yokogaki`) on a vertical 35mm contact sheet with left sprocket rail and right index sidebar.
   - **Mobile default:** vertical Japanese text (`縦書き` / `tategaki`, `writing-mode: vertical-rl`) on a horizontal RTL 35mm filmstrip with top and bottom sprocket rails.
4. **UI Internationalization (`i18n`):**
   - Never hardcode user-facing UI chrome strings in React components. Add every key to `apps/client/src/i18n/locales/en.json` and access it through the typed `i18n` helper so additional locales can be added without modifying components.

## Security Non-Negotiables

- **Zero Raw HTML Injection:** Never use `dangerouslySetInnerHTML`, `innerHTML`, or unescaped HTML rendering in `apps/client/src`. Render cards strictly via React text nodes and typed `<ruby>` token components.
- **Strict URL Validation:** Allow only `http` and `https` schemes for RSS feeds, discovery probes, and external links opened from the client.
- **Prompt Injection Defense:** Always wrap untrusted article text in randomized per-call nonce boundary delimiters via `sukurooru-llm::fencing` and validate LLM responses against strict schemas before persisting.
- **No Plaintext Secrets:** Worker reads keys strictly from environment variables; client stores keys/tokens strictly in native OS secure storage (keyring/Keystore/Keychain). Never place raw API keys or master secrets into config files, logs, or reusable/unprotected QR payloads.

## Explicit Out of Scope

Do **not** implement:
- Translation/rewriting of English or Spanish content into Japanese.
- Built-in SRS engine, direct Anki mining in core, or bundled third-party plugins.
- Standalone PWA, Telegram integration, or hard Tailscale dependency.
- SaaS backend, user accounts, hosted auth servers, billing, or multi-tenancy.
- Closed social network scrapers (X, Reddit, Instagram) or Android `AccessibilityService`/MITM interception.

## Verification Checklist Before Every Commit

```bash
# Rust workspace checks (once scaffolded)
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace

# Mobile dependency isolation gate
cargo tree -p sukurooru-client --edges normal | grep -E 'sudachi|sukurooru-(nlp|tts|store|plugins|search)' && exit 1 || true

# Frontend checks (once apps/client is scaffolded)
npm --prefix apps/client run typecheck
npm --prefix apps/client run test
```

## Working Protocol for Orchestrator & Subagents

- Execute waves strictly in the dependency order defined in [PLAN.md](./PLAN.md).
- Parallelize only across disjoint owned paths (e.g., separate crates in Wave 2).
- Keep all automated tests offline, deterministic, and token-free using trait mocks and local fixtures.
- Commit logical work units with code, tests, and matching docs together.
