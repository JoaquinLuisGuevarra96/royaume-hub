# T-087: Local goods movement (carts on roads)

Priority: high
Status: done (royaume-game PR #45; manual play check pending)

## Goal

Goods travel along the roads between buildings in a cart, and the road layout decides which buildings can trade.

## Context

- Per-building stock (T-065) is the only stock. Today a business takes its input from the nearest building at once, with no road check and no travel time (`economy.gd`, `find_nearest_with_stock` / `pull_stock`).
- Roads exist: the fixed main road (row 8) plus road tiles the player places (`grid_map.gd`). A building needs a clear column to the main road within 4 rows (`get_reach_problem`).
- Historical note: goods moved by cart and hand, not at once across the whole town.

## Scope

In:
- A road path between two buildings: the source, its gate on the main road, the target gate, the target.
- Haul jobs. A business that needs an input orders a cart, and stays idle until the goods arrive.
- Travel time: 2 cells per second of game time. A cart carries up to 4 units.
- A visible cart (small colored box, color per good), one node per live haul.
- No road path means no cart, no goods taken, and a warning on the building.
- Hover info shows "cart on the way" or "no road to grain".
- Save and load keep carts in flight. Old saves load no carts.
- Carts stop when the game is paused, like passerbys.
- Demolishing a building drops the carts that touch it.

Out:
- Cart art (the box is the fallback look, as for buildings without sprites).
- Carts as a worker job, warehouses or depots, player-set stock targets, priorities, spoilage, multi-good carts.
- Resident consumption and player restock use the town total and stay instant in this slice.

## Acceptance criteria

- [x] A road path exists between two buildings that reach the main road, and is empty when a column is blocked.
- [x] A business with an empty input orders a cart; the goods leave the source at once and do not arrive in the same step.
- [x] The business does not produce while the cart is on the road.
- [x] The load arrives after the trip and the cart node is removed.
- [x] A blocked road path gives no cart, no stock change and a "no road" warning and hover text.
- [x] Save and load keep a cart in flight; it still delivers after the load.

## Verify

- Smoke: `T-087 AC-1 PASS`, `T-065 AC-1 PASS`, `SMOKE PASS` (royaume-game PR #45).
- Perf: `PERF PASS` (limit 5.0 ms).
- Manual: place a farm and a brewery away from each other, watch the cart travel, then block the brewery column with a building and check the warning.

## Notes

- Depends on T-065.
- Branch: `feat/local-goods-movement` in `royaume-game`. Predicted bump: MINOR (feat).
- The Director approved the scope (Option B, slices 1 and 2, box cart) in chat on 2026-12-24.
- Related: T-065, T-072, T-083.
