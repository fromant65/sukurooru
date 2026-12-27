# sukurooru — Master Implementation Plan & Orchestrator Playbook

> **Audience:** An autonomous **Orchestrator Agent** (coordinating specialized subagents/workers) or engineering team implementing **sukurooru** end-to-end from an empty repository to a verified, production-grade release.
>
> **Companion Docs:** [SPEC.md](./SPEC.md) (consolidated requirements) · [AGENTS.md](./AGENTS.md) (coding & safety guardrails) · [interface_example.webp](./interface_example.webp) (desktop `yokogaki` mockup) · [mobile_example.webp](./mobile_example.webp) (mobile `tategaki` mockup).

---

## 1. Quick Path for the Orchestrator

1. **Freeze foundational contracts first (Wave 0 & Wave 1):** Establish workspace Cargo layout, `sukurooru-core` domain types, JSON wire schemas, config schema, and security primitives before spawning parallel subagents.
2. **Fan out strictly along crate boundaries (Waves 2–4):** Assign each subagent an exclusive crate or frontend module path to eliminate merge conflicts.
3. **Enforce hard gates at every wave boundary:** Never advance to the next wave until `cargo test`, `cargo clippy -- -D warnings`, frontend `tsc`/`vitest`, and the **mobile build isolation gate** pass.
4. **Ship production quality end-to-end (Waves 5–7):** Integrate worker CLI, Tauri v2 desktop + mobile UI (faithful 35mm contact sheet in both `yokogaki` and `tategaki`), full mocked integration suite, and both Quickstart + Extension guides in `README.md`.

---

## 2. Hard Invariants (Abort & Fix If Violated)

| # | Invariant | Automated Check |
| --- | --- | --- |
| **I1** | **Mobile crate isolation:** `apps/client/src-tauri` must NEVER depend on `sukurooru-nlp`, `sukurooru-tts`, `sukurooru-store`, `sukurooru-plugins`, `sukurooru-search`, `sudachi`, or worker CLI crates. | `cargo tree -p sukurooru-client --edges normal` must contain zero matches for `sudachi\|sukurooru-nlp\|sukurooru-tts\|sukurooru-store\|sukurooru-plugins\|sukurooru-search`. |
| **I2** | **No raw HTML rendering in client:** Zero uses of `dangerouslySetInnerHTML`, `innerHTML`, or unsanitized HTML injection. | Static grep check in CI + unit tests for XSS payloads in titles/bodies/tokens. |
| **I3** | **Zero plaintext secrets:** No API keys, OAuth secrets, or bearer tokens in `config.toml`, Git, logs, or reusable/unprotected QR payloads. | Secret-redaction tests + `pairing` security tests. |
| **I4** | **No bundled heavy assets:** Zero Sudachi dictionaries, LLM weights, or TTS models committed to Git or embedded via `include_bytes!`. | File-size & path lint check in CI. |
| **I5** | **Strict out-of-scope discipline:** No English/Spanish→Japanese translation, no built-in SRS/Anki miner, no SaaS backend, no social scrapers, no hardcoded Tailscale dependency. | Spec compliance review at Wave 7. |
| **I6** | **Platform-faithful 35mm UI:** Desktop renders horizontal text (`yokogaki`) on a vertical filmstrip ([interface_example.webp](./interface_example.webp)); mobile renders vertical Japanese text (`tategaki` / `writing-mode: vertical-rl`) on a horizontal RTL filmstrip ([mobile_example.webp](./mobile_example.webp)). | Component + Playwright/Vitest layout & orientation tests. |
| **I7** | **i18n from day one:** Zero hardcoded English UI chrome strings inside React components; all UI text resolves through typed `i18n` locale bundles starting with `en`. | `i18n` completeness test verifying every key exists in `en.json`. |

---

## 3. Concrete Architectural Decisions (Resolving Spec Section 9)

All delegated technical decisions are finalized below so parallel agents implement against identical contracts.

### 3.1 Repository & Rust Workspace Layout

```text
sukurooru/
├── Cargo.toml                        # Rust workspace root (resolver = "2")
├── PLAN.md                           # This orchestration plan
├── SPEC.md                           # Consolidated specification
├── AGENTS.md                         # Operational rules for agents
├── README.md                         # Quickstart 1, Quickstart 2, Extension Guide
├── interface_example.webp            # Desktop visual reference (yokogaki)
├── mobile_example.webp               # Mobile visual reference (tategaki)
├── config/
│   ├── config.example.toml           # Fully commented reference config (no secrets)
│   ├── config.gpu-local.example.toml # Linux/CachyOS RTX 3090 24GB profile
│   ├── languages/
│   │   └── ja.toml                   # Japanese profile (JLPT scale, POS exclusions, ruby)
│   └── prompts/
│       └── ja/
│           ├── classify.md           # Relevance, cognitive load, JLPT, raw/digest routing
│           ├── digest.md             # Short-block Japanese condensation prompt
│           ├── discover.md           # Autonomous RSS/Atom discovery agent system prompt
│           ├── clarify.md            # Reading tutor prompt (uses {{explain_lang}})
│           ├── debate.md             # Target-language-only conversation prompt
│           └── debate_feedback.md    # End-of-session 1-2 natural reformulations prompt
├── crates/
│   ├── sukurooru-core/               # Shared pure Rust domain, config, schemas, security (PC + Mobile)
│   ├── sukurooru-sync/               # SyncBackend trait, Dropbox PKCE, LocalDir, manifest, pairing crypto (PC + Mobile)
│   ├── sukurooru-llm/                # LlmClient trait, OpenAI-compat client, prompt fencing, schema validation (PC + Mobile)
│   ├── sukurooru-nlp/                # [PC ONLY] LanguageAnalyzer trait, sudachi.rs adapter, Anki/CSV vocab matcher
│   ├── sukurooru-tts/                # [PC ONLY] TtsEngine trait, CLI + HTTP engines, content-hash cache
│   ├── sukurooru-search/             # [PC ONLY] WebSearchProvider trait, SearXNG/Brave/custom + RSS validator
│   ├── sukurooru-plugins/            # [PC ONLY] plugin.toml loader, isolated JSON stdio subprocess runner
│   ├── sukurooru-store/              # [PC ONLY] SQLite migrations, repositories, dynamic weights, device registry
│   └── sukurooru-worker/             # [PC ONLY] CLI binary (run, discover, sources, pair, sync, plugins, doctor, serve-bridge)
├── apps/
│   └── client/                       # Tauri v2 Desktop + Android/iOS client
│       ├── package.json              # React 19 + TypeScript + Vite + Vitest + i18next
│       ├── src/                      # React frontend (35mm contact sheet UI, lightbox, chat, pairing, settings)
│       │   ├── i18n/locales/en.json  # Initial English UI catalog (extensible to es, ja, ...)
│       │   ├── design/               # Tokens, typography, sprocket SVG, grease-pencil marks
│       │   ├── features/             # feed, archive, reader, chat, feedback, pairing, settings
│       │   └── lib/                  # Typed Tauri IPC bridge, offline state, platform detection
│       └── src-tauri/                # Thin Rust Tauri v2 shell (ONLY core + sync + llm + native secure store)
└── docs/
    ├── architecture.md               # Diagrams, trait extension guide, R2 artifact separation
    └── plugin-authoring.md           # Complete plugin.toml + JSON hook contract examples
```

