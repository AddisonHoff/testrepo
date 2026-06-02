# AGENTS.md

Guidance for AI agents working in this repository.

## Project overview

`testrepo` is a minimal Git placeholder repository. It contains a single tracked file, `test.txt` (currently empty). There is no application code, package manifest, Docker setup, or CI configuration.

## Cursor Cloud specific instructions

### Services

| Service | Required? | Notes |
|---------|-----------|--------|
| *(none)* | No | No databases, APIs, or dev servers are defined in this repo. |

### Startup

No long-running services need to be started for development or testing in the current tree.

### Lint / test / build

No lint, test, or build commands are configured. Skip these unless new tooling is added (for example `package.json`, `Makefile`, or `.github/workflows`).

### Git workflow (primary “product”)

The repository’s purpose is Git-based verification. Useful checks:

```bash
git status
git fetch origin
git branch -a
```

### When real application code is added

Update this section and the VM `update_script` when manifests appear:

- **Node:** `package.json` → `npm install` or lockfile-appropriate install (`pnpm install`, `yarn install`)
- **Python:** `requirements.txt` or `pyproject.toml` → `pip install -r requirements.txt` or `pip install -e .`
- **Docker:** document `docker compose up` here; do not add compose startup to the VM update script.

### Gotchas

- Both `master` and `origin/newBranch` currently point at the same single-file tree.
- There is no `README.md`; rely on this file and repo layout until documentation is added.
