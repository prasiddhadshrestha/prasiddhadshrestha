### Prasiddha Das Shrestha

CS @ Knox '29. I build evals and measure where AI systems break. **Portfolio & Case Studies:** [prasi.dev](https://prasi.dev)

*Built late Nov to Dec 2026, after planning it through the fall term.*

---

#### Selected Projects

| Area | Project | Takeaway | Links |
| :--- | :--- | :--- | :--- |
| **LLM Evaluation** | **[rlhf-mode-collapse-bench](https://github.com/prasiddhadshrestha/rlhf-mode-collapse-bench)** | Reinforcement learning (GRPO, v0.4.1, preregistered): after catching format-sensitive reward gaming, removing format from reward and score beat one coin-flip control by +11.5 pts on GSM8K-500 and +14.2 pts on GSM-Symbolic across 3 seeds. Earlier work: prompt steering cut AI clichés 75.6%, but a blind rater (me, 30 pairs) went 10 vs. 12 with 8 ties (11 vs. 11 post-fix). | [Notes](https://prasi.dev/notes) · [v0.4.1](https://github.com/prasiddhadshrestha/rlhf-mode-collapse-bench/releases/tag/v0.4.1) · [![CI](https://github.com/prasiddhadshrestha/rlhf-mode-collapse-bench/actions/workflows/ci.yml/badge.svg)](https://github.com/prasiddhadshrestha/rlhf-mode-collapse-bench/actions/workflows/ci.yml) |
| **Inference Systems** | **[jevons-compute-telemetry](https://github.com/prasiddhadshrestha/jevons-compute-telemetry)** | AWQ-Marlin in vLLM cut GPU-board energy per correct GSM8K answer by 59-63% vs. BF16 on an L4 (2.6-2.9x faster at the same 72 W; 33/40 vs. 35-36/40 correct, n=40). | [Note](https://prasi.dev/notes/jevons-gpu-board-gap) · [v0.3.0](https://github.com/prasiddhadshrestha/jevons-compute-telemetry/releases/tag/v0.3.0) · [![CI](https://github.com/prasiddhadshrestha/jevons-compute-telemetry/actions/workflows/ci.yml/badge.svg)](https://github.com/prasiddhadshrestha/jevons-compute-telemetry/actions/workflows/ci.yml) |
| **Agent Verification** | **[agent-compliance-bench](https://github.com/prasiddhadshrestha/agent-compliance-bench)** | Checks an AI coding agent's "done, tests pass" against its own tool log, and flags claims the log doesn't back (31/31 regression fixtures; not yet scored on real transcripts). | [v0.4.3](https://github.com/prasiddhadshrestha/agent-compliance-bench/releases/tag/v0.4.3) · [![CI](https://github.com/prasiddhadshrestha/agent-compliance-bench/actions/workflows/ci.yml/badge.svg)](https://github.com/prasiddhadshrestha/agent-compliance-bench/actions/workflows/ci.yml) |
| **Quant & Tail Risk** | **[tailbench](https://github.com/prasiddhadshrestha/tailbench)** | Tested textbook models against 1,520 Premier League matches and ETF returns from 2015 to 2026: closing odds beat my goal model in every season, and a 2022 rate shock broke both Normal VaR and the stock-bond hedge. | [Note](https://prasi.dev/notes/tailbench-fat-tails) · [v0.3.0](https://github.com/prasiddhadshrestha/tailbench/releases/tag/v0.3.0) · [![CI](https://github.com/prasiddhadshrestha/tailbench/actions/workflows/ci.yml/badge.svg)](https://github.com/prasiddhadshrestha/tailbench/actions/workflows/ci.yml) |
| **Deterministic Infra** | **[sieve](https://github.com/prasiddhadshrestha/sieve)** | Plain text matchers merge math problems with identical words even when the plotted graph differs. Alpha-renaming plus a visual veto caught every trap on a 6-PDF synthetic suite without an LLM. | [Note](https://prasi.dev/notes/sieve-visual-pdf-traps) · [v0.1.0](https://github.com/prasiddhadshrestha/sieve/releases/tag/v0.1.0) · [![CI](https://github.com/prasiddhadshrestha/sieve/actions/workflows/ci.yml/badge.svg)](https://github.com/prasiddhadshrestha/sieve/actions/workflows/ci.yml) |
| **Applied Systems** | **[spadio](https://github.com/prasiddhadshrestha/spadio)** | NASA Space Apps prototype that turns bundled NASA Earth imagery into sound in the browser in real time (my Web Audio synthesizer paired with a teammate's Three.js globe). | [Live Site](https://prasiddhadshrestha.github.io/spadio/) · [![CI](https://github.com/prasiddhadshrestha/spadio/actions/workflows/ci.yml/badge.svg)](https://github.com/prasiddhadshrestha/spadio/actions/workflows/ci.yml) |
| **Video Diffusion** | **[video-gen-lab](https://github.com/prasiddhadshrestha/video-gen-lab)** | Fine-tuned Wan 2.1 on 12 car clips and got a backwards-driving Porsche; rewriting captions to name camera direction gave forward-driving cars on the same seed without changing a single training frame. | [Live Videos](https://prasi.dev/projects#videogen) · [![CI](https://github.com/prasiddhadshrestha/video-gen-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/prasiddhadshrestha/video-gen-lab/actions/workflows/ci.yml) |

---

#### Stack

Python, PyTorch, Reinforcement Learning (GRPO), TRL, vLLM, Diffusers / LoRA, NumPy / SciPy, PEFT / QLoRA / DPO, JavaScript, Web Audio API, PyMuPDF, FFmpeg, uv, pytest, GitHub Actions

**Contact:** Open to Summer 2027 SWE / ML / Eval / Quant internships (F-1 CPT), undergraduate research, and open-source collabs · [Let's Connect](https://prasi.dev/about#connect) · [LinkedIn](https://www.linkedin.com/in/prasiddha-das-shrestha) · prasiddhadshrestha@gmail.com
