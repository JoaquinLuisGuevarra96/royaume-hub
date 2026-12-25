# Task Board Conventions

File tickets in this repo are the only task tracker. Do not use GitHub Issues for tasks.

Folders are status: `backlog/` (open), `inbox/` (draft notes), `done/` (accepted or closed). Move a ticket file to change its status.

## Ticket format

Each ticket is one markdown file named `T-###-short-slug.md`.

Fields:
- ID, Title, Priority (high/medium/low), Status (folder).
- Acceptance criteria as checkboxes.
- Verify: a command that returns non-zero on failure. Use `$GODOT`, not a machine-specific path.

## Rules

- One builder at a time owns a ticket. Write the owner in HANDOFF.md.
- Do not work on two tickets that touch the same files.
- Move the file to `done/` only when all acceptance criteria pass.
- Signed contracts (`T-###.contract.json`) are immutable records. New contracts use `$GODOT` and are never edited after sign-off.
