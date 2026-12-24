# T-088: Cart rule for resident consumption and player restock

Priority: high
Status: active (built with T-087 follow-up, 2026-12-24)

## Goal

Remove the last instant transfers that matter in play: residents eat from a house larder filled by cart, and the player restock action sends carts from a market.

## Context

- T-087 made business inputs travel by cart. Two instant transfers were left:
  - `_run_consumption` took ale and food from any building at once (`take_good`), with no road check and no travel time.
  - `restock_inn` added 5 ale and 5 food to each inn at once for 20 money per inn, with no source building.
- Per-building stock is the only stock (T-065). Houses had no stock of their own.

## Scope

In:
- Each house keeps a larder in its own stock, target 4 ale and 4 food.
- Each consumption tick (60 s), a house eats 1 ale and 1 food from its larder. Grain counts as food.
- A cart refills the larder from the nearest road-reachable building.
- A house is never a supplier: `find_nearest_with_stock`, `find_road_supplier` and `add_good` skip housing.
- Happiness: +0.5 when every house is served, -1.0 when none is served, no change on a partial result.
- Restock needs a market with a road path to the inn. The fee is charged at once and two carts (ale, food) carry the goods. A refused restock takes no money and sends no cart.

Out:
- Market buy/sell, caravan import/export and inn visit pulls still move goods at once.
- Per-resident larders, spoilage, warehouses, restock priority.

## Acceptance criteria

- [x] A house with an empty larder orders carts and does not get goods without travel time.
- [x] The carts arrive and fill the larder to the target.
- [x] A house larder never supplies another building.
- [x] Restock is refused with no market, or with no road to the market, and takes no money.
- [x] Restock charges at once and delivers 5 ale and 5 food by cart after the trip.

## Verify

- Smoke: `T-088 AC-1 PASS`, `SMOKE PASS` (royaume-game branch `feat/cart-consumption-restock`).
- Perf: `PERF avg_ms=2.0502`, `PERF PASS` (limit 5.0 ms).
- Manual: let residents go hungry with no road, then clear the column and watch the carts refill the house.

## Notes

- Depends on T-065 and T-087.
- Old smoke checks for restock and consumption were updated: they now place a market and a house, and wait for the cart.
