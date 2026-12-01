# Combining `mise-create` with Ecosystem Scaffolders

Pass any ecosystem scaffolder after `--` and `mise-create` handles everything in **one command**:
1. Scaffolds the `mise-env` template (`mise.toml`, `justfile`, `.vscode/`, Copilot/Claude configs, `.gitignore`).
2. Runs `mise trust` and `mise install` so **`mise.toml` controls the exact runtime versions** (`node`, `yarn`, `python`, `uv`, `dotnet`, `go`).
3. Executes your scaffolder inside `mise exec --` (no global runtimes required).

---

## Nuxt (`nuxi`)

```bash
mise-create --from nuxt my-nuxt-app -- npx nuxi@latest init . --force --packageManager yarn
```

> **Tip:** If `nuxi init . --force` overwrites `.gitignore`, run `mise-create --from nuxt my-nuxt-app` once more to re-append any missing `.gitignore` entries without touching your Nuxt files.

---

## Fullstack Nuxt + Python `uv` (`nuxt-uv`)

```bash
mise-create --from nuxt-uv --git-init my-fullstack-app -- bash -c 'npx nuxi@latest init frontend --packageManager yarn --gitInit=false && uv init backend --no-readme'
```

---

## Node.js / Vite / Next.js / Astro (`yarn create` / `npx`)

```bash
mise-create --from node-yarn --git-init my-web-app -- yarn init -y
# or: mise-create --from node-yarn --git-init my-web-app -- yarn create vite .
# or: mise-create --from node-yarn --git-init my-web-app -- npx create-next-app@latest .
# or: mise-create --from node-yarn --git-init my-web-app -- npm create astro@latest .
```

---

## Python (`uv init`)

```bash
mise-create --from python-uv my-py-app -- uv init --no-readme
# Library package:
mise-create --from python-uv my-py-lib -- uv init --lib --no-readme
```

---

## .NET (`dotnet new`)

Works with any `.NET` project type (`webapi`, `console`, `blazor`, `mvc`, `classlib`, `worker`, `sln`):

```bash
mise-create --from dotnet --git-init my-api -- dotnet new webapi -n MyApi
```

*(The `dotnet` template's `.gitignore` ignores `**/bin/Debug/` and `**/bin/Release/` while keeping root `/bin/activate` and `/bin/mise` tracked in Git.)*

---

## Go (`go mod init`)

```bash
mise-create --from go --git-init my-service -- go mod init github.com/you/my-service
```

---

## Third-Party GitHub Starters (`gh:owner/repo`)

Any GitHub repository without `mise-template.toml` is copied standalone (without `.git/` history), so you can pull a community starter and layer a `mise-env` template onto it cleanly:

```bash
mise-create --from gh:nuxt/starter my-app && mise-create --from nuxt --git-init my-app
```
