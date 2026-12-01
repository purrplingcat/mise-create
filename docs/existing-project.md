# Retrofitting `mise-env` into an Existing Project

This guide walks through adding `mise-env` to an existing repository **without overwriting** your current files (`.gitignore`, `README.md`, `.vscode/settings.json`, `AGENTS.md`, `justfile`, etc.).

## 1. Preview what will be added or skipped

With `mise-create` installed (`./scripts/mise-create --install`), run a dry run against your existing project:

```bash
mise-create --dry-run /path/to/existing-project
```

You can also choose a stack preset (`mise-create --list`) if your project does not already have a `mise.toml` or `justfile`:

```bash
mise-create --dry-run --from nuxt /path/to/existing-project
```

## 2. Apply the template safely

```bash
mise-create --from nuxt /path/to/existing-project
# Or from inside the project directory:
mise-create --from nuxt .
```

What `mise-create` does on an existing project:
- **Copies** missing files from the selected template and its `extends` chain (e.g. `templates/base/`), never copying `mise-template.toml`.
- **Merges `.gitignore`** by appending only missing lines under a `# mise-env` section (never overwrites your existing rules).
- **Skips any file that already exists** (such as `README.md`, `.vscode/settings.json`, `AGENTS.md`, or `justfile`) and lists them at the end so you can merge only the settings you want.

## 3. Merge any skipped files (if applicable)

If your repository already had:
- **`.vscode/settings.json`**: Copy the `mise.*` keys and `terminal.integrated.*` profiles from `mise-env/templates/base/.vscode/settings.json` into your existing file.
- **`AGENTS.md`**: Append the `mise exec --` non-interactive shell instructions from `mise-env/templates/base/AGENTS.md`.
- **`justfile` / `mise.toml`**: Ensure `[tasks.bootstrap]` points to your project's setup command (or `just setup`) and pin your project's runtimes in `mise.toml`.

## 4. Activate & verify

```bash
cd /path/to/existing-project
source bin/activate
mise run bootstrap
mise exec -- just --list
```
