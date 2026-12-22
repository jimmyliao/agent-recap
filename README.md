# Agent Recap · Jimmy Liao

Ask a coding agent with local file and executable access to do this:

> Read https://github.com/jimmyliao/agent-recap/blob/master/SKILL.md and generate my combined annual recap locally. Download only the matching binary, verify its SHA-256, then open the HTML. Keep all data on my machine.

For a single runtime, replace “combined” with AGY, Claude, Codex or OMP. See [SKILL.md](SKILL.md) for setup and flags. The repository URL is the intended distribution location. For offline use extract the bundle and point your agent at its SKILL.md.

Example on Apple Silicon after verifying the checksum

    ./bin/agent-recap-darwin-arm64 -agent claude -year 2026 -out ../claude.html

Supports macOS, Ubuntu and Windows on x64 and ARM64. No runtime dependency or network request from the generator. Unsigned binaries may be restricted by local policy. Download checksums detect transfer errors, not a compromised publisher.

The tool reads default home locations only. AGY uses .gemini/antigravity-cli/history.jsonl, Claude uses .claude/projects, Codex uses .codex/sessions, and OMP uses .omp/agent/sessions. Custom profiles, nested agents and nonstandard event formats can be absent. The optional project filter uses recorded working directories. It cannot verify account ownership. Without -root, all matching local projects are included. Timestamps use UTC+8. Identical session and event IDs count once per runtime. Missing event IDs fall back to timestamps and can collide. Codex exec runs are separate. The HTML contains aggregate counts and visible attribution. Open it locally and click Play.

Binary distribution only. See [LICENSE](LICENSE). Generated with [Agent Recap by Jimmy Liao](https://github.com/jimmyliao/agent-recap).
