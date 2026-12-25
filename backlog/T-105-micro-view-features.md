# T-105: Micro view lacks its actual features

Priority: medium
Status: backlog

## Goal

Give the micro view its planned features.

## Context

- Director playtest on 2026-12-25 (commit `3c704e9`): entering the micro view works, but it has no actual features yet.
- See the HANDOFF.md playtest record for 2026-12-25.

## Acceptance criteria

- [ ] The micro view shows the building's interior or working state, not only a placeholder.
- [ ] Building-specific actions are usable from the micro view (see T-104).
- [ ] The micro view has at least one feature that the macro view does not have.
- [ ] Leave the micro view returns to the same macro camera state.
- [ ] Smoke prints `T-105 AC-1 PASS` and all existing markers plus `SMOKE PASS`. Perf prints `PERF PASS`.

## Verify

- Manual: enter an inn and a farm micro view; each shows its own interior or working state and an action.
- Smoke: `$GODOT --headless --path game --script res://tests/smoke.gd`.

## Notes

- Found in the 2026-12-25 playtest at commit `3c704e9`.
- Related: T-075 (view inside inn), T-104 (hover tooltip actions).
