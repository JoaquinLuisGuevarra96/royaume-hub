# T-089: Developer path overlay

Priority: low
Status: done (2026-12-25, playtest pass)

## Goal

Let the developer see the road path and the cart route in play, to check road placement. Developer-only.

## Context

- F1 shows the debug overlay text (T-020). It had no view of the road graph.
- Carts follow a road path (T-087): source, source road gate, target road gate, target. The player cannot see that path, so a bad column is hard to find.

## Scope

In:
- With F1 on, hover a building to see a yellow line for the road path to its supplier for each good it uses (a farm has none; a brewery uses grain; inn, tavern, market and housing use ale and food).
- With F1 on, every live cart route is a cyan line.
- The debug overlay text shows the cart count and a one-line legend.
- Lines follow the camera and update every frame. With F1 off, every line is hidden.

Out:
- Any player-facing control, key or menu.
- Pathfinding beyond the current road rule, wall or bridge routing, cost or length labels.

## Acceptance criteria

- [x] With F1 on and a brewery hovered, one yellow road path line with 4 points is drawn to its grain supplier.
- [x] No cart route line is drawn when no cart is on the road.
- [x] A live cart route is drawn as a cyan line.
- [x] With F1 off, every path line is hidden.
- [x] The debug overlay text names the colors and the cart count.

## Verify

- Smoke: `T-089 AC-1 PASS`, `SMOKE PASS` (royaume-game branch `feat/debug-path-overlay`).
- Perf: `PERF PASS` (limit 5.0 ms; the overlay does no work when F1 is off).
- Manual: press F1, hover a brewery, then block and clear its column.

## Notes

- Depends on T-087. Related: T-072 road access preview, T-020 developer tools.
