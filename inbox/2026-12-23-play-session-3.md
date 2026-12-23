# Play session 3 notes (2026-12-23, Director, royaume-game main 5d0fb4b)

Status: partial. The Director sent notes while still playing. More notes may come.

## Director notes (as sent)

- Zooming in/out is currently in respect to where the mouse is, which can be very confusing. It should just zoom in/out with respect to center of screen. Zoom feature still doesn't follow my vision that's similar to DST...
- After one minute, I can have a general but not really clear vision that the goal of the game is to maybe expand my town and move up the tech tree/building levels. I can finish the tutorial. Stock labels and warning markers are not clear. F5 shows the Save/Load panel; saving and loading works, but the passerbys/entities don't return to their initial positions. I didn't test the passerby rate.

## Zoom check after T-074 (2026-12-23, royaume-game main cdc43d7)

- Director tested zoom in the game window: zoom stays centered on the screen center and ignores the mouse cursor. Result: pass (Director: excellent).
- Future note from the Director: sprite resolution and quality should be better (added to `TODO.md` Future Agenda).

## Code findings (assistant, read-only)

- Zoom focus: `camera.gd` `_zoom_by()` sets `_focus_target = _cursor_ground_point()`. The pivot moves to the ground point under the mouse cursor during zoom. That is why zoom is relative to the mouse. Fix direction: keep the pivot on the screen center (only ease the zoom size, do not move the pivot on zoom). The pitch still follows zoom size (30 to 60 degrees, linear).
- Goal clarity: the tutorial steps exist and can finish. After the tutorial, the goal "expand the town and climb the tech tree/building levels" is not shown clearly. Needs a goal or next-step display that stays visible.
- Stock labels and warning markers (T-047 / T-050): still not clear. Needs a visual check of the top stock line and the bottom alert text, and a clearer design.
- Save/load entities: `save_game()` saves the town, stock, time, residents, and resident entities (positions only). It does not save passerbys; they are transient and spawn at the left road edge. On load, resident entities are cleared and re-spawned at their saved positions. Passerbys keep their current positions or respawn. Need Director answer: what did you expect after load (entities at save-time positions, or reset to start)?
- Passerby rate (T-061): not tested in this session.

## Manual checks (from notes)

- T-045 goal clarity: weak (see notes).
- T-046 tutorial: can finish (pass).
- T-047 warning markers and stock label: fail (not clear).
- T-048 save and load: pass with note (panel shows, save and load work; entities do not return to initial positions).
- T-061 passerby flow factors: not tested.
- T-063 build 3 buildings in under 30 s: not reported.
- T-064 plain play session: in progress.
- Q/E turn and 3D view: not reported.
- T-070 design note accept/reject and 3D visual check: waiting for Director.

## Tickets (draft, pending full notes)

- Zoom to screen center (high, from play notes): change `camera.gd` so zoom does not follow the mouse; zoom keeps the screen center. Related: T-069.
- Goal clarity after tutorial (high, from play notes): show the current goal and next steps. Related: T-045.
- Stock labels and warning markers (medium, from play notes): clearer text and markers. Related: T-047, T-050.
- Save/load entity positions (low, from play notes): decide whether passerbys are saved or reset; confirm resident positions restore. Related: T-048.
