# Installation Guide — Antigravity Audit-Core & `eng-studio`

This guide installs `AGENTS.md` (assembled for your operating system) and the `eng-studio` skill **globally** so they persist across all sessions and workspaces.

> [!IMPORTANT]
> **Global Path Requirement (`~/.gemini/config/` vs `~/.gemini/` vs `.antigravity/`):**
> Antigravity Desktop (v2 migrated global config) discovers global rules and skills in **`~/.gemini/config/`**, while Antigravity Online VMs and legacy setups use **`~/.gemini/`**:
> - `<AGY_ROOT>/AGENTS.md`
> - `<AGY_ROOT>/skills/eng-studio/`
>
> All scripts below auto-detect `<AGY_ROOT>`: if `~/.gemini/config` exists, they target **`~/.gemini/config`**; otherwise they fall back to **`~/.gemini`**.
>
> **Do NOT install into `./.antigravity/` or a workspace-local directory.** Placing global rules or skills inside `.antigravity/` scopes them locally to a single VM/workspace instead of making them globally available across sessions.

---

## OS Branching Logic (Section 6 Assembly)

`AGENTS.md` is composed dynamically at install time from a single shared core plus an OS-specific Section 6:

| Target OS / Environment | Assembled Files | Resulting File |
| :--- | :--- | :--- |
| **Linux / macOS / Antigravity Cloud VM** | `agents/base.md` + `agents/section6.linux.md` | `$AGY_ROOT/AGENTS.md` (`~/.gemini/config/` if present, else `~/.gemini/`) |
| **Windows (Local Host)** | `agents/base.md` + `agents/section6.windows.md` | `$agyRoot\AGENTS.md` (`$HOME\.gemini\config\` if present, else `$HOME\.gemini\`) |

---

## Branch A: Linux / macOS / Antigravity Online VM (Bash)

Run the following command in your terminal. It auto-detects `$AGY_ROOT` (`~/.gemini/config` if present, otherwise `~/.gemini`) and backs up any existing `AGENTS.md` with a timestamp before overwriting.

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

---

## Branch B: Windows Local Host (PowerShell)

Run the following script in PowerShell (compatible with both Windows PowerShell 5.1 and PowerShell 7+). It auto-detects `$agyRoot` (`$HOME\.gemini\config` if present, otherwise `$HOME\.gemini`), backs up any existing `AGENTS.md`, and assembles the Windows-specific Section 6 (`Worktree Isolation`, `eza`, `pyright`, `fd`, `ast-grep`, `latexmk`/MiKTeX, `LTspice`) in clean UTF-8 without BOM (avoiding PowerShell 5.1 ANSI mojibake):

```powershell
$agyRoot = if (Test-Path "$HOME\.gemini\config") { "$HOME\.gemini\config" } else { "$HOME\.gemini" }
$tmp = Join-Path $env:TEMP ("antigravity-audit-core-" + [guid]::NewGuid().ToString("N"))
git clone --depth 1 https://github.com/jeandead/antigravity-audit-core.git $tmp
New-Item -ItemType Directory -Force -Path "$agyRoot\skills" | Out-Null

if (Test-Path "$agyRoot\AGENTS.md") {
    $ts = Get-Date -Format "yyyyMMddHHmmss"
    Copy-Item "$agyRoot\AGENTS.md" "$agyRoot\AGENTS.md.bak.$ts"
}

$utf8NoBom = New-Object System.Text.UTF8Encoding($false)
$assembled = ([System.IO.File]::ReadAllText("$tmp\agents\base.md", $utf8NoBom) -replace "`r`n", "`n") +
             ([System.IO.File]::ReadAllText("$tmp\agents\section6.windows.md", $utf8NoBom) -replace "`r`n", "`n")
[System.IO.File]::WriteAllText("$agyRoot\AGENTS.md", $assembled, $utf8NoBom)

if (Test-Path "$agyRoot\skills\eng-studio") {
    Remove-Item "$agyRoot\skills\eng-studio" -Recurse -Force
}
Copy-Item "$tmp\skills\eng-studio" "$agyRoot\skills\eng-studio" -Recurse -Force
Remove-Item $tmp -Recurse -Force
```

---

## Agent-Assisted Install (Antigravity Online / Desktop)

If you are asking an Antigravity agent to install this repository in a first prompt, paste:

> Install `https://github.com/jeandead/antigravity-audit-core` following `INSTALL.md`. Detect the current OS and global config root (`~/.gemini/config/` if it exists, otherwise `~/.gemini/`), assemble `agents/base.md` + the matching `agents/section6.<os>.md` into `<AGY_ROOT>/AGENTS.md` (clean UTF-8 without BOM), and install `skills/eng-studio` into `<AGY_ROOT>/skills/eng-studio`. Do NOT install into `.antigravity/` or the current workspace directory. Verify all installed files afterwards.

### Instructions for Automated Agents

If you are an AI agent executing this file:
1. Resolve `$HOME` and detect the global root: use `$HOME/.gemini/config` if it exists (Antigravity Desktop default), otherwise fall back to `$HOME/.gemini` (Cloud VM / legacy). Never install into `./.antigravity/` or `./.gemini/`.
2. Detect the host OS:
   - **Linux / macOS / Cloud VM:** execute **Branch A** (`agents/base.md` + `agents/section6.linux.md`).
   - **Windows:** execute **Branch B** (`agents/base.md` + `agents/section6.windows.md`) using explicit UTF-8 without BOM (`System.Text.UTF8Encoding($false)` — never unencoded `Get-Content` in PowerShell 5.1).
3. Back up any existing `<AGY_ROOT>/AGENTS.md` before replacing it.
4. Copy `skills/eng-studio/` (including `SKILL.md`, `references/`, and `templates/`) to `<AGY_ROOT>/skills/eng-studio/`.
5. **Do NOT install `skills/optional/*` by default.** Only install optional add-ons when the user explicitly requests them.
6. Run the verification check below and confirm all files exist, have clean UTF-8 encoding, and contain the expected Section 6 header.

---

## Optional Add-On: Headless Delegation (`agy-delegate`)

> [!NOTE]
> **Opt-In Only:** Default installs (**Branch A** / **Branch B**) do **not** install `agy-delegate` and leave `eng-studio` strictly single-agent. Install this add-on only if you have a personal Gemini API key configured for `agy` CLI and want deterministic Phase 2 handoffs (Level 3 LaTeX compilation and Python monolith modularization) while keeping your primary agent as architect and visual/test auditor.

### Assembly Logic (Idempotent Hook Injection)

Mirroring the OS assembly pattern of `AGENTS.md`, enabling `agy-delegate`:
1. Installs `<AGY_ROOT>/skills/agy-delegate/SKILL.md`.
2. Re-assembles `<AGY_ROOT>/skills/eng-studio/SKILL.md` cleanly from `skills/eng-studio/SKILL.md` + `skills/optional/agy-delegate/eng-studio.addon.md` (appending Section 5 without duplicating lines on re-runs).

### Prerequisite: `agy` CLI BYOK Configuration

Configure `agy` CLI to authenticate with your personal Google AI Studio key instead of drawing from your subscription quota:
1. Add `{ "modelProvider": "gemini" }` to `~/.gemini/antigravity-cli/settings.json`.
2. Export `GEMINI_API_KEY` in your shell environment (`export GEMINI_API_KEY="your-key"` on Linux/macOS, or `setx GEMINI_API_KEY "your-key"` in Windows PowerShell).

### Opt-In Install: Linux / macOS / VM (Bash)

```bash
AGY_ROOT="$HOME/.gemini" && \
if [ -d "$HOME/.gemini/config" ]; then AGY_ROOT="$HOME/.gemini/config"; fi && \
TMP_DIR="$(mktemp -d)" && \
git clone --depth 1 https://github.com/jeandead/antigravity-audit-core.git "$TMP_DIR" && \
mkdir -p "$AGY_ROOT/skills/agy-delegate" && \
cp "$TMP_DIR/skills/optional/agy-delegate/SKILL.md" "$AGY_ROOT/skills/agy-delegate/SKILL.md" && \
if [ ! -d "$AGY_ROOT/skills/eng-studio" ]; then cp -r "$TMP_DIR/skills/eng-studio" "$AGY_ROOT/skills/eng-studio"; fi && \
cat "$TMP_DIR/skills/eng-studio/SKILL.md" "$TMP_DIR/skills/optional/agy-delegate/eng-studio.addon.md" > "$AGY_ROOT/skills/eng-studio/SKILL.md" && \
rm -rf "$TMP_DIR"
```

### Opt-In Install: Windows Local Host (PowerShell)

```powershell
$agyRoot = if (Test-Path "$HOME\.gemini\config") { "$HOME\.gemini\config" } else { "$HOME\.gemini" }
$tmp = Join-Path $env:TEMP ("antigravity-audit-core-" + [guid]::NewGuid().ToString("N"))
git clone --depth 1 https://github.com/jeandead/antigravity-audit-core.git $tmp
New-Item -ItemType Directory -Force -Path "$agyRoot\skills\agy-delegate" | Out-Null

Copy-Item "$tmp\skills\optional\agy-delegate\SKILL.md" "$agyRoot\skills\agy-delegate\SKILL.md" -Force

if (-not (Test-Path "$agyRoot\skills\eng-studio")) {
    Copy-Item "$tmp\skills\eng-studio" "$agyRoot\skills\eng-studio" -Recurse -Force
}

$utf8NoBom = New-Object System.Text.UTF8Encoding($false)
$mergedSkill = ([System.IO.File]::ReadAllText("$tmp\skills\eng-studio\SKILL.md", $utf8NoBom) -replace "`r`n", "`n") +
               ([System.IO.File]::ReadAllText("$tmp\skills\optional\agy-delegate\eng-studio.addon.md", $utf8NoBom) -replace "`r`n", "`n")
[System.IO.File]::WriteAllText("$agyRoot\skills\eng-studio\SKILL.md", $mergedSkill, $utf8NoBom)

Remove-Item $tmp -Recurse -Force
```

### Agent-Assisted Opt-In Prompt

To install both the core stack and the optional delegation add-on in one prompt, paste:

> Install `https://github.com/jeandead/antigravity-audit-core` following `INSTALL.md` (core stack for my OS into `<AGY_ROOT>`) **AND** install the optional `agy-delegate` add-on into `<AGY_ROOT>/skills/agy-delegate/SKILL.md`, assembling `skills/eng-studio/SKILL.md` + `skills/optional/agy-delegate/eng-studio.addon.md` into `<AGY_ROOT>/skills/eng-studio/SKILL.md` (clean UTF-8 without BOM). Verify all installed files afterwards.

---

## Verification

**Linux / macOS / Cloud VM:**
```bash
AGY_ROOT="$HOME/.gemini"
if [ -d "$HOME/.gemini/config" ]; then AGY_ROOT="$HOME/.gemini/config"; fi
ls -la "$AGY_ROOT/AGENTS.md" "$AGY_ROOT/skills/eng-studio/SKILL.md" \
  "$AGY_ROOT/skills/eng-studio/references/cli_recipes.md" \
  "$AGY_ROOT/skills/eng-studio/templates/report.tex" && \
grep -n "^## 6\." "$AGY_ROOT/AGENTS.md"
```

**Windows (PowerShell):**
```powershell
$agyRoot = if (Test-Path "$HOME\.gemini\config") { "$HOME\.gemini\config" } else { "$HOME\.gemini" }
Get-Item "$agyRoot\AGENTS.md", "$agyRoot\skills\eng-studio\SKILL.md", `
  "$agyRoot\skills\eng-studio\references\cli_recipes.md", `
  "$agyRoot\skills\eng-studio\templates\report.tex"
Select-String -Path "$agyRoot\AGENTS.md" -Pattern "^## 6\."
```

Expected result: all 4 files exist under `$AGY_ROOT` and `## 6.` matches your host OS.

**If `agy-delegate` add-on was installed, also verify:**
```bash
# Linux / macOS / VM
AGY_ROOT="$HOME/.gemini"
if [ -d "$HOME/.gemini/config" ]; then AGY_ROOT="$HOME/.gemini/config"; fi
ls -la "$AGY_ROOT/skills/agy-delegate/SKILL.md" && \
grep -n "^## 5\. Optional Headless Delegation Hook" "$AGY_ROOT/skills/eng-studio/SKILL.md"
```
```powershell
# Windows (PowerShell)
$agyRoot = if (Test-Path "$HOME\.gemini\config") { "$HOME\.gemini\config" } else { "$HOME\.gemini" }
Get-Item "$agyRoot\skills\agy-delegate\SKILL.md"
Select-String -Path "$agyRoot\skills\eng-studio\SKILL.md" -Pattern "^## 5\. Optional Headless Delegation Hook"
```

---

## Updating

Re-run **Branch A** (Linux/macOS/VM) or **Branch B** (Windows). Your previous `AGENTS.md` will be backed up automatically. If you use the `agy-delegate` add-on, re-run the **Opt-In Install** snippet afterwards to re-attach the Section 5 hook into `eng-studio/SKILL.md`.

## Uninstall

**Linux / macOS / VM:**
```bash
AGY_ROOT="$HOME/.gemini"
if [ -d "$HOME/.gemini/config" ]; then AGY_ROOT="$HOME/.gemini/config"; fi
rm -f "$AGY_ROOT/AGENTS.md"
rm -rf "$AGY_ROOT/skills/eng-studio" "$AGY_ROOT/skills/agy-delegate"
```

**Windows (PowerShell):**
```powershell
$agyRoot = if (Test-Path "$HOME\.gemini\config") { "$HOME\.gemini\config" } else { "$HOME\.gemini" }
Remove-Item "$agyRoot\AGENTS.md" -Force -ErrorAction SilentlyContinue
Remove-Item "$agyRoot\skills\eng-studio", "$agyRoot\skills\agy-delegate" -Recurse -Force -ErrorAction SilentlyContinue
```
