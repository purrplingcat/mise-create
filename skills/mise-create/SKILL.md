---
name: mise-create
description: Create a new project or safely retrofit an existing repository using the mise-env templates via the mise-create CLI. Use when the user asks to scaffold a new project, initialize mise/just/VS Code/agent configs, or add the mise-env template to an existing codebase.
---

# Creating & Retrofitting Projects with `mise-create`

Use this skill whenever the user wants to:
- Start a **new project** based on `mise-env` (`mise`, `just`, VS Code, Copilot & Claude configs).
- Retrofit `mise-env` into an **existing project** without overwriting current files.

## 1. Check Available Templates

```bash
mise-create --list
```

Built-in templates in `templates/` (passed via `--from <name>`):
- `base` — minimal `mise` + `just` + VS Code + Copilot/Claude base template (default)
- `dotnet` — .NET SDK (`dotnet restore`, `watch`, `test`, `format`, Debug/Release `build`, safe `.gitignore` keeping root `/bin/`)
- `go` — Go (`go mod download`, `run`, `test -race`, `vet`, `build`)
- `node-yarn` — Generic Node.js + Yarn + `mise.prod.toml`
- `nuxt` — Nuxt + Node.js + Yarn (`nuxt prepare`, `dev`, `typecheck`, `build`, `preview`)
- `nuxt-uv` — Fullstack monorepo (`frontend/` Nuxt + `backend/` Python `uv` with parallel `mise run dev`)
- `python-uv` — Python + `uv` with automatic `.venv`

You can also pass a local directory or remote Git/GitHub source via `--from`:
- `--from /path/to/template` — local directory
- `--from gh:owner/repo` (or `github:`, `gl:`, `gitlab:`, `cb:`, `codeberg:`) — remote repository
- `--from gh:owner/repo//templates/rust#v1.0` — subdirectory and optional branch/tag/commit
- `--from https://github.com/owner/repo.git` or `git@host:owner/repo.git` — any Git URL

Template inheritance is controlled by `mise-template.toml`:
- With `extends = "<parent>"`, `mise-create` resolves and applies the whole chain automatically.
- Without `mise-template.toml`, the source is treated as a **standalone / from-scratch template** (pass `--extends base` to layer it onto `base` explicitly).

## 2. Creating a New Project

1. Choose the target directory and appropriate `--from` template based on the user's request.
2. Run `mise-create` (optionally passing an ecosystem scaffolder after `--` so `mise` installs the pinned runtimes from `mise.toml` and runs it in one step; pass `-v` for per-layer file details):
   ```bash
   mise-create --git-init [--from <template>] <target-dir> [-- <scaffolder-command...>]
   ```
   Examples: `mise-create --from dotnet --git-init my-api -- dotnet new webapi`, `mise-create --from python-uv my-lib -- uv init --lib --no-readme`, `mise-create --from nuxt my-app -- npx nuxi@latest init . --force --packageManager yarn`. See `docs/scaffolders.md` for more stack-specific one-liners.
3. Customize the generated files for the user's actual project:
   - **`mise.toml`**: Pin concrete tool versions under `[tools]` (avoid `"latest"` in production repos to prevent unnecessary offline lookups).
   - **`justfile`**: Replace any remaining `TODO` recipes (`setup`, `dev`, `test`, `build`, `lint`) with real project commands.
   - **`README.md`** & **`AGENTS.md`**: Update with project-specific architecture and build/test commands.
4. Verify the new environment (remember agent shells are non-interactive):
   ```bash
   cd <target-dir>
   mise trust -q -a
   mise install
   mise run bootstrap
   mise exec -- just --list
   ```
   *(If `mise` is not on `PATH`, use `./bin/mise` on Linux/macOS or `.\bin\mise.cmd` on Windows.)*

## 3. Retrofitting an Existing Project (Non-Destructive)

1. **Inspect the existing repository first** to detect its stack (`nuxt.config.*` + `pyproject.toml` → `nuxt-uv`, `nuxt.config.*` → `nuxt`, `package.json` / `yarn.lock` → `node-yarn`, `pyproject.toml` / `uv.lock` → `python-uv`, `*.csproj` / `*.sln` → `dotnet`, `go.mod` → `go`) and see which config files already exist (`.gitignore`, `README.md`, `.vscode/settings.json`, `AGENTS.md`, `justfile`, `mise.toml`).
2. **Preview changes with `--dry-run`**:
   ```bash
   mise-create --dry-run [--from <template>] <target-dir>
   ```
3. **Apply safely** (never use `--force` on an existing repository unless the user explicitly asks):
   ```bash
   mise-create [--from <template>] <target-dir>
   ```
   `mise-create` automatically merges missing entries into `.gitignore` under `# mise-env` and skips every file that already exists.
4. **Selectively merge any skipped config files** reported in the summary:
   - **`.vscode/settings.json`**: Merge the `mise.*` keys and `terminal.integrated.*` profiles from `templates/base/.vscode/settings.json` without removing existing project settings.
   - **`AGENTS.md`**: Append the non-interactive `mise exec --` rules and repository conventions without losing existing instructions.
   - **`justfile` / `mise.toml`**: Integrate `[tasks.bootstrap]` and tool versions alongside existing recipes/tools.
   - Leave an existing `README.md` intact (or only add a concise Quick Start section if the user asks).
5. **Verify**:
   ```bash
   cd <target-dir>
   mise trust -q -a
   mise install
   mise exec -- just --list
   ```

## Guardrails

- Never hand-edit `bin/mise` or `bin/mise.cmd` (regenerate via `mise generate install-script --write ./bin/mise --windows`).
- Never break `source bin/activate` semantics.
- Never commit `.env`, `.env.*`, or `*.local.toml`.
