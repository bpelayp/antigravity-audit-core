
---

## 5. Optional Headless Delegation Hook (`agy-delegate`)

When the `agy-delegate` add-on is installed, split heavy mechanical delivery from core engineering reasoning:
- **Keep in Primary Agent (Phases 0–2a):** All PDF visual extraction, derivations, `state.md`, `calc_and_plot.py` verification, `metrics.json` export, Markdown verdict, and parallel visual auditing of generated `.png` figures.
- **Delegate via `agy-delegate` (Phase 2b — Frozen Handoff):** Once calculations and figures are **frozen and passing**, call `lookup_skill("agy-delegate")` to offload:
  1. **Level 3 LaTeX Delivery:** Populating `templates/report.tex` from the frozen Markdown draft, `metrics.json`, and audited figures, then compiling (`latexmk -pdf` on Windows / `tectonic` on Linux).
  2. **Monolith Modularization:** Refactoring a validated `calc_and_plot.py` into clean Python modules with `ruff`, `pyright`, and `pytest` verification.
- **Primary Agent Audit Role:** After `agy -p` completes, inspect the compiled PDF via `view_file` (floats, legibility, numerical parity against `metrics.json`) and verify code diffs/tests, enforcing the **Max-2 Handoff** breaker. If `agy` CLI or `GEMINI_API_KEY` pre-flight fails, fall back seamlessly to standard single-agent Phase 2 execution.
