# T-057: Passerbys reach inns

Priority: high
Status: backlog

## Goal

Make the core loop close: passerbys have a wish for a building type, go to a matching building the player placed, pay coins there, and the player sees coins go up. The player can also see where passerbys walk.

## Context

- Director definition of "playable" (T-043, confirmed 2026-12-21): passerbys spawn, move to the other end, want specific buildings, walk to them if they exist, pay with coins, and the player sees coins go up.
- Director play session (T-043, 2026-12-21): placed two inns; passerbys did not go to them; stopped immediately.
- Passerbys spawn at the left edge of row 8 and move east in a straight line (`scripts/passerby.gd`, `scripts/passerby_spawner.gd`).
- A passerby visits a building only when it steps on that cell. Inns on other cells are ignored.
- The main road is not drawn (`placed` starts empty in `scripts/grid_map.gd`), so the player cannot see the row.
- A placed tile blocks building placement (`place_building` rejects `placed.has(cell)`).
- No existing ticket covers this gap.

## Acceptance criteria

- [ ] A passerby wants a building type (for example an inn).
- [ ] A passerby walks to a matching building the player placed, and pays coins when it visits.
- [ ] The map shows the main road and the path passerbys take.
- [ ] A passerby goes to an inn the player places near the road, not only on the exact walk line.
- [ ] The player gets a clear signal when an inn cannot get visitors (blocked cell or too far from the road).
- [ ] After the player places a reachable inn, the first visit and income come within one minute at 1x speed.
- [ ] The smoke test covers a passerby visit to an inn placed off the road line.

## Verify

- Manual: Director places an inn near the road and sees a passerby visit and income rise.
- Smoke test prints `SMOKE PASS` and covers the off-road inn visit.
- `grep -qw "T-057" TODO.md`

## Notes

- Found in T-043 playability review, 2026-12-21. Ranked gap 1 (blocker). Next work after T-043.
