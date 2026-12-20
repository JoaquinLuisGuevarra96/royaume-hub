# Task Board Conventions

Folders are status: `backlog/`, `inbox/`, `done/`. Move a ticket file to change its status.

## Ticket format

Each ticket is one markdown file named `T-###-short-slug.md`.

Fields:
- ID, Title, Priority (high/medium/low), Status (folder).
- Acceptance criteria as checkboxes.
- Verify: a command that returns non-zero on failure.

## Rules

- One builder at a time owns a ticket. Write the owner in HANDOFF.md.
- Do not work on two tickets that touch the same files.
- Move the file to `done/` only when all acceptance criteria pass.