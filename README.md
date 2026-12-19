# Antigravity Audit-Core

Global agent ruleset (`AGENTS.md`, modular by OS) and engineering workbench skill (`eng-studio`) for Antigravity.

## Contents

- [`agents/base.md`](./agents/base.md): Shared core ruleset (Sections 0–5: **Audit-Core & Technical Director**) enforcing epistemic frame routing, first-principles validation, confidence scoring (`[CS: X%]`), and tone firewall between chat and formal deliverables.
- [`agents/section6.linux.md`](./agents/section6.linux.md): Section 6 execution protocol for **Linux / macOS / Antigravity Cloud VM** (`uv`, `tectonic`, `ngspice`, `rg`, clean Git PR branches).
- [`agents/section6.windows.md`](./agents/section6.windows.md): Section 6 execution protocol for **Windows local hosts** (worktree isolation, `eza`, `pyright`, `fd`, `ast-grep`, `latexmk`/MiKTeX, `LTspice`).
- [`skills/eng-studio/`](./skills/eng-studio/): Multi-domain engineering workbench skill (`SKILL.md`, `references/cli_recipes.md`, `templates/report.tex`) enforcing Single-Script Truth via `uv`/Python, `state.md` persistence, parallel visual figure auditing, and `tectonic` LaTeX compilation.
- [`skills/optional/agy-delegate/`](./skills/optional/agy-delegate/): **Opt-in** headless delegation add-on (`SKILL.md` + `eng-studio.addon.md`) to offload closed-contract leaf tasks (Level 3 LaTeX assembly/compilation, monolith modularization, unit tests, ETL) to `agy -p` with a personal Gemini API key while keeping the primary agent as architect and visual auditor. Not installed by default; see [`INSTALL.md`](./INSTALL.md).
- [`INSTALL.md`](./INSTALL.md): OS-branched global installation instructions targeting `~/.gemini/` (explicitly preventing local `.antigravity/` VM-only installs), plus opt-in add-on assembly.

## Quick Install

See [`INSTALL.md`](./INSTALL.md) for Windows PowerShell and agent-assisted install instructions.

**Linux / macOS / Antigravity Cloud VM:**
```bash
TMP_DIR="$(mktemp -d)" && \
git clone --depth 1 https://github.com/jeandead/antigravity-audit-core.git "$TMP_DIR" && \
mkdir -p "$HOME/.gemini/skills" && \
if [ -f "$HOME/.gemini/AGENTS.md" ]; then cp "$HOME/.gemini/AGENTS.md" "$HOME/.gemini/AGENTS.md.bak.$(date +%Y%m%d%H%M%S)"; fi && \
cat "$TMP_DIR/agents/base.md" "$TMP_DIR/agents/section6.linux.md" > "$HOME/.gemini/AGENTS.md" && \
rm -rf "$HOME/.gemini/skills/eng-studio" && \
cp -r "$TMP_DIR/skills/eng-studio" "$HOME/.gemini/skills/eng-studio" && \
rm -rf "$TMP_DIR"
```
