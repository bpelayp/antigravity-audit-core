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
5. Run the verification check below and confirm all files exist and contain the expected Section 6 header.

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

---

## Updating

Re-run **Branch A** (Linux/macOS/VM) or **Branch B** (Windows). Your previous `AGENTS.md` will be backed up automatically.

## Uninstall

**Linux / macOS / VM:**
```bash
rm -f "$HOME/.gemini/AGENTS.md"
rm -rf "$HOME/.gemini/skills/eng-studio"
```

**Windows (PowerShell):**
```powershell
Remove-Item "$HOME\.gemini\AGENTS.md" -Force -ErrorAction SilentlyContinue
Remove-Item "$HOME\.gemini\skills\eng-studio" -Recurse -Force -ErrorAction SilentlyContinue
```
