# T-078: Building info panel on hover

Built 2026-12-23 in `royaume-game` on `feat/building-info-panel` (PR #29, squash-merged).

Priority: high
Status: done

## Goal

Replace the single hover text line with a real UI panel that shows organized information for the building under the mouse.

## Context

- Director, play session 4: "Building hover tooltips should be better: have an actual UI panel and organized information." See `inbox/2026-12-23-play-session-4.md`.
- Today hover info is one plain Label at the top right (`royaume-game/game/scripts/ui_shell.gd:427-441`), with text from `get_hover_info` (`ui_shell.gd:623-656`).
- The label is 552 px wide with no wrap. Long text, for example an inn with a warning, runs past the box and off the right edge of the screen.
- Every inn shows the same level, rooms, occupied beds and appeal (town-wide values, see T-076).
- Related: T-076, T-079, T-083, T-050.

## Acceptance criteria

- [ ] Hovering a building shows a panel (not a raw text line) with a title (name and cell) and grouped rows: level or status, stock per good, income or role, and warnings with their cause.
- [ ] The panel stays inside the screen at 1280x720, text wraps, and it does not overlap other open panels (see T-079).
- [ ] Inn rows show that building's own values when T-076 is done; values update live.
- [ ] The panel hides when the mouse leaves buildings, in build mode and in the micro view. A short hint says how to open the view inside (Enter).
- [ ] Smoke prints T-078 AC-1 PASS and all existing markers plus SMOKE PASS. Perf prints PERF PASS (limit 5.0 ms).

## Verify

- Contract verify commands (smoke markers `T-078 AC-n PASS`, perf `PERF PASS`) run from the `royaume-game` repo root.
- Manual: hover each building type at the screen edges; check the panel stays on screen and reads clearly.

## Notes

- From play session 4.
