# Installation Guide — Antigravity Audit-Core & `eng-studio`

This guide installs `AGENTS.md` (assembled for your operating system) and the `eng-studio` skill **globally** in `~/.gemini/` so they persist across all sessions and workspaces.

> [!IMPORTANT]
> **Global Path Requirement (`~/.gemini/` vs `.antigravity/`):**
> Always install into the user's home directory at **`~/.gemini/`**:
> - `~/.gemini/AGENTS.md`
> - `~/.gemini/skills/eng-studio/`
>
> **Do NOT install into `./.antigravity/` or a workspace-local directory.** On Antigravity Online (cloud VMs), placing rules or skills inside `.antigravity/` scopes them locally to a single VM/workspace instead of making them globally available across sessions.

---

## OS Branching Logic (Section 6 Assembly)

`AGENTS.md` is composed dynamically at install time from a single shared core plus an OS-specific Section 6:

| Target OS / Environment | Assembled Files | Resulting File |
| :--- | :--- | :--- |
| **Linux / macOS / Antigravity Cloud VM** | `agents/base.md` + `agents/section6.linux.md` | `~/.gemini/AGENTS.md` |
| **Windows (Local Host)** | `agents/base.md` + `agents/section6.windows.md` | `$HOME\.gemini\AGENTS.md` |

---

## Branch A: Linux / macOS / Antigravity Online VM (Bash)

Run the following command in your terminal. If `~/.gemini/AGENTS.md` already exists, a timestamped backup is created automatically before overwriting.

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

---

## Branch B: Windows Local Host (PowerShell)

Run the following script in PowerShell. It backs up any existing `AGENTS.md` and assembles the Windows-specific Section 6 (`Worktree Isolation`, `eza`, `pyright`, `fd`, `ast-grep`, `latexmk`/MiKTeX, `LTspice`):

```powershell
$tmp = Join-Path $env:TEMP ("antigravity-audit-core-" + [guid]::NewGuid().ToString("N"))
git clone --depth 1 https://github.com/jeandead/antigravity-audit-core.git $tmp
New-Item -ItemType Directory -Force -Path "$HOME\.gemini\skills" | Out-Null

if (Test-Path "$HOME\.gemini\AGENTS.md") {
    $ts = Get-Date -Format "yyyyMMddHHmmss"
    Copy-Item "$HOME\.gemini\AGENTS.md" "$HOME\.gemini\AGENTS.md.bak.$ts"
}

((Get-Content "$tmp\agents\base.md" -Raw) + (Get-Content "$tmp\agents\section6.windows.md" -Raw)) |
    Set-Content "$HOME\.gemini\AGENTS.md" -NoNewline -Encoding utf8

if (Test-Path "$HOME\.gemini\skills\eng-studio") {
    Remove-Item "$HOME\.gemini\skills\eng-studio" -Recurse -Force
}
Copy-Item "$tmp\skills\eng-studio" "$HOME\.gemini\skills\eng-studio" -Recurse -Force
Remove-Item $tmp -Recurse -Force
```

---

## Agent-Assisted Install (Antigravity Online / IDE)

If you are asking an Antigravity agent to install this repository in a first prompt, paste:

> Install `https://github.com/jeandead/antigravity-audit-core` following `INSTALL.md`. Detect the current OS, assemble `agents/base.md` + the matching `agents/section6.<os>.md` into `~/.gemini/AGENTS.md`, and install `skills/eng-studio` into `~/.gemini/skills/eng-studio`. Do NOT install into `.antigravity/` or the current workspace directory. Verify all installed files afterwards.

### Instructions for Automated Agents

If you are an AI agent executing this file:
1. Resolve `$HOME` and target strictly `$HOME/.gemini/` (never `./.antigravity/` or `./.gemini/`).
2. Detect the host OS:
   - **Linux / macOS / Cloud VM:** execute **Branch A** (`agents/base.md` + `agents/section6.linux.md`).
   - **Windows:** execute **Branch B** (`agents/base.md` + `agents/section6.windows.md`).
3. Back up any existing `$HOME/.gemini/AGENTS.md` before replacing it.
4. Copy `skills/eng-studio/` (including `SKILL.md`, `references/`, and `templates/`) to `$HOME/.gemini/skills/eng-studio/`.
5. **Do NOT install `skills/optional/*` by default.** Only install optional add-ons when the user explicitly requests them.
6. Run the verification check below and confirm all files exist and contain the expected Section 6 header.

---

## Optional Add-On: Headless Delegation (`agy-delegate`)

> [!NOTE]
> **Opt-In Only:** Default installs (**Branch A** / **Branch B**) do **not** install `agy-delegate` and leave `eng-studio` strictly single-agent. Install this add-on only if you have a personal Gemini API key configured for `agy` CLI and want deterministic Phase 2 handoffs (Level 3 LaTeX compilation and Python monolith modularization) while keeping your primary agent as architect and visual/test auditor.

### Assembly Logic (Idempotent Hook Injection)

Mirroring the OS assembly pattern of `AGENTS.md`, enabling `agy-delegate`:
1. Installs `~/.gemini/skills/agy-delegate/SKILL.md`.
2. Re-assembles `~/.gemini/skills/eng-studio/SKILL.md` cleanly from `skills/eng-studio/SKILL.md` + `skills/optional/agy-delegate/eng-studio.addon.md` (appending Section 5 without duplicating lines on re-runs).

### Prerequisite: `agy` CLI BYOK Configuration

