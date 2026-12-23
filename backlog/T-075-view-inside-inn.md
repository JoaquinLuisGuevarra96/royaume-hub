# T-075: View inside the inn (T-062 slice 1)

Priority: high
Status: ready (contract v1 waits for Director co-sign)

## Goal

Add a micro view for the inn: point at the inn and press Enter or click "View inside" to see inside it, and return to the same town view with Escape or "Back to town".

## Context

- First code slice of the accepted T-062 macro and micro view design (`docs/MACRO_MICRO_VIEW.md` §7).
- The macro view is the current 3D town view. The micro view shows one building in detail. The world grid stays the one source of truth; both views read and write the same town state.
- First slice covers the inn only. Other interiors come later, one at a time.
- Inn data already exists: level, rooms, occupied beds, appeal, building stock (ale, food), income per visit and guests (T-029, T-044, T-065, T-047).
- Macro camera (T-070, T-074): orthographic, zoom 200 to 1200, pitch follows zoom, Q/E yaw in 45 degree steps, pan 400, zoom around the screen center.

## Acceptance criteria

- [ ] Enter on the inn under the mouse, or the "View inside" action, enters the inn micro view: the micro panel shows the inn name, level, rooms and occupied beds, appeal, ale and food stock, income per visit and visitors; the macro build menu, alert bar, stock label, goal label and tutorial hint hide; the camera moves to a close view of the inn and stops taking pan, zoom and Q/E input.
- [ ] Housing, other buildings and empty ground do not enter the micro view; a short note says "Nothing to see inside".
- [ ] Escape, "Back to town" or `exit_micro_view()` returns to the macro view with the macro UI visible and the same pivot, zoom, zoom target and yaw as before entry; pan, zoom and Q/E work again.
- [ ] Entering the micro view turns build mode off. Enter does nothing on empty ground or a non-inn building. In the macro view, Escape still cancels build mode.
- [ ] Pause (P/Space), speed (1/2/4), money and inn stock stay in sync in both views: pause and speed change the same TimeSystem, and stock or money changes show in the micro panel and in the macro hover info on the next frame.
- [ ] Save and load still work from the macro view, and a load always opens the macro view at the default camera (pivot 768, 0, 512; size 700; yaw 0), even when the save was made in the micro view. The save format does not change.
- [ ] Smoke prints T-075 AC-1 to AC-5 PASS, all existing markers (T-057 AC-1 to AC-7, T-058 AC-1, T-049 AC-1 to AC-3, T-059 AC-1 to AC-2, T-060 AC-1 to AC-5, T-048 AC-1 to AC-4, T-074 AC-1) and SMOKE PASS. Perf prints PERF PASS (limit 5.0 ms).

## Verify

- Contract verify commands in `backlog/T-075.contract.json` (run from the `royaume-game` repo root).
- Manual: in the game window, point at the inn and press Enter; check the micro view values; press Escape; check the macro view returns.
- Manual: hover a house or empty ground and press Enter; check the note shows.

## Notes

- Route: controlled. Contract v1 waits for Director co-sign.
- Bump: minor (`feat`). Branch: `feat/view-inside-inn` in `royaume-game`.
- Expected files: `game/scripts/main.gd`, `game/scripts/camera.gd`, `game/scripts/ui_shell.gd`, `game/tests/smoke.gd`.
- No new art files: use simple shapes, colours, labels and existing sprites.
- Related: T-062, T-070, T-074, T-029, T-044, T-065, T-073, T-069.
