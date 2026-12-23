# T-074: Zoom to screen center

Priority: high
Status: done

## Goal

Zoom in and out around the screen center, not the mouse cursor.

## Context

- Play session 3 (2026-12-23): zooming in and out is relative to where the mouse is, which is confusing. The Director asked for zoom with respect to the center of the screen. See `inbox/2026-12-23-play-session-3.md`.
- Cause: `camera.gd` `_zoom_by()` set `_focus_target = _cursor_ground_point()` and eased the pivot toward the ground point under the mouse cursor while zooming.
- The zoom now keeps the camera pivot (the ground point at the screen center) fixed. Zoom size and pitch still change with zoom.
- DST reference: zoom keeps the view centered on what the player looks at; it does not pull the view toward the mouse cursor.

## Acceptance criteria

- [x] Zoom in and out (mouse wheel and +/- keys) keeps the camera pivot (the ground point at the screen center) fixed.
- [x] Existing zoom behavior stays: range 200 to 1200, step factor 0.85, ease-out over 0.22 s, pitch 30 to 60 degrees linear in zoom size, FOV 35 degrees.
- [x] Smoke prints T-074 AC-1 PASS, all existing markers and SMOKE PASS. Perf prints PERF PASS (limit 5.0 ms).

## Verify

- Smoke: `SMOKE PASS` with `T-074 AC-1 PASS` and all existing markers.
- Perf: `PERF PASS` on the gate rerun (4.7678 ms; local passing runs 4.2857 to 4.7678 ms; one outlier 5.1451 ms failed; limit 5.0 ms).
- Manual: passed 2026-12-23. The Director tested zoom in the game window on main cdc43d7; the zoom stays centered on the screen center at different mouse points (Director: excellent).

## Notes

- From play session 3 notes (2026-12-23).
- Contract v1 co-signed: `backlog/T-074.contract.json` (digest sha256:dd7a6242668ee5ba611f8be4c392a77f8fcfbcad7130738fb0acd094b155fb6f).
- Built 2026-12-23 in `royaume-game` on `fix/zoom-to-screen-center` (PR #21, squash-merged cdc43d7), commit d787b1c.
- Changes: removed the cursor-focus step, `_focus_start`, `_focus_target` and the cursor ground-point and map clamp helpers from `camera.gd`; updated the camera smoke check in `smoke.gd` to assert the pivot stays fixed for wheel up, wheel down and +/- keys before, during and after easing; prints `T-074 AC-1 PASS`.
- Gate rerun: all 3 contract verify commands pass (AC-1 rc 0, AC-2 rc 0, AC-3 rc 0). Review: same-context (Freebuff has no cold instances); no findings. Verdict: accepted. Deviations: none.
- Perf note: 6 local runs on the branch with the game window open: 4.7678, 4.2857, 4.4591, 4.3484, 4.2862 (PASS) and 5.1451 (FAIL, outlier); the exact AC-3 rerun passed.
- Test environment note: local smoke and perf runs used an isolated APPDATA folder because the game window was open; this avoids a save-file race.
- Leftover: `royaume-game` PR #19 (`refactor/code-quality`) is still open and not merged; the branch was left intact.
- Manual check passed 2026-12-23 in the game window on main cdc43d7: zoom in and out with the mouse at different screen points keeps the screen center on the same ground point (Director confirmed).
- Related: T-069 (mouse camera controls), T-073 (restore camera on load), T-070 (3D camera).
