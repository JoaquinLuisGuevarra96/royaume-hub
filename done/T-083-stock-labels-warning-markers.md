# T-083: Stock labels and warning markers clarity

Built 2026-12-23 in `royaume-game` on `feat/stock-labels-warnings` (PR #31, squash-merged).

Priority: medium
Status: done

## Goal

Make the stock labels and the warning markers easy to read and placed correctly.

## Context

- Play session 3 (2026-12-23): stock labels and warning markers are not clear; T-047 manual check failed. See `inbox/2026-12-23-play-session-3.md`.
- Play session 4: still unclear. Warning markers are labeled with a fixed -48 px screen offset (`royaume-game/game/scripts/ui_shell.gd:772-860`) and drift off the building top as the zoom changes in orthographic view.
- Related: T-047, T-050, T-078, T-079.

## Acceptance criteria

- [ ] Stock labels name each good and its amount in a readable panel, with per-building stock where it applies (see T-076, T-078).
- [ ] Warning markers stay over the top of the building sprite at every zoom and yaw, use a clear icon or text, and show the cause on hover.
- [ ] Marker and alert text use plain words (for example "No ale at Inn (5,9) - restock with O").
- [ ] Markers sit under open panels (see T-079).
- [ ] Smoke prints T-083 AC-1 PASS and all existing markers plus SMOKE PASS. Perf prints PERF PASS (limit 5.0 ms).

## Verify

- Contract verify commands (smoke markers `T-083 AC-n PASS`, perf `PERF PASS`) run from the `royaume-game` repo root.
- Manual: run an inn out of ale at minimum and maximum zoom; check the marker sits on the building and the cause reads clearly.

## Notes

- From play session 3 and play session 4.
