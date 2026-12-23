# T-081: Restock inns: not only the first inn, no charge at stock cap

Priority: high
Status: done

Built 2026-12-23 in `royaume-game` on `feat/restock-all-inns` (PR #24, squash-merged 6298a73).

## Goal

Fix restocking: restock the inn the player chooses, and never take coins when no stock is added.

## Context

- Director, play session 4: "Restocking inns seem to only restock the first inn." See `inbox/2026-12-23-play-session-4.md`.
- Verified in `royaume-game/game/scripts/main.gd:1454-1474`: `restock_inn()` loops over buildings, takes the first `"inn"` and breaks. The O key and the "Restock Inn (O)" button call the same function.
- `money -= RESTOCK_COST` (20) runs before the stock is added. `add_building_stock` caps each good at `GOOD_STOCK_CAP` (40), so a restock at the cap takes coins and adds less, or nothing.
- Related: T-076 (per-building actions), T-065 (per-building stock), T-047.

## Acceptance criteria

- [ ] Restock acts on the chosen inn (hovered or selected, see T-076). A town-wide restock, if kept, serves every inn and shows the total cost.
- [ ] Restock is refused with a short reason when no inn is chosen, coins are below 20, or both ale and food are already at the stock cap. Coins are not taken when nothing is added.
- [ ] When an inn is partly full, either coins cover only the added stock or the action is refused when less than one unit fits; the contract states which rule.
- [ ] The O key and the button use the same fixed function; two inns can be restocked one at a time.
- [ ] Smoke prints T-081 AC-1 PASS and all existing markers plus SMOKE PASS. Perf prints PERF PASS (limit 5.0 ms).

## Verify

- Contract verify commands (smoke markers `T-081 AC-n PASS`, perf `PERF PASS`) run from the `royaume-game` repo root.
- Manual: place two inns, restock each one, check stock and coins; restock at cap; check coins are kept.

## Notes

- Bug from play session 4.
