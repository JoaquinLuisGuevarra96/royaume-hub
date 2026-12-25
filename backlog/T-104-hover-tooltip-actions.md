# T-104: Building actions live in the hover tooltip and are inaccessible

Priority: high
Status: backlog

## Goal

Make building-specific actions reachable, and move them into the micro view.

## Context

- Director playtest on 2026-12-25 (commit `3c704e9`): actions such as Demolish and Restock Inn are in the hover tooltip. The tooltip closes when the mouse leaves the building, so the actions are hard to reach.
- Director note: Restock Inn and other building-specific actions should move into the micro view. The current placement is tolerable for dev work, but needs a design revamp later.
- See the HANDOFF.md playtest record for 2026-12-25.

## Acceptance criteria

- [ ] Building-specific actions (Demolish, Restock Inn, and others) are in the micro view, not only in the hover tooltip.
- [ ] The player can reach each action without keeping the mouse on the building.
- [ ] The hover tooltip keeps only the building info.
- [ ] The design revamp note is recorded for later UI work.
- [ ] Smoke prints `T-104 AC-1 PASS` and all existing markers plus `SMOKE PASS`. Perf prints `PERF PASS`.

## Verify

- Manual: open a building's micro view and use Demolish and Restock Inn without hovering the building.
- Smoke: `$GODOT --headless --path game --script res://tests/smoke.gd`.

## Notes

- Found in the 2026-12-25 playtest at commit `3c704e9`.
- Related: T-067 (demolish), T-075 (view inside inn), T-076 (contextual per-building actions), T-090 (Restock Inn).
