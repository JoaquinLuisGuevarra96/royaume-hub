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

- [x] A building cannot be placed on a tile that holds a road.
- [x] The placement preview shows the tile as blocked, with a short reason.
- [x] A road can still be built on a free tile, and a building can still be built on a free tile next to a road.
- [x] Smoke prints `T-101 AC-1 PASS` and all existing markers plus `SMOKE PASS`. Perf prints `PERF PASS`.

## Verify

- Manual: try to place a building on a road tile; it is refused and the reason is shown.
- Smoke: `$GODOT --headless --path game --script res://tests/smoke.gd`.

## Notes

- Found in the 2026-12-25 playtest at commit `3c704e9`.
- Built 2026-12-25 in `royaume-game` on `fix/t101-buildings-on-roads` (commit `85d4a52`).
- Rule: `grid_map.is_road_cell` blocks `place_building`, and `get_reach_problem` returns `on the road`, so the placement preview shows that reason.
- Smoke: `T-101 AC-1 PASS`; `T-057 AC-3` now checks that a road cell cannot be built on; existing test placements moved from row 8 to row 7.
- Verified: import exit 0, `SMOKE PASS`, `PERF PASS` (large 10.91 ms, under 20 ms limit, 1 run).
- Manual check pending.