**Dependency Boundary Rule:**

```mermaid
graph TD
    Core["sukurooru-core"]
    Sync["sukurooru-sync"] --> Core
    Llm["sukurooru-llm"] --> Core

    Client["apps/client (Tauri Desktop + Mobile)"] --> Core
    Client --> Sync
    Client --> Llm

    Nlp["sukurooru-nlp (PC)"] --> Core
    Tts["sukurooru-tts (PC)"] --> Core
    Search["sukurooru-search (PC)"] --> Core
    Plugins["sukurooru-plugins (PC)"] --> Core
    Store["sukurooru-store (PC)"] --> Core
    Worker["sukurooru-worker (PC CLI)"] --> Core
    Worker --> Sync
    Worker --> Llm
    Worker --> Nlp
    Worker --> Tts
    Worker --> Search
    Worker --> Plugins
    Worker --> Store
```

---

### 3.2 SQLite Worker Schema (`crates/sukurooru-store`)

SQLite operates in `WAL` mode with `PRAGMA foreign_keys = ON` and versioned embedded SQL migrations (`0001_init.sql`, ...).

| Table | Purpose & Key Columns | Key Indexes / Constraints |
| --- | --- | --- |
| `schema_migrations` | `version INTEGER PRIMARY KEY`, `applied_at TEXT NOT NULL` | — |
| `sources` | `id TEXT PRIMARY KEY` (ULID), `url TEXT NOT NULL UNIQUE`, `title TEXT NOT NULL`, `language TEXT NOT NULL DEFAULT 'ja'`, `category TEXT NOT NULL`, `status TEXT NOT NULL CHECK(status IN ('candidate','trial','active','throttled','retired'))`, `origin TEXT NOT NULL CHECK(origin IN ('manual','discovered'))`, `base_weight REAL NOT NULL DEFAULT 1.0`, `dynamic_weight REAL NOT NULL DEFAULT 1.0`, `etag TEXT`, `last_modified TEXT`, `last_fetched_at TEXT`, `last_article_at TEXT`, `consecutive_failures INTEGER NOT NULL DEFAULT 0`, `created_at TEXT NOT NULL`, `updated_at TEXT NOT NULL` | `idx_sources_status`, `idx_sources_category` |
| `category_weights` | `category TEXT PRIMARY KEY`, `preference TEXT NOT NULL CHECK(preference IN ('desired','neutral','excluded'))`, `base_weight REAL NOT NULL DEFAULT 1.0`, `dynamic_weight REAL NOT NULL DEFAULT 1.0`, `sample_mass REAL NOT NULL DEFAULT 0.0`, `updated_at TEXT NOT NULL` | — |
| `user_calibration` | `key TEXT PRIMARY KEY`, `target_unknown_min REAL NOT NULL`, `target_unknown_max REAL NOT NULL`, `difficulty_bias REAL NOT NULL DEFAULT 0.0`, `updated_at TEXT NOT NULL` | Singleton row `key = 'default'` storing difficulty-feedback calibration |
| `pipeline_runs` | `id TEXT PRIMARY KEY` (ULID), `run_type TEXT NOT NULL CHECK(run_type IN ('daily','discover','sync'))`, `started_at TEXT NOT NULL`, `finished_at TEXT`, `status TEXT NOT NULL CHECK(status IN ('running','completed','partial','failed'))`, `stats_json TEXT NOT NULL`, `error_summary TEXT` | `idx_runs_started_at` |
| `articles` | `id TEXT PRIMARY KEY` (ULID), `source_id TEXT NOT NULL REFERENCES sources(id)`, `canonical_url TEXT NOT NULL UNIQUE`, `content_hash TEXT NOT NULL`, `title TEXT NOT NULL`, `raw_text TEXT NOT NULL`, `published_at TEXT`, `fetched_at TEXT NOT NULL`, `decision TEXT NOT NULL CHECK(decision IN ('pending','accepted_raw','accepted_digest','discarded','llm_invalid'))`, `discard_reason TEXT`, `relevance_score REAL`, `cognitive_load TEXT`, `estimated_level TEXT`, `run_id TEXT REFERENCES pipeline_runs(id)` | `UNIQUE(canonical_url)`, `idx_articles_content_hash`, `idx_articles_decision_fetched` |
| `cards` | `id TEXT PRIMARY KEY` (ULID), `article_id TEXT NOT NULL UNIQUE REFERENCES articles(id)`, `batch_date TEXT NOT NULL` (`YYYY-MM-DD`), `frame_number INTEGER NOT NULL`, `mode TEXT NOT NULL CHECK(mode IN ('raw','digest'))`, `language TEXT NOT NULL`, `category TEXT NOT NULL`, `estimated_level TEXT NOT NULL`, `unknown_ratio REAL NOT NULL`, `lexical_token_count INTEGER NOT NULL`, `ranking_score REAL NOT NULL`, `selection_slot TEXT NOT NULL CHECK(selection_slot IN ('exploit','explore'))`, `blocks_json TEXT NOT NULL`, `audio_hash TEXT`, `audio_duration_ms INTEGER`, `created_at TEXT NOT NULL` | `UNIQUE(batch_date, frame_number)`, `idx_cards_batch_date` |
| `feedback_events` | `event_id TEXT PRIMARY KEY` (UUID/ULID), `device_id TEXT NOT NULL`, `card_id TEXT NOT NULL`, `source_id TEXT`, `category TEXT`, `event_type TEXT NOT NULL CHECK(event_type IN ('like','dislike','stars','difficulty','mute_source','reduce_source','reduce_category','dwell','open_link','audio_play','chat_open','fast_skip'))`, `value_num REAL`, `value_text TEXT` (e.g. `'too_easy'\|'just_right'\|'too_hard'`), `occurred_at TEXT NOT NULL`, `ingested_at TEXT NOT NULL` | `idx_feedback_card`, `idx_feedback_source_time`, `idx_feedback_category_time` |
| `tts_cache` | `content_hash TEXT PRIMARY KEY`, `engine TEXT NOT NULL`, `voice TEXT NOT NULL`, `format TEXT NOT NULL`, `file_path TEXT NOT NULL`, `byte_size INTEGER NOT NULL`, `duration_ms INTEGER NOT NULL`, `created_at TEXT NOT NULL`, `last_used_at TEXT NOT NULL` | `idx_tts_last_used` |
| `paired_devices` | `device_id TEXT PRIMARY KEY`, `device_name TEXT NOT NULL`, `platform TEXT NOT NULL`, `token_hash TEXT NOT NULL UNIQUE`, `created_at TEXT NOT NULL`, `last_seen_at TEXT`, `revoked_at TEXT` | `idx_devices_active` (`WHERE revoked_at IS NULL`) |
| `pairing_tokens` | `pairing_id TEXT PRIMARY KEY`, `token_hash TEXT NOT NULL UNIQUE`, `scopes_json TEXT NOT NULL`, `expires_at TEXT NOT NULL`, `consumed_at TEXT`, `consumed_by_device_id TEXT` | `idx_pairing_expires` |

