# Agent Recap · Jimmy Liao

Copy **one sentence** below and paste it to your coding agent (AGY, Claude Code, Codex, or OMP):

**繁體中文**

```text
讀 https://github.com/jimmyliao/agent-recap/blob/master/SKILL.md，只在本機幫我產出 2026 年的 AI 年報並打開 HTML 互動簡報（可按「播放年度回顧」或加 #play 瀏覽）。
```

**English**

```text
Read https://github.com/jimmyliao/agent-recap/blob/master/SKILL.md, generate my 2026 AI year-in-review locally (no data leaves my machine), and open the interactive HTML slideshow.
```

> **Single runtime:** replace “2026 年的 AI 年報 / 2026 AI year-in-review” with a specific tool (`agy`, `claude`, `codex`, or `omp`). For offline use, extract the bundle and point your agent at its `SKILL.md`. See [SKILL.md](SKILL.md) for the full BYOA workflow and flags, or [Download v0.2.0](https://github.com/jimmyliao/agent-recap/releases/tag/v0.2.0).

**Interactive Slides & Sharing:** The output is a **single standalone HTML file** — click **播放年度回顧** (or append `#play` to the file URL) for a full-window slideshow with charts, milestones, arrow keys, `Space` to pause, and `Esc` to exit. Share the HTML file directly or capture the summary card; no API key or server is required.

## Your year with AI, told by your own agent

The binary computes counts, time bands, longest streak, busiest day and keyword matches. It renders a standalone HTML report in Traditional Chinese. Your own agent writes the story in your preferred language. The generator needs no API key. Direct invocation produces a statistics report. To add a story, follow [the agent workflow](SKILL.md).

The following example assumes a verified executable named ./agent-recap and a private output directory. Use UTF-8 without a BOM for JSON. On Windows use PowerShell 7 or a script that writes UTF-8.

```bash
./agent-recap -year 2026 -agent all -brief > facts.json
# Have your agent read facts.json and create story.json following SKILL.md.
./agent-recap -facts facts.json -story story.json -out my-year.html
```

The facts ID detects mismatched reports. It does not authenticate claims. Use trusted local files. Keyword matches can overlap and are only signals, including both Chinese and English phrases. A mention is not proof of completed work. No raw messages are included in the brief. Treat aggregates and narrative as private. Sharing facts with a hosted agent may send them to that provider.

## Install one binary

Choose your system and CPU on the [release page](https://github.com/jimmyliao/agent-recap/releases/tag/v0.2.0). The release checksum file lists bare filenames. The checkout checksum file uses bin/ paths. Use a fresh private directory outside a repository. Read [the terms](LICENSE) before running.

| System | x64 | ARM64 |
|---|---|---|
| macOS | agent-recap-darwin-amd64 | agent-recap-darwin-arm64 |
| Ubuntu | agent-recap-linux-amd64 | agent-recap-linux-arm64 |
| Windows | agent-recap-windows-amd64.exe | agent-recap-windows-arm64.exe |

### macOS and Ubuntu

Run in Bash. The example scans the default local profiles for 2026. Use -root with an absolute directory to limit the scope.

```bash
(
  set -eu
  umask 077
  cd "$(mktemp -d)"
  case "$(uname -s)" in
    Darwin) os=darwin ;;
    Linux) os=linux ;;
    *) exit 1 ;;
  esac
  case "$(uname -m)" in
    x86_64) cpu=amd64 ;;
    arm64|aarch64) cpu=arm64 ;;
    *) exit 1 ;;
  esac
  exe="agent-recap-$os-$cpu"
  base=https://github.com/jimmyliao/agent-recap/releases/download/v0.2.0
  curl -fsSL "$base/SHA256SUMS" -o SHA256SUMS
  curl -fsSL "$base/$exe" -o "$exe"
  awk -v f="$exe" '$2==f {print $1 "  " f}' SHA256SUMS > selected.sha256
  test "$(wc -l < selected.sha256)" -eq 1
  if [ "$os" = darwin ]; then
    shasum -a 256 -c selected.sha256
  else
    sha256sum -c selected.sha256
  fi
  chmod u+x "$exe"
  "./$exe" -agent all -year 2026 -out recap.html
  echo "$PWD/recap.html"
)
```

### Windows PowerShell

```powershell
$ErrorActionPreference = 'Stop'
$cpu = switch ([System.Runtime.InteropServices.RuntimeInformation]::OSArchitecture.ToString()) {
  'X64' { 'amd64' }
  'Arm64' { 'arm64' }
  default { throw 'Unsupported CPU' }
}
$dir = New-Item -Type Directory -Path (Join-Path $env:TEMP ([guid]::NewGuid().ToString()))
$exe = "agent-recap-windows-$cpu.exe"
$base = 'https://github.com/jimmyliao/agent-recap/releases/download/v0.2.0'
$path = Join-Path $dir.FullName $exe
$sums = Join-Path $dir.FullName 'SHA256SUMS'
Invoke-WebRequest "$base/SHA256SUMS" -OutFile $sums
Invoke-WebRequest "$base/$exe" -OutFile $path
$line = @(Get-Content $sums | Where-Object { ($_ -split '\s+')[1] -eq $exe })
if ($line.Count -ne 1 -or (Get-FileHash $path -Algorithm SHA256).Hash -ne ($line[0] -split '\s+')[0]) { throw 'Checksum mismatch' }
$report = Join-Path $dir.FullName 'recap.html'
& $path -agent all -year 2026 -out $report
if ($LASTEXITCODE -ne 0) { throw 'Generation failed' }
Write-Output $report
```

Move the report to a private folder to keep it. Click 播放年度回顧 to start a full-window slideshow. Use arrow keys to move, Space to pause, Esc to exit, or append #play to the file URL. To regenerate an existing Agent Recap, add -refresh. For one runtime use -agent agy, claude, codex or omp.

## Coverage and privacy

Supports macOS, Ubuntu and Windows on x64 and ARM64. No runtime dependency or network request from the generator. Unsigned binaries may be restricted by local policy. Download checksums detect transfer errors, not a compromised publisher.

The tool reads default home locations only. AGY uses .gemini/antigravity-cli/history.jsonl, Claude uses .claude/projects, Codex uses .codex/sessions, and OMP uses .omp/agent/sessions. Custom profiles, nested agents and nonstandard event formats can be absent. The optional project filter uses recorded working directories. It cannot verify account ownership. Without -root, all matching local projects are included. Timestamps use UTC+8. Identical session and event IDs count once per runtime. Missing event IDs fall back to timestamps and can collide. Codex exec runs are separate. The HTML contains aggregate counts and visible attribution. Open it locally and click Play.

Binary distribution only. See [LICENSE](LICENSE). Generated with [Agent Recap by Jimmy Liao](https://github.com/jimmyliao/agent-recap).
