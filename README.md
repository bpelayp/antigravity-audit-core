# Antigravity Audit-Core

Global agent ruleset (`AGENTS.md`) and engineering workbench skill (`eng-studio`) for Antigravity.

## Contents

- [`AGENTS.md`](./AGENTS.md): Global ruleset (**Audit-Core & Technical Director**) enforcing epistemic frame routing, first-principles validation, confidence scoring (`[CS: X%]`), tone firewall between chat and formal deliverables, and token-frugal Linux VM execution.
- [`skills/eng-studio/`](./skills/eng-studio/): Multi-domain engineering workbench skill (`SKILL.md`, `references/cli_recipes.md`, `templates/report.tex`) enforcing Single-Script Truth via `uv`/Python, `state.md` persistence, parallel visual figure auditing, and `tectonic` LaTeX compilation.
- [`INSTALL.md`](./INSTALL.md): Global installation instructions targeting `~/.gemini/` (explicitly preventing local `.antigravity/` VM-only installs).

## Quick Install

See [`INSTALL.md`](./INSTALL.md) for full instructions (Linux, macOS, Windows, and agent-assisted installs).

```bash
TMP_DIR="$(mktemp -d)" && \
git clone --depth 1 https://github.com/jeandead/antigravity-audit-core.git "$TMP_DIR" && \
mkdir -p "$HOME/.gemini/skills" && \
if [ -f "$HOME/.gemini/AGENTS.md" ]; then cp "$HOME/.gemini/AGENTS.md" "$HOME/.gemini/AGENTS.md.bak.$(date +%Y%m%d%H%M%S)"; fi && \
cp "$TMP_DIR/AGENTS.md" "$HOME/.gemini/AGENTS.md" && \
rm -rf "$HOME/.gemini/skills/eng-studio" && \
cp -r "$TMP_DIR/skills/eng-studio" "$HOME/.gemini/skills/eng-studio" && \
rm -rf "$TMP_DIR"
```
