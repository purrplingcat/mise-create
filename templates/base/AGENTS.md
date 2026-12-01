# AGENTS.md

Instructions for AI coding agents working in this repository (GitHub Copilot, Claude Code, Codex, and other `AGENTS.md`-compatible agents).

## Environment & Running Commands

Coding agents execute commands in **non-interactive shells**, where `~/.bashrc`, `~/.zshrc`, and `bin/activate` do not run automatically. Always run project tools and task recipes through `mise` so the declared runtimes, `PATH`, `.mise/conf.d/project.toml`, and `.env` are loaded:

- **Linux / macOS:** `mise exec -- <command>` (or `./bin/mise exec -- <command>` if `mise` is not on `PATH`)
- **Windows:** `mise exec -- <command>` (or `.\bin\mise.cmd exec -- <command>`)
- **Bootstrap / setup:** `mise run bootstrap` (runs `just setup`)
- **Common workflows:**
  - `mise exec -- just --list` — list available recipes
  - `mise exec -- just setup` — install project dependencies
  - `mise exec -- just dev` — run the development environment
  - `mise exec -- just test` — run tests
  - `mise exec -- just build` — build for the active `MISE_ENV` (override with `MISE_ENV=prod mise exec -- just build`)
- **Installing missing tools:** `mise install` (never assume globally installed runtimes match `mise.toml`).
- **Concise task output:** Set `MISE_TASK_OUTPUT=summary` when running verbose `mise` tasks if needed.

## Repository Layout & Rules

| Path | Role & Rules |
| --- | --- |
| `mise.toml` | Project tools, default `MISE_ENV`, and `mise` tasks (`bootstrap`). Pin concrete tool versions when initializing real projects. |
| `.mise/conf.d/project.toml` | Shared project env (`PROMPT_PROJECT`, `PROMPT_MISE_ENV`, `.env` autoloading, `./bin` in `PATH`). Add modular configs in `.mise/conf.d/` and custom tasks in `.mise/tasks/`. |
| `justfile` | Project command entrypoints (`setup`, `dev`, `test`, `build`). Cross-platform (`windows-shell` configured). |
| `bin/activate` | Interactive `bash`/`zsh` activation helper meant to be **sourced** (`source bin/activate`). Do not break `source` semantics. |
| `bin/mise`, `bin/mise.cmd` | Generated self-bootstrapping `mise` wrappers. **Do not hand-edit**—regenerate with `mise generate install-script --write ./bin/mise --windows`. |
| `.vscode/` | VS Code settings, recommended extensions (`hverlin.mise-vscode`, `skellock.just`, `tamasfe.even-better-toml`), tasks, and MCP config (`.vscode/mcp.json`). |
| `.claude/` | Claude Code `SessionStart` hook (`.claude/settings.json`) and `.claude/skills` symlink pointing to `.agents/skills`. |
| `.mcp.json` | Claude Code project MCP configuration exposing `mise mcp`. |
| `.github/copilot-instructions.md` | GitHub Copilot entrypoint pointing to this file. |

### Secrets & Local Overrides

- Never commit `.env`, `.env.*`, or `*.local.toml` (e.g., `mise.local.toml`)—they are gitignored.
- Put shared non-secret defaults in `mise.toml` or `mise.<env>.toml`; put personal overrides in `mise.local.toml` and secrets in `.env`.
- `.vscode/mise-tools/` is gitignored for `hverlin.mise-vscode` tool symlinks.

## Agent Skills & MCP

- **Project skills** live in `.agents/skills/` (symlinked from `.claude/skills` for Claude Code, and auto-discovered by GitHub Copilot):
  - `.agents/skills/mise-env/SKILL.md` — workflow for initializing a new project from this template, managing `mise`/`just`, syncing tool skills, and updating wrappers.
- **Tool-bundled skills (`mise skills`):** Active `packslip:` tools may ship version-matched `SKILL.md` files. Inspect with `mise skills ls` and link into `.agents/skills` with `mise skills sync`.
- **Mise MCP server (`mise mcp`):** Configured in `.vscode/mcp.json` (VS Code / Copilot) and `.mcp.json` (Claude Code), exposing `mise://tools`, `mise://tasks`, `mise://env`, `mise://config`, and trusted task execution.
