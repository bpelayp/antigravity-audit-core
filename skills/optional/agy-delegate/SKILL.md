---
name: agy-delegate
description: Delegate deterministic, closed-contract leaf tasks (monolith-to-module Python refactors, Level 3 LaTeX report assembly and compilation, unit test suites, ETL scripts, static typing/lint cleanup, and read-only legacy codebase scans) to headless Antigravity CLI (`agy -p`) authenticated via a personal Gemini API key, keeping the primary agent as architect and visual/test auditor. Activate when a frozen specification, `metrics.json`, or validated monolith is ready for mechanical execution.
---
# Headless Delegation Protocol (`agy-delegate`)

Offload token-heavy, deterministic execution to a headless `agy -p` worker (billed to `GEMINI_API_KEY`) while preserving the primary agent's full context and subscription quota for architecture, physics, derivations, and visual/logical auditing.

---

## 1. Eligibility Gate (Strict Pure-Function Filter)

Delegate **ONLY** when all three conditions hold simultaneously:
1. **Frozen Context:** All design decisions, numerical metrics (`metrics.json`, `state.md`), and input artifacts are already written to disk.
2. **Closed Contract:** Explicit `input paths -> output paths` with zero open engineering or architectural questions.
3. **Mechanical Verification:** Output can be audited objectively via `ruff`, `pyright`, `pytest`, `latexmk`/`tectonic`, or visual PDF inspection.

### Eligible Leaf Tasks (99% Parity)
- Modularizing a validated single-file Python monolith (`calc_and_plot.py`) into structured modules + unit tests.
- Generating and compiling Level 3 LaTeX reports (`report.tex` -> `.pdf`) from a frozen Markdown draft, `metrics.json`, and audited figures.
- Writing unit test suites for pure functions with explicit edge cases.
- Building standalone ETL / data-cleaning scripts (`raw CSVs -> normalized table/Parquet`).
- Mechanical code hygiene (strict type hints, docstrings, lint/type-check cleanup).
- Read-only factual codebase scans returning exact `file:line` references.

### Strictly Non-Delegable (Keep in Primary Agent)
- Visual extraction from technical PDFs (papers, datasheets, schematics) during design.
- Mathematical derivations, control/physics modeling, and architectural decisions.
- Coupled multi-file debugging or iterative `calc_and_plot.py` physics/figure generation loops.

---

## 2. Pre-Flight Check (Windows / Linux)

Before invoking the headless worker:
1. Verify `agy` is available on `PATH` and `GEMINI_API_KEY` is exported in the environment.
2. Confirm `~/.gemini/antigravity-cli/settings.json` contains `"modelProvider": "gemini"` (required by `agy` CLI so it uses `GEMINI_API_KEY` instead of the subscription account).
3. If `agy`, `GEMINI_API_KEY`, or `modelProvider` is missing, **abort delegation silently** and execute the task directly in the primary agent.
4. On any doubt regarding CLI flags, run `agy --help` once (never guess flags).

---

## 3. Handoff Contract & Headless Execution

Invoke the worker in non-interactive print mode (`agy -p`) with a compact, self-contained contract referencing file paths on disk:

```bash
agy -p "<Task contract: exact input file paths, target output file paths, formatting/style constraints, and required verification command (ruff/pyright/pytest/latexmk/tectonic). Return only a concise summary of modified files and PASS/FAIL check results.>" --mode accept-edits --output-format text
```

### Handoff Rules
- **Pass paths, never prose dumps:** Point `agy -p` to `state.md`, `metrics.json`, `calc_and_plot.py`, `templates/report.tex`, and figure paths rather than pasting large payloads into the CLI argument.
- **Mandate local verification inside the worker:** Require the worker to run static checks (`ruff`, `pyright`), tests (`pytest -q --tb=short --maxfail=1`), or LaTeX compilation (`latexmk -pdf` on Windows / `tectonic` on Linux) before exiting.
- **Strict tone firewall:** All generated code comments, tables, and `.tex` prose must follow rigorous, objective engineering style (zero slang).

---

## 4. Primary Agent Audit & Max-2 Handoff Circuit Breaker

After `agy -p` returns, the primary agent assumes the **Auditor** role:
1. **Code Deliverables:** Inspect `git diff --stat` and run scoped `pytest -q --tb=short --maxfail=1` plus static analysis (`ruff`/`pyright`).
2. **LaTeX / PDF Deliverables:** Inspect rendered PDF pages via `view_file` to verify float placement, margins, page breaks, figure legibility, and 1:1 numerical parity against `metrics.json`.
3. **Max-2 Handoff Rule:** Issue at most **2** surgical follow-up `agy -p` invocations to fix audit defects. If defects persist after round 2, stop delegating and apply the final patch directly from the primary agent.
