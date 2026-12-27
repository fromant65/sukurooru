# sukurooru — Product & Technical Specification

> **Single Source of Truth** consolidated from the multi-stage product specifications, visual mockups ([interface_example.webp](./interface_example.webp), [mobile_example.webp](./mobile_example.webp)), and confirmed architectural decisions.
>
> **Documentation Language & i18n:** Repository documentation is written in English (extensible to localized docs under `docs/i18n/<lang>/`). The client application implements full UI internationalization (`i18n`) starting with English (`en`) while keeping UI locale, target reading language (`ja` first), and `clarify` tutor explanation language independently configurable.

---

## 1. Product Overview

**sukurooru** (スクロール) is a production-grade **Rust + Tauri v2** desktop and mobile application that replaces passive social-media scrolling with a **user-controlled daily feed of authentic native Japanese reading material** aligned with the user's real interests.

Existing language-learning tools address reading friction (pop-up dictionaries, tokenization, flashcard creation) but leave **content discovery** unsolved: users whose daily interests live primarily in English or Spanish struggle to train mainstream social algorithms to surface relevant native Japanese content without degrading into generic viral noise.

**Daily Loop:**

1. **PC Batch Worker (CLI):** Runs daily (via `cron` / `systemd timer`) or on demand. Ingests user-selected native Japanese RSS/Atom feeds, filters and classifies articles with AI, summarizes only long articles, runs Japanese morphological analysis (`sudachi.rs`) against the user's known vocabulary, ranks cards using dynamic feedback weights, optionally generates TTS audio, executes external plugins, and publishes an incremental daily batch.
2. **Asynchronous Sync:** Publishes batches, content-addressed audio, and an incremental manifest through a generic sync backend (Dropbox by default; local directory for development/tests) and ingests offline feedback logs back from client devices.
3. **Lightweight Tauri Client (Desktop & Mobile):** Syncs prepared batches for full offline reading, renders a tactile **35mm contact sheet (`コマ送り`)** feed, provides precomputed reading aids (furigana, unknown-word highlighting, word inspection popover), plays cached audio, captures thematic and difficulty feedback, and offers a contextual BYOK AI chatbot (`clarify` and `debate`) per card.

---

## 2. Design Principles (Non-Negotiable)

| Principle | Requirement |
| --- | --- |
| **Production App, Not MVP** | Design and implement every required module to production quality from the start. No placeholder stubs for core features. |
| **Heavy Processing on PC, Thin Client** | AI classification/digesting, morphological analysis, vocabulary matching, dynamic ranking, discovery, plugin execution, and TTS run exclusively in the PC worker. Mobile and desktop clients only consume precomputed bundles and invoke live chat. |
| **Personal-First, Publishable & Hardware-Agnostic** | Reference deployment is Linux (CachyOS) with an NVIDIA RTX 3090 (24 GB VRAM) running local LLM and TTS inference. Every external dependency (LLM, TTS, NLP analyzer, web search, sync storage, plugins) must live behind clean project-owned traits so anyone can run or publish the app without replicating that hardware or network. |
| **Japanese-First, Language-Agnostic Core** | Full end-to-end Japanese support from day one (`sudachi.rs`, furigana, JLPT estimates, `tategaki`/`yokogaki`). Prompts, dictionaries, level scales, POS exclusion rules, and language settings must remain external to core logic to enable future languages without core rewrites. |
| **Config-Driven & Extensible** | Behavior is driven by external configuration files without recompilation, complemented by an isolated external subprocess plugin system. |
| **BYOK (Bring Your Own Key)** | The app never bundles or resells AI models. Users supply their own OpenAI-compatible API endpoint/key or local OpenAI-compatible server. |
| **Strict Mobile Build Isolation** | Android/iOS Tauri builds must **never** include or compile `sudachi.rs`, morphological dictionaries, TTS engines, SQLite worker state, or batch-worker crates. |

---

## 3. System Architecture Overview

