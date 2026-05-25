# CLAUDE.md

A protocol for setting up a project's development environment from a bare clone to a working first run. Merge with project-specific instructions as needed.

The goal is a setup that someone else can reproduce. "Works on my machine" starts with an undocumented setup; this protocol documents it as it happens.

**Tradeoff**: This biases toward verifying each step over assuming it worked. For a project you set up yesterday, use judgment.

## 1. Check requirements

Find what the project needs before installing anything.

- Read the project's own docs first: `README`, `CONTRIBUTING`, `.tool-versions`, `engines` in `package.json`, `python_requires` in `pyproject.toml` or `setup.py`, `go.mod`, `Cargo.toml`, `Gemfile`.
- Note the required runtime and its version. A version mismatch is the most common setup failure.
- Note system-level dependencies (a database, a C toolchain, image libraries, a message broker).
- Compare against what is already installed. Report the gaps before closing them.

```bash
node --version
python3 --version
git --version
```

## 2. Install the runtime and package manager

Install the version the project asks for, not the latest.

- Prefer a version manager over a system-wide install: `nvm` for Node, `pyenv` for Python, `rbenv` for Ruby, `rustup` for Rust. Version managers let one machine hold several projects with different version needs.
- Install the package manager the project uses, not a substitute. A `pnpm-lock.yaml` means `pnpm`; a `poetry.lock` means `poetry`. Using the wrong one regenerates the lockfile and changes the dependency graph.
- For system dependencies, use the platform package manager (`apt`, `brew`, `dnf`) and record the exact package names.

## 3. Install dependencies

Install from the lockfile so the dependency graph matches the project's.

```bash
npm ci          # respects package-lock.json exactly
pip install -r requirements.txt
```

- Use the lockfile-respecting command (`npm ci`, not `npm install`; `poetry install`, not `poetry add`) so versions match the committed graph.
- For Python, create an isolated environment first (`python3 -m venv .venv` then activate) so project dependencies do not collide with the system interpreter.
- If install fails, read the first error, not the last. A native build failure near the top often cascades into a wall of unrelated errors below.

## 4. Configure environment and config files

Set the configuration the project reads at startup.

- Copy the example file: `.env.example` to `.env`. Fill in every variable the example lists.
- For each variable, find what value it expects. A connection string, an API key, a port. Leave a clear placeholder where a real secret is missing rather than inventing one.
- Generate any local secrets or keys the project needs (app key, JWT secret).
- Apply config files the project expects to exist locally (a local settings file, an editor config). Do not commit secrets.

## 5. Verify with a working first run

The setup is not done until something runs.

- Run the build if there is one. A clean build proves dependencies resolved.
- Run the test suite. A green suite proves the wiring is sound.
- Start the dev server or run the CLI entry point. Then observe it, do not just read the exit code: hit the health endpoint, load a page, run the command with `--help`.

```bash
npm run build
npm test
npm run dev
```

- If a step fails, treat the failure as the next task. Read the error, form a hypothesis about which earlier step it traces to (wrong runtime version, missing env var, missing system dependency), and fix that step rather than working around the symptom.

## 6. Document what was done

Record the setup so the next person reproduces it without rediscovery.

- Write the exact steps that worked: runtime version installed, system packages added, env vars set, commands run.
- Note anything that was not obvious from the project's own docs: an undocumented system dependency, a version pin that mattered, a config value that had to be a specific shape.
- List the common-command set: build, test, run, lint.
- Record fixes for problems hit along the way (port conflict, permission error, version mismatch) so the next person does not hit them blind.

---

## Apply this protocol when

- Setting up a project from a fresh clone
- Onboarding onto an unfamiliar codebase
- Reproducing a "works on my machine" environment elsewhere
- Standing up a new runtime or toolchain for the first time

---

**License**: MIT. Use it, fork it, merge it into your own.
