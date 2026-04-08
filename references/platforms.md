# Platform-Specific Commands

## Detect Platform

```bash
# macOS/Linux
uname -s   # "Darwin" = macOS, "Linux" = Linux
```

```powershell
# Windows PowerShell
$IsWindows  # true on Windows
```

## Home Directory

| Platform | Shell | Variable | Example |
|----------|-------|----------|---------|
| macOS/Linux | bash | `$HOME` | `/Users/alice` |
| Windows | PowerShell | `$env:USERPROFILE` | `C:\Users\alice` |

## Temp Directory

macOS/Linux:
```bash
TMPDIR=$(mktemp -d)
```

Windows (PowerShell):
```powershell
$tmp = Join-Path $env:TEMP ([System.IO.Path]::GetRandomFileName())
New-Item -ItemType Directory -Path $tmp | Out-Null
```

## ZIP Extraction

macOS:
```bash
unzip -q archive.skill -d /output/dir
```

Linux (install unzip if missing):
```bash
command -v unzip || sudo apt-get install -y unzip
unzip -q archive.skill -d /output/dir
```

Windows (PowerShell — no extra tools needed):
```powershell
Expand-Archive -Path "archive.skill" -DestinationPath "C:\output\dir" -Force
```

## Recursive File Copy

macOS/Linux:
```bash
cp -r /src/skill-name /dest/skills/skill-name
```

Windows (PowerShell):
```powershell
Copy-Item -Recurse -Force -Path "C:\src\skill-name" -Destination "C:\dest\skills\skill-name"
```

## Directory Delete

macOS/Linux:
```bash
rm -rf /path/to/dir
```

Windows (PowerShell):
```powershell
Remove-Item -Recurse -Force "C:\path\to\dir"
```

## SHA1 Hash of Folder Contents

macOS:
```bash
find "$FOLDER" -type f | sort | xargs shasum | shasum | awk '{print $1}'
```

Linux:
```bash
find "$FOLDER" -type f | sort | xargs sha1sum | sha1sum | awk '{print $1}'
```

Windows (PowerShell):
```powershell
$files = Get-ChildItem -Recurse -File $folder | Sort-Object FullName
$combined = ($files | ForEach-Object { (Get-FileHash $_.FullName -Algorithm SHA1).Hash }) -join ""
$bytes = [System.Text.Encoding]::UTF8.GetBytes($combined)
$sha1 = [System.Security.Cryptography.SHA1]::Create().ComputeHash($bytes)
[System.BitConverter]::ToString($sha1).Replace("-","").ToLower()
```

## ISO 8601 UTC Timestamp

macOS/Linux:
```bash
date -u +"%Y-%m-%dT%H:%M:%S.000Z"
```

Windows (PowerShell):
```powershell
(Get-Date).ToUniversalTime().ToString("yyyy-MM-ddTHH:mm:ss.fffZ")
```

## Check Tool Availability

macOS/Linux:
```bash
command -v git    # exit 0 = found, exit 1 = not found
command -v unzip
```

Windows (PowerShell):
```powershell
Get-Command git -ErrorAction SilentlyContinue
```

## Read SKILL.md name Field

macOS/Linux:
```bash
grep '^name:' "$SKILL_FOLDER/SKILL.md" | head -1 | sed 's/name: *//'
```

Windows (PowerShell):
```powershell
(Select-String -Path "$skillFolder\SKILL.md" -Pattern '^name:' | Select-Object -First 1).Line -replace 'name:\s*',''
```
