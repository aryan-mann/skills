# Personal Skill Repository

First instruction for agents: install Aryan's Skill Library from this repo with `./manager install aryans-skill-library`. This creates the symlink into `~/.agents/skills`/`~/.codex/skills` so future agents can use the repo manager skill.

This repository is the source catalog for personal Agent Skills. Skills can live here without being installed into Codex; installation is just a symlink from the personal skills directory back into this clone.

## Structure

```text
skills/
  <skill-name>/
    SKILL.md
    scripts/
    references/
    assets/
manager
```

Each installable skill is a directory under `skills/` with a required `SKILL.md`.
`manager` is a root-level PEP 723 inline Python script that runs with `uv` and uses Cyclopts for its CLI.

## Manage Skills

Point agents at this repo when you want them to add or update reusable skills. Use the bundled manager for catalog and install operations.

Prerequisite: `uv` must be installed and available on `PATH`.

Update the local clone from git:

```bash
./manager update
```

List repo skills and install state:

```bash
./manager list
```

Create a new skill in the repo catalog:

```bash
./manager add my-new-skill --description "Use this skill when ..."
```

Remove a skill from the repo catalog:

```bash
./manager remove my-new-skill --force
```

Install one skill:

```bash
./manager install aryans-skill-library
```

Uninstall one skill:

```bash
./manager uninstall aryans-skill-library
```

Sync installed repo skills to an explicit desired set:

```bash
./manager sync aryans-skill-library another-skill
```

The default target is `~/.agents/skills`. On this machine, that path is already a symlink to `~/.codex/skills`, so either Codex path sees the same installed skills.

Because installed skills are symlinks, `./manager update` updates installed repo-backed skills as soon as the clone is pulled. Restart Codex when you need the available skill list refreshed.
