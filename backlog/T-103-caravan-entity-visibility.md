# T-103: Caravan entity is invisible in the world

Priority: medium
Status: backlog

## Goal

Show the caravan in the world when it visits.

## Context

- Director playtest on 2026-12-25 (commit `3c704e9`): the caravan entity does not show itself in the world.
- Trade and import/export work, but the player cannot see the caravan.
- See the HANDOFF.md playtest record for 2026-12-25.

## Acceptance criteria

- [ ] A caravan sprite or marker is visible in the world while the caravan is present.
- [ ] The caravan enters and leaves the world with a visible path or position change.
- [ ] The debug overlay and the caravan UI state agree with the visible entity.
- [ ] Smoke prints `T-103 AC-1 PASS` and all existing markers plus `SMOKE PASS`. Perf prints `PERF PASS`.

## Verify

- Manual: start a session and watch for the caravan; it is visible in the world while present.
- Smoke: `$GODOT --headless --path game --script res://tests/smoke.gd`.

## Notes

- Found in the 2026-12-25 playtest at commit `3c704e9`.
- Related: T-019 trade routes, T-086 trade panel.
