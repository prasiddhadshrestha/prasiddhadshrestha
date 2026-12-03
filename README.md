### Prasiddha Das Shrestha

CS at Knox College (Class of 2029). Building empirical LLM evaluation harnesses, deterministic Python/TypeScript developer tooling, and data-driven web systems.

---

#### Shipped Systems

| Project | Stack | What It Does | Live / CI |
| :--- | :--- | :--- | :--- |
| **[rlhf-mode-collapse-bench](https://github.com/prasiddhadshrestha/rlhf-mode-collapse-bench)** | Python, PyTorch, Transformers, PEFT, TRL, uv, pytest | Empirical stylometry harness and `Qwen3-4B` benchmark quantifying RLHF entropy collapse (`-33.2%` entropy, `+76.3%` perplexity) and running a 3-seed `v0.2.0` Memory Ladder on pre-Nov-2022 `CC-BY-4.0` prose + `50`-item `GSM8K` (`KV` context prompting cut clichés `63.1%` at `96%` `GSM8K-50`, `41/41` pytest). | [v0.2.0](https://github.com/prasiddhadshrestha/rlhf-mode-collapse-bench/releases/tag/v0.2.0) · [![CI](https://github.com/prasiddhadshrestha/rlhf-mode-collapse-bench/actions/workflows/ci.yml/badge.svg)](https://github.com/prasiddhadshrestha/rlhf-mode-collapse-bench/actions/workflows/ci.yml) |
| **[sieve](https://github.com/prasiddhadshrestha/sieve)** | Python, PyMuPDF, scikit-learn, Pillow, uv, pytest | Deterministic zero-LLM STEM PDF duplicate & gap detector combining boilerplate pruning, Unicode math alpha-renaming, TF-IDF cosine similarity, and 64-bit Pillow `dHash` vector-diagram guards (`14/14` pytest, `0` ruff). | [Repo](https://github.com/prasiddhadshrestha/sieve) · [![CI](https://github.com/prasiddhadshrestha/sieve/actions/workflows/ci.yml/badge.svg)](https://github.com/prasiddhadshrestha/sieve/actions/workflows/ci.yml) |
| **[spadio](https://github.com/prasiddhadshrestha/spadio)** | JavaScript, Three.js, WebGL, W3C Web Audio API, WCAG AAA | NASA Space Apps 2026 interactive app transforming 11 official NASA SVS/EIC satellite datasets (IMERG precipitation, DYAMOND CO2, Black Marble, GEDI canopy) into deterministic 48-band Web Audio DSP sonifications and a 3D Live Earth Digital Twin (`15` unit tests). | [Live Site](https://prasiddhadshrestha.github.io/spadio/) |
| **[strata](https://github.com/prasiddhadshrestha/strata)** | Python, Pydantic v2, ReportLab, PyMuPDF, Matplotlib | Declarative YAML assessment compiler outputting 1/2-column print PDFs, zero-CDN offline HTML timed runners (Web Audio chimes + JSON export), and stateless mastery-streak triage (`23/23` pytest). | [Live Runner Demo](https://prasiddhadshrestha.github.io/strata/) · [![CI](https://github.com/prasiddhadshrestha/strata/actions/workflows/ci.yml/badge.svg)](https://github.com/prasiddhadshrestha/strata/actions/workflows/ci.yml) |

---

#### Staged & Upcoming Public Releases

| Project | Target Window | Status & Scope |
| :--- | :--- | :--- |
| **`retail-star-etl`** | Dec 2026 | **Staged locally**: Refactored `128,975`-row Amazon Sales ETL into a normalized PostgreSQL 16 Star Schema (`FACT_SALES` + 5 dimension tables) with Docker Compose and `pytest` FK integrity tests. |
| **`shopify-event-ops`** | Late Dec 2026 | **Staged locally**: 10 event-driven Shopify operations workflows (`WF00` error bus + `continueErrorOutput` fault isolation) on self-hosted Docker Compose (`PostgreSQL 16`, `n8n`, `Caddy 2` auto-TLS) with Python static graph contract validation. |

---

#### Stack & Focus

`Python` · `PyTorch` · `SQL (PostgreSQL)` · `Docker Compose` · `TypeScript` · `PEFT` · `TRL` · `Pydantic` · `Three.js` · `uv` · `pytest` · `GitHub Actions`