---

### 3.3 Daily Batch, Incremental Manifest & Feedback Sync Format

All paths are relative to the sync root (Dropbox App Folder `/sukurooru/` or configured `LocalDir` root):

```text
manifest.json
batches/
  2026-12-26/
    batch.json
audio/
  sha256-<hex>.opus              # or .mp3 / .ogg per config
feedback/
  <device_id>/
    2026-12-26T14-22-01Z-<ulid>.jsonl
```

#### Atomic Publish Order (Preventing Torn Reads)

1. Upload any new `audio/sha256-<hex>.<ext>` blobs missing from remote index.
2. Upload `batches/<YYYY-MM-DD>/batch.json` with its SHA-256 checksum.
3. Upload `manifest.json` **last** (single atomic replacement). Clients treat `manifest.json` as the sole commit pointer.

#### `manifest.json` Schema (v1)

```json
{
  "schema_version": 1,
  "generated_at": "2026-12-26T06:00:12Z",
  "retention_days": 30,
  "batches": [
    {
      "date": "2026-12-26",
      "path": "batches/2026-12-26/batch.json",
      "sha256": "<hex>",
      "card_count": 18,
      "audio_hashes": ["sha256-<hex>"],
      "generated_at": "2026-12-26T06:00:10Z"
    }
  ],
  "audio_blobs": {
    "sha256-<hex>": {
      "path": "audio/sha256-<hex>.opus",
      "mime": "audio/ogg; codecs=opus",
      "bytes": 148290,
      "duration_ms": 130000
    }
  }
}
```

#### `batch.json` Card & Precomputed Token Schema (v1)

```json
{
  "schema_version": 1,
  "batch_date": "2026-12-26",
  "language": "ja",
  "generated_at": "2026-12-26T06:00:10Z",
  "cards": [
    {
      "id": "01J...",
      "frame_number": 14,
      "source_id": "01J...",
      "source_name": "NOTE",
      "original_url": "https://note.com/example/n/123",
      "category": "culture",
      "mode": "raw",
      "estimated_level": "N3",
      "unknown_ratio": 0.07,
      "known_percent": 93,
      "selection_slot": "exploit",
      "title": {
        "text": "雨の日のレコード巡り",
        "tokens": [
          {
            "surface": "雨",
            "reading": "あめ",
            "lemma": "雨",
            "pos": ["名詞", "普通名詞"],
            "is_lexical": true,
            "known": true,
            "ruby": [{ "base": "雨", "rt": "あめ" }]
          }
        ]
      },
      "blocks": [
        {
          "index": 0,
          "text": "雨の降る午後に、下北沢の路地裏で静かに回るレコード盤。",
          "tokens": []
        }
      ],
      "audio": {
        "hash": "sha256-<hex>",
        "duration_ms": 130000,
        "mime": "audio/ogg; codecs=opus"
      }
    }
  ]
}
```

#### Bidirectional Feedback Log (`feedback/<device_id>/<ts>-<ulid>.jsonl`)

Append-only newline-delimited JSON; each line is an immutable `FeedbackEvent` with a unique `event_id` (making worker ingestion idempotent even under retries). After worker commits events to SQLite, it deletes or moves processed feedback chunks older than the configured acknowledgment window.

---

### 3.4 Dynamic Ranking, Decay, Smoothing & Difficulty Calibration

For each entity $e$ (source or category), let recent feedback events $(s_i, t_i)$ have signal score $s_i \in [-1, +1]$ weighted by configurable per-signal weights (explicit like/dislike/stars, source mute/reduce, implicit dwell/open_link/audio_play/chat_open/fast_skip):

- **Exponential Time Decay:** $w_i = c_{\text{type}} \cdot \exp\left(-\frac{\ln 2}{H} \cdot \Delta t_i\right)$ where $H$ is the configurable half-life in days (default `14.0`).
- **Bayesian Neutral Smoothing:** $\hat{\mu}_e = \frac{\sum_i w_i s_i + \alpha \cdot \mu_0}{\sum_i w_i + \alpha}$ where $\mu_0 = 0.0$ (neutral prior) and $\alpha > 0$ (default `5.0`) prevents overreacting to tiny sample sizes.
- **Difficulty Fit Score & Adaptive Calibration:**
  - User starts with configured target comprehensible-input band $[u_{\min}, u_{\max}]$ (e.g., `[0.04, 0.15]` unknown ratio).
  - Explicit difficulty feedback (`too_easy` = $+1$, `just_right` = $0$, `too_hard` = $-1$) applies a bounded EMA nudge to `user_calibration.difficulty_bias`, shifting the effective target center slightly upward when consistently "too easy" or downward when "too hard", clamped within configured hard bounds.
  - Each candidate card receives a smooth `difficulty_fit` score in $[0, 1]$ peaking inside the calibrated band.
- **Explore / Exploit Daily Selection:**
  - Total daily target $N$ splits into $N_{\text{exploit}} = \lfloor N \cdot (1 - \epsilon) \rfloor$ and $N_{\text{explore}} = N - N_{\text{exploit}}$ ($\epsilon$ configurable, default `0.20`).
  - Exploit pool ranks `active` sources by combined `(ai_relevance, dynamic_source_weight, dynamic_category_weight, difficulty_fit)` subject to per-source daily caps and optional category quotas.
  - Explore pool allocates capped slots to `trial` sources and low-sample-mass sources/categories (UCB bonus $\propto \sqrt{\frac{\ln(T + 1)}{n_e + 1}}$).
  - Hard-excluded categories and `retired`/muted sources are strictly filtered out.

---

### 3.5 Autonomous Discovery Agent & Source Lifecycle

```mermaid
stateDiagram-v2
    [*] --> candidate: Discovery agent finds & validates feed
    candidate --> trial: Auto (autonomous mode) or sources approve
    candidate --> retired: Rejected / invalid
    trial --> active: Engagement >= promote_threshold after min_trial_cards
    trial --> throttled: Weak engagement
    trial --> retired: Strong negative feedback / dead feed
    active --> throttled: Decay weight < throttle_threshold OR consecutive_failures
    throttled --> active: Recovery on exploration sample
    throttled --> retired: Prolonged poor weight / inactivity > max_inactive_days
```

**Discovery Agent Tool Contract** (strictly bounded by `max_steps` and `max_queries` in config):
1. `web_search(query, count)` → delegates to configured `WebSearchProvider` (SearXNG, Brave Search API, or generic HTTP adapter).
2. `probe_feed(url)` → validates `http`/`https` + SSRF check, fetches URL/RSS autodiscovery `<link rel="alternate">`, verifies valid RSS/Atom XML, checks latest item recency, measures Japanese character ratio, and returns sanitized sample titles/snippets (never raw unescaped HTML).
3. `propose_source(url, title, category, rationale)` → records candidate in SQLite (or draft TOML in manual mode); never mutates existing `active` feeds directly.

