# Lock File Operations

Path: `~/.agents/.skill-lock.json`

## Schema (version 3)

```json
{
  "version": 3,
  "skills": {
    "<skill-name>": {
      "source": "owner/repo | /abs/path/to/file.skill | https://url | /abs/path/to/dir",
      "sourceType": "github | file | url | local",
      "sourceUrl": "https://github.com/owner/repo.git | file:///abs/path | https://url",
      "skillPath": "skills/<skill-name>/SKILL.md",
      "skillFolderHash": "<sha1-40-chars>",
      "installedAt": "2026-04-08T00:00:00.000Z",
      "updatedAt": "2026-04-08T00:00:00.000Z"
    }
  },
  "dismissed": {}
}
```

Field rules:
- `source`: raw user-provided input
- `sourceType`: `github` | `file` | `url` | `local`
- `sourceUrl`: full URL or `file://` absolute path
- `skillPath`: always `skills/<skill-name>/SKILL.md`
- `skillFolderHash`: SHA1 of all file contents in the installed folder (see platforms.md)
- `installedAt`: set once on first install, never changed on update
- `updatedAt`: updated on every install/reinstall

## Add or Update Entry (Install)

macOS/Linux — use inline python3 heredoc, replacing the PLACEHOLDER values:

```bash
python3 - <<'PYEOF'
import json, os
from datetime import datetime, timezone

lock_path = os.path.expanduser("~/.agents/.skill-lock.json")
os.makedirs(os.path.dirname(lock_path), exist_ok=True)

if os.path.exists(lock_path):
    try:
        with open(lock_path) as f:
            data = json.load(f)
    except json.JSONDecodeError:
        os.rename(lock_path, lock_path + ".bak")
        data = {"version": 3, "skills": {}, "dismissed": {}}
else:
    data = {"version": 3, "skills": {}, "dismissed": {}}

now = datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%S.000Z")
name = "SKILL_NAME"
existing = data["skills"].get(name, {})

data["skills"][name] = {
    "source":          "SOURCE",
    "sourceType":      "SOURCETYPE",
    "sourceUrl":       "SOURCEURL",
    "skillPath":       f"skills/{name}/SKILL.md",
    "skillFolderHash": "HASH",
    "installedAt":     existing.get("installedAt", now),
    "updatedAt":       now,
}

with open(lock_path, "w") as f:
    json.dump(data, f, indent=2)
    f.write("\n")
print(f"Lock file updated: {name}")
PYEOF
```

Windows (PowerShell):
```powershell
$lockPath = "$env:USERPROFILE\.agents\.skill-lock.json"
New-Item -ItemType Directory -Force -Path (Split-Path $lockPath) | Out-Null
if (Test-Path $lockPath) {
    $data = Get-Content $lockPath -Raw | ConvertFrom-Json
} else {
    $data = [PSCustomObject]@{ version=3; skills=[PSCustomObject]@{}; dismissed=[PSCustomObject]@{} }
}
$now = (Get-Date).ToUniversalTime().ToString("yyyy-MM-ddTHH:mm:ss.fffZ")
$existing = $data.skills.$skillName
$entry = [PSCustomObject]@{
    source          = $source
    sourceType      = $sourceType
    sourceUrl       = $sourceUrl
    skillPath       = "skills/$skillName/SKILL.md"
    skillFolderHash = $hash
    installedAt     = if ($existing) { $existing.installedAt } else { $now }
    updatedAt       = $now
}
$data.skills | Add-Member -NotePropertyName $skillName -NotePropertyValue $entry -Force
$data | ConvertTo-Json -Depth 10 | Set-Content $lockPath
```

## Remove Entry (Uninstall)

macOS/Linux:
```bash
python3 - <<'PYEOF'
import json, os, sys
lock_path = os.path.expanduser("~/.agents/.skill-lock.json")
if not os.path.exists(lock_path):
    print("Lock file not found"); sys.exit(0)
with open(lock_path) as f:
    data = json.load(f)
name = "SKILL_NAME"
if name in data["skills"]:
    del data["skills"][name]
    with open(lock_path, "w") as f:
        json.dump(data, f, indent=2); f.write("\n")
    print(f"Removed {name} from lock file")
else:
    print(f"{name} not in lock file")
PYEOF
```

Windows (PowerShell):
```powershell
$lockPath = "$env:USERPROFILE\.agents\.skill-lock.json"
$data = Get-Content $lockPath -Raw | ConvertFrom-Json
$data.skills.PSObject.Properties.Remove($skillName)
$data | ConvertTo-Json -Depth 10 | Set-Content $lockPath
```

## List All Skills

macOS/Linux:
```bash
python3 -c "
import json, os
p = os.path.expanduser('~/.agents/.skill-lock.json')
if not os.path.exists(p): print('No lock file'); exit()
d = json.load(open(p))
print(f\"{'NAME':<30}  {'TYPE':<8}  {'UPDATED'}\")
print('-'*60)
for n, v in d['skills'].items():
    print(f\"{n:<30}  {v['sourceType']:<8}  {v['updatedAt'][:10]}\")
"
```
