# T-079: UI panels, layout and overlap fixes

Priority: high
Status: backlog

## Goal

Give every UI area a proper panel and layout, so nothing intersects and nothing clips out of the screen.

## Context

- Director, play session 4: "All other UI should have panels and proper organization. Many UI intersect and clip out of screen." See `inbox/2026-12-23-play-session-4.md`.
- Verified in `royaume-game/game/scripts/ui_shell.gd`:
  - Help panel (224..900, 40..380) overlaps the Tech panel (224..784, 40..600) and the hover label (720..1272, 40..72). Only Help and Save exclude each other (`ui_shell.gd:554-575`). Opening T then F5 or F10 does not close the other panel.
  - Tech panel is 560 px tall and holds 20 tech rows in a plain VBox with no scroll (about 640 px needed), so the bottom rows spill past the panel.
  - Alerts label is one line at the bottom left with no wrap or clip. A town with several alerts runs past the right edge.
  - Stock label (220..432) sits on the same row as the centered goal label and can meet it at 1280 width.
  - Warning markers have `z_index = 200` (`ui_shell.gd:824`) and draw above open panels.
  - In the micro view, keys B, T, F5, F10, F1, F2 still open macro panels over the MicroPanel (8..424, 40..300) (`ui_shell.gd:703`).
- Related: T-076, T-077, T-078, T-082, T-083.

## Acceptance criteria

- [ ] All UI sits in visible panels with one shared style: top bar, goal/stock, hover info, build menu, tech, help, save/load, budget, dashboard, alerts, tutorial hint and micro panel.
- [ ] Opening one panel closes or avoids others that share its space (Help, Save, Tech, Budget, Dashboard). In the micro view, macro panels do not open over the MicroPanel.
- [ ] The Tech panel fits its 20 rows (scroll, or a taller panel); no row spills out.
- [ ] Alerts and hover text wrap inside the screen. Stock and goal labels do not overlap at 1280x720.
- [ ] Warning markers draw under open panels, not above them.
- [ ] Checked at 1280x720 and at a wider window. Smoke prints T-079 AC-1 PASS and all existing markers plus SMOKE PASS. Perf prints PERF PASS (limit 5.0 ms).

## Verify

- Contract verify commands (smoke markers `T-079 AC-n PASS`, perf `PERF PASS`) run from the `royaume-game` repo root.
- Manual: open each panel pair; check no overlap and no text off screen.

## Notes

- From play session 4 plus a read-only code audit (see `inbox/2026-12-23-play-session-4.md`).