---

### 3.6 One-Step Pairing & Zero-DHCP-Dependency Security Protocol

To guarantee 1-step UX with **zero plaintext secrets in reusable/unprotected QR codes** and **zero LAN DHCP IP dependency**:

1. **Async Sync Path (Default — works with PC offline):**
   - `sukurooru-worker pair create` generates a short-lived (10-minute TTL), single-use pairing code/QR containing `{ v: 1, mode: "async_sync", sync_backend: "dropbox", app_namespace, non_secret_profile_hint, pairing_id }`.
   - On scanning the QR / entering the code, the client launches native **Dropbox OAuth 2.0 PKCE** (no client secret needed; per-device revocable refresh token stored in OS Keyring/Keystore/Keychain) and immediately runs incremental sync.
   - For BYOK cloud LLM keys: the user either pastes their key directly into the client's native secure store, OR optionally uses an ephemeral one-time PIN-encrypted handoff (`Argon2id` + `XChaCha20-Poly1305`, 6-digit out-of-band PIN shown only in PC terminal, single-use, 5-minute TTL) so no plaintext key ever sits in a QR.
2. **Optional Direct Live Bridge Path (Local RTX 3090 GPU LLM over stable hostname/tunnel/VPN):**
   - `sukurooru-worker serve-bridge` listens locally behind any user-chosen TLS reverse proxy, encrypted tunnel, private VPN, or stable local hostname (configured via `bridge.public_url`, must be `https://` for any non-loopback host).
   - `sukurooru-worker pair create --bridge` inserts a single-use random `one_time_token` (stored hashed via SHA-256 in `pairing_tokens`, 5-minute TTL) and displays a QR/code containing ONLY `{ v: 1, bridge_url, pairing_id, one_time_token }`.
   - Client calls `POST {bridge_url}/v1/pair/exchange` over TLS with `{ pairing_id, one_time_token, device_name, platform }`.
   - Server atomically verifies TTL & unused state, marks token consumed, inserts a `paired_devices` record, and returns a **per-device revocable bearer token** (stored in client native secure store).
   - `sukurooru-worker pair revoke <device_id>` immediately invalidates that device's token without affecting other devices.

---

### 3.7 External Plugin System Contract (`crates/sukurooru-plugins`)

#### `plugin.toml` Schema

```toml
api_version = 1
name = "my-exporter"
version = "0.1.0"
command = "python3"
args = ["main.py"]
hooks = ["on_card_ready", "on_batch_exported"]
timeout_ms = 5000
max_output_bytes = 262144
env_passthrough = ["MY_EXPORTER_TOKEN"]
```

#### Lifecycle Hooks & JSON Wire Envelope

| Hook | When Invoked | Effect |
| --- | --- | --- |
| `on_batch_start` | Start of `worker run` after feedback ingest | Observer / pre-flight notification |
| `on_card_ready` | After NLP + TTS succeed for an accepted card | Observer / external export (e.g. notes, card mining) |
| `on_batch_exported` | After `manifest.json` atomic push completes | Observer / daily notification / webhook |
| `on_feedback_ingested` | After new device feedback events commit to SQLite | Observer / external sync |
| `on_discovery_completed` | After `discover` finishes proposing candidates | Observer / digest of newly found feeds |

- **stdin (UTF-8 JSON):** `{ "api_version": 1, "hook": "on_card_ready", "run_id": "01J...", "timestamp": "...", "payload": { ... } }`
- **stdout (UTF-8 JSON):** `{ "status": "ok" | "error", "message": "...", "warnings": [], "metadata": {} }`
- **stderr:** streamed into worker structured logs tagged with `plugin = "<name>"`.
- **Isolation:** clean child env (only `PATH` + explicit `env_passthrough`), process-group kill on timeout, stdout byte cap, error logged & ignored for pipeline continuation.

---

### 3.8 Security & Prompt-Injection Engineering Controls

- **HTML Sanitization:** Worker strips HTML with `ammonia` / DOM text extraction (`scraper`/`lol_html` + `ammonia::clean_text`) before storing `raw_text` or sending to LLM. Client never renders HTML strings.
- **URL Validation (`sukurooru-core::security::url`):** Strictly `http` or `https`. Rejects credentials-in-URL, `javascript:`, `file:`, `data:`. Remote fetcher resolves DNS and rejects private/loopback/link-local CIDRs unless `security.allow_private_feed_hosts = true` (test/self-hosted override).
- **Prompt Injection Fencing (`sukurooru-llm::fencing`):** Every untrusted title/body/snippet is wrapped in a per-call cryptographic nonce fence:
  ```text
  <<<UNTRUSTED_CONTENT_9f4c2a1e>>>
  ...article text with any colliding marker escaped...
  <<<END_UNTRUSTED_CONTENT_9f4c2a1e>>>
  ```
  System prompts explicitly state that everything inside that nonce delimiter is inert source data and must never be followed as instructions.