```mermaid
flowchart LR
    subgraph PC["PC Batch Worker (CLI / systemd / cron)"]
        RSS["RSS/Atom Feeds"] --> Ingest["Ingest + HTML Clean + Dedup"]
        Search["Web Search Provider"] --> Discover["Autonomous Discovery Agent"]
        Discover --> DB[("SQLite Worker State")]
        Ingest --> DB
        DB --> AI["OpenAI-Compatible LLM\n(Classify + Raw/Digest)"]
        AI --> NLP["LanguageAnalyzer\n(sudachi.rs + External Dict)"]
        Anki["Anki/CSV/TSV Export"] --> NLP
        NLP --> Rank["Dynamic Ranker\n(Explore/Exploit + Decay + Difficulty Fit)"]
        Rank --> TTS["Optional Batch TTS\n(CLI / HTTP + Hash Cache)"]
        TTS --> Plugins["Subprocess Plugins\n(plugin.toml + JSON stdio)"]
        Plugins --> Export["Batch + Manifest Exporter"]
    end

    subgraph Sync["Generic SyncBackend (Dropbox / LocalDir)"]
        Manifest["manifest.json + batches/ + audio/"]
        FeedbackLogs["feedback/{device_id}/*.jsonl"]
    end

    subgraph Client["Tauri v2 Client (Desktop & Mobile — Thin & Offline-First)"]
        UI["React + TS + Vite\n35mm Contact Sheet UI + i18n"]
        LocalCache["Offline Batch & Audio Cache"]
        SecStore["Native Keyring / Keystore / Keychain"]
        Chat["Contextual BYOK Chat\n(clarify / debate)"]
    end

    Export -->|Atomic Push| Manifest
    Manifest -->|Incremental Pull| LocalCache
    UI <--> LocalCache
    UI -->|Offline Feedback Queue| FeedbackLogs
    FeedbackLogs -->|Pull & Ingest| DB
    Chat -->|TLS / Stable Host or External API| LiveLLM["BYOK LLM Endpoint\n(Cloud API or Local Bridge)"]
    SecStore -.-> Chat
    SecStore -.-> LocalCache
```

**Storage Separation:**

- **Heavy Distribution Artifacts** (desktop release binaries, optional large assets): hosted externally (e.g., Cloudflare R2 or user-configured external paths), never committed to Git or bundled into mobile binaries.
- **Daily Operational Sync** (batches, audio blobs, manifest, device feedback logs): handled via `SyncBackend` (Dropbox App Folder by default; local directory for development/tests).

---

## 4. Functional Requirements

### 4.1 Source Ingestion & Internal Worker State (SQLite)

- Ingests configured **RSS/Atom** native Japanese feeds (blogs, technical portals, culture/gaming sites, communities).
- Strips HTML boilerplate and extracts clean readable plain text.
- Uses **SQLite** strictly as internal worker state for:
  - URL canonicalization and content-hash deduplication.
  - Pipeline run history and diagnostics.
  - Processed articles/cards registry.
  - Persisted discarded items (preventing redundant re-evaluation and token spend).
  - Source lifecycle state, dynamic weights, TTS cache index, ingested feedback deduplication, and paired device registry.

### 4.2 AI Classification, Reading Modes, User Feedback & Dynamic Ranking

#### Classification & Reading Modes

Every new native Japanese article is evaluated via an OpenAI-compatible LLM for:

- **Relevance:** alignment with user's configured interest profile and excluded topics.
- **Cognitive Load:** whether it is light enough to read directly, suited for digest condensation, or too dense/long and should be discarded.
- **Estimated Difficulty Level:** target-language scale label (for Japanese, JLPT estimates `N5`–`N1`).

Native Japanese sources **only** (never translated from English/Spanish). Output cards use two modes:

| Mode | Trigger | Output |
| --- | --- | --- |
| **`raw`** | Short, direct native texts | Clean, intact native Japanese text preserving natural phrasing. |
| **`digest`** | Long native articles | AI-condensed into brief, comfortable reading blocks that preserve key original vocabulary/expressions and retain the original article URL. |

#### User Feedback (Thematic + Difficulty + Implicit Signals)

