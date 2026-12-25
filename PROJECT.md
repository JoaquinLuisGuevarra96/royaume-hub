# PROJECT.md | royaume-hub

Docs, research, backlog and project state for the Royaume medieval town management simulation game. Game code lives in `royaume-game`: https://github.com/JoaquinLuisGuevarra96/royaume-game. Design notes live in `royaume-wiki`.

This repo is the single home of the process: `roles/` and `scripts/` here are authoritative for both repos. Game commands use the `GODOT` environment variable (set it to the Godot 4.8 console binary, or `godot` if on PATH).

## Tracker
- File tickets only: `backlog/` (open), `inbox/` (drafts), `done/` (closed). Do not use GitHub Issues. See `backlog/CONVENTIONS.md`.

## Commands
- Session open: `bash scripts/session-open.sh`
- Session close: `bash scripts/session-close.sh`
- Session merge: `bash scripts/session-merge.sh`
- Game checks (smoke test, performance benchmark) run in `royaume-game` with `$GODOT`; see its `README.md`.

## Versioning
- This repo holds docs and state; it is not released.
- The game version and release-please live in `royaume-game` (`VERSION`, `CHANGELOG.md`).

## ID Formats
- Tasks: T-### (monotonic, never reused)
- Decisions: D-###
- Acceptance criteria: AC-# (scoped to its contract)
- Findings: F-###

## Domain Invariants
- Setting: generic medieval Europe, High Middle Ages (about 1000 to 1300), optional post-Black Death late-game.
- Systems must match or try to match real medieval data (see `docs/REQUIREMENTS.md` §3, `research/historical.md`).
- Engine: Godot 4, GDScript for v1.

## Authorized Files
- Planning docs: docs/REQUIREMENTS.md, docs/SYSTEMS.md, docs/ROADMAP.md, docs/ORCHESTRATION.md
- Research: research/*.md
- State: TODO.md, HANDOFF.md, backlog/, inbox/, done/
- Project files: README.md, PROJECT.md, AGENTS.md, roles/, scripts/, .github/
