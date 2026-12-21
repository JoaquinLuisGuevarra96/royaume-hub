# T-065: Per-building stock

Priority: medium
Status: in progress (slice 1: data model + production chain + inn/tavern consumption + HUD + warnings + save/load)

## Goal

Let each building keep its own stock of goods instead of one town-wide stock.

## Context

- Today all buildings share one town stock per good (SYSTEMS.md sections 3 and 18). This hides where goods are and makes placement less important.
- Research: Manor Lords and Cities of the Aegean move goods through granaries, storehouses, markets, and runners. Game Mechanics Hoard notes that storage caps create pressure to spend, expand, or trade. Anno buildings show warning icons when an input is missing or output storage is full.
- Historical note: medieval towns used granaries, storehouses, and market stalls. Goods moved by cart and hand, not instantly across the whole town.

## Acceptance criteria

- [ ] Each active building has its own stock for the goods it uses or makes.
- [ ] A building stops or slows when an input stock is empty.
- [ ] A building stops when its output stock is full.
- [ ] The player can see a building's stock in its details panel.
- [ ] The design states whether town stock remains as a shared fallback or is removed.
- [ ] Save and load keep per-building stock.

## Verify

- Manual: place a farm and a brewery; confirm grain leaves farm stock and enters brewery stock before ale is made.

## Notes

- Depends on T-047 feedback.
- Start after the core loop feels stable.
- Related: T-047, T-050.