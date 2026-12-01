---
name: mise-env
description: Work inside an initialized mise + just project—run commands in non-interactive agent shells, manage runtimes and environments in mise.toml/.mise/conf.d/, sync tool-bundled agent skills, and update bundled mise wrappers.
---

# Working Inside a `mise-env` Project

Use this skill when working inside a repository that uses the `mise-env` setup (`mise.toml`, `.mise/conf.d/project.toml`, `justfile`, `bin/activate`, `bin/mise`).

## 1. Running Commands in Non-Interactive Agent Shells

Agent shells do not run `~/.bashrc`, `~/.zshrc`, or `bin/activate`. Always invoke project tools through `mise`:

```bash
# Prefer system mise if available, otherwise fall back to the bundled wrapper
mise exec -- just --list
./bin/mise exec -- just test      # Linux/macOS fallback
```

On Windows:

```powershell
.\bin\mise.cmd exec -- just test
```

Use `mise run bootstrap` to execute `just setup`, and `MISE_TASK_OUTPUT=summary` if you need compact output.

## 2. Managing Tools, Tasks, and Environments

1. **Runtimes & CLI tools (`mise.toml`)**:
   - Declare project tools under `[tools]` and prefer pinned versions over `"latest"` in production repos to avoid remote version lookups when offline.
   - Run `mise install` after modifying `[tools]`.
2. **Project recipes (`justfile`)**:
   - Keep `setup`, `dev`, `test`, `build` (and optional `lint`) wired to real project commands.
   - Keep `set windows-shell := ["powershell.exe", "-NoLogo", "-Command"]` and cross-platform commands where possible.
   - Reference `{{ env('MISE_ENV', 'default') }}` when behavior depends on the active `mise` environment.
3. **Environment layering & secrets**:
   - Shared project defaults belong in `mise.toml`, `.mise/conf.d/*.toml`, or environment-specific files (`mise.prod.toml`, `mise.staging.toml`, activated via `MISE_ENV=prod`).
   - Add reusable mise tasks under `.mise/tasks/` if needed.
   - Override the `[project:env]` prompt label by setting `MISE_PROJECT` in `mise.toml` or `.env`.
   - Keep local secrets in `.env` and personal overrides in `mise.local.toml` (both gitignored).

## 3. Syncing Tool-Bundled Agent Skills (`mise skills`)

Tools installed via `mise`'s `packslip:` backend can bundle version-matched `SKILL.md` files:

```bash
mise skills ls                # List skills provided by active tools
mise skills sync --prune      # Link into .agents/skills (and .claude/skills symlink)
```

Mise only manages its own symlinks into its installs directory and leaves committed real directories (such as `.agents/skills/mise-env/`) untouched.

## 4. Updating Bundled `mise` Wrappers

Never hand-edit `bin/mise` or `bin/mise.cmd`. Regenerate both from `mise` (without `--localize`, so tools share the user's `MISE_DATA_DIR` across projects):

```bash
mise generate install-script --write ./bin/mise --windows
```

In CI environments requiring strictly workspace-local storage (e.g., read-only `$HOME`), override `MISE_DATA_DIR`, `MISE_CACHE_DIR`, and `MISE_INSTALL_PATH` in the CI job environment instead of baking `--localize` into the wrapper.