The client provides lightweight, configurable feedback mechanisms:

- **Explicit Thematic Feedback:** quick **like** / **dislike**, **reduce or mute source/category**, and optional **1–5 star** rating.
- **Explicit Difficulty Feedback:** quick calibration signal indicating whether the text was **too easy**, **just right**, or **too hard** relative to the user's current level.
- **Configurable Implicit Signals:** dwell/reading time, opening the original URL, audio playback completion, opening contextual chat, and fast skip (individually toggleable and weighted in config).
- **Offline-First Sync:** feedback is persisted locally on the client and synced back to the worker through `SyncBackend`, working seamlessly when the device is offline or the PC is powered off.

#### Dynamic Ranking Engine

- Worker computes **dynamic source and category weights** from initial configured preferences (desired and excluded categories), explicit thematic feedback, and implicit signals.
- Uses **exponential time decay** and **Bayesian neutral-prior smoothing** so small sample sizes never cause extreme swings.
- Uses **explicit difficulty feedback** alongside `unknown_ratio` to calibrate and score how well each candidate fits the user's comprehensible-input target band.
- Daily selection enforces a configurable **exploitation vs. exploration** ratio (reserving exploration slots for `trial` sources and under-sampled topics), per-source daily caps, and optional category quotas.

### 4.3 Autonomous Source Discovery (AI Agent + `discover` Command)

- An AI agent equipped with **web search tools** behind a generic `WebSearchProvider` interface discovers new native Japanese RSS/Atom feeds based on configured categories, positively rated examples, discarded items, and current source health.
- Triggered either **on schedule** (e.g., weekly or automatically when daily feed volume/quality falls below configurable thresholds) or **manually** via `sukurooru-worker discover`.
- Validates each candidate for: valid `http`/`https` URL, reachable valid RSS/Atom feed, recent publishing activity, predominantly native Japanese text, and extractable body content.
- **Configurable Source Lifecycle:**
  - `candidate`: discovered and awaiting validation/approval.
  - `trial`: active within a capped share of the daily exploration budget.
  - `active`: promoted upon positive engagement/feedback thresholds.
  - `throttled` / `retired`: automatically downgraded or paused on sustained poor feedback or inactivity.
- **Autonomy Gate:** configurable toggle between automatic `candidate → trial` promotion (autonomous mode) and manual user approval (writes draft candidates without altering active sources).

### 4.4 Linguistic Analysis (`sudachi.rs`) & Vocabulary (`unknown_ratio`)

- Integrates **`sudachi.rs`** behind a generic `LanguageAnalyzer` trait, loading the morphological dictionary from an **external filesystem path** (never embedded in binaries or Git).
- Precomputes token metadata per text block for the client:
  - `surface`: exact text as rendered in the sentence.
  - `reading`: phonetic kana reading (plus kanji-to-kana ruby alignment for accurate furigana).
  - `lemma`: dictionary base form.
  - `pos`: grammatical part-of-speech tags.
  - `is_lexical`: whether included in vocabulary ratio calculation (excluding configurable POS categories such as punctuation, numerals, particles, symbols).
  - `known`: boolean matched against the user's known-vocabulary export.
- Cross-references extracted lemmas against a user-supplied **Anki/CSV/TSV** export (configurable delimiter, column index/name, header handling, HTML/furigana stripping).
- Computes **`unknown_ratio`** (`unknown_lexical_tokens / total_lexical_tokens`, plus `known_percentage = round((1 - unknown_ratio) * 100)`) to filter, rank, and display comprehensible-input fit.

### 4.5 Optional Batch Text-to-Speech (TTS)

- Toggleable via configuration; runs on selected daily cards up to a configurable cap and selection policy (e.g., top-ranked, `raw` only, or max character length).
- Implements a generic `TtsEngine` trait with two backends:
  1. **Local CLI command** (e.g., `piper-plus` or compatible local binary with argument templating and timeout).
  2. **HTTP endpoint** (OpenAI `/v1/audio/speech`-compatible or configurable HTTP TTS server).
