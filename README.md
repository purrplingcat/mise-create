# mise-env

A portable project template collection and `mise-create` CLI powered by [mise](https://mise.jdx.dev/) and [just](https://just.systems/)—for **creating new projects** and **safely retrofitting existing repositories**.

## Install & Use (`mise-create`)

### 1. Install once (`mise-create` CLI + global agent skill)

Clone this repository once (e.g. to `~/mise-env`) and run:

```bash
./scripts/mise-create --install
```

This links:
- **`~/.local/bin/mise-create`** → `scripts/mise-create` (CLI available from any directory),
- **`~/.agents/skills/mise-create`**, **`~/.claude/skills/mise-create`**, and **`~/.copilot/skills/mise-create`** → `skills/mise-create` (global Agent Skill so GitHub Copilot and Claude Code—including `/mise-create`—can scaffold or retrofit projects from any workspace).

Pulling updates in `mise-env` automatically updates the CLI, `templates/`, and the global skill. *(Use `--install --no-skills` for CLI only, or `--install-skills [dir]` for skills only.)*

### 2. Create a new project

```bash
# Minimal base template
mise-create --git-init ~/projects/my-app

# From a stack template (see `mise-create --list`)
mise-create --from nuxt --git-init ~/projects/my-nuxt-app
mise-create --from nuxt-uv --git-init ~/projects/my-fullstack-app
mise-create --from dotnet --git-init ~/projects/my-dotnet-app
mise-create --from python-uv --git-init ~/projects/my-python-app

# Or from a local directory or remote Git/GitHub repository
mise-create --from gh:user/my-templates//rust#v1.0 --git-init ~/projects/my-rust-app
mise-create --from gh:user/bare-overlay --extends base ~/projects/layered-app
```

Supported remote formats (for `--from`, `--extends`, and `extends` inside `mise-template.toml`): `gh:owner/repo` (or `github:`, `gl:`/`gitlab:`, `cb:`/`codeberg:`), `https://...`, `ssh://...`, `git@host:...`, `file://...`, with optional `//subpath` and `#branch-or-tag`. Pass `-v` / `--verbose` to inspect per-layer file actions.

### 3. Combine with external scaffolders in one command (`-- <cmd...>`)

Pass any ecosystem scaffolder after `--`—`mise-create` copies the template, installs the exact runtimes from `mise.toml`, and executes your scaffolder inside `mise exec` in a single command:

```bash
mise-create --from nuxt my-app -- npx nuxi@latest init . --force --packageManager yarn
mise-create --from dotnet --git-init my-api -- dotnet new webapi
mise-create --from python-uv my-lib -- uv init --lib --no-readme
mise-create --from go --git-init my-svc -- go mod init github.com/you/my-svc
```

See [docs/scaffolders.md](docs/scaffolders.md) for stack-by-stack recipes (`nuxi`, `nuxt-uv`, `npx`/`yarn create`, `uv init`, `dotnet new`, `go mod init`, and third-party GitHub starters).

### 4. Add to an existing project (non-destructive)

```bash
# Preview what will be copied, rendered, merged, or skipped
mise-create --dry-run ~/projects/existing-repo

# Apply (merges .gitignore, never overwrites existing files)
mise-create ~/projects/existing-repo

# Or run directly inside an existing project directory with a stack template:
mise-create --from nuxt .
```

See [docs/existing-project.md](docs/existing-project.md) for a step-by-step retrofit guide.

## How Templates & Inheritance Work (`mise-template.toml`)

`scripts/mise-create` has **no hardcoded file list** and uses an optional **`mise-template.toml`** manifest in any template or remote repository:

```toml
# Example: templates/nuxt/mise-template.toml (or your own GitHub template repo)
extends = "base"            # another template ("base", "nuxt"), relative path, or Git/GitHub URL
description = "Nuxt + Node.js 22 + Yarn 4"
```

- **With `extends = "..."`**: `mise-create` resolves the full multi-level inheritance chain automatically (child files override parent files, `.gitignore` merges across layers, circular references are detected).
- **Without `mise-template.toml`** (or without `extends`): the source is treated as a **standalone / from-scratch template**—nothing from `templates/base/` is silently mixed in. *(Pass `--extends base` if you explicitly want to layer a bare repo on top of `base`.)*
- `mise-template.toml` itself is **never copied** into generated projects.
- Any file ending in `.tmpl` (such as `README.md.tmpl`) is rendered with `{{PROJECT_NAME}}` and written without the `.tmpl` suffix.
- Symlinks and executable bits are preserved dynamically; `.git/` in cloned repos is always excluded.

## Available Templates

List templates anytime with `mise-create --list`:

| Template (`--from`) | Description |
| --- | --- |
| [templates/base/](templates/base/) | Core `mise` + `just` + VS Code + Copilot/Claude setup |
| [templates/dotnet/](templates/dotnet/) | .NET 9 SDK (`restore`, `watch`, `test`, `format`, Debug/Release `build`) |
| [templates/go/](templates/go/) | Go 1.24 (`go mod`, `run`, `test -race`, `vet`, `build`) |
| [templates/node-yarn/](templates/node-yarn/) | Generic Node.js 22 + Yarn 4 (`setup`, `dev`, `test`, `lint`, `build`) |
| [templates/nuxt/](templates/nuxt/) | Nuxt + Yarn (`prepare`, `dev`, `test`, `lint`, `typecheck`, `build`, `preview`) |
| [templates/nuxt-uv/](templates/nuxt-uv/) | Fullstack monorepo (`frontend/` Nuxt + `backend/` Python `uv`, parallel `mise run dev`) |
| [templates/python-uv/](templates/python-uv/) | Python 3.13 + `uv` with automatic `.venv` (`uv sync`, `pytest`, `ruff`, `uv build`) |

## Repository Layout

```text
.
├── docs/
│   ├── existing-project.md         # Step-by-step existing-repo retrofit guide
│   └── scaffolders.md              # Recipes for nuxi, npx, uv init, dotnet new, go mod init...
├── scripts/
│   └── mise-create                 # Generic template applier CLI & skill installer
├── skills/
│   └── mise-create/
│       └── SKILL.md                # Global Agent Skill for creating/retrofitting projects (Copilot & Claude)
└── templates/
    ├── base/                       # Core base template (default --from base)
    │   ├── .agents/skills/mise-env/
    │   │   └── SKILL.md            # Project Agent Skill for mise-env repos
    │   ├── .claude/
    │   │   ├── settings.json       # Claude Code SessionStart hook (mise hook-env)
    │   │   └── skills -> ../.agents/skills
    │   ├── .github/
    │   │   └── copilot-instructions.md
    │   ├── .mise/conf.d/
    │   │   └── project.toml        # Prompt vars, .env loading, ./bin in PATH
    │   ├── .vscode/                # extensions, settings, tasks, mcp
    │   ├── bin/                    # activate, mise, mise.cmd
    │   ├── .gitignore
    │   ├── .mcp.json               # Claude Code MCP config (mise mcp)
    │   ├── AGENTS.md
    │   ├── CLAUDE.md
    │   ├── README.md.tmpl
    │   ├── justfile
    │   ├── mise-template.toml
    │   └── mise.toml
    ├── dotnet/
    ├── go/
    ├── node-yarn/
    ├── nuxt/
    ├── nuxt-uv/
    └── python-uv/
```

## Quick Start (Inside a Generated Project)

### Linux / macOS (shell activation)

```bash
source bin/activate
mise run bootstrap
```

`bin/activate` uses your global `mise` if installed (or falls back to `./bin/mise`), trusts the project config, installs missing tools, loads `.mise/conf.d/project.toml` and `.env`, and prefixes your prompt with `[<project>:<env>]`.

### Without shell activation (Linux / macOS / Windows / CI)

```bash
# Linux / macOS
./bin/mise install
./bin/mise run bootstrap
```

```powershell
# Windows (PowerShell / cmd)
.\bin\mise.cmd install
.\bin\mise.cmd run bootstrap
```

Tools and caches are stored in the shared `mise` data directory (`~/.local/share/mise` on Linux/macOS, `%LOCALAPPDATA%\mise` on Windows), avoiding duplicate downloads across projects while isolating active versions per project via `mise.toml`.

## VS Code & AI Agent Integration (Included in `templates/base/`)

- **VS Code (`templates/base/.vscode/`):** Recommends `hverlin.mise-vscode`, `skellock.just`, and `tamasfe.even-better-toml`; auto-sources `bin/activate` in new terminals via default profiles **`mise (bash)`** (Linux) and **`mise (zsh)`** (macOS) with clean `automationProfile` shells for tasks; includes `bootstrap`, `dev`, `test`, `build`, and `mise:*` tasks plus `mise mcp` in `.vscode/mcp.json`.
- **GitHub Copilot & Claude Code:** Single source of truth in `AGENTS.md`, linked from `CLAUDE.md` (`@AGENTS.md`) and `.github/copilot-instructions.md`; Agent Skill in `.agents/skills/mise-env/SKILL.md` (with `.claude/skills -> ../.agents/skills`); Claude `SessionStart` hook in `.claude/settings.json`; `mise mcp` in `.vscode/mcp.json` and `.mcp.json`.

> **Tip (no global `mise` installed):** Point `"mise.binPath"` (and `command` in `.vscode/mcp.json`) to `${workspaceFolder}/bin/mise` (Linux/macOS) or `${workspaceFolder}\bin\mise.cmd` (Windows) if `mise` is not on your system `PATH`.
