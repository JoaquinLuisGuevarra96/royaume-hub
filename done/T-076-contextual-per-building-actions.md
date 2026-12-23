# T-076: Contextual per-building actions

Built 2026-12-23 in `royaume-game` on `feat/contextual-per-building-actions` (PR #27, squash-merged f72eb56).

Priority: high
Status: done

## Goal

Actions apply to the selected or hovered building, not to the whole town, and each building keeps its own state.

## Context

- Director, play session 4: "Actions could be contextualized to per-building / per-business." See `inbox/2026-12-23-play-session-4.md`.
- Today the Actions tab is town-wide: Restock Inn, Upgrade Inn, Add Room, Sell Produce, Toggle Curfew, Pause, Speed.
- Inn level, rooms, occupied beds and appeal are town-wide values (`royaume-game/game/scripts/main.gd:480-540`). Every inn shows the same numbers in hover info, and all inns share one lodging pool.
- There is no action for the building under the mouse. Unavailable actions fail silently: restock with no inn or too little money (`main.gd:1454`), curfew with no courthouse (`main.gd:691`), add room or upgrade with no inn (`main.gd:500`, `main.gd:518`).
- Related: T-081 restock, T-078 building info panel, T-029, T-044, T-065.

## Acceptance criteria

- [ ] Hovering or selecting a building shows a panel of actions for that building only: for an inn: View inside, Restock, Upgrade, Add room; for a tavern and market: their own actions; for housing: info only.
- [ ] Each inn has its own level, rooms, occupied beds, appeal and stock. Hover info and the micro view show that inn's values (the town-wide inn level is replaced or mapped by a contract co-signed by the Director).
- [ ] Actions that cannot run (not enough coins, missing building, stock at cap) are disabled or show a short reason in the panel.
- [ ] Restock acts on the chosen inn only (see T-081).
- [ ] Existing keys still work. The old town-wide Actions tab does not contradict the per-building panel.
- [ ] Smoke prints T-076 AC-1 PASS and all existing markers plus SMOKE PASS. Perf prints PERF PASS (limit 5.0 ms).

## Verify

- Contract verify commands (smoke markers `T-076 AC-n PASS`, perf `PERF PASS`) run from the `royaume-game` repo root.
- Manual: in the game window, hover an inn; check its actions and its own numbers; hover a second inn; check the values differ.

## Notes

- From play session 4. Needs a controlled route and a contract with the exact rule for per-building inn state.