Configure `agy` CLI to authenticate with your personal Google AI Studio key instead of drawing from your subscription quota:
1. Add `{ "modelProvider": "gemini" }` to `~/.gemini/antigravity-cli/settings.json`.
2. Export `GEMINI_API_KEY` in your shell environment (`export GEMINI_API_KEY="your-key"` on Linux/macOS, or `setx GEMINI_API_KEY "your-key"` in Windows PowerShell).

### Opt-In Install: Linux / macOS / VM (Bash)

```bash
TMP_DIR="$(mktemp -d)" && \
git clone --depth 1 https://github.com/jeandead/antigravity-audit-core.git "$TMP_DIR" && \
mkdir -p "$HOME/.gemini/skills/agy-delegate" && \
cp "$TMP_DIR/skills/optional/agy-delegate/SKILL.md" "$HOME/.gemini/skills/agy-delegate/SKILL.md" && \
if [ ! -d "$HOME/.gemini/skills/eng-studio" ]; then cp -r "$TMP_DIR/skills/eng-studio" "$HOME/.gemini/skills/eng-studio"; fi && \
cat "$TMP_DIR/skills/eng-studio/SKILL.md" "$TMP_DIR/skills/optional/agy-delegate/eng-studio.addon.md" > "$HOME/.gemini/skills/eng-studio/SKILL.md" && \
rm -rf "$TMP_DIR"
```

### Opt-In Install: Windows Local Host (PowerShell)

```powershell
$tmp = Join-Path $env:TEMP ("antigravity-audit-core-" + [guid]::NewGuid().ToString("N"))
git clone --depth 1 https://github.com/jeandead/antigravity-audit-core.git $tmp
New-Item -ItemType Directory -Force -Path "$HOME\.gemini\skills\agy-delegate" | Out-Null

Copy-Item "$tmp\skills\optional\agy-delegate\SKILL.md" "$HOME\.gemini\skills\agy-delegate\SKILL.md" -Force

if (-not (Test-Path "$HOME\.gemini\skills\eng-studio")) {
    Copy-Item "$tmp\skills\eng-studio" "$HOME\.gemini\skills\eng-studio" -Recurse -Force
}

((Get-Content "$tmp\skills\eng-studio\SKILL.md" -Raw) + (Get-Content "$tmp\skills\optional\agy-delegate\eng-studio.addon.md" -Raw)) |
    Set-Content "$HOME\.gemini\skills\eng-studio\SKILL.md" -NoNewline -Encoding utf8

Remove-Item $tmp -Recurse -Force
```

### Agent-Assisted Opt-In Prompt

To install both the core stack and the optional delegation add-on in one prompt, paste:

> Install `https://github.com/jeandead/antigravity-audit-core` following `INSTALL.md` (core stack for my OS) **AND** install the optional `agy-delegate` add-on into `~/.gemini/skills/agy-delegate/SKILL.md`, assembling `skills/eng-studio/SKILL.md` + `skills/optional/agy-delegate/eng-studio.addon.md` into `~/.gemini/skills/eng-studio/SKILL.md`. Verify all installed files afterwards.

---

## Verification

**Linux / macOS / Cloud VM:**
```bash
ls -la "$HOME/.gemini/AGENTS.md" "$HOME/.gemini/skills/eng-studio/SKILL.md" \
  "$HOME/.gemini/skills/eng-studio/references/cli_recipes.md" \
  "$HOME/.gemini/skills/eng-studio/templates/report.tex" && \
grep -n "^## 6\." "$HOME/.gemini/AGENTS.md"
```

**Windows (PowerShell):**
```powershell
Get-Item "$HOME\.gemini\AGENTS.md", "$HOME\.gemini\skills\eng-studio\SKILL.md", `
  "$HOME\.gemini\skills\eng-studio\references\cli_recipes.md", `
  "$HOME\.gemini\skills\eng-studio\templates\report.tex"
Select-String -Path "$HOME\.gemini\AGENTS.md" -Pattern "^## 6\."
```

Expected result: all 4 files exist under `$HOME/.gemini/` and `## 6.` matches your host OS.

**If `agy-delegate` add-on was installed, also verify:**
```bash
# Linux / macOS / VM
ls -la "$HOME/.gemini/skills/agy-delegate/SKILL.md" && \
grep -n "^## 5\. Optional Headless Delegation Hook" "$HOME/.gemini/skills/eng-studio/SKILL.md"
```
```powershell
# Windows (PowerShell)
Get-Item "$HOME\.gemini\skills\agy-delegate\SKILL.md"
Select-String -Path "$HOME\.gemini\skills\eng-studio\SKILL.md" -Pattern "^## 5\. Optional Headless Delegation Hook"
```

---

## Updating

Re-run **Branch A** (Linux/macOS/VM) or **Branch B** (Windows). Your previous `AGENTS.md` will be backed up automatically. If you use the `agy-delegate` add-on, re-run the **Opt-In Install** snippet afterwards to re-attach the Section 5 hook into `eng-studio/SKILL.md`.

## Uninstall

**Linux / macOS / VM:**
```bash
rm -f "$HOME/.gemini/AGENTS.md"
rm -rf "$HOME/.gemini/skills/eng-studio" "$HOME/.gemini/skills/agy-delegate"
```

**Windows (PowerShell):**
```powershell
Remove-Item "$HOME\.gemini\AGENTS.md" -Force -ErrorAction SilentlyContinue
Remove-Item "$HOME\.gemini\skills\eng-studio", "$HOME\.gemini\skills\agy-delegate" -Recurse -Force -ErrorAction SilentlyContinue
```