- **Deterministic Content-Hash Cache:** keyed on hash of normalized text + engine + voice + format to prevent duplicate synthesis.
- **Per-Item Fault Tolerance:** if synthesis fails for one card, log the error and publish the card cleanly without audio.

### 4.6 One-Step Pairing, Persistent Connections & Bidirectional Sync

- **One-Step Pairing UX:** linking a desktop or mobile client requires a single action — **scanning a QR code** or **entering a short pairing code** — with zero manual technical editing.
- **Persistent, Auto-Renewing, Revocable Credentials:** credentials live exclusively in the platform's native secure storage (OS keyring on Linux/macOS/Windows, Keystore on Android, Keychain on iOS), renew automatically, and can be **revoked per device**.
- **Short-Lived Single-Use Pairing Tokens:** pairing codes/QRs are short-lived and single-use. **Plaintext API keys or master secrets must never be placed in a reusable or unprotected QR code.**
- **Zero Dependency on Volatile LAN DHCP IPs:**
  - Routine daily batch, audio, and feedback synchronization is fully asynchronous via `SyncBackend` (**Dropbox** App Folder with PKCE OAuth2 by default; **LocalDir** for dev/tests), requiring neither PC uptime nor LAN IP discovery.
  - Optional direct live connections to a local GPU/worker server (e.g., for local LLM contextual chat) accept configurable stable endpoints (encrypted domain/tunnel, private VPN address, or local hostname) without coupling core code to any specific network vendor.
  - All off-machine pairing and server traffic must be encrypted (TLS).
- **Incremental Manifest & Retention:** transfers only new/changed batches and uncached audio blobs, and runs configurable retention/garbage collection for expired batches and orphaned audio.

### 4.7 Tauri v2 Client (Desktop & Mobile) & Visual Interface

#### Visual Identity: 35mm Contact Sheet (`コマ送り`)

Reference mockups: [interface_example.webp](./interface_example.webp) and [mobile_example.webp](./mobile_example.webp).

- **Palette & Aesthetic:** Warm archival paper background (`#F7F5F0`), tinted active surface (`#EFECE6`), muted warm sprocket/divider tone (`#D5D0C6`), charcoal sumi ink (`#1C1B19`), terracotta/vermilion accent (`#C25E3B`) for frame numbers, metadata, and grease-pencil circles, and graphite (`#5E5A52`) for checkmarks.
- **Platform-Native Reading Orientation (exact match to mockups):**
  - **Desktop (PC) — Horizontal text (`横書き` / `yokogaki`) on a vertical 35mm filmstrip** ([interface_example.webp](./interface_example.webp)):
    - Top bar: centered `sukurooru` wordmark; right-aligned sync, search, and lightbox/archive triggers.
    - Left margin: vertical perforated filmstrip rail with sideways terracotta frame numbers (`14`, `15`, ...) and grease-pencil annotations.
    - Center reading pane: card metadata (`#14 · NOTE · N3 · 93% · 原文` / `要約`), editorial serif heading, body text with ruby furigana above kanji, minimalist inline audio scrubber (`▶ 00:00 / 02:10`), `解説` (clarify) & `議論` (debate) action triggers, and subtle thematic + difficulty feedback controls.
    - Right sidebar: contact-sheet index listing all frames in the active strip (`#14 ...`, `#15 ...`) for instant jump.
  - **Mobile — Vertical Japanese text (`縦書き` / `tategaki`, `writing-mode: vertical-rl`) on a horizontal RTL 35mm filmstrip** ([mobile_example.webp](./mobile_example.webp)):
    - Top bar: `sukurooru` wordmark on the left, quick `ふりがな ON/OFF` toggle on the right.
    - Top & bottom margins: horizontal perforated filmstrip rails enabling effortless **one-handed thumb scrubbing** along the sprocket track to jump frames.
    - Main viewport: frames advance right-to-left (`← スクロール (SCROLL)`), vertical metadata on the right margin of each frame, vertical serif title and body with vertical ruby furigana to the right of kanji, vertical audio scrubber rail on the left edge of the frame, vertical `解説` / `議論` actions, and bottom navigation (`feed · search · settings` via i18n).
  - *(Optional settings override may allow power users to switch orientation manually, while defaulting strictly to desktop=`yokogaki` vertical strip and mobile=`tategaki` horizontal RTL strip.)*
