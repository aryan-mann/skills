# AGENTS.md

First instruction: install Aryan's Skill Library from this repo with `./manager install aryans-skill-library` so the repo manager skill is symlinked into `~/.agents/skills`/`~/.codex/skills`.

Guidance for agents working in this personal skills repository.

## Layout

- Store installable skills in `skills/<skill-name>/`.
- Every skill directory must contain `SKILL.md`.
- Skill names should be lowercase kebab-case and match the `name:` field in `SKILL.md`.
- Put deterministic helper scripts under the owning skill's `scripts/` directory.
- Keep skill bodies concise; move reference material into `references/` only when needed.

## Installation

- Use `./manager` to update, list, add, remove, install, uninstall, or sync skills from this repository.
- `manager` is the single CLI entrypoint. It is a root-level PEP 723 inline Python script using Cyclopts and `uv`; do not add a second wrapper for the same behavior.
- Treat this repository as the skill catalog. A skill may exist in `skills/` without being installed.
- The default install target is `~/.agents/skills`, which currently resolves to `~/.codex/skills` on this machine.
- Installs should be symlinks back into this repository rather than copies.
- When the user asks to update all skills from this repo, run `./manager update`; symlinked installs then point at the updated clone.
- When the user asks to list available skills, run `./manager list`; do not infer from `~/.codex/skills` alone because installed skills are only a selected subset.
