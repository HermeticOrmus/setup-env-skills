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

### As a project CLAUDE.md

Drop [`CLAUDE.md`](CLAUDE.md) at the root of your repository. Claude Code picks it up automatically. Merge with existing project instructions if any.

```bash
curl -o CLAUDE.md https://raw.githubusercontent.com/HermeticOrmus/setup-env-skills/main/CLAUDE.md
```

### As a Claude Code skill

The same content is packaged as a skill under [`skills/setup-env/`](skills/setup-env/) for `~/.claude/skills/`. See the `SKILL.md` inside for installation.

### As a `/setup-env` slash command

Save [`CLAUDE.md`](CLAUDE.md) as a command file so you can invoke the protocol on demand:

```bash
curl -o ~/.claude/commands/setup-env.md https://raw.githubusercontent.com/HermeticOrmus/setup-env-skills/main/CLAUDE.md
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
