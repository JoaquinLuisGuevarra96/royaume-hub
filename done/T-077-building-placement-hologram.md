# T-077: Building placement hologram preview

Built 2026-12-23 in `royaume-game` on `feat/placement-hologram` (PR #28, squash-merged).

Priority: high
Status: done

## Goal

While a building is chosen, show a hologram at the mouse cursor: green where placement is allowed, red where it is not, with the reason.

## Context

- Director, play session 4: "Placing buildings could use a green-red hologram at the cursor." See `inbox/2026-12-23-play-session-4.md`.
- Today a click with build mode on calls `try_place_building` (`royaume-game/game/scripts/main.gd:381`). `place_building` only checks grid bounds, `placed` and `buildings` (`game/scripts/grid_map.gd:117`).
- There is no preview at the cursor and no green/red valid marker. Road reach is only shown after placement, by alert and "!" marker (`grid_map.gd:194`, `get_reach_problem`).
- Related: T-079 (UI panels), T-072 (road access preview), T-050.

## Acceptance criteria

- [ ] In build mode, the cell under the mouse shows a green or red hologram of the chosen building on the ground.
- [ ] The hologram is red when the cell is off the map, already has a tile or a building, coins are too few, or the cell cannot reach the road (`get_reach_problem`).
- [ ] The hologram is green when a click places the building. It follows the cursor and clears when build mode ends (Esc, placement, entering the micro view).
- [ ] A short line shows the reason when red (for example "not enough coins", "path blocked", "too far from the road").
- [ ] Placement rules stay the same as today. Perf stays at or below 5.0 ms. No new art files.
- [ ] Smoke prints T-077 AC-1 PASS and all existing markers plus SMOKE PASS. Perf prints PERF PASS.

## Verify

- Contract verify commands (smoke markers `T-077 AC-n PASS`, perf `PERF PASS`) run from the `royaume-game` repo root.
- Manual: choose a building, move the cursor over free ground, a blocked cell and the map edge; check green/red and the reason line.

## Notes

- From play session 4.
