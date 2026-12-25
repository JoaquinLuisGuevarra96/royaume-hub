# T-065: Per-building stock

Priority: medium
Status: done (slice 1 merged in PR #12 1735c8c; closeout PR #44 955919e)

## Goal

Let each building keep its own stock of goods instead of one town-wide stock.

## Context

- Today all buildings share one town stock per good (SYSTEMS.md sections 3 and 18). This hides where goods are and makes placement less important.
- Research: Manor Lords and Cities of the Aegean move goods through granaries, storehouses, markets, and runners. Game Mechanics Hoard notes that storage caps create pressure to spend, expand, or trade. Anno buildings show warning icons when an input is missing or output storage is full.
- Historical note: medieval towns used granaries, storehouses, and market stalls. Goods moved by cart and hand, not instantly across the whole town.

## Acceptance criteria

- [x] Each active building has its own stock for the goods it uses or makes.
- [x] A building stops or slows when an input stock is empty.
- [x] A building stops when its output stock is full.
- [x] The player can see a building's stock in its details panel.
- [x] The design states whether town stock remains as a shared fallback or is removed.
- [x] Save and load keep per-building stock.

## Verify

- Smoke: `T-065 AC-1 PASS`, `SMOKE PASS` (royaume-game PR #44, 955919e).
- Perf: `PERF avg_ms=1.6131`, `PERF PASS` (limit 5.0 ms).
- Manual: place a farm and a brewery; confirm grain leaves farm stock and enters brewery stock before ale is made. Pending play check.

## Notes

- Depends on T-047 feedback.
- Start after the core loop feels stable.
- Design decision: no shared town fallback pool. Per-building stock is the only stock. The town total (`get_good_stock`) is the sum of building stocks for HUD and alerts only. Old saves with `town_goods` convert on load.
- Model resolved 2026-12-25 (royaume-game PR #66):
  - Houses haul grain as food when no building holds food; grain in the larder counts as food.
  - Market purchases land in a market building with room; with no market or no room the purchase is refused and takes no money. The market trade stock pool is separate and only serves trade.
  - Visits use only the visited inn or tavern's own stock (no instant pull from other buildings). Inns and taverns refill by cart on the consumption tick (target 8 ale and 8 food; a tavern also keeps 4 grain).
  - Smoke check `T-093 AC-1 PASS` covers the grain cart to a house, the house eating grain, the market purchase destination and refusal, and local-only visits.
- Related: T-047, T-050, T-087, T-088, T-093.