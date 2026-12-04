### Prasiddha Das Shrestha

**AI Engineering & Systems Builder** (CS @ Knox College, Class of 2029). I investigate where intelligent systems fail, build reproducible harnesses and tools to measure them, and explain what the evidence actually changes.

---

#### Shipped Evidence Portfolio

| Evidence Type | Project | Stack | What It Proves ("So What?") | Live / CI |
| :--- | :--- | :--- | :--- | :--- |
| **Research & Eval** | **[rlhf-mode-collapse-bench](https://github.com/prasiddhadshrestha/rlhf-mode-collapse-bench)** | Python, PyTorch, PEFT, TRL, uv, pytest | Proves surface style metrics can fool automated evals (`Goodhart's Law`): `KV` prompting cut clichés and lifted Flow (`65%`) with `<= 1/50` math loss, yet a `30`-pair blind human check split `50/50` on Naturalness (`FN-06`, `49/49` pytest). | [v0.3.0](https://github.com/prasiddhadshrestha/rlhf-mode-collapse-bench/releases/tag/v0.3.0) · [![CI](https://github.com/prasiddhadshrestha/rlhf-mode-collapse-bench/actions/workflows/ci.yml/badge.svg)](https://github.com/prasiddhadshrestha/rlhf-mode-collapse-bench/actions/workflows/ci.yml) |
| **Deterministic Infra** | **[sieve](https://github.com/prasiddhadshrestha/sieve)** | Python, PyMuPDF, scikit-learn, Pillow, uv, pytest | Catches boilerplate, variable renames (`x^2` vs. `t^2`), and diagram conflicts offline at `22.55 ms/page` for `$0` before an LLM ever touches the PDF (`14/14` pytest, `0` ruff). | [Repo](https://github.com/prasiddhadshrestha/sieve) · [![CI](https://github.com/prasiddhadshrestha/sieve/actions/workflows/ci.yml/badge.svg)](https://github.com/prasiddhadshrestha/sieve/actions/workflows/ci.yml) |
| **Applied Systems** | **[spadio](https://github.com/prasiddhadshrestha/spadio)** | JavaScript, Three.js, WebGL, Web Audio API, WCAG AAA | NASA Space Apps 2026 prototype turning live NASA Earth imagery (`CO2`, night lights, canopy, SST, precipitation) into accessible 2D/3D browser soundscapes (`15` unit tests). | [Live Site](https://prasiddhadshrestha.github.io/spadio/) |
| **Applied Tooling** | **[strata](https://github.com/prasiddhadshrestha/strata)** | Python, Pydantic v2, ReportLab, PyMuPDF, Matplotlib | Compiles one YAML spec into print PDFs, zero-CDN offline timed HTML exams, and stateless mastery triage so assessments stay reproducible (`23/23` pytest). | [Live Runner Demo](https://prasiddhadshrestha.github.io/strata/) · [![CI](https://github.com/prasiddhadshrestha/strata/actions/workflows/ci.yml/badge.svg)](https://github.com/prasiddhadshrestha/strata/actions/workflows/ci.yml) |

---

#### Staged & Upcoming Public Releases

| Project | Target Window | Status & Scope |
| :--- | :--- | :--- |
| **`retail-star-etl`** | Dec 2026 | **Staged locally**: Refactored `128,975`-row Amazon Sales ETL into a normalized PostgreSQL 16 Star Schema (`FACT_SALES` + 5 dimension tables) with Docker Compose and `pytest` FK integrity tests. |
| **`shopify-event-ops`** | Late Dec 2026 | **Staged locally**: 10 event-driven Shopify operations workflows (`WF00` error bus + `continueErrorOutput` fault isolation) on self-hosted Docker Compose (`PostgreSQL 16`, `n8n`, `Caddy 2` auto-TLS) with Python static graph contract validation. |

---

#### Stack & Focus

`Python` · `PyTorch` · `SQL (PostgreSQL)` · `Docker Compose` · `TypeScript` · `PEFT` · `TRL` · `Pydantic` · `Three.js` · `uv` · `pytest` · `GitHub Actions`
