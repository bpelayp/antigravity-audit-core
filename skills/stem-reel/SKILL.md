---
name: stem-reel
description: Generates domain-agnostic, phone-friendly vertical STEM problem-reel PDFs on top of eng-studio for reconstructive pattern recognition and active prediction (ADHD-friendly, zero-maintenance, Spanglish technical contract, locked Cue/Reveal/Mutation/Mixed-Retrieval frames, and targeted gap-patch micro-reels). Use whenever the user wants to learn, drill, deconstruct exam archetypes, build a study reel PDF, or patch broken predictions for any STEM topic (control, circuits, electromagnetics, signals, power systems, physics, mechanics, thermodynamics, math, algorithms).
---
# STEM Problem Reel (`stem-reel`)

Domain-agnostic engine for manufacturing **vertical, phone-friendly STEM problem-reel PDFs** designed for **reconstructive, prediction-driven pattern recognition** under zero maintenance.

Delegates all symbolic/numerical math, 300 DPI plotting, parallel visual auditing, `state.md` tracking, and `tectonic` LaTeX compilation to **`eng-studio`**. Always call `lookup_skill("eng-studio")` before entering Phase 2 (Script & Render) if not already loaded.

---

## 1. Core Cognitive & Structural Invariants (Non-Negotiable)

1. **One Idea / One Decision Per Page:** Never put 2 decisions on one page. *Split diagnostic:* if a page requires algebra to be understood, 2 decisions were packed onto it — split it.
2. **Hard Anti-Cheat Page Breaks:** The answer/reveal NEVER shares a page with the prediction prompt. Page break = forced pause; scroll = reveal.
3. **Visual First, Algebra Last & Minimal:** Diagrams carry the state and movement. Formulas appear only AFTER the user already expects the movement.
4. **Pixel-Locked Before/After Diagrams:** Every Cue/Reveal and Mutation Cue/Reveal figure pair MUST use identical `figsize`, `xlim`, `ylim`, aspect ratio, ticks, and margins (`bbox_inches=None`, fixed `subplots_adjust`). The eye must see ONLY what moved. See [references/reel_plot_spec.md](./references/reel_plot_spec.md).
5. **Template Lock:** Never alter archetype page order or reveal slot names (`Cue:`, `Movement:`, `Rejected:`, `Sanity check:`). Zero cognitive load spent decoding layout.
6. **Rejected Alternative Mandatory:** Every Reveal explicitly names what competing method/movement was rejected and WHY.
7. **Qualitative Sanity Check First:** Train catching physically/mathematically impossible answers before numbers.
8. **Short Lines & Linear Flow Only:** Max 3 lines per text block. Strictly linear consumption — zero cross-references ("ver pág. X"), zero optional branches.
9. **Finite Visible Progress Footer:** Every page displays progress (e.g., `Archetype 2 de 5  |  Página 14 de 49`).
10. **Zero Maintenance / Zero Storage / No Socratic Loops:** Never ask the user to take notes, maintain Anki/Obsidian, do paper exercises while reading, choose what to study next, or keep a summary. Do not act as an interactive chat tutor during consumption.
11. **Spanglish Technical Contract (Explicit Override):** Unlike formal `eng-studio` reports, `stem-reel` PDFs strictly follow [references/language_contract.md](./references/language_contract.md) — direct informal Spanish connectors + untranslated English technical nouns, zero textbook verbosity, zero motivational fluff.

---

## 2. Locked Document Architecture

Build the PDF with [templates/reel.tex](./templates/reel.tex) (vertical phone page `110mm x 185mm`, sans-serif, `RaggedRight`).

### Part 1 — Archetype Map (Exactly 1 Page)
- 4 to 6 archetypes covering ~80–90% of exam variants.
- Each card contains ONLY: **Archetype Name** + **Trigger Cue** + **Mini Thumbnail**. Nothing else.

### Part 2 — Archetype Loop (Repeat Exact 7-Page Sequence for Archetype $i = 1 \dots N$)
1. **CUE PAGE:** Problem/diagram in initial state ONLY + 1 prediction question in a box. Stop.
2. **REVEAL PAGE:** Identical-scale diagram AFTER movement + fixed 4-slot reveal (max 3 short lines per slot):
   - `Cue:`
   - `Movement:`
   - `Rejected:`
   - `Sanity check:`
3. **WHY PAGE:** The exact expert exam question that triggers this step + qualitative sanity check heuristic. Zero derivation. Minimal formula only if needed after movement is expected.
4. **MUTATION CUE PAGE:** Same archetype, ONE single parameter/condition changed (explicitly flagged) + prediction question. Stop.
5. **MUTATION REVEAL PAGE:** Identical-scale diagram after mutated movement + exact same 4-slot reveal (`Cue / Movement / Rejected / Sanity check`).
6. **RECOGNITION CUE PAGE:** 3 mini-cues interleaved with prior archetypes (for Archetype 1: 2 disguised variants of Archetype 1 + 1 contrast trap from the Map). Prompt: name ONLY the archetype + first movement. Stop.
7. **RECOGNITION REVEAL PAGE:** Answers for all 3 mini-cues (Archetype + first movement + discriminator).

