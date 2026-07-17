# detect-it-easy-skills

An AI-agent skill — [`detect-it-easy-windows`](skills/detect-it-easy-windows/SKILL.md) — for driving
[Detect It Easy](https://github.com/horsicq/Detect-It-Easy)'s Windows command-line executable,
`diec.exe`. It is a concise cheatsheet for signature scans, deep/heuristic/aggressive modes,
entropy and file-information reports, hashes, JSON/XML/CSV/TSV output, database selection, exit
codes, and reliable PowerShell automation. The skill assumes Detect It Easy was installed with
WinGet and `diec.exe` is available on `PATH`.

```text
detect-it-easy-skills/
├── README.md
├── LICENSE
└── skills/
    └── detect-it-easy-windows/
        ├── SKILL.md
        ├── agents/
        │   └── openai.yaml
        └── references/
            ├── upstream-run.md
            ├── diec-help-3.21.md
            └── UPSTREAM-LICENSE.txt
```

The CLI guidance was checked against the official 3.21 Windows x64 portable release and the
4.0.0 Beta help output on 2026-07-17, plus the 3.21 release source. No Detect It Easy executable or
signature database is included in this repository.

## Get Detect It Easy

WinGet provides Detect It Easy as [`horsicq.DIE-engine`](https://github.com/microsoft/winget-pkgs/tree/master/manifests/h/horsicq/DIE-engine).
Its [portable-package manifest](https://github.com/microsoft/winget-pkgs/blob/master/manifests/h/horsicq/DIE-engine/3.21/horsicq.DIE-engine.installer.yaml)
installs `die.exe`, `diec.exe`, and `diel.exe` together and adds their install directory to `PATH`.

```powershell
winget install --id horsicq.DIE-engine --exact --source winget
```

Open a new PowerShell window after installation so it inherits the updated `PATH`, then verify the
CLI:

```powershell
diec.exe --version
diec.exe --help
```

Use `diec.exe` for non-interactive analysis. `die.exe` is the full GUI, and `diel.exe` is the
lightweight GUI. The [official release archives](https://github.com/horsicq/DIE-engine/releases)
remain available as a manual-install fallback, but the skill assumes the WinGet/PATH setup above.

## Install the skill

Copy the whole `detect-it-easy-windows` directory into an agent's personal skills directory:

| Agent | Windows skills directory |
| --- | --- |
| OpenAI Codex | `%USERPROFILE%\.codex\skills\` |
| Claude Code | `%USERPROFILE%\.claude\skills\` |
| GitHub Copilot | `%USERPROFILE%\.copilot\skills\` |

```powershell
$source = 'C:\projects\detect-it-easy-skills\skills\detect-it-easy-windows'
foreach ($agentDir in '.codex', '.claude', '.copilot') {
    $destination = Join-Path $env:USERPROFILE "$agentDir\skills"
    New-Item -ItemType Directory -Path $destination -Force | Out-Null
    Copy-Item -LiteralPath $source -Destination $destination -Recurse -Force
}
```

## Licensing

- The authored skill and repository content are released under the [MIT License](LICENSE).
- The bundled upstream `RUN.md` snapshot and help output are from Detect It Easy and remain under
  its MIT license; see
  [`skills/detect-it-easy-windows/references/UPSTREAM-LICENSE.txt`](skills/detect-it-easy-windows/references/UPSTREAM-LICENSE.txt).
- Detect It Easy itself is not redistributed here.
