# T-084: Save and load entity positions

Built 2026-12-23 in `royaume-game` on `feat/save-load-entity-positions` (PR #32, squash-merged). Director decision: passerbys reset on load; residents saved and restored.

Priority: low
Status: done

## Goal

Decide and make the save/load behaviour clear for passerbys and residents.

## Context

- Play session 3 (2026-12-23): saving and loading works, but passerbys and entities do not return to their initial positions. See `inbox/2026-12-23-play-session-3.md`.
- Code finding: `save_game()` saves residents and resident entity positions, but not passerbys. Passerbys are transient and spawn at the left road edge. On load, resident entities are cleared and restored at saved positions; passerbys stay where they are or spawn again (`royaume-game/game/scripts/main.gd`, save and load functions).
- Related: T-048, T-070.

## Acceptance criteria

- [ ] Director decision recorded: passerbys reset on load, or they are saved and restored.
- [ ] With the chosen rule, entities after load match it.
- [ ] The save/load panel or a short note says what happens to moving people on load.
- [ ] Smoke prints T-084 AC-1 PASS and existing T-048 AC-1 to AC-4 plus SMOKE PASS. Perf prints PERF PASS (limit 5.0 ms).

## Verify

- Contract verify commands (smoke markers `T-084 AC-n PASS`, perf `PERF PASS`) run from the `royaume-game` repo root.
- Manual: save with passerbys on the road, load, check the result matches the chosen rule.

## Notes

- From play session 3, recorded as a ticket during play session 4 notes intake. Needs a Director answer first.
