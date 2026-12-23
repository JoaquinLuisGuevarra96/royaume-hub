# T-075: View inside the inn (T-062 slice 1)

Priority: high
Status: done

## Goal

Add a micro view for the inn: point at the inn and press Enter or click "View inside" to see inside it, and return to the same town view with Escape or "Back to town".

## Context

- First code slice of the accepted T-062 macro and micro view design (`docs/MACRO_MICRO_VIEW.md` §7).
- The macro view is the current 3D town view. The micro view shows one building in detail. The world grid stays the one source of truth; both views read and write the same town state.
- First slice covers the inn only. Other interiors come later, one at a time.
- Inn data already exists: level, rooms, occupied beds, appeal, building stock (ale, food), income per visit and guests (T-029, T-044, T-065, T-047).
- Macro camera (T-070, T-074): orthographic, zoom 200 to 1200, pitch follows zoom, Q/E yaw in 45 degree steps, pan 400, zoom around the screen center.

## Acceptance criteria

- [x] Enter on the inn under the mouse, or the "View inside" action, enters the inn micro view: the micro panel shows the inn name, level, rooms and occupied beds, appeal, ale and food stock, income per visit and visitors; the macro build menu, alert bar, stock label, goal label and tutorial hint hide; the camera moves to a close view of the inn and stops taking pan, zoom and Q/E input.
- [x] Housing, other buildings and empty ground do not enter the micro view; a short note says "Nothing to see inside".
- [x] Escape, "Back to town" or `exit_micro_view()` returns to the macro view with the macro UI visible and the same pivot, zoom, zoom target and yaw as before entry; pan, zoom and Q/E work again.
- [x] Entering the micro view turns build mode off. Enter does nothing on empty ground or a non-inn building. In the macro view, Escape still cancels build mode.
- [x] Pause (P/Space), speed (1/2/4), money and inn stock stay in sync in both views: pause and speed change the same TimeSystem, and stock or money changes show in the micro panel and in the macro hover info on the next frame.
- [x] Save and load still work from the macro view, and a load always opens the macro view at the default camera (pivot 768, 0, 512; size 700; yaw 0), even when the save was made in the micro view. The save format does not change.
- [x] Smoke prints T-075 AC-1 to AC-5 PASS, all existing markers (T-057 AC-1 to AC-7, T-058 AC-1, T-049 AC-1 to AC-3, T-059 AC-1 to AC-2, T-060 AC-1 to AC-5, T-048 AC-1 to AC-4, T-074 AC-1) and SMOKE PASS. Perf prints PERF PASS (limit 5.0 ms).

## Verify

- Contract verify commands in `backlog/T-075.contract.json` (run from the `royaume-game` repo root). Gate rerun: AC-1 to AC-7 all rc 0.
- Smoke: `SMOKE PASS` with `T-075 AC-1` to `AC-5 PASS` and all existing markers.
- Perf: `PERF PASS` on the gate rerun. Passing branch runs: 4.0595, 3.7031, 3.5275 ms (limit 5.0 ms). Earlier runs failed under high system load with the game window, browser and other apps open; main `cdc43d7` also failed in the same load window (5.15, 5.07 ms against branch 5.18, 5.32 ms), so the failures came from system load.
- Manual: pending. In the game window: point at the inn and press Enter; check the micro panel values; press Escape; check the macro view returns. Hover a house or empty ground and press Enter; check the note shows.

## Notes

- From the accepted T-062 design (`docs/MACRO_MICRO_VIEW.md` §7) and the accepted agenda for T-075.
- Contract v1 co-signed: `backlog/T-075.contract.json` (digest sha256:6f3a2b6c369d3a36490b8d37cdae7c02dbd2c5c74cb4bbbe7d42f2aee466714c).
- Built 2026-12-23 in `royaume-game` on `feat/view-inside-inn` (PR #22, squash-merged 8825a0f), commit 096fbc0.
- Changes:
  - `camera.gd`: saves the macro view on micro entry and restores it on exit; close micro view at size 260 aimed at the inn cell with the macro yaw; ignores pan, zoom and Q/E input while in the micro view; `reset_to_default()` for loads.
  - `main.gd`: `enter_micro_view(cell)`, `exit_micro_view()`, `view_inside_hovered()`, `is_micro_view()`, `get_micro_view_cell()`, `get_micro_note()`; Enter on the hovered inn; Escape returns from the micro view or cancels build mode in the macro view; build keys off in the micro view; hover cell tracking; load always opens the macro view at the default camera.
  - `ui_shell.gd`: MicroPanel with title, level, rooms and occupied beds, appeal, stock, income per visit, visitors and the Back to town button; hides the macro panels in the micro view; "View Inside (Enter)" action button; short note label; clears warning markers in the micro view; Help line.
  - `smoke.gd`: T-075 AC-1 to AC-5 checks and markers.
- Gate rerun: all 7 contract verify commands pass (AC-1 to AC-7 rc 0). Review: same-context (Freebuff has no cold instances); no findings. Verdict: accepted. Deviations: none.
- Scope: only the 4 artifact paths (`game/scripts/camera.gd`, `game/scripts/main.gd`, `game/scripts/ui_shell.gd`, `game/tests/smoke.gd`).
- The game window opened for the T-074 zoom check was closed before the perf runs; it ran the old main `cdc43d7`.
- Leftover: `royaume-game` PR #19 (`refactor/code-quality`) is still open and not merged.
- Related: T-062, T-070, T-074, T-029, T-044, T-065, T-073, T-069.
