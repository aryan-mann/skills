---
name: aryans-skill-library
description: Manage a personal repository of Codex or Agent Skills as a source catalog by updating the git clone, listing repo skills, adding or removing catalog skills, and installing selected skills as symlinks into ~/.agents/skills or ~/.codex/skills.
metadata:
  short-description: Manage Aryan's skill repo
---

# Aryan's Skill Library

Use this skill when the user wants to manage skills from `/Users/aryan/create/soft/skills`, point an agent at the personal skills repository, update the local clone from git, list available repo skills, add or remove catalog skills, or choose which skills are installed into the personal Agent Skills directory.

The repository is the source catalog. Installed skills are only a selected subset represented by symlinks from `~/.agents/skills` into this clone.

## Workflow

1. Use the repo CLI instead of hand-writing symlinks. `manager` is a root-level PEP 723 inline Python script that runs with `uv` and uses Cyclopts for command parsing:

   ```bash
   /Users/aryan/create/soft/skills/manager update
   /Users/aryan/create/soft/skills/manager list
   /Users/aryan/create/soft/skills/manager add <skill-name> --description "Use this skill when ..."
   /Users/aryan/create/soft/skills/manager remove <skill-name> --force
   /Users/aryan/create/soft/skills/manager install <skill-name>
   /Users/aryan/create/soft/skills/manager uninstall <skill-name>
   /Users/aryan/create/soft/skills/manager sync <skill-name> [...]
   ```

2. Prefer `~/.agents/skills` as the install target unless the user asks for a different target. On this machine, `~/.agents/skills` points to `~/.codex/skills`.

3. When the user asks to update all skills from the repo, run `update`. This performs `git pull --ff-only` in the repository clone. Existing symlink installs then point at the updated files automatically.

4. When the user asks what skills exist, run `list`. Do not list only `~/.agents/skills`; that directory is the installed subset, not the full catalog.

5. Installs should be symlinks back to `skills/<skill-name>/` in this repository, not copies.

6. After installing, uninstalling, syncing, adding, removing, or updating skills, tell the user to restart Codex if they need the skill list refreshed.

## Commands

- `update`: pull the latest repo changes with `git pull --ff-only`.
- `list`: show every skill in the repo catalog and whether it is installed.
- `add <skill-name> --description "...": create a new `skills/<skill-name>/SKILL.md` scaffold in the repo catalog.
- `remove <skill-name> --force`: remove a skill from the repo catalog and unlink it first if it is installed from this repo.
- `install <skill-name> [...]`: symlink selected repo skills into the target.
- `uninstall <skill-name> [...]`: remove installed symlinks for selected repo skills. Refuses to remove non-symlink directories unless `--force` is passed.
- `sync <skill-name> [...]`: make the installed repo-managed symlink set exactly match the provided names.
- `where`: print the repo root, skill source directory, and resolved target directory.
