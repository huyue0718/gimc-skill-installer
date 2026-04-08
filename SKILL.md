---
name: gimc-skill-installer
description: |
  Install, uninstall, and list Claude Code / Lark agent skills on macOS, Windows, and Ubuntu.
  Use when the user wants to: (1) install a skill from a .skill file, GitHub repo, URL, or local
  folder, (2) uninstall / remove an installed skill by name, (3) list currently installed skills,
  (4) update/reinstall a skill. Manages ~/.claude/skills/ (local) and ~/.agents/skills/ (agents).
  Triggers: "install skill", "uninstall skill", "remove skill", "list skills", "update skill",
  "add skill", "skill install", "skill remove", "skill list", "安装skill", "卸载skill"
---

# Skill Installer

Install and manage skills for Claude Code and Lark agents. No external tools required — use Bash and Write tools directly.

## Install Targets

| Target | Path | Use for |
|--------|------|---------|
| `local` | `~/.claude/skills/` | Claude Code user skills (default) |
| `agents` | `~/.agents/skills/` | Lark / shared agent skills |

Lock file: `~/.agents/.skill-lock.json`

Load `references/platforms.md` before running any shell commands.
Load `references/lock-file.md` before reading or writing the lock file.

---

## Operation: Install

### Step 1 — Detect platform and source type

Detect OS: run `uname -s` (macOS/Linux) or check `$IsWindows` (PowerShell). See platforms.md.

Determine source type from user input:

| Input pattern | sourceType |
|---------------|------------|
| Path ending in `.skill` | `file` |
| `owner/repo` or `github.com/...` URL | `github` |
| `http://` or `https://` URL (non-GitHub) | `url` |
| Local directory path | `local` |

### Step 2 — Acquire the skill folder into a temp directory

**`file` — extract ZIP:**

macOS/Linux:
```bash
TMPDIR=$(mktemp -d)
unzip -q /path/to/skill-name.skill -d "$TMPDIR"
SKILL_FOLDER="$TMPDIR/$(ls "$TMPDIR" | head -1)"
```

Windows (PowerShell):
```powershell
$tmp = Join-Path $env:TEMP ([System.IO.Path]::GetRandomFileName())
New-Item -ItemType Directory -Path $tmp | Out-Null
Expand-Archive -Path "C:\path\to\skill.skill" -DestinationPath $tmp -Force
$skillFolder = (Get-ChildItem $tmp | Select-Object -First 1).FullName
```

**`github` — shallow clone:**

macOS/Linux:
```bash
TMPDIR=$(mktemp -d)
git clone --depth 1 https://github.com/owner/repo.git "$TMPDIR/repo"
# If repo root has SKILL.md → skill folder is the repo root
# If repo has skills/ subdir → each skills/<name>/ is a separate skill
```

Windows (PowerShell):
```powershell
$tmp = Join-Path $env:TEMP ([System.IO.Path]::GetRandomFileName())
New-Item -ItemType Directory -Path $tmp | Out-Null
git clone --depth 1 https://github.com/owner/repo.git "$tmp\repo"
```

If `git` is unavailable on Windows, instruct the user to install Git for Windows from https://git-scm.com/download/win.

**`url` — download then extract:**

macOS/Linux:
```bash
TMPDIR=$(mktemp -d)
curl -fsSL "https://example.com/skill.skill" -o "$TMPDIR/skill.skill"
unzip -q "$TMPDIR/skill.skill" -d "$TMPDIR/extracted"
SKILL_FOLDER="$TMPDIR/extracted/$(ls "$TMPDIR/extracted" | head -1)"
```

Windows (PowerShell):
```powershell
$tmp = Join-Path $env:TEMP ([System.IO.Path]::GetRandomFileName())
New-Item -ItemType Directory -Path $tmp | Out-Null
Invoke-WebRequest -Uri "https://example.com/skill.skill" -OutFile "$tmp\skill.skill"
Expand-Archive -Path "$tmp\skill.skill" -DestinationPath "$tmp\extracted" -Force
$skillFolder = (Get-ChildItem "$tmp\extracted" | Select-Object -First 1).FullName
```

**`local` — use directory directly:**

Verify `SKILL.md` exists in the directory. No copy to temp needed.

### Step 3 — Validate

Confirm `SKILL.md` exists in the skill folder. If missing, abort with an error.

Extract the canonical skill name from frontmatter (see platforms.md for the grep/Select-String command).

If a skill with the same name already exists in the target directory, ask the user whether to overwrite before proceeding.

### Step 4 — Copy to target directory

Determine install path: `~/.claude/skills/<skill-name>/` (local) or `~/.agents/skills/<skill-name>/` (agents). Default to `local` unless user specifies otherwise.

macOS/Linux:
```bash
mkdir -p "$HOME/.claude/skills"
cp -r "$SKILL_FOLDER" "$HOME/.claude/skills/$SKILL_NAME"
```

Windows (PowerShell):
```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.claude\skills" | Out-Null
Copy-Item -Recurse -Force -Path $skillFolder -Destination "$env:USERPROFILE\.claude\skills\$skillName"
```

### Step 5 — Compute folder hash

Compute SHA1 of the installed folder contents. See platforms.md for the exact command per platform. Store the result as `$HASH`.

### Step 6 — Update lock file

Load `references/lock-file.md` and follow the "Add or Update Entry" pattern. Replace all PLACEHOLDER values with actual values before running.

### Step 7 — Clean up temp directory

macOS/Linux: `rm -rf "$TMPDIR"`
Windows (PowerShell): `Remove-Item -Recurse -Force $tmp`

---

## Operation: Uninstall

### Step 1 — Confirm skill exists

Check `~/.agents/.skill-lock.json` for the skill name. If not found, scan the target directories directly. If not found anywhere, report and stop.

### Step 2 — Remove skill folder(s)

macOS/Linux:
```bash
rm -rf "$HOME/.claude/skills/$SKILL_NAME"
rm -rf "$HOME/.agents/skills/$SKILL_NAME"   # if also in agents target
```

Windows (PowerShell):
```powershell
Remove-Item -Recurse -Force "$env:USERPROFILE\.claude\skills\$skillName" -ErrorAction SilentlyContinue
Remove-Item -Recurse -Force "$env:USERPROFILE\.agents\skills\$skillName" -ErrorAction SilentlyContinue
```

### Step 3 — Update lock file

Load `references/lock-file.md` and follow the "Remove Entry" pattern.

---

## Operation: List

Read `~/.agents/.skill-lock.json` and display all entries. See lock-file.md "List All Skills" section.

If the lock file does not exist, fall back to listing directory contents:

macOS/Linux:
```bash
ls "$HOME/.claude/skills/"
ls "$HOME/.agents/skills/" 2>/dev/null
```

Windows (PowerShell):
```powershell
Get-ChildItem "$env:USERPROFILE\.claude\skills\" -ErrorAction SilentlyContinue
Get-ChildItem "$env:USERPROFILE\.agents\skills\" -ErrorAction SilentlyContinue
```

---

## Error Handling

- `unzip` not found on Ubuntu → run `sudo apt-get install -y unzip` first
- `git` not found on Windows → direct user to https://git-scm.com/download/win
- Lock file is malformed JSON → back it up as `.skill-lock.json.bak`, then recreate with `{"version":3,"skills":{},"dismissed":{}}`
- Skill already exists → ask user to confirm overwrite before proceeding
