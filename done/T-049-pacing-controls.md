# T-049: Pacing controls

Priority: high
Status: done

## Goal

Let the player pause, speed up, and see the day and night cycle. Speed 2x and 4x scale the whole simulation.

## Context

- The game runs at one speed with no pause.
- Play session 2 (2026-12-21): pause and speed buttons exist, but speed changes only the clock. Passerbys and residents walk at the same speed at 1x, 2x and 4x, and the spawner does not speed up.

## Acceptance criteria

- [x] The player can pause the game.
- [x] The player can speed up the game.
- [x] The day and night cycle is visible.
- [x] Speed 2x and 4x scale the whole simulation: passerbys and residents move faster, and the passerby spawn timer runs faster, in the same ratio as the clock.
- [x] Pause still stops walking and spawning.

## Verify

- Smoke test checks passerby, resident and spawner rate at 1x, 2x and 4x.

## Notes

- Rank: 5 of the brainstormed follow-ups. Play session 2 added the speed scaling criterion. Passerby rate factors (time of day, weather) are T-061.
- Built 2026-12-21 in `royaume-game` on `fix/speed-and-ui-clarity` (PR #4, merged b04a419; commit dbc464a).
- Contract v1 co-signed: `backlog/T-049.contract.json` (digest sha256:6e99e2497c5362ab0386cf6f50668c83170e3dce56a359cbf701cdb7f1834a20).
- Fix: `passerby.gd`, `resident.gd` and `passerby_spawner.gd` multiply movement and spawn time by `time_sys.speed`; pause still stops them.
- Verify: T-049 AC-1 to AC-5 PASS; SMOKE PASS (19 markers); perf PERF PASS, 3.15 to 3.93 ms over 5 runs (limit 5.0 ms); all session verify commands exit 0. Review: same-context.
- Note: local smoke runs can race with an open game window on `user://save_0.json` (autosave). Verify ran with a separate APPDATA folder; CI has no game window open.
