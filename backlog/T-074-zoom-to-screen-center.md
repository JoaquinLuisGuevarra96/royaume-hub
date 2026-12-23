# T-074: Zoom to screen center

Priority: high
Status: backlog

## Goal

Zoom in and out around the screen center, not the mouse cursor.

## Context

- Play session 3 (2026-12-23): zooming in and out is relative to where the mouse is, which is confusing. The Director asked for zoom with respect to the center of the screen. See `inbox/2026-12-23-play-session-3.md`.
- Cause: `camera.gd` `_zoom_by()` sets `_focus_target = _cursor_ground_point()` and eases the pivot toward the ground point under the mouse cursor while zooming.
- The zoom now keeps the camera pivot (the ground point at the screen center) fixed. Zoom size and pitch still change with zoom.
- DST reference: zoom keeps the view centered on what the player looks at; it does not pull the view toward the mouse cursor.

## Acceptance criteria

- [ ] Zoom in and out (mouse wheel and +/- keys) keeps the camera pivot (the ground point at the screen center) fixed.
- [ ] Existing zoom behavior stays: range 200 to 1200, step factor 0.85, ease-out over 0.22 s, pitch 30 to 60 degrees linear in zoom size, FOV 35 degrees.
- [ ] Smoke prints T-074 AC-1 PASS, all existing markers and SMOKE PASS. Perf prints PERF PASS (limit 5.0 ms).

## Verify

- Smoke: `"C:/Program Files/Godot/Godot_v4.8-stable_win64_console.exe" --headless --path game --script res://tests/smoke.gd` prints `T-074 AC-1 PASS` and `SMOKE PASS`.
- Perf: `"C:/Program Files/Godot/Godot_v4.8-stable_win64_console.exe" --headless --path game --script res://tests/perf.gd` prints `PERF PASS`.
- Manual: zoom in and out with the mouse at different screen points; the screen center stays on the same ground point.

## Notes

- From play session 3 notes (2026-12-23).
- Contract: `backlog/T-074.contract.json` (controlled route).
- Related: T-069 (mouse camera controls), T-073 (restore camera on load), T-070 (3D camera).