### Part 3 — Final Mixed Retrieval (20 Pages: 10 Cue + 10 Reveal Alternating)
- 10 disguised/mutated cues spanning all archetypes, **one cue per page**.
- Prompt: predict ONLY the **first 2 movements** (no full solutions).
- Each Cue page is immediately followed by its dedicated single Reveal page (`Archetype + Cue:`, `Move 1:`, `Move 2:`, `Rejected trap:`).

---

## 3. Mandatory 6-Step Execution Workflow

Follow this sequence strictly. Never skip Step 1's approval gate.

### Step 1 — Scope & Archetype Map Gate (HARD STOP)
- Required scope inputs: `Topic`, `Ramo / estilo de prueba`, `Entra`, `No entra` (+ optional course-local term exceptions such as `LGR`, `Thévenin`). If any are missing, ask ONLY for those in a compact 4-bullet list. Never ask how the user learns.
- **Do NOT follow textbook chapter order.** Reconstruct the domain from **exam problem cues and expert decision chains** (classification cue $\to$ trigger question $\to$ dependency order $\to$ rejected paths $\to$ physical/math sanity bounds).
- Present **ONLY** the proposed **Archetype Map** in a compact table: `Archetype | Trigger Cue | Decision Trained | Primary Rejected Trap`.
- **STOP and wait for user OK or scope correction** before writing any script or compiling any PDF.

### Step 2 — Single-Script Truth & Visual Audit (via `eng-studio`)
1. Initialize/update `state.md` in the working/artifact scratch folder storing: `Scope`, `Approved Archetype Map`, `Course Term Exceptions`, and an empty `Session Error Log` table.
2. Fetch [references/language_contract.md](./references/language_contract.md) and [references/reel_plot_spec.md](./references/reel_plot_spec.md) via `get_skill_resources`.
3. Write ONE Python script (`build_reel_assets.py`) executed via `uv run --with <exact-deps>` (`numpy,scipy,matplotlib,sympy` + domain libs like `control`, `schemdraw` as needed) that:
   - Computes and verifies every symbolic/numerical example, mutation, and sanity bound (prints compact PASS/FAIL table to stdout).
   - Exports all Map thumbnails + all pixel-locked Cue/Reveal/Mutation/Mixed figures at 300 DPI.
4. Run `ruff check build_reel_assets.py --fix`, execute via `uv run`, and inspect generated `.png` pairs in **one parallel turn** via `view_file` (confirming identical axes/framing between Before & After, high legibility, zero clipped labels).

### Step 3 — Compile & Visually Audit PDF Reel
1. Fetch [templates/reel.tex](./templates/reel.tex) via `get_skill_resources`.
2. Populate all pages using the template's locked page macros (`\CuePage`, `\RevealPage`, `\WhyPage`, `\MutationCuePage`, `\MutationRevealPage`, `\RecognitionCuePage`, `\RecognitionRevealPage`, `\MixedCuePage`, `\MixedRevealPage`).
3. Compile via `tectonic` (install on-demand per `eng-studio` `cli_recipes.md` if absent).
4. Spot-check rendered PDF pages via `view_file` to verify:
   - Zero pages with 2 decisions or overflow spilling onto blank/orphan pages.
   - Zero reveal text leaking onto a cue page.
   - Footer `Página P de T` resolved cleanly.
   - Spanglish contract respected (zero banned textbook translations, max 3 lines/block).
5. Deliver the PDF cleanly without textbook explanations or follow-up chat quizzes.

### Step 4 — Silent Linear Consumption
- The user consumes the PDF offline on phone/laptop. Do not prompt for notes, reflections, or interactive Socratic loops.

### Step 5 — Gap-Patch Mode & Session Error Log
When the user returns reporting specific broken predictions (e.g., *"en mutation de archetype 2 predije X y no"* or *"no supe distinguir método A vs B"*):
1. **NEVER regenerate the full PDF.**
2. Update `Session Error Log` in `state.md`:
   `| # | Cue / Disguise | Broken Prediction | Correct Movement & Discriminator | Passed 2x? |`
3. Generate ONLY a compact **Patch Reel PDF** (`patch_01.pdf`, `patch_02.pdf`, ...) containing:
   - Disguised framings of the exact failed cue(s),
   - Single-variable mutations around the failure boundary,
   - Side-by-side contrast cues (Archetype A vs Archetype B),
   using the exact same `\CuePage` / `\RevealPage` macros and `Gap Patch` progress footer, until the user nails each gap **twice**.

### Step 6 — Closure (Zero Storage)
- Once the user classifies archetypes from cues, predicts the first 2 movements on mixed retrieval, and clears Error Log items 2x, declare the topic **closed**.
- **Do NOT generate a summary, cheatsheet, or archive note.** The pattern library lives in the user's head, not in storage.
