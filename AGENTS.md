# Compliance_Manager_API

Backend API repository (name only at present). See [README.md](README.md).

## Repository status

As of the initial commit, this tree contains **only** `README.md`. There is no application source, dependency manifest, Docker setup, or CI configuration. Lint, test, build, and dev-server commands cannot be defined until the stack is chosen and code is added.

## Cursor Cloud specific instructions

### What runs today

| Service | Required? | How to run |
|---------|-------------|------------|
| *(none)* | — | No processes are defined in this repository |

The VM already provides **git**, **Node.js 22** (via nvm), **pnpm/npm**, and **Python 3.12** for when manifests are added.

### Update script (automatic startup)

The registered VM update script is a no-op (`true`) because there are no dependency manifests to refresh. When `package.json`, `pyproject.toml`, `requirements.txt`, or similar files exist, **change the update script** to the appropriate install command (for example `pnpm install` or `pip install -r requirements.txt`) via the SetupVmEnvironment tool.

### When application code exists

After the first implementation lands, future agents should:

1. Read the root README and any stack-specific docs for install, dev, lint, test, and build commands.
2. Run the update script’s install step (or equivalent) before starting work.
3. Start any **required** backing services (database, cache, etc.) as documented in `docker-compose.yml` or README—do not add those to the update script.
4. Run lint and tests from documented scripts before considering work complete.

### Gotchas

- **Do not assume** Node, Python, or Docker without checking the repo—only manifests and docs define the stack.
- **E2E and hello-world demos** require runnable API entrypoints and documented setup; they are not possible on an empty stub repo.