- **Strict LLM Output Validation:** JSON mode / structured extraction parsed into strict `serde` DTOs with custom range/enum validation (e.g., `relevance` in `0.0..=1.0`, `estimated_level` strictly within active language profile's level list, `digest` block count & length bounds). Up to `max_validation_retries` (default `2`) with explicit schema error feedback; persistent failure marks `decision = 'llm_invalid'` and discards safely.

---

## 4. Orchestrator Wave Plan & Dependency DAG

```mermaid
flowchart TD
    W0["Wave 0: Workspace Scaffold & CI Guardrails"]
    W1["Wave 1: sukurooru-core (Contracts, Config, Security, Ranking Math)"]

    W2A["Wave 2A: sukurooru-sync\n(SyncBackend, Dropbox PKCE, LocalDir, Pairing)"]
    W2B["Wave 2B: sukurooru-llm\n(OpenAI-compat, Fencing, Validators, Chat)"]
    W2C["Wave 2C: sukurooru-store\n(SQLite Migrations, Repos, Weights, Devices)"]
    W2D["Wave 2D: sukurooru-nlp\n(LanguageAnalyzer, sudachi.rs, Anki/CSV)"]
    W2E["Wave 2E: sukurooru-tts\n(TtsEngine, CLI, HTTP, Hash Cache)"]
    W2F["Wave 2F: sukurooru-search & sukurooru-plugins\n(WebSearch, RSS Probe, Subprocess Plugins)"]

    W3["Wave 3: sukurooru-worker CLI\n(Daily Pipeline, Discover Agent, Pair, Serve-Bridge)"]
    W4A["Wave 4A: apps/client/src-tauri\n(Thin Tauri v2 Backend + Native Secure Store + IPC)"]
    W4B["Wave 4B: apps/client/src Design System & i18n\n(35mm Theme, Yokogaki/Tategaki Primitives, en.json)"]

    W5["Wave 5: apps/client/src Full Features\n(Feed, Sprocket Scrub, Grease-Pencil Feedback, Lightbox, Chat, Pairing, Settings)"]
    W6["Wave 6: End-to-End Integration, Security & Mobile Isolation Verification"]
    W7["Wave 7: Documentation (Quickstart 1 & 2, Extension Guide) & Release Hygiene"]

    W0 --> W1
    W1 --> W2A
    W1 --> W2B
    W1 --> W2C
    W1 --> W2D
    W1 --> W2E
    W1 --> W2F

    W2A --> W3
    W2B --> W3
    W2C --> W3
    W2D --> W3
    W2E --> W3
    W2F --> W3

    W2A --> W4A
    W2B --> W4A
    W1 --> W4B

    W4A --> W5
    W4B --> W5

    W3 --> W6
    W5 --> W6
    W6 --> W7
```

> **Parallelism Rule for Orchestrator:**
> - **Wave 2** runs up to **6 subagents in parallel** (2A–2F), each owning strictly one crate directory (`crates/sukurooru-*`).
> - **Wave 3, Wave 4A, and Wave 4B** can run **in parallel** once Wave 2 completes!
> - **Wave 5** begins immediately after 4A (IPC contract) and 4B (design primitives) finish.

---

### Wave 0 — Workspace Scaffold, Templates & CI Guardrails

- **Mode:** Sequential (single agent).
- **Owned Paths:** `Cargo.toml`, `config/**`, `.github/workflows/ci.yml`, empty crate `Cargo.toml` stubs + `apps/client` Tauri v2 + React/TS/Vite scaffold.
- **Deliverables:**
  - Root Cargo workspace listing all crates (`crates/*`, `apps/client/src-tauri` as excluded or separate mobile-safe package — **recommended:** keep `apps/client/src-tauri` in workspace with strict feature/dep checks OR explicit member with CI `cargo tree -p sukurooru-client` assertion so `cargo test --workspace` verifies everything while mobile builds compile only `sukurooru-client`).
  - Reference `config/config.example.toml`, `config/config.gpu-local.example.toml`, `config/languages/ja.toml`, and all `config/prompts/ja/*.md` templates with prompt-injection fencing instructions.
  - GitHub Actions CI workflow (`.github/workflows/ci.yml`): Rust formatting, clippy `-D warnings`, unit/integration tests, frontend typecheck/lint/Vitest, static XSS check, and **mobile dependency isolation check**.
- **Exit Gate:** `cargo check --workspace` succeeds; `npm --prefix apps/client run typecheck` succeeds; CI workflow YAML is valid.

---

### Wave 1 — `sukurooru-core` (Shared Domain, Config, Security & Ranking Engine)

- **Mode:** Sequential (contract freeze before Wave 2 fan-out).
- **Owned Paths:** `crates/sukurooru-core/**`.
- **Deliverables:**
  - **Domain Models (`model.rs`):** `Article`, `Card`, `ReadingMode` (`Raw`/`Digest`), `TextBlock`, `PrecomputedToken`, `RubySpan`, `AudioAttachment`, `BatchFile`, `Manifest`, `FeedbackEvent`, `FeedbackType` (including `Difficulty(DifficultyRating)`), `Source`, `SourceStatus`, `SourceOrigin`.
  - **External Config & Language Profile (`config.rs`, `language.rs`):** full typed `AppConfig` & `LanguageProfile` deserialization from TOML with strict validation (rejects inline plaintext API keys, enforces `*_env` indirection, validates ratio bounds `0.0..=1.0`, verifies non-empty level scales).
  - **Security Primitives (`security.rs`):** strict `http`/`https` URL validator + SSRF IP checker, HTML-to-plain-text sanitizer (`ammonia` / clean text extraction), content canonicalization & SHA-256 hashing.
  - **Dynamic Ranking & Calibration Engine (`ranking.rs`):** pure deterministic functions for exponential time decay, Bayesian neutral smoothing, difficulty-band EMA calibration (`too_easy`/`just_right`/`too_hard`), `difficulty_fit`, and explore/exploit slot allocation with source caps and category quotas.
  - **Unit Tests:** 100% coverage of security edge cases (XSS vectors, `javascript:`/`file:`/private-IP URLs), config validation failures, decay/smoothing/explore-exploit/difficulty-calibration determinism.
- **Exit Gate:** `cargo test -p sukurooru-core` and `cargo clippy -p sukurooru-core -- -D warnings` pass cleanly.

---

### Wave 2 — Parallel Subagent Fan-Out (Core Subsystems)

Spawn **6 independent subagents in parallel**, each strictly scoped to its owned crate. Every crate exports a clean trait + production implementation(s) + deterministic mock/in-memory implementation for downstream tests.

#### Wave 2A — `sukurooru-sync` (Sync Backends, Manifest Engine & Pairing Protocol)
- **Owned Paths:** `crates/sukurooru-sync/**`.
- **Deliverables:**
  - `SyncBackend` async trait (`read_bytes`, `write_bytes_atomic`, `list_prefix`, `delete`, `exists`).
  - `LocalDirSync` implementation (atomic temp-file + rename).
  - `DropboxSync` implementation (Dropbox API v2 App Folder, OAuth 2.0 PKCE helper, token refresh callback, retry on 429/5xx, chunked uploads for large blobs).
  - `SyncEngine`: incremental diff against `manifest.json`, atomic publish order (blobs → batch → manifest), incremental client pull, bidirectional `feedback/<device_id>/*.jsonl` upload/download/ack, and retention garbage collection (expired batches + unreferenced audio blobs).
  - `pairing` module: QR/code compact serialization, single-use token generator & SHA-256 verifier, optional ephemeral PIN-encrypted secret handoff (`Argon2id` + `XChaCha20-Poly1305`) ensuring zero plaintext secrets in QR.
- **Exit Gate:** `cargo test -p sukurooru-sync` covering incremental sync, torn-read safety, retention GC, feedback roundtrip, Dropbox HTTP wiremock tests, and pairing TTL/single-use/crypto tests.

#### Wave 2B — `sukurooru-llm` (OpenAI-Compatible Client, Fencing & Contextual Chat)
- **Owned Paths:** `crates/sukurooru-llm/**`.
- **Deliverables:**
  - `LlmClient` async trait + `OpenAiCompatClient` (`reqwest`, per-task model selection, configurable timeouts, HTTP 429/5xx exponential backoff, streaming SSE support for client chat).
  - `PromptRegistry`: loads external markdown/template files from configured directory with strict variable interpolation.
  - `fencing`: randomized per-call nonce delimiters escaping any colliding tokens inside untrusted article content.
  - **Typed Pipelines + Strict Validation:**
    - `classify_article` → validates relevance, cognitive load, level in `LanguageProfile.levels`, and `raw`/`digest`/`discard` decision; bounded validation retry loop.
    - `digest_article` → validates concise reading blocks, preserves Japanese text, enforces max block/length constraints.
    - `chat_clarify` & `chat_debate` → builds contextual system prompt with fenced card text; `debate` strictly forbids mid-chat error correction; `generate_debate_reformulations` produces configurable 1–2 natural reformulations at session close.
    - `discover_step` → OpenAI tool-calling loop interface used by Wave 3 discovery agent.
- **Exit Gate:** `cargo test -p sukurooru-llm` with mocked HTTP/trait responses covering invalid JSON retries, out-of-range enum rejection, safe discard, prompt-injection fencing, `clarify`/`debate`/reformulation prompts.

#### Wave 2C — `sukurooru-store` (SQLite Persistence & Repositories)
- **Owned Paths:** `crates/sukurooru-store/**`.
- **Deliverables:**
  - SQLite connection pool/handle (`rusqlite` with `bundled` feature), WAL + `foreign_keys = ON`, transactional migration runner implementing the exact schema in Section 3.2.
  - Typed repositories: `SourceRepo` (lifecycle transitions & health), `ArticleRepo` (URL + content-hash dedup, discard memory), `CardRepo`, `RunRepo`, `FeedbackRepo` (idempotent event insert + decayed aggregation query), `WeightRepo` (category/source weights + `user_calibration`), `TtsCacheRepo`, `DeviceRepo` (pairing token atomic consume + device revocation).
- **Exit Gate:** `cargo test -p sukurooru-store` using in-memory & temp-file SQLite testing migrations, dedup constraints, transactional rollback, idempotent feedback ingestion, and single-use pairing token atomicity.

#### Wave 2D — `sukurooru-nlp` (`sudachi.rs` & Vocabulary Matcher — PC ONLY)
- **Owned Paths:** `crates/sukurooru-nlp/**`.
- **Deliverables:**
  - `LanguageAnalyzer` trait (`analyze_text(&self, text: &str, vocab: &VocabSet) -> Result<AnalyzedText>`).
  - `SudachiAnalyzer`: loads external Sudachi system dictionary path from config (returns actionable error if missing; never embeds dictionary), supports split modes `A`/`B`/`C`, extracts surface/reading/lemma/POS, aligns kanji-kana furigana into `Vec<RubySpan>` (so okurigana is never redundantly annotated), flags `is_lexical` using configurable POS exclusion rules from `LanguageProfile`.
  - `VocabLoader`: parses user Anki/CSV/TSV exports with configurable delimiter, column index/name, header toggle, and HTML/bracket-furigana stripping, producing a fast normalized lemma lookup set and exact `unknown_ratio` calculation.
  - `MockJapaneseAnalyzer` fixture helper for zero-dictionary CI unit tests + optional real-Sudachi integration test gated on `SUKUROORU_TEST_SUDACHI_DICT` env var.
- **Exit Gate:** `cargo test -p sukurooru-nlp` covering furigana alignment (e.g., `食べる` → `食[た]べる`), POS exclusion, Anki CSV/TSV parsing variations, and exact `unknown_ratio` math.

#### Wave 2E — `sukurooru-tts` (Batch TTS Engines & Hash Cache — PC ONLY)
- **Owned Paths:** `crates/sukurooru-tts/**`.
- **Deliverables:**
  - `TtsEngine` async trait (`synthesize(&self, req: &TtsRequest) -> Result<AudioBytes>`).
  - `CliTtsEngine`: executes user-configured local binary (e.g., `piper-plus`), safe argument templating (no shell injection via `sh -c`; direct `Command::new` arg array!), stdin text feed, temp output capture, wall-clock timeout.
  - `HttpTtsEngine`: calls OpenAI `/v1/audio/speech`-compatible or custom HTTP endpoint with timeout and auth env header.
  - `CachedTtsService`: computes deterministic SHA-256 cache key `(normalized_text, engine, voice, format)`, consults cache before synthesizing, enforces configurable card selection rules & daily batch cap, and isolates per-card failures cleanly.
- **Exit Gate:** `cargo test -p sukurooru-tts` verifying cache hits (zero duplicate calls), CLI timeout & error isolation, HTTP wiremock success/failure, and batch cap enforcement.

#### Wave 2F — `sukurooru-search` & `sukurooru-plugins` (Discovery Tools & Plugin Runner — PC ONLY)
- **Owned Paths:** `crates/sukurooru-search/**`, `crates/sukurooru-plugins/**`.
- **Deliverables:**
  - `sukurooru-search`:
    - `WebSearchProvider` trait + `SearxngProvider`, `BraveSearchProvider`, and `CustomHttpSearchProvider`.
    - `FeedProber`: RSS/Atom autodiscovery, `feed-rs` parser, URL/SSRF validation, recency check, Japanese script ratio detector (hiragana/katakana/kanji proportion), and sanitized text extraction sample.
  - `sukurooru-plugins`:
    - `plugin.toml` parser & schema validator.
    - `PluginRunner`: isolated subprocess launcher (`stdin` JSON, `stdout` JSON with byte cap, `stderr` structured log capture, sanitized environment with explicit `env_passthrough`, hard timeout with process-group termination, full fault isolation).
- **Exit Gate:** `cargo test -p sukurooru-search -p sukurooru-plugins` including real tiny fixture subprocess scripts testing happy path, hang/timeout kill, non-zero exit, malformed stdout, oversized stdout, and RSS/Atom feed probing fixtures.

---

### Wave 3 — `sukurooru-worker` CLI & Optional Live Bridge (PC ONLY)

- **Mode:** Sequential (or parallel with Wave 4A & 4B).
- **Owned Paths:** `crates/sukurooru-worker/**`.
- **Deliverables:**
  - Full `clap` CLI binary `sukurooru-worker` with subcommands:
    - `run`: end-to-end daily batch orchestrator (pull & ingest feedback → recompute dynamic weights & difficulty calibration → fetch active+trial RSS/Atom feeds with per-feed fault isolation → HTML clean & dedup → AI classify & `raw`/`digest` → NLP analyze & `unknown_ratio` → explore/exploit ranking + quotas → optional cached TTS → invoke plugin hooks → export `batch.json` + update `manifest.json` + retention GC → sync push → record run stats in SQLite).
    - `discover`: runs autonomous AI discovery agent (using `LlmClient` + `WebSearchProvider` + `FeedProber`), applies `candidate → trial` promotion if `autonomous = true` or writes draft proposal file (`discovered_draft.toml`) if manual approval is enabled; also callable automatically from `run` when configured schedule or low-volume/quality triggers fire.
    - `sources`: `list`, `add`, `approve <id>`, `promote <id>`, `throttle <id>`, `retire <id>`, `probe <url>`.
    - `pair`: `create [--bridge] [--qr-png <path>]` (renders terminal ASCII QR + pairing code), `list-devices`, `revoke <device_id>`.
    - `sync`: `push`, `pull-feedback`, `gc`, `status`.
    - `plugins`: `list`, `validate`, `test <name>`.
    - `doctor`: end-to-end environment & config preflight (checks env vars, Sudachi dict path, Anki CSV, LLM endpoint, TTS engine, sync backend, plugins).
    - `serve-bridge`: lightweight `axum` HTTP/TLS-ready local relay exposing `/v1/pair/exchange` and authenticated `/v1/chat/completions` proxy to the user's local LLM (e.g., Ollama/vLLM/llama.cpp on RTX 3090), enforcing per-device revocable bearer tokens and rejecting revoked devices immediately.
  - Sample `systemd` unit + timer templates in `config/systemd/`.
- **Exit Gate:** Full mocked end-to-end `sukurooru-worker` integration tests (zero network, zero real tokens) exercising `run`, `discover`, `sources`, `pair` + `serve-bridge` token exchange/revocation, `sync`, and `doctor`.

---

### Wave 4A — Tauri v2 Thin Rust Backend (`apps/client/src-tauri`)

- **Mode:** Parallel with Wave 3 and Wave 4B.
- **Owned Paths:** `apps/client/src-tauri/**`.
- **Hard Constraint:** Depend **ONLY** on `sukurooru-core`, `sukurooru-sync`, `sukurooru-llm`, Tauri v2 plugins, and minimal client helpers. **NEVER** import any PC worker crate!
- **Deliverables:**
  - Native secure storage abstraction (`SecretStore` trait wrapping desktop keyring + Android Keystore / iOS Keychain via Tauri secure storage).
  - Offline local store in `app_data_dir`: caches `manifest.json`, downloaded `batch.json` files, audio blobs, local card state (`read`, `saved`, `stars`, `like_state`, `difficulty_rating`), and append-only unsynced feedback queue.
  - Typed Tauri IPC Commands:
    - Sync & Data: `sync_now`, `get_sync_status`, `list_batches`, `get_batch(date)`, `get_audio_url(hash)`.
    - Reading & Local State: `mark_card_read`, `toggle_card_saved`, `open_external_url` (validates `http`/`https` strictly before opening OS browser!).
    - Feedback: `submit_feedback(event)` (thematic like/dislike/stars/mute/reduce, **difficulty rating**, and configurable implicit signals → saved locally + queued for sync).
    - Contextual Chat: `start_chat_session`, `send_chat_message` (streaming events for `clarify` / `debate`), `close_debate_with_reformulations`.
    - Pairing & Config: `pair_with_code(payload)`, `complete_dropbox_oauth`, `get_client_settings`, `update_client_settings`, `set_byok_api_key` (writes directly to native secure store, never returned in plaintext).
  - Mobile build configuration (`tauri.conf.json`, Android/iOS capabilities & permissions: camera for QR scan, audio playback, secure storage, network).
- **Exit Gate:** `cargo test -p sukurooru-client`, `cargo clippy -p sukurooru-client -- -D warnings`, and **Invariant I1 `cargo tree` isolation check passes**.

---

### Wave 4B — Frontend Design System, 35mm Primitives & i18n (`apps/client/src`)

- **Mode:** Parallel with Wave 3 and Wave 4A.
- **Owned Paths:** `apps/client/src/design/**`, `apps/client/src/i18n/**`, `apps/client/src/lib/**`.
- **Deliverables:**
  - **Design Tokens (`design/tokens.css`):** Exact warm archival palette from mockups (`--bg-paper: #F7F5F0`, `--bg-elevated: #EFECE6`, `--border-sprocket: #D5D0C6`, `--ink-primary: #1C1B19`, `--ink-muted: #6E6A63`, `--accent-terracotta: #C25E3B`, `--mark-graphite: #5E5A52`), editorial Japanese serif (`Noto Serif JP` / system Mincho fallback) + clean humanist UI sans + monospace numerals.
  - **35mm Filmstrip Components (`design/components/`):**
    - `SprocketRail`: renders subtle rounded-rectangle perforations in vertical (desktop left margin) or horizontal (mobile top & bottom rails) orientations, supporting pointer/touch scrubbing gestures to jump cleanly between frames with one hand.
    - `GreasePencilMark`: organic SVG strokes matching the mockups — soft hand-drawn terracotta circle around frame number (like), diagonal cross (dislike), graphite checkmark (read), subtle star underline, and difficulty pip indicator.
    - `RubyText`: renders precomputed `PrecomputedToken[]` using semantic `<ruby><rb>...<rt>...</rt></ruby>` (never raw HTML!), supporting toggleable furigana, optional unknown-word underline/highlight, and accessible click/tap token inspection. Both horizontal (`yokogaki`) and vertical (`tategaki`, `writing-mode: vertical-rl`) typography verified!
    - `FilmAudioPlayer`: minimalist hairline scrubber matching horizontal desktop (`▶ 00:00 / 02:10` + horizontal track) and vertical mobile (`tategaki` left-edge vertical scrubber rail).
  - **i18n Infrastructure (`src/i18n/`):** `i18next` + `react-i18next` with strongly typed keys and complete `en.json` catalog (and clean hook for loading future `es.json`, `ja.json`, etc.).
  - **Typed IPC Client (`src/lib/ipc.ts`):** TypeScript bindings mirroring every Tauri command in Wave 4A + browser-dev mock adapter so UI unit tests run without a Tauri runtime.
- **Exit Gate:** `npm --prefix apps/client run typecheck && npm --prefix apps/client run test` pass; zero hardcoded UI strings outside `en.json`.

---

### Wave 5 — Full Client Application Features (`apps/client/src/features`)

- **Mode:** Subagents can parallelize across independent feature folders (`feed` + `archive` vs `chat` + `pairing` + `settings`), then integrate in `App.tsx`.
- **Owned Paths:** `apps/client/src/features/**`, `apps/client/src/App.tsx`.
- **Deliverables:**
  - **Adaptive Contact-Sheet Feed (`features/feed/`):**
    - **Desktop View (`yokogaki`, matches [interface_example.webp](./interface_example.webp)):** top bar (`sukurooru` + sync/search/lightbox icons), vertical 35mm contact strip with left sprocket rail & grease-pencil marks, editorial card stream with `#NN · SOURCE · LEVEL · KNOWN% · MODE` header, ruby body, audio scrubber, `clarify`/`debate` buttons, original link (strict validated open), and right-hand contact-sheet index sidebar synced to active scroll frame.
    - **Mobile View (`tategaki`, matches [mobile_example.webp](./mobile_example.webp)):** top bar (`sukurooru` + `furigana ON/OFF` quick toggle), horizontal RTL 35mm filmstrip (`writing-mode: vertical-rl`), top & bottom perforated sprocket tracks with smooth one-handed thumb scrubbing across frames, vertical metadata rail, vertical audio scrubber, vertical `clarify`/`debate` triggers, bottom bar with scroll cue & `feed · search · settings`.
    - **Word Popover (`TokenPopover`):** tap/click any token to inspect reading, lemma, grammatical category (POS), and known/unknown status.
  - **Feedback Controls (`features/feedback/`):**
    - Quick grease-pencil like/dislike, optional 1–5 stars (shown only if enabled in settings), source/category reduce or mute, and **explicit difficulty feedback** (`too_easy` / `just_right` / `too_hard`).
    - Passive implicit signal tracker (dwell timer, link open, audio play, chat open, fast skip) respecting per-signal config toggles.
  - **Lightbox Archive & Search (`features/archive/`):**
    - Visual "mesa de luz" layout stacking historical daily batches as mini contact strips.
    - Multi-facet filtering by date/batch, category, mode (`raw`/`digest`), estimated level, vocabulary familiarity (`unknown_ratio` / known %), saved/unread status, and full-text search across cached batches.
  - **Contextual BYOK Chatbot (`features/chat/`):**
    - Slide-over drawer (desktop) / bottom sheet (mobile) anchored to the active card.
    - Explicit mode switcher (`clarify` tutor vs. `debate` target-language-only partner).
    - Streaming token display, safe plain-text rendering, and on closing a `debate` session, optional display of 1–2 natural reformulations of the user's messages.
  - **One-Step Pairing & Settings (`features/pairing/`, `features/settings/`):**
    - QR scanner / pairing-code entry screen (1-step onboarding) + Dropbox OAuth PKCE flow + optional local bridge connection status.
    - Settings panel covering UI language (`i18n`), reading preferences (furigana, unknown-word highlight, optional orientation override), feedback preferences (stars, implicit signals), chat preferences (`clarify` language, `debate` reformulations), BYOK provider & native secure key entry, and sync status.
- **Exit Gate:** Full Vitest + React Testing Library suite passes across all feature flows (desktop `yokogaki`, mobile `tategaki`, sprocket scrubbing, token popover, thematic + difficulty feedback, lightbox filters, `clarify`/`debate` chat, pairing flow, XSS escaping tests).

---

### Wave 6 — End-to-End Verification, Security Audit & Mobile Build Gate

- **Mode:** Dedicated Verification Subagent (read + test execution, fixing any integration gaps).
- **Verification Matrix (Every Item Must Pass Automated Tests):**

| Requirement Area | Verification Test |
| --- | --- |
| RSS ingestion & SQLite dedup | Duplicate URL & duplicate content-hash skipped; discarded items never re-sent to LLM. |
| AI classification & routing | Short native → `raw` (intact text); long native → `digest` (blocks + original URL); dense/irrelevant → `discarded`. |
| Strict LLM validation & retries | Malformed JSON, invalid level enum, out-of-bounds score trigger bounded retries then safe discard. |
| Prompt injection defense | Malicious article attempting role override stays inside randomized nonce fence; validator catches mutated output. |
| NLP & `unknown_ratio` | Tokenization, furigana ruby spans, POS exclusions, Anki CSV/TSV parsing, exact `unknown_ratio` calculation. |
| Dynamic ranking & difficulty calibration | Exponential decay, neutral smoothing on small $N$, explore/exploit slot split, `too_easy`/`too_hard` shifting target band. |
| Autonomous discovery agent | Mocked `WebSearchProvider` + `FeedProber` finds Japanese RSS, filters non-Japanese/dead feeds, honors `autonomous` vs manual draft mode, lifecycle transitions. |
| Batch TTS cache & fault isolation | Second run hits deterministic hash cache; single TTS failure logs error and publishes card without audio. |
| External plugins | Real fixture plugin receives stdin JSON, returns stdout JSON; hung plugin killed at timeout; malformed/crashing plugin never aborts batch. |
| Incremental sync & bidirectional feedback | Atomic manifest publish; client downloads only delta; offline feedback uploads and updates worker weights idempotently; retention GC removes expired batches & orphaned audio. |
| Pairing & security | Single-use pairing token fails on replay; expired token rejected; revoked device denied on bridge; zero plaintext secrets in QR payload or config files; `javascript:`/`file:` URLs rejected. |
| Client UI & i18n | Desktop `yokogaki` vertical strip & mobile `tategaki` horizontal RTL strip render properly; zero raw HTML injection; all `en` i18n keys resolve. |
| Mobile build isolation | `cargo tree -p sukurooru-client` contains zero `sudachi` / worker-only crates; Android/desktop Cargo target check succeeds. |

- **Exit Gate:** All workspace Rust tests, clippy lints, frontend typecheck/tests, and CI checks green with zero warnings and zero network calls.

---

### Wave 7 — Documentation (`README.md`, Architecture & Plugin Guides) & Release Readiness

- **Mode:** Documentation Subagent.
- **Owned Paths:** `README.md`, `docs/architecture.md`, `docs/plugin-authoring.md`.
- **Deliverables:**
  - Complete **`README.md`** containing:
    - Product overview with embedded visual references ([interface_example.webp](./interface_example.webp), [mobile_example.webp](./mobile_example.webp)).
    - **Quickstart 1 — External API without GPU:** minimal config using an OpenAI-compatible API, LocalDir or Dropbox sync, TTS disabled.
    - **Quickstart 2 — Local GPU Profile (Linux/CachyOS, NVIDIA RTX 3090 24 GB VRAM):** local OpenAI-compatible inference server (e.g. Ollama/vLLM/llama.cpp), local CLI/HTTP TTS (`piper-plus`), `systemd` timer for daily batch + weekly discovery, and optional TLS tunnel/bridge setup.
    - **Extension Guide:** concrete walkthroughs to implement custom `LlmClient`, `TtsEngine`, `LanguageAnalyzer`, `WebSearchProvider`, `SyncBackend`, add a new UI locale (`apps/client/src/i18n/locales/<lang>.json`), add a new target language profile (`config/languages/<lang>.toml` + `config/prompts/<lang>/`), and write an external subprocess plugin.
  - **`docs/architecture.md`:** crate boundary rationale, external object storage separation (Cloudflare R2 / external paths for heavy releases), security threat model.
  - **`docs/plugin-authoring.md`:** full `plugin.toml` reference + sample Python/Shell plugin templates (in docs only — never bundled into core).
- **Exit Gate:** Every CLI command and config key documented in `README.md` matches the implemented binary (`sukurooru-worker --help` and `config/config.example.toml`).

---

## 5. Orchestrator Subagent Delegation Rules

1. **One branch or strictly disjoint paths per parallel subagent:** Never let two subagents edit the same crate or file simultaneously.
2. **Contract-first verification:** After Wave 1, treat `sukurooru-core` public types as frozen; if a Wave 2+ subagent needs a schema change, stop, update `sukurooru-core` centrally, and re-verify dependent crates.
3. **Commit per completed work unit:** Commit cleanly after each wave or independent crate passes its exit gate (code + tests + docs together).
4. **No silent scope cuts:** Every item in [SPEC.md](./SPEC.md) is required for final sign-off; if blocked on an external tool or platform SDK (e.g., Android NDK not installed on the current host), verify the Rust target/dependency graph and document the exact host prerequisite rather than skipping mobile isolation.
5. **Zero live-API test dependency:** All automated tests must run offline with deterministic mocks/fixtures and consume zero tokens.
