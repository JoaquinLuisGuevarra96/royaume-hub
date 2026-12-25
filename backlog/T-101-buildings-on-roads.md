# T-101: Buildings can be placed on roads

Priority: high
Status: backlog

## Goal

Stop new buildings from being placed on road tiles.

## Context

- Director playtest on 2026-12-25 (commit `3c704e9`): buildings can be placed on roads.
- Roads are a separate tile layer. Placement checks should reject a tile that holds a road.
- See the HANDOFF.md playtest record for 2026-12-25.

## Acceptance criteria

- [ ] A building cannot be placed on a tile that holds a road.
- [ ] The placement preview shows the tile as blocked, with a short reason.
- [ ] A road can still be built on a free tile, and a building can still be built on a free tile next to a road.
- [ ] Smoke prints `T-101 AC-1 PASS` and all existing markers plus `SMOKE PASS`. Perf prints `PERF PASS`.

## Verify

- Manual: try to place a building on a road tile; it is refused and the reason is shown.
- Smoke: `$GODOT --headless --path game --script res://tests/smoke.gd`.

## Notes

- Found in the 2026-12-25 playtest at commit `3c704e9`.
