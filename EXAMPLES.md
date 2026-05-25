# Examples

Two worked setups, each from a bare clone to a verified first run. Each follows the protocol in [`CLAUDE.md`](CLAUDE.md): check requirements, install runtime, install dependencies, configure, verify, document.

---

## 1. A Node and TypeScript project from a bare clone

**Scenario**: You cloned a TypeScript API server. The repo has a `package.json`, a `package-lock.json`, a `.env.example`, and an `.nvmrc`. Nothing runs yet.

### Check requirements

Read what the project pins:

```bash
cat .nvmrc          # 20.11.0
cat package.json    # "engines": { "node": ">=20" }, packageManager hints, scripts
```

The `package-lock.json` (not `pnpm-lock.yaml` or `yarn.lock`) tells you the package manager is npm. The `.env.example` lists `DATABASE_URL` and `PORT`. Check what is already installed:

```bash
node --version      # v18.19.0 (wrong major version)
```

The installed Node is v18; the project wants v20. That gap is the first thing to close.

### Install the runtime and package manager

Install the pinned version with the version manager rather than overwriting the system Node:

```bash
nvm install 20.11.0
nvm use 20.11.0
node --version      # v20.11.0
```

npm ships with Node, so no separate package-manager install is needed.

### Install dependencies

Install from the lockfile so the graph matches exactly:

```bash
npm ci
```

`npm ci` respects `package-lock.json` and fails loudly if it has drifted, which is what you want for a clean setup. `npm install` would silently rewrite the lockfile.

### Configure environment

Copy the example and fill every variable:

```bash
cp .env.example .env
```

`.env.example` lists `DATABASE_URL` and `PORT`. Set `PORT=3000` and point `DATABASE_URL` at a local database. Leave no variable blank, and do not invent a value for a secret you do not have; flag it instead.

### Verify with a working first run

Build, test, then start and observe:

```bash
npm run build       # tsc completes, no type errors
npm test            # suite green
npm run dev         # server logs "listening on :3000"
```

Then confirm it actually serves, rather than trusting the log line:

```bash
curl -s http://localhost:3000/health    # {"status":"ok"}
```

A 200 with the expected body is the verified first run. The setup is now done.

### Document what was done

Record the steps that worked: Node 20.11.0 via `nvm`, `npm ci`, `.env` from `.env.example` with `PORT` and `DATABASE_URL` set, build and test green, health endpoint returns ok. Note the gotcha worth saving: the system Node was v18 and the project needs v20, so the first symptom anyone hits is a version mismatch.

---

## 2. A Python project with a virtualenv

**Scenario**: You cloned a Python CLI tool. The repo has a `pyproject.toml`, a `requirements.txt`, and a `.env.example`. The system Python is shared across projects, so installing into it is a mistake.

### Check requirements

```bash
cat pyproject.toml   # requires-python = ">=3.11"
python3 --version    # Python 3.11.6 (satisfies the floor)
```

The `requirements.txt` is the dependency source. `pyproject.toml` pins the Python floor at 3.11, which the installed interpreter meets, so no version manager work is needed here.

### Install the runtime and package manager

Python 3.11 is already present and satisfies the floor, so the runtime step is just confirming it. `pip` ships with Python. The one thing to add is isolation: never install project dependencies into the system interpreter.

### Install dependencies

Create and activate a virtualenv first, then install:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

The virtualenv keeps this project's packages out of the system Python, so two projects with conflicting versions can coexist on one machine. Confirm the active interpreter is the venv one:

```bash
which python        # .../.venv/bin/python
```

### Configure environment

```bash
cp .env.example .env
```

Fill the variables the example lists (here, an `API_BASE_URL` and an `API_TOKEN`). Set the URL; leave the token as a clearly marked placeholder if you do not have a real one yet.

### Verify with a working first run

```bash
pytest               # suite green
python -m mytool --help   # CLI prints usage and exits 0
```

Running the entry point with `--help` proves the package is importable and the console script is wired. For a CLI, a clean `--help` is the verified first run.

### Document what was done

Record: Python 3.11 satisfied the floor, dependencies installed into `.venv` (activate before running anything), `.env` from `.env.example` with `API_BASE_URL` set and `API_TOKEN` left as a placeholder, `pytest` green, `--help` works. Note the gotcha: every session needs `source .venv/bin/activate` first, or the tool runs against the wrong interpreter.

---

## A note on the verify step

The cheap version of "verify" is reading an exit code. The real version is observing behavior: a health endpoint returning the right body, a page loading, a CLI printing usage. The difference matters because a process can start successfully and still be misconfigured: a server that boots but cannot reach its database, a CLI that imports but crashes on first real command.

A first run you watched succeed is the line between "I think it is set up" and "it is set up."

## Further reading

- [`dx-audit-skills`](https://github.com/HermeticOrmus/dx-audit-skills): once setup works, audit how fast a new contributor reaches it
