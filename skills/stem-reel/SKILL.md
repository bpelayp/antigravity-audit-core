---
name: stem-reel
description: Generates phone-friendly, continuous vertical Manhwa-Scroll HTML study guides on top of eng-studio. Enforces zero-leap operator micro-expansion (explicit Chain/Product/Quotient peeling for braindead scrolling), strict vertical equation cascading (zero horizontal scroll), specialist Ojo Clínico + Regla de Prueba, Light Mode default, KaTeX rendering, and automatic Language/Visual Mode switches.
---
# STEM Manhwa-Scroll Guide (`stem-reel` v2.3)

Domain-agnostic engine for manufacturing **continuous vertical, phone-friendly HTML study guides** (Manhwa/Webtoon scroll UX) designed for **zero-friction, braindead-scrolling pattern recognition**: every exercise exposes **specialist metacognitive heuristics** AND **zero-leap operator micro-expansions** in strict vertical cascade, backed by `eng-studio` verification.

Delegates all symbolic/numerical verification (`SymPy`, `SciPy`, `control`) and domain plots (only when visually needed) to **`eng-studio`**. Always call `lookup_skill("eng-studio")` before entering Phase 2 if not already loaded.

---

## 1. Core Cognitive & UX Invariants (Non-Negotiable)

1. **Continuous Manhwa Scroll (Zero Page Breaks, Light Mode Default):** Deliver a single self-contained `.html` file (`max-width: 460px`, responsive mobile viewport, crisp Light Mode default, KaTeX rendered reliably on `window.addEventListener("load", ...)`).
2. **Strict Vertical Equation Cascade (ZERO Horizontal Scroll on 360px Mobile):**
   - **FORBIDDEN:** Placing 2 partial derivatives or 2 equations side-by-side on the same line (no `\qquad` / `\quad` pairing).
   - **FORBIDDEN:** Chaining multiple `=` transformations horizontally (`A = B = C = D`).
   - **REQUIRED:** Every single equation and every single `=` transformation cascades **vertically downward**, one step per line, so mobile Chrome NEVER renders horizontal scrollbars.
3. **Zero-Leap Operator Micro-Expansion (Braindead Scroll Invariant):**
   - **FORBIDDEN:** Jumping directly from $f$ to the final simplified answer (e.g., jumping from $e^z\cos(xy)$ directly to $-ye^z\operatorname{sen}(xy)$).
   - **REQUIRED:** Whenever applying Chain Rule, Product Rule, Quotient Rule, or Power/Exponential rules, ALWAYS write the explicit intermediate operator cascade downward:
     1. Pull out frozen constant: $c \cdot \frac{\partial}{\partial x}[\text{active}]$
     2. Peel outer layer leaving inner derivative explicit: $\text{outer}'(\text{inner}) \cdot \frac{\partial}{\partial x}(\text{inner})$
     3. Evaluate inner derivative and simplify cleanly.
   - The reader must be able to scroll effortlessly and absorb the exact mechanical pattern without doing mental algebra leaps.
4. **Specialist Metacognitive Heuristics (BAN Procedural Narration):**
   - **FORBIDDEN:** Dry recipe openers (*"Paso 1: deriva X"*, *"Paso 2: sustituye"*).
   - **REQUIRED:** Every exercise follows this 3-layer structure:
     1. **`Ojo Clínico` (Before Step 1):** *Qué miro* (structural cue) $\to$ *Por qué esta ruta* (economic/math reason) $\to$ *Descartado* (tempting trap & why it fails).
     2. **Decision-Driven Micro-Cascade:** Every micro-text above an equation answers *"¿Por qué hago este movimiento y no otro?"*, followed by the zero-leap vertical equations.
     3. **`Regla de Prueba` + `Sanity Check`:** 1-line transferable exam heuristic + quick sign/symmetry/dimension check.
5. **Language Mode Switch (Domain-Aware):**
   - **Modo Ciencias Básicas (`Español Directo`):** Cálculo, Álgebra, EDO, Física básica. Terminología nativa (*numerador, denominador, regla de la cadena, exponente*).
   - **Modo Ingeniería Aplicada (`Spanglish Técnico`):** Control, Circuitos, Electrónica, Señales, Potencia, CS/ML. Conectores en español directo + sustantivos técnicos en inglés sin traducir (`pole`, `zero`, `overshoot`, `steady state`, `open circuit`, `bandwidth`).
6. **Visual Mode Switch (Zero Overengineering):**
   - **Dominio Simbólico / Algebraico:** KaTeX + HTML/CSS nativo (**0 PNGs de Matplotlib**).
   - **Dominio Gráfico** (Control/Bode/LGR, Circuitos, DCL): Inline SVG/Canvas o 300 DPI Matplotlib/Schemdraw auditados vía `eng-studio`.
7. **Single-Script Truth (`eng-studio`):** Every formula, numerical evaluation, and PDE/identity check MUST be verified via `uv run` (`SymPy`/`NumPy`) before writing the HTML. Zero hallucinated algebra.

---

## 2. Execution Workflow

### Step 1 — Scope, Switches & Archetype Map Gate (HARD STOP)
- Infer or confirm: `Topic`, `Language Mode`, `Visual Mode`, `Entra`, `No entra`.
- Present a compact **Archetype Map** table (`Archetype | Trigger Cue | Criterio / Regla | Trampa Descartada`).
- **STOP and wait for user OK** before running scripts or generating HTML.

### Step 2 — Single-Script Verification (`eng-studio`)
- Run ONE Python script (`uv run --with sympy,numpy,...`) to verify 100% of exercises/examples symbolically and numerically (print compact `PASS/FAIL` table).
- Only generate 300 DPI plots if `Visual Mode == Gráfico` (and audit them in parallel via `view_file`).

### Step 3 — Build & Deliver Manhwa-Scroll HTML
- Generate a single self-contained `.html` file (`<topic>_manhwa.html`) with sticky top progress bar, compact Archetype Map index, Light Mode default, strict vertical equation cascade, zero-leap operator micro-expansion, and the 3-layer metacognitive structure.
- Also save as a `UserFacing: true` `.html` artifact so the user can preview it directly.

### Step 4 — Gap-Patch Mode
- If the user returns reporting specific ejercicios/criterios donde se trabó, generate ONLY a compact `patch_01_manhwa.html` focused on those exact failure boundaries and contrast cases.