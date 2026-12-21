# T-057: Passerbys reach inns

Priority: high
Status: done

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

- [x] A passerby wants a building type (for example an inn).
- [x] A passerby walks to a matching building the player placed, and pays coins when it visits.
- [x] The map shows the main road and the path passerbys take.
- [x] A passerby goes to an inn the player places near the road, not only on the exact walk line.
- [x] The player gets a clear signal when an inn cannot get visitors (blocked cell or too far from the road).
- [x] After the player places a reachable inn, the first visit and income come within one minute at 1x speed.
- [x] The smoke test covers a passerby visit to an inn placed off the road line.

## Verify

- Manual: Director places an inn near the road and sees a passerby visit and income rise.
- Smoke test prints `SMOKE PASS` and covers the off-road inn visit.
- `grep -qw "T-057" TODO.md`

## Notes

- Found in T-043 playability review, 2026-12-21. Ranked gap 1 (blocker). Next work after T-043.
- Built 2026-12-21 in `royaume-game` on `feat/passerby-path-to-inn` (PR #3, merged 6880830; three commits: road and reach, UI alert, passerby wish and path with smoke).
- Contract v1 co-signed: `backlog/T-057.contract.json` (digest sha256:20cedcd45b0def30cea8437d4227bde2a5390ad31be0c9cfd8d773895b5ec5d0).
- Wish cycle: inn, tavern, market. Reach: at most 4 rows from road row 8, with a clear column path (no building or painted tile). Alert text: "<Type> (x,y) cannot get visitors: too far from the road" or "path blocked".
- Verify: smoke prints T-057 AC-1 PASS to AC-7 PASS, then `SMOKE PASS`; perf `PERF PASS` at 3.2123 ms (limit 5.0 ms, 1 run); all 7 contract verify commands exit 0.
- Review: same-context (Freebuff has no subagents). No blocking findings. Notes: perf rose from about 1.35 ms to about 3.2 ms (still under limit); a passerby whose target is removed mid-walk keeps moving east from its current row.
- Manual play check: Director should see the road on row 8 and check the alert text (after the release).
