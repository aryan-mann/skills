---
name: terminal-processes
description: Read this skill anytime an agent needs to run commands for long-running terminal processes, especially commands expected to take more than 5 minutes, dev servers, interactive work where the user might need to jump in such as password prompts, or interactive CLIs.
---

# Terminal Processes

Use Zellij as the terminal control plane for commands that are long-running, interactive, or likely to need user intervention.

## Prerequisite

Require Zellij 0.44.0 or newer. Before using this skill, check:

```bash
zellij --version
```

Success prints a version such as `zellij 0.44.3`. If Zellij is missing or older than `0.44.0`, ask the user to install or update Zellij before using this skill. The commands below rely on newer pane IDs, pane targeting, and capture behavior.

## Canonical Layout

Use one canonical Zellij session per repository or workspace.

- Derive the session name from the repository root folder name unless `AGENTS.md`, repository instructions, or the user explicitly provide session names.
- Run every command related to that repository inside its canonical session.
- For a monorepo, give each subrepo or app its own tab inside the repository session unless instructions provide tab names.
- For separate long-running or interactive jobs inside a subrepo, create named panes inside that subrepo tab unless instructions provide pane names.

For example, if a monorepo at `/work/acme-suite` contains `webapp/` and `api/`, use one session for the repository and one tab per subrepo:

```text
session: acme-suite
tab: webapp
pane: dev server
pane: typecheck

tab: api
pane: dev server
pane: worker
```

## Naming

- Session: `{project_name}`, such as `acme-suite`.
- Tab: `{subrepo_or_app_name}`, such as `webapp`.
- Pane: `{job_name}`, such as `dev server`, `worker`, `logs`, or another concise purpose.

For a non-monorepo, use a single tab named after the main app, package, or repository when that is the clearest place to group work.

## Zellij Workflow

Use Zellij 0.44.0 or newer so pane creation returns pane IDs and pane capture can target a specific pane.

1. Ensure the canonical session exists.

```bash
zellij attach {project_name} --create-background
```

Success creates the session if needed and returns without attaching the current shell. Failure usually means Zellij is missing, too old, or could not create a session. Side effect: a new detached session may be created.

2. Inspect the current session before creating duplicate tabs or panes.

```bash
zellij list-sessions --short --no-formatting
zellij action list-tabs --json --panes --state
zellij action list-panes --json --tab --command --state
```

Success prints the known sessions, tab IDs, pane IDs, pane names, running commands, and state. Failure can mean no active/default session is addressable from the current shell. Side effect: read-only.

3. Create a subrepo tab when it is missing and keep the returned tab ID.

```bash
zellij action new-tab --name {subrepo_name} --cwd {project_root}
```

Success prints the new numeric tab ID. Failure usually means no active/default session is addressable or the command syntax is invalid. Side effect: creates a new tab and an initial shell pane.

4. Start each long-running or interactive process in a named pane in the subrepo tab.

```bash
zellij action new-pane --tab-id {tab_id} --name "{job_name}" --cwd {project_root} -- {command}
```

Success prints the new pane ID, such as `terminal_2`. Failure usually means the tab ID is wrong, the session is unavailable, or the command cannot be launched. Side effect: starts the command in a new pane and leaves it running unless the command exits.

5. Capture or inspect a pane by its returned pane ID.

```bash
zellij action dump-screen --pane-id {pane_id} --full | tail -n 200
zellij action list-panes --json --tab --command --state
```

Success prints the pane output or pane metadata. Failure usually means the pane ID no longer exists. Side effect: read-only.

Prefer IDs returned by `new-tab`, `new-pane`, and `list-panes` over focus-based commands. If Zellij creates an extra blank tab or shell pane during setup, close that specific tab or pane by ID after confirming it is not running useful work.

```bash
zellij action close-pane --pane-id {pane_id}
zellij action close-tab-by-id {tab_id}
```

Success closes the targeted pane or tab. Failure usually means the ID no longer exists. Side effect: terminates anything running in that pane or tab, so only close work the agent created for bounded tasks or work the user asked to stop.

## Screen Capture

Capture a pane by ID. Without `--full`, Zellij dumps the visible viewport. With `--full`, it includes the pane scrollback.

```bash
# Visible viewport only
zellij action dump-screen --pane-id {pane_id}

# Full scrollback plus viewport, bounded to recent output
zellij action dump-screen --pane-id {pane_id} --full | tail -n 200

# Full scrollback plus viewport, unbounded
zellij action dump-screen --pane-id {pane_id} --full

# Save a capture to a file when a persistent artifact is useful
zellij action dump-screen --pane-id {pane_id} --full --path {output_path}
```

Success prints or writes the pane content. Failure usually means the pane ID no longer exists. Side effect: read-only unless `--path` is used, which writes or overwrites the target file.

Use `--full | tail -n 200` first when inspecting long-running process logs. Increase the line count only when needed. Use unbounded `--full` only when earlier history is necessary. Use viewport capture when the current prompt or screen state matters more than history.

## Input

Use `write-chars` for literal text and `send-keys` for terminal keys. Always target the pane by ID.

```bash
# Type literal text without pressing Enter
zellij action write-chars --pane-id {pane_id} "literal text"

# Press Enter or another named key
zellij action send-keys --pane-id {pane_id} Enter

# Send common control keys
zellij action send-keys --pane-id {pane_id} "Ctrl c"
zellij action send-keys --pane-id {pane_id} "Ctrl u"
```

Success sends bytes or key events to the target pane. Failure usually means the pane ID no longer exists or the key name is invalid. Side effect: mutates the running terminal process exactly as if a user typed into it.

For prompts, capture the pane first, send only the intended input, then capture again to verify the prompt accepted it. Do not send passwords, tokens, or irreversible choices unless the user explicitly provided that input for the prompt.

## Deleting And Correcting Input

Use `Backspace` for character-level correction and `Ctrl u` for clearing the current input line before retyping it.

```bash
# Delete one character before the cursor
zellij action send-keys --pane-id {pane_id} Backspace

# Clear the current prompt line
zellij action send-keys --pane-id {pane_id} "Ctrl u"
```

Success changes the current input line in the target pane. Failure usually means the pane ID no longer exists or the key name is invalid. Side effect: deletes user-visible prompt input; it does not usually affect already-submitted commands.

If a prompt or selector is polluted with accidental input, prefer `Ctrl u`, `Esc`, or restarting the pane over clever cleanup. Capture before and after cleanup so the next action is based on the actual terminal state.

## Interrupting And Cleanup

Use `Ctrl c` to interrupt a running command when the user asks to stop it, when cleaning up a temporary pane created for the task, or when a command is clearly stuck and interruption is the intended next step.

```bash
zellij action send-keys --pane-id {pane_id} "Ctrl c"
zellij action dump-screen --pane-id {pane_id} --full | tail -n 200
zellij action list-panes --json --tab --command --state
```

Success sends an interrupt and then prints updated output and metadata. Failure usually means the pane ID no longer exists. Side effect: can terminate, cancel, or partially stop the running process, depending on how it handles `Ctrl c`.

After interrupting, verify whether the pane is still running, returned to a prompt, or exited. Close only panes that the agent created for bounded work or panes the user explicitly asked to close.

```bash
zellij action close-pane --pane-id {pane_id}
```

Success closes the target pane. Failure usually means the pane ID no longer exists. Side effect: terminates anything still running in that pane.
