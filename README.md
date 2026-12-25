<p align="center">
  <img src="https://ormus.solutions/mascot/pixellab_liquid_to_seed.gif" alt="Setup Env Skills" width="128" style="image-rendering: pixelated;" />
</p>

<h1 align="center">Setup Env Skills</h1>

<p align="center">
  <em>A Claude Code skill for setting up a project's development environment — requirements, dependencies, config, and a working first run.</em>
</p>

<p align="center">
  <a href="https://github.com/HermeticOrmus/setup-env-skills/stargazers"><img src="https://img.shields.io/github/stars/HermeticOrmus/setup-env-skills?style=flat-square&color=aa8142" alt="Stars" /></a>
  <a href="https://github.com/HermeticOrmus/setup-env-skills/blob/main/LICENSE"><img src="https://img.shields.io/github/license/HermeticOrmus/setup-env-skills?style=flat-square&color=aa8142" alt="License" /></a>
  <a href="https://github.com/HermeticOrmus/setup-env-skills/commits"><img src="https://img.shields.io/github/last-commit/HermeticOrmus/setup-env-skills?style=flat-square&color=aa8142" alt="Last Commit" /></a>
  <img src="https://img.shields.io/badge/Claude_Code-aa8142?style=flat-square&logo=anthropic&logoColor=white" alt="Claude Code" />
</p>

<p align="center">
  Install in one line: <code>claude plugin install setup-env --marketplace HermeticOrmus/setup-env-skills</code>. More ways in <a href="#install">Install</a>.
</p>

---

## The problem

"Works on my machine" starts with an undocumented setup. The person who built the environment installed a runtime, set some env vars, ran a migration, and never wrote it down. The next person clones the repo, runs the start command, and hits a wall: wrong Node version, missing system library, an env var nobody mentioned.

The fix is to treat setup as a reproducible procedure, not a one-time act of memory. Check what the project needs, install the right versions, configure what it reads at startup, verify with a run that actually works, and document the steps as you take them.

## The setup steps

| Step | What it does |
|---|---|
| Check requirements | Find the runtime, versions, and system dependencies the project needs |
| Install runtime and package manager | Install the version the project asks for, via a version manager |
| Install dependencies | Install from the lockfile so the graph matches |
| Configure env and config | Copy `.env.example`, fill every variable, generate local secrets |
| Verify with a first run | Build, test, and start, then observe rather than assume |
| Document what was done | Record steps, gotchas, and the common-command set |

Full protocol: [`CLAUDE.md`](CLAUDE.md). Worked setups: [`EXAMPLES.md`](EXAMPLES.md).

## Install

### One line, as a Claude Code plugin

```bash
claude plugin install setup-env --marketplace HermeticOrmus/setup-env-skills
```

This adds the repository as a plugin marketplace and installs its one plugin, `setup-env`, which carries the skill in [`skills/setup-env/`](skills/setup-env/). The skill loads as `/setup-env:setup-env`. The one-step form needs Claude Code 2.1.275 or later. On an older version, use two steps:

```bash
claude plugin marketplace add HermeticOrmus/setup-env-skills
claude plugin install setup-env@setup-env-skills
```

Check what was installed:

```bash
claude plugin details setup-env
```

### One line, with the `skills` CLI

