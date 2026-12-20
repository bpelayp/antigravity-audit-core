# Antigravity Audit-Core

Global agent ruleset (`AGENTS.md`, modular by OS) and engineering workbench skill (`eng-studio`) for Antigravity.

## Contents

- [`agents/base.md`](./agents/base.md): Shared core ruleset (Sections 0–5: **Audit-Core & Technical Director**) enforcing epistemic frame routing, first-principles validation, confidence scoring (`[CS: X%]`), and tone firewall between chat and formal deliverables.
- [`agents/section6.linux.md`](./agents/section6.linux.md): Section 6 execution protocol for **Linux / macOS / Antigravity Cloud VM** (`uv`, `tectonic`, `ngspice`, `rg`, clean Git PR branches).
- [`agents/section6.windows.md`](./agents/section6.windows.md): Section 6 execution protocol for **Windows local hosts** (worktree isolation, `eza`, `pyright`, `fd`, `ast-grep`, `latexmk`/MiKTeX, `LTspice`).
- [`skills/eng-studio/`](./skills/eng-studio/): Multi-domain engineering workbench skill (`SKILL.md`, `references/cli_recipes.md`, `templates/report.tex`) enforcing Single-Script Truth via `uv`/Python, `state.md` persistence, parallel visual figure auditing, and `tectonic` LaTeX compilation.
- [`skills/optional/agy-delegate/`](./skills/optional/agy-delegate/): **Opt-in** headless delegation add-on (`SKILL.md` + `eng-studio.addon.md`) to offload closed-contract leaf tasks (Level 3 LaTeX assembly/compilation, monolith modularization, unit tests, ETL) to `agy -p` with a personal Gemini API key while keeping the primary agent as architect and visual auditor. Not installed by default; see [`INSTALL.md`](./INSTALL.md).
- [`INSTALL.md`](./INSTALL.md): OS-branched global installation instructions with auto-detection of `~/.gemini/config/` (Antigravity Desktop) vs `~/.gemini/` (Cloud VM / legacy), clean UTF-8 PowerShell assembly, and opt-in add-on wiring.

## Quick Install

See [`INSTALL.md`](./INSTALL.md) for Windows PowerShell and agent-assisted install instructions.

**Linux / macOS / Antigravity Cloud VM:**
```bash
AGY_ROOT="$HOME/.gemini" && \
if [ -d "$HOME/.gemini/config" ]; then AGY_ROOT="$HOME/.gemini/config"; fi && \
TMP_DIR="$(mktemp -d)" && \
git clone --depth 1 https://github.com/jeandead/antigravity-audit-core.git "$TMP_DIR" && \
mkdir -p "$AGY_ROOT/skills" && \
if [ -f "$AGY_ROOT/AGENTS.md" ]; then cp "$AGY_ROOT/AGENTS.md" "$AGY_ROOT/AGENTS.md.bak.$(date +%Y%m%d%H%M%S)"; fi && \
cat "$TMP_DIR/agents/base.md" "$TMP_DIR/agents/section6.linux.md" > "$AGY_ROOT/AGENTS.md" && \
rm -rf "$AGY_ROOT/skills/eng-studio" && \
cp -r "$TMP_DIR/skills/eng-studio" "$AGY_ROOT/skills/eng-studio" && \
rm -rf "$TMP_DIR"
```
