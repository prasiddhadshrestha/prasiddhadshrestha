### Prasiddha Das Shrestha

CS at Knox College (Class of 2029). Building empirical LLM evaluation harnesses, deterministic Python/TypeScript developer tooling, and data-driven web systems.

---

#### Shipped Systems

| Project | Stack | What It Does | Live / CI |
| :--- | :--- | :--- | :--- |
| **[rlhf-mode-collapse-bench](https://github.com/prasiddhadshrestha/rlhf-mode-collapse-bench)** | Python, PyTorch, Transformers, PEFT, TRL, uv, pytest | Empirical stylometry harness across `Qwen3-4B`, `Qwen3-8B`, and `Mistral-7B` quantifying RLHF entropy collapse (`-33.2%`), `DPO-286` reasoning/repetition failures (`FN-04`, `FN-05`), and a `v0.3.0` Stage 5 blind human eval exposing a Goodhart split (`65%` Flow vs. `50%` Naturalness, `49/49` pytest). | [main](https://github.com/prasiddhadshrestha/rlhf-mode-collapse-bench) · [![CI](https://github.com/prasiddhadshrestha/rlhf-mode-collapse-bench/actions/workflows/ci.yml/badge.svg)](https://github.com/prasiddhadshrestha/rlhf-mode-collapse-bench/actions/workflows/ci.yml) |
| **[sieve](https://github.com/prasiddhadshrestha/sieve)** | Python, PyMuPDF, scikit-learn, Pillow, uv, pytest | Deterministic zero-LLM STEM PDF duplicate & gap detector combining boilerplate pruning, Unicode math alpha-renaming, TF-IDF cosine similarity, and 64-bit Pillow `dHash` vector-diagram guards (`14/14` pytest, `0` ruff). | [Repo](https://github.com/prasiddhadshrestha/sieve) · [![CI](https://github.com/prasiddhadshrestha/sieve/actions/workflows/ci.yml/badge.svg)](https://github.com/prasiddhadshrestha/sieve/actions/workflows/ci.yml) |
| **[spadio](https://github.com/prasiddhadshrestha/spadio)** | JavaScript, Three.js, WebGL, Web Audio API, WCAG AAA | NASA Space Apps 2026 browser prototype (Team Smooth Butter) mapping NASA Earth imagery (CO2, night lights, canopy, SST, precipitation) to live Web Audio sound across 2D and 3D globe views with spoken narration, keyboard controls, and `15` unit tests. | [Live Site](https://prasiddhadshrestha.github.io/spadio/) |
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