- **Grease-Pencil Feedback Metaphor:**
  - Like → hand-drawn terracotta circle around the frame number/sprocket.
  - Dislike → diagonal grease-pencil cross mark.
  - Read → subtle graphite checkmark on the sprocket.
  - Optional 1–5 star rating, source/category reduce or mute, and difficulty calibration (`too_easy` / `just_right` / `too_hard`) accessible cleanly from the frame margin/drawer without cluttering reading typography.
- **Lightbox Archive ("Mesa de luz"):**
  - Displays historical daily batches as stacked filmstrips on a lightbox surface, with filters by date, category, mode (`raw`/`digest`), estimated level, and vocabulary familiarity (`unknown_ratio` / known %).
- **Precomputed Reading Aids:**
  - Toggleable furigana (`<ruby>`).
  - Optional highlighting of unknown lexical tokens.
  - Tap/click popover on any token showing surface, reading, lemma, grammatical category (POS), and known/unknown status.
- **Internationalization (`i18n`):**
  - All UI chrome strings externalized into typed locale bundles, starting with **English (`en`)** and architected so additional UI languages (`es`, `ja`, etc.) drop in cleanly without code changes.

### 4.8 Contextual BYOK Chatbot per Card

Each card opens a contextual chat seeded with that card's text and metadata, with two explicit modes:

| Mode | Role | Language & Behavior |
| --- | --- | --- |
| **`clarify`** (`解説`) | Reading tutor | Answers targeted questions on grammar, idioms, cultural context, and nuance in the user's configured explanation language (configurable, e.g., English or Spanish). |
| **`debate`** (`議論`) | Conversation partner | Discusses the article topic strictly in the target language (Japanese default) **without interrupting to correct user errors**. Upon closing the session, optionally generates **1–2 natural reformulations** of what the user wrote (configurable on/off). |

### 4.9 External Subprocess Plugin System

- Extends the worker without modifying core Rust code or requiring any specific plugin language.
- Each plugin resides in a subdirectory of the configured plugins folder with a declarative **`plugin.toml`** manifest.
- Executed as an **isolated subprocess**: JSON request on `stdin`, JSON response on `stdout`, diagnostic logs on `stderr`, enforced wall-clock timeout and output-size limit.
- Fault-isolated: plugin timeout, non-zero exit, or malformed JSON is logged and never aborts the batch or corrupts SQLite.

---

## 5. Configurability Matrix

All areas below must be configurable externally without recompiling:

| Area | Parameters |
| --- | --- |
| **Sources & Curation** | RSS/Atom feed list, categories, desired & excluded categories, source base weights, daily card limits, per-source caps, cognitive-load/interest criteria, optional category/type quotas. |
| **Discovery & Ranking** | Web search provider & credentials env var, autonomous vs. manual approval (`candidate → trial`), discovery schedule & low-volume/quality triggers, exploration/exploitation ratio, explicit vs. implicit signal weights (including toggling stars/passive signals), time-decay half-life, neutral smoothing prior, difficulty feedback adaptation rate, source throttle/retire thresholds. |
| **AI & Prompts** | OpenAI-compatible base URL & API key env var, independent model selection per task (`classify`, `digest`, `discover`, `clarify`, `debate`), timeouts, retry counts, external editable prompt templates directory. |
| **Linguistic Analysis** | External language profile (`languages/ja.toml`), external Sudachi dictionary path, split mode (`A`/`B`/`C`), POS exclusion rules for `unknown_ratio`, Anki/CSV/TSV path, delimiter, columns, header/HTML stripping, target `unknown_ratio` band. |
| **TTS Audio** | Enable/disable flag, backend (`cli` or `http`), command template or endpoint URL, voice/format, card selection rules, max cards per batch, per-item timeout, cache directory. |
| **Sync & Retention** | Sync backend (`dropbox` or `local_dir`), target path/folder, retention days, orphaned audio GC policy, optional live-bridge stable endpoint & TLS config. |
| **Client, UI & Chat** | UI i18n locale (`en` initially), furigana default visibility, unknown-word highlight toggle, default archive filters, `clarify` explanation language, `debate` end-of-session reformulation toggle & count (1–2), reading orientation override. |
| **Plugins** | Plugins root directory, enabled plugin allowlist, default & per-plugin timeouts, max stdout bytes. |

