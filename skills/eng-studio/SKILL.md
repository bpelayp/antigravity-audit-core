---
name: eng-studio
description: Engineering workbench for practical mechanical, electrical, control, and software design. Enforces Single-Script Truth via uv/Python, state persistence for long sequential tasks, parallel visual auditing of figures, Python-First GUI delivery (Simulink/CAD), and tectonic LaTeX reports with minimal token overhead.
---
# Engineering Studio (`eng-studio`)

High-density execution protocol for multi-domain engineering analysis, simulations, technical drawings, schematics, and LaTeX reports. Designed for maximum output-per-token on sequential workflows.

---

## 1. Core Invariants (Non-Negotiable)

1. **State Persistence (`state.md`):** For tasks spanning >2 turns or involving multiple subsystems, maintain a compact `state.md` (max 60 lines) storing: **frozen parameters, design constraints, verified metrics, BOM, and open decisions**. Read `state.md` first on every continuation instead of re-deriving from chat history.
2. **Single-Script Truth (`calc_and_plot.py`):** Never calculate numbers in prose and hardcode them separately into plots or tables. Write **one** Python script executed via `uv run --with ...` that:
   - Computes all geometry, physics, or dynamic metrics.
   - Prints a compact verification table to `stdout` (metric pass/fail check).
   - Exports all required figures at **300 DPI** (`.png`) or vector (`.pdf`/`.svg`) in a single execution.
   - Guarantees **1:1 numerical parity** across text, tables, and diagrams.
3. **Metric Gate Before Plotting:** If a computed metric violates a physical/design constraint (e.g., negative freeboard, phase margin $< 45^\circ$, thermal overload), fix the model before generating final plots or LaTeX.
4. **Parallel Visual Audit:** After generating figures, inspect **all generated `.png` files in a single parallel turn** using `view_file`. Check strictly for: clipped borders, overlapping labels/callouts, unreadable dimensions, or missing units. Fix layout defects before compiling PDF or delivering.
5. **Python First, GUI Delivery:** Never generate brittle GUI files blindly (Simulink `.slx`, CAD 3D binaries, KiCad schematics). Solve and validate 100% in Python first, then deliver either:
   - Direct plots/drawings/PDFs, OR
   - A surgical **Blueprint** (exact blocks/dimensions, variable names—never hardcoded numbers, explicit connections) + an automation/parameter script (e.g., `setup_and_run.m`, `.cir` netlist).

---

## 2. Tool Routing Matrix (Linux Remote VM)

Select the minimum viable tool for the deliverable. Fetch [references/cli_recipes.md](./references/cli_recipes.md) via `get_skill_resources` only when an exact CLI flag or snippet is needed.

| Domain / Artifact | Primary Tool (`uv` / CLI) | Output & Audit Path |
| :--- | :--- | :--- |
| **Quantitative plots & 2D engineering drawings** (sections, top/side views, dimension arrows, callouts) | `uv run --with numpy,scipy,matplotlib,sympy` | 300 DPI `.png` $\to$ parallel `view_file` |
| **Control & dynamic systems** (TF, state-space, Bode, Nyquist, LQR, $t_r, M_p, t_s, e_{ss}$) | `uv run --with control,scipy,matplotlib` | Metric stdout check + 300 DPI `.png` (+ `.m` script if Simulink) |
| **Electrical schematics & circuit simulation** | `uv run --with schemdraw` + `ngspice -b` | `.png` schematic + batch netlist check $\to$ `view_file` |
| **Software / architecture / flowcharts** | **Mermaid** (Markdown/chat) or **`d2`** (PDF figures) | Inline Mermaid in `.md`; `d2` `.png` $\to$ `view_file` for `.tex` |
| **Interactive calculators / live plots in chat** | Built-in `generative_ui` skill (HTML/SVG/JS) | Self-contained `.html` artifact |
| **Formal PDF report / workshop manual** | **`tectonic`** + [templates/report.tex](./templates/report.tex) | `.pdf` compiled on-the-fly $\to$ `view_file` final pages |

---

## 3. Execution Pipeline

### Phase 0: Scope & State Initialization
- Classify deliverable level:
  - **Level 1 (Quick calculation / qualitative trade-off):** Answer directly; run a 1-line `uv run` check only if math is involved. No files.
  - **Level 2 (Technical spec / Markdown + figures):** Create/update `state.md`, run `calc_and_plot.py`, audit figures, deliver Markdown artifact.
  - **Level 3 (Formal PDF / fabrication manual):** Execute Level 2 + instantiate [templates/report.tex](./templates/report.tex) + compile with `tectonic`.
- For qualitative + practical field engineering (e.g., fabrication, field operations), anchor decisions to **materials available, failure modes, ergonomics/safety, and BOM**—do not invent unnecessary equations.

### Phase 1: Single-Script Verification & Rendering
- Write `calc_and_plot.py` in `<Artifact Directory>/scratch/` (or `.eng_tmp/` inside a repo).
- Static check before run: `ruff check <script> --fix`.
- Execute via `uv run --with <exact-deps> python3 <script>`.
- Enforce **Max-2 Circuit Breaker**: if a script or compilation fails twice consecutively, stop and diagnose root cause instead of looping.

### Phase 2: Visual Audit & Delivery
- Call `view_file` on all generated figures in **one parallel turn**.
- If compiling Level 3 PDF:
  1. Fetch [templates/report.tex](./templates/report.tex) via `get_skill_resources`.
  2. Populate sections, tables (`booktabs`), and `\includegraphics` paths (forward slashes).
  3. Compile with `tectonic <file>.tex` (install binary on-demand if missing; see `references/cli_recipes.md`).
  4. Visually spot-check the compiled PDF via `view_file` to verify page breaks, floats, and figure legibility.

---

## 4. Workspace Hygiene & Tone Firewall
- **Deliverables** (`.md`, `.tex`, `.pdf`, code comments, figure labels): Strictly objective, rigorous engineering Spanish/English per user language. Zero slang.
- **Directory discipline:** Keep scripts and intermediate build files in `<Artifact Directory>/scratch/` (or `.eng_tmp/`). Only clean deliverables (`state.md`, figures, final `.md`/`.pdf`) go into the target output directory.