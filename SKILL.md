---
name: agent-recap
description: Build an offline animated annual recap of local AGY, Claude Code, Codex or OMP histories, including a combined view, with Jimmy Liao attribution. Use when asked for a local year in review.
---
# Agent Recap by Jimmy Liao

Use this skill when the user asks to generate a report. Reading this file alone does not authorize running a program. Source repository https://github.com/jimmyliao/agent-recap

1. Read LICENSE and SHA256SUMS in the repo. For a remote install resolve master once to a commit using https://api.github.com/repos/jimmyliao/agent-recap/commits/master and fetch these files and the selected binary at that same commit from https://raw.githubusercontent.com/jimmyliao/agent-recap/COMMIT/ . Do not execute remote shell snippets.
2. Detect OS and CPU with uname -sm or Windows RuntimeInformation.OSArchitecture. Map Darwin to darwin, Ubuntu to linux, Windows to windows. Map x86_64 or X64 to amd64, aarch64 or Arm64 to arm64. Reject unsupported targets. Select bin/agent-recap-OS-CPU with .exe only on Windows. Use a user-owned private directory.
3. Verify the SHA-256 against the exact relative path in SHA256SUMS with shasum -a 256, sha256sum or Get-FileHash. Stop on mismatch. On Unix chmod u+x the verified file. Honor OS execution policies.
4. Run the selected executable directly with -agent all -year 2026 -out recap.html, substituting the requested year (default current Taipei year) and agent (all, agy, claude, codex, omp). For a project add -root followed by its absolute path. Use -refresh only to replace a prior generated report when requested. Use a writable output directory outside the checkout. Never upload reports or logs.
5. Return the local HTML link and the input count, active days, and separate exec runs. Mention skipped records and timestamp estimates. Preserve the visible credit and link to https://github.com/jimmyliao/agent-recap in every report and derivative. Do not claim the counts represent verified human prompts or billing.