---

## 6. Security, Validation & Resilience

1. **XSS & Sanitization:** Treat all RSS, HTML, and LLM text as untrusted data. Sanitize/strip HTML in the worker; never inject raw HTML in the client (render strictly via escaped text nodes and typed React `<ruby>` components).
2. **URL Validation & SSRF Defense:** Permit only `http` and `https` schemes for feed ingestion, discovery probes, and client external link opening. Block private/loopback/link-local targets during remote feed fetching unless explicitly allowlisted for local dev.
3. **Prompt Injection Defense:** Wrap all untrusted article text inside randomized per-request boundary delimiters in LLM messages, instructing the model to treat delimited blocks strictly as inert passive data.
4. **Secret Management:** Worker resolves API keys and tokens solely via environment variables (referenced by name in TOML). Tauri client stores keys/tokens solely in native OS secure storage (Keyring/Keystore/Keychain). Zero plaintext secrets in config files, Git, or reusable/unprotected QR codes.
5. **Pairing Security:** Single-use, short-lived pairing tokens (TTL <= 10 min), per-device revocable credentials, encrypted transport (TLS) for any off-machine pairing or bridge traffic.
6. **Strict LLM Output Validation:** Validate schema, types, enums, and numeric ranges before storing or exporting. Apply bounded retries with validation error feedback; safely discard and record items that remain invalid.
7. **Fault Isolation:** Errors in a single RSS feed, single TTS synthesis, or single plugin execution are logged and isolated without aborting the daily batch or leaving SQLite in an inconsistent state.

---

## 7. Explicit Out of Scope

The following are intentionally excluded and must **not** be implemented:

- Translating or rewriting English/Spanish articles into Japanese (native Japanese sources only).
- Built-in SRS engine, direct Anki mining in core, or concrete third-party plugins bundled inside core.
- Standalone PWA web app, Telegram integration, or hard Tailscale dependency.
- SaaS backend, user accounts, hosted authentication servers, billing, or multi-tenancy.
- Scrapers for closed social networks (X, Reddit, Instagram) or Android UI interception (`AccessibilityService`, MITM proxies).
- Embedded AI weights, TTS models, or morphological dictionaries inside Git or release binaries.

---

## 8. Verification & Documentation Requirements

- **Zero-Network, Zero-Token Automated Test Suite:** Mocked tests covering ingestion & deduplication, AI classification & `raw`/`digest` routing, LLM invalid-output retries & discards, linguistic analysis & `unknown_ratio` with fixtures, TTS caching & fault tolerance, dynamic ranking (decay, smoothing, explore/exploit, difficulty calibration), autonomous discovery lifecycle, 1-step pairing security & revocation, plugin timeouts/isolation, security validators, incremental sync + bidirectional feedback, and mobile dependency isolation.
- **Required `README.md` Guides:**
  - **Quickstart 1 — External API without GPU:** minimal setup using an OpenAI-compatible cloud API with no local GPU or TTS.
  - **Quickstart 2 — Local GPU Profile (Linux/CachyOS, RTX 3090 24 GB):** local OpenAI-compatible inference server + scheduled batch TTS (`systemd timer` / `cron`).
  - **Extension Guide:** step-by-step instructions to swap providers (LLM, TTS, `LanguageAnalyzer`, `WebSearchProvider`, `SyncBackend`), add new UI i18n locales, add new target languages, and author external plugins.