The [`skills`](https://skills.sh/docs) CLI of the open agent skills ecosystem reads the same `skills/` directory. List what the repository offers, then install the skill for Claude Code into the current project:

```bash
npx skills add HermeticOrmus/setup-env-skills --list
npx skills add HermeticOrmus/setup-env-skills --skill setup-env -a claude-code -y
```

### Manual copy, as the fallback

Copy the skill folder into your personal skills directory:

```bash
git clone https://github.com/HermeticOrmus/setup-env-skills.git
mkdir -p ~/.claude/skills && cp -r setup-env-skills/skills/setup-env ~/.claude/skills/
```

### As a project CLAUDE.md

Drop [`CLAUDE.md`](CLAUDE.md) at the root of your repository. Claude Code picks it up automatically. Merge with existing project instructions if any.

```bash
curl -o CLAUDE.md https://raw.githubusercontent.com/HermeticOrmus/setup-env-skills/main/CLAUDE.md
```

### As a `/setup-env` slash command

Save [`CLAUDE.md`](CLAUDE.md) as a command file so you can invoke the protocol on demand:

```bash
mkdir -p ~/.claude/commands && curl -o ~/.claude/commands/setup-env.md https://raw.githubusercontent.com/HermeticOrmus/setup-env-skills/main/CLAUDE.md
```

Then run `/setup-env` in any Claude Code session to apply the protocol to the current project.

### In Cursor

See [`CURSOR.md`](CURSOR.md) for the Cursor-rule equivalent at [`.cursor/rules/setup-env.mdc`](.cursor/rules/setup-env.mdc).

### In other AI coding tools

If your tool reads a single instruction file at the project root, copy `CLAUDE.md` to whatever name your tool expects (`AGENTS.md`, `INSTRUCTIONS.md`, etc.).

## See also

- [`dx-audit-skills`](https://github.com/HermeticOrmus/dx-audit-skills): audit a project's developer experience, including how fast a new contributor gets from clone to first run

## Contributing

PRs welcome, especially additional worked setups in [`EXAMPLES.md`](EXAMPLES.md) for other stacks (Go, Rust, Ruby, Docker-Compose), translations of the README, and adaptations of `CURSOR.md` for other AI coding tools.

## License

MIT. Use it, fork it, merge it into your own CLAUDE.md.

---

## Part of the Libre Open-Source Stack for Claude Code

This repository is part of a growing family of open-source toolkits for Claude Code.

### Libre suite — comprehensive plugin bundles

- [LibreUIUX-Claude-Code](https://github.com/HermeticOrmus/LibreUIUX-Claude-Code) — UI/UX development (152 agents, 70 plugins, 76 commands, 74 skills)
- [LibreArch-Claude-Code](https://github.com/HermeticOrmus/LibreArch-Claude-Code) — Software architecture and system design
- [LibreCopy-Claude-Code](https://github.com/HermeticOrmus/LibreCopy-Claude-Code) — Technical writing and documentation engineering
- [LibreDevOps-Claude-Code](https://github.com/HermeticOrmus/LibreDevOps-Claude-Code) — DevOps engineering and infrastructure automation
- [LibreEmbed-Claude-Code](https://github.com/HermeticOrmus/LibreEmbed-Claude-Code) — Embedded systems, firmware, and IoT development
- [LibreFinTech-Claude-Code](https://github.com/HermeticOrmus/LibreFinTech-Claude-Code) — Financial technology development
- [LibreGEO-Claude-Code](https://github.com/HermeticOrmus/LibreGEO-Claude-Code) — AI-search optimization (ChatGPT, Perplexity, Gemini, Google AI Overviews)
- [LibreGameDev-Claude-Code](https://github.com/HermeticOrmus/LibreGameDev-Claude-Code) — Game development across Godot, Unity, Unreal
- [LibreMLOps-Claude-Code](https://github.com/HermeticOrmus/LibreMLOps-Claude-Code) — ML engineering and AI operations
- [LibreMobileDev-Claude-Code](https://github.com/HermeticOrmus/LibreMobileDev-Claude-Code) — Mobile app development (Flutter, React Native, native iOS, native Android)
- [LibreSecOps-Claude-Code](https://github.com/HermeticOrmus/LibreSecOps-Claude-Code) — Security operations
- [LibreSessionFlow-Claude-Code](https://github.com/HermeticOrmus/LibreSessionFlow-Claude-Code) — Session lifecycle: handoff, pickup, absorb, explore, close

### Skills mini-repos — single CLAUDE.md drop-ins

- [vibe-engineer-skills](https://github.com/HermeticOrmus/vibe-engineer-skills) — Direct AI codegen well: hypothesis before help, scoped prompts, validate before accepting
- [markdown-discipline-skills](https://github.com/HermeticOrmus/markdown-discipline-skills) — Strip AI-slop from markdown (no em dashes, no marketing fluff)
- [shell-safety-skills](https://github.com/HermeticOrmus/shell-safety-skills) — `set -euo pipefail` discipline plus 15 failure-mode examples
- [commit-standard-skills](https://github.com/HermeticOrmus/commit-standard-skills) — Ormus Commit Standard v1.0 plus commit-msg hook and commitlint
- [unwoke-skills](https://github.com/HermeticOrmus/unwoke-skills) — Strip AI theater (ten sins to eliminate, symmetric engagement)
- [python-conventions-skills](https://github.com/HermeticOrmus/python-conventions-skills) — Modern Python 3.11+ (types, pathlib, async, ruff, mypy, uv)
- [typescript-conventions-skills](https://github.com/HermeticOrmus/typescript-conventions-skills) — TypeScript strict mode, discriminated unions, Result types
- [hermetic-laws-skills](https://github.com/HermeticOrmus/hermetic-laws-skills) — Seven Hermetic Principles applied to engineering
- [riper-workflow-skills](https://github.com/HermeticOrmus/riper-workflow-skills) — Research / Innovate / Plan / Execute / Review systematic dev
- [six-day-cycle-skills](https://github.com/HermeticOrmus/six-day-cycle-skills) — Sustainable shipping cadence with mandatory rest
- [token-optimization-skills](https://github.com/HermeticOrmus/token-optimization-skills) — Claude Code token and context optimization
- [osint-skills](https://github.com/HermeticOrmus/osint-skills) — OSINT research methodology (multi-wave investigative spiral)
- [calcinate-skills](https://github.com/HermeticOrmus/calcinate-skills) — Stage 1 of the Magnum Opus (burn project bloat)
- [claude-md-overhaul-skills](https://github.com/HermeticOrmus/claude-md-overhaul-skills) — Audit CLAUDE.md and MEMORY.md against caps
- [session-handoff-skills](https://github.com/HermeticOrmus/session-handoff-skills) — Session handoff and pickup discipline
- [naming-skills](https://github.com/HermeticOrmus/naming-skills) — Product naming methodology (mine the brand's vocabulary)
- [magnum-opus-skills](https://github.com/HermeticOrmus/magnum-opus-skills) — Seven-stage alchemy applied to project transformation
- [mem-search-skills](https://github.com/HermeticOrmus/mem-search-skills) — Search claude-mem cross-session memory: search, filter, fetch
- [hypothesis-debugging-skills](https://github.com/HermeticOrmus/hypothesis-debugging-skills) — Hypothesis-driven debugging: reproduce, isolate, test, fix
- [vibe-proof-skills](https://github.com/HermeticOrmus/vibe-proof-skills) — Security hardening for vibe-coded full-stack apps
- [tdd-skills](https://github.com/HermeticOrmus/tdd-skills) — Test-driven development (Red-Green-Refactor) for JS/TS and Python
- [mars-skills](https://github.com/HermeticOrmus/mars-skills) — Production-readiness audit: the five mortal sins of vibe-coded MVPs
- [git-workflow-skills](https://github.com/HermeticOrmus/git-workflow-skills) — Clean git workflow: branch, atomic commits, reviewable PRs
- [code-review-skills](https://github.com/HermeticOrmus/code-review-skills) — Domain-aware code review: classify the code, then focus
- [code-comprehension-skills](https://github.com/HermeticOrmus/code-comprehension-skills) — Understand an unfamiliar codebase fast
- [dx-audit-skills](https://github.com/HermeticOrmus/dx-audit-skills) — Audit developer experience: docs, onboarding, tooling friction
- [automate-skills](https://github.com/HermeticOrmus/automate-skills) — Turn repetitive tasks into reliable automation scripts
- [quick-fix-skills](https://github.com/HermeticOrmus/quick-fix-skills) — Fast troubleshooting for common issues
- [prime-context-skills](https://github.com/HermeticOrmus/prime-context-skills) — Prime project context at the start of a session
- [auto-docs-skills](https://github.com/HermeticOrmus/auto-docs-skills) — Generate and maintain project documentation
- [learning-skills](https://github.com/HermeticOrmus/learning-skills) — Learn any technology: roadmaps, explanations, practice, cheatsheets, comparisons
- [linux-sysadmin-skills](https://github.com/HermeticOrmus/linux-sysadmin-skills) — Linux system administration: security, performance, diagnostics, monitoring, maintenance

### Template source

- [andrej-karpathy-skills](https://github.com/HermeticOrmus/andrej-karpathy-skills) — the canonical single-file CLAUDE.md pattern (fork of jiayuan_jy's original)

Star the family, not just one — that's how the suite stays coherent.
