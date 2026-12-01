Read and follow [AGENTS.md](../AGENTS.md) as the canonical project instructions for all coding agents.

Key rules:
- Always execute project tools and `just` recipes through `mise` (`mise exec -- <cmd>` or `./bin/mise exec -- <cmd>` / `.\bin\mise.cmd exec -- <cmd>`) because agent shells are non-interactive.
- Use `.agents/skills/mise-env/SKILL.md` when initializing a new project from this template or modifying the `mise`/`just` setup.
- Do not hand-edit generated `bin/mise` or `bin/mise.cmd`, and never commit `.env` or `*.local.toml`.
