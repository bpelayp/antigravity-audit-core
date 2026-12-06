# Installation Guide — Antigravity Audit-Core & `eng-studio`

This guide installs `AGENTS.md` and the `eng-studio` skill **globally** in `~/.gemini/` so they persist across all sessions and workspaces.

> [!IMPORTANT]
> **Global Path Requirement (`~/.gemini/` vs `.antigravity/`):**
> Always install into the user's home directory at **`~/.gemini/`**:
> - `~/.gemini/AGENTS.md`
> - `~/.gemini/skills/eng-studio/`
>
> **Do NOT install into `./.antigravity/` or a workspace-local directory.** On Antigravity Online (cloud VMs), placing rules or skills inside `.antigravity/` scopes them locally to a single VM/workspace instead of making them globally available across sessions.

---

## Option 1: One-Line Global Install (Linux / macOS / Antigravity Online VM)

Run the following command in your terminal. If `~/.gemini/AGENTS.md` already exists, a timestamped backup is created automatically before overwriting.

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

---

## Option 2: Global Install on Windows (PowerShell)

```powershell
$tmp = Join-Path $env:TEMP ("antigravity-audit-core-" + [guid]::NewGuid().ToString("N"))
git clone --depth 1 https://github.com/jeandead/antigravity-audit-core.git $tmp
New-Item -ItemType Directory -Force -Path "$HOME\.gemini\skills" | Out-Null

if (Test-Path "$HOME\.gemini\AGENTS.md") {
    $ts = Get-Date -Format "yyyyMMddHHmmss"
    Copy-Item "$HOME\.gemini\AGENTS.md" "$HOME\.gemini\AGENTS.md.bak.$ts"
}

Copy-Item "$tmp\AGENTS.md" "$HOME\.gemini\AGENTS.md" -Force
if (Test-Path "$HOME\.gemini\skills\eng-studio") {
    Remove-Item "$HOME\.gemini\skills\eng-studio" -Recurse -Force
}
Copy-Item "$tmp\skills\eng-studio" "$HOME\.gemini\skills\eng-studio" -Recurse -Force
Remove-Item $tmp -Recurse -Force
```

---

## Option 3: Agent-Assisted Install (Antigravity Online / IDE)

If you are asking an Antigravity agent to install this repository for you, paste this instruction:

> Install `https://github.com/jeandead/antigravity-audit-core` following `INSTALL.md`. You MUST install `AGENTS.md` to `~/.gemini/AGENTS.md` and `skills/eng-studio` to `~/.gemini/skills/eng-studio` (global user scope). Do NOT install into `.antigravity/` or the current workspace directory. Verify the installed files afterwards.

### Instructions for Automated Agents

If you are an AI agent executing this file:
1. Resolve `$HOME` and target strictly `$HOME/.gemini/` (never `./.antigravity/` or `./.gemini/`).
2. Back up any existing `$HOME/.gemini/AGENTS.md` before replacing it.
3. Copy `AGENTS.md` to `$HOME/.gemini/AGENTS.md`.
4. Copy `skills/eng-studio/` (including `SKILL.md`, `references/`, and `templates/`) to `$HOME/.gemini/skills/eng-studio/`.
5. Run the verification check below and confirm all files exist.

---

## Verification

Confirm that the global files are in place:

```bash
ls -la "$HOME/.gemini/AGENTS.md" "$HOME/.gemini/skills/eng-studio/SKILL.md" \
  "$HOME/.gemini/skills/eng-studio/references/cli_recipes.md" \
  "$HOME/.gemini/skills/eng-studio/templates/report.tex"
```

Expected result: all 4 files exist under `$HOME/.gemini/`.

---

## Updating

Re-run Option 1 (Linux/macOS/VM) or Option 2 (Windows). Your previous `AGENTS.md` will be backed up automatically.

## Uninstall

```bash
rm -f "$HOME/.gemini/AGENTS.md"
rm -rf "$HOME/.gemini/skills/eng-studio"
```
