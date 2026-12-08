### Prasiddha Das Shrestha

**AI Engineering & Systems Builder** (CS @ Knox College, Class of 2029, Sophomore Standing). I investigate where intelligent systems fail, build reproducible harnesses and tools to measure them, and explain what the evidence actually changes. 
**Portfolio & Case Studies:** [prasi.dev](https://prasi.dev)

---

#### Shipped Evidence Portfolio

| Evidence Type | Project | Stack | What It Proves ("So What?") | Live / CI |
| :--- | :--- | :--- | :--- | :--- |
| **Quant & Tail Risk** | **[tailbench](https://github.com/prasiddhadshrestha/tailbench)** | Python, NumPy, SciPy, pytest | Evaluates Dixon-Coles vs Pinnacle closing odds across 1,520 Premier League matches, 4-way 99% VaR / Kupiec POF across 2022 rate-shock breaks, and 10,000-rule winner's curse collapse (`25/25` pytest). | [Case Study](https://prasi.dev/notes/tailbench-fat-tails) · [v0.3.0](https://github.com/prasiddhadshrestha/tailbench/releases/tag/v0.3.0) · [![CI](https://github.com/prasiddhadshrestha/tailbench/actions/workflows/ci.yml/badge.svg)](https://github.com/prasiddhadshrestha/tailbench/actions/workflows/ci.yml) |
| **Hardware & Econ** | **[jevons-compute-telemetry](https://github.com/prasiddhadshrestha/jevons-compute-telemetry)** | Python, NVML, PyTorch, bitsandbytes, uv, pytest | Counterbalanced `AB/BA` NVIDIA `L4` GPU telemetry + rebound economics (`600` evals): `4-bit NF4` cut compute Joules `42.75%` at identical accuracy (`46/60`), yet `+29.05%` `batch=1` latency shrank wall-plug savings to `5.73%` (`10/10` pytest). | [Case Study](https://prasi.dev/notes/jevons-wall-plug-gap) · [![CI](https://github.com/prasiddhadshrestha/jevons-compute-telemetry/actions/workflows/ci.yml/badge.svg)](https://github.com/prasiddhadshrestha/jevons-compute-telemetry/actions/workflows/ci.yml) |
| **Research & Eval** | **[rlhf-mode-collapse-bench](https://github.com/prasiddhadshrestha/rlhf-mode-collapse-bench)** | Python, PyTorch, PEFT, TRL, uv, pytest | Proves surface style metrics can fool automated evals (`Goodhart's Law`): `KV` steering cut clichés and lifted Flow (`65%`) with `<= 1/50` math loss, yet a `30`-pair blind human check split `50/50` on Naturalness (`49/49` pytest). | [Case Study](https://prasi.dev/notes/rlhf-goodhart-gap) · [v0.3.0](https://github.com/prasiddhadshrestha/rlhf-mode-collapse-bench/releases/tag/v0.3.0) · [![CI](https://github.com/prasiddhadshrestha/rlhf-mode-collapse-bench/actions/workflows/ci.yml/badge.svg)](https://github.com/prasiddhadshrestha/rlhf-mode-collapse-bench/actions/workflows/ci.yml) |
| **Deterministic Infra** | **[sieve](https://github.com/prasiddhadshrestha/sieve)** | Python, PyMuPDF, scikit-learn, Pillow, uv, pytest | Catches duplicate STEM problems and missing topic coverage offline at `18.87-22.55 ms/page` (`F1 = 1.000` vs `0.286` raw TF-IDF) before an LLM ever touches the PDF (`14/14` pytest, `0` ruff). | [Case Study](https://prasi.dev/notes/sieve-visual-pdf-traps) · [![CI](https://github.com/prasiddhadshrestha/sieve/actions/workflows/ci.yml/badge.svg)](https://github.com/prasiddhadshrestha/sieve/actions/workflows/ci.yml) |
| **Applied Systems** | **[spadio](https://github.com/prasiddhadshrestha/spadio)** | JavaScript, Three.js, WebGL, Web Audio API, WCAG | NASA Space Apps 2026 prototype turning live NASA Earth imagery (`CO2`, night lights, canopy, SST, precipitation) into accessible 2D/3D browser soundscapes (`15` unit tests). | [Live Site](https://prasiddhadshrestha.github.io/spadio/) · [![CI](https://github.com/prasiddhadshrestha/spadio/actions/workflows/ci.yml/badge.svg)](https://github.com/prasiddhadshrestha/spadio/actions/workflows/ci.yml) |
| **Applied Tooling** | **[strata](https://github.com/prasiddhadshrestha/strata)** | Python, Pydantic v2, ReportLab, PyMuPDF, Matplotlib | Compiles one YAML spec into print PDFs, zero-CDN offline timed HTML exams, and stateless mastery triage so assessments stay reproducible (`23/23` pytest). | [Live Runner Demo](https://prasiddhadshrestha.github.io/strata/) · [![CI](https://github.com/prasiddhadshrestha/strata/actions/workflows/ci.yml/badge.svg)](https://github.com/prasiddhadshrestha/strata/actions/workflows/ci.yml) |

---

#### Stack & Focus

`Python` · `Machine Learning` · `PyTorch` · `SQL (PostgreSQL, SQLite)` · `JavaScript` · `Docker Compose` · `PEFT / QLoRA / DPO` · `NumPy / SciPy` · `Pydantic v2` · `Three.js` · `uv` · `pytest` · `GitHub Actions (CI/CD)`
