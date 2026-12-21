# Play session 2 notes (2026-12-21, Director, royaume-game main 6880830)

## Director notes

- The 45 degree views still do not work. Pressing Q or E does nothing.
- UI and controls still feel unclear and not user-friendly.
- Increasing speed does not increase passerby walking speed.
- Passerby rate should increase or decrease based on time of day, weather, and other factors.
- View idea: a grid-based macro view, then a detailed Minecraft-like or Roblox-like building view in the micro view.
- Zoning still does not make sense. Zoning could use its own menu. (Director answer: remove zoning for now.)
- Hovering over a building can display info about it.
- Passerbys may not need to walk strictly 8-directionally; they can walk omnidirectionally.
- Reference: The Sims.

## Code findings (assistant)

- Camera rotation: `camera.gd` changes `Camera2D.rotation` by PI/4 on Q/E. `Camera2D.ignore_rotation` is `true` at runtime (checked headless: `ignore_rotation=true`), so the view ignores the rotation. That is why Q/E does nothing. The smoke test calls `_unhandled_input` and checks `rotation`, not the view, so it passed.
- Speed: `time_system.gd` scales the clock by speed. `passerby.gd`, `resident.gd` and `passerby_spawner.gd` use plain `delta`; only pause stops them. Speed 2x and 4x do not speed up walking or spawning.
- Zoning: zones are stored, saved and drawn as a colored overlay only (`grid_map.gd`, `main.gd`, `ui_shell.gd`). No game rule reads them. Zoning has no gameplay effect today.
- Omnidirectional walking: the T-057 wish path already moves in a straight line (along the road, then to the building), not snapped to 8 directions. Only the manual `set_direction` test helper and residents use 8 directions.
- Hover info: T-050 AC-1 already asks for a label on hover.

## Director answers (2026-12-21)

- Q/E: nothing happens.
- Zoning: remove it for now.
- Next session: speed fix + UI clarity first, then the macro/micro view.

## Tickets

- T-058 camera rotation with Q/E (new, high): fix `ignore_rotation` so the view rotates.
- T-049 pacing controls (updated, high): speed also scales passerby and resident walking and passerby spawning.
- T-059 remove zoning for now (new, high).
- T-060 clear UI and controls (new, high): small top bar, Build menu with Buildings and Actions only, Help panel, build prompt, hover building info.
- T-061 passerby flow factors (new, medium): rate by time of day, weather and other factors.
- T-062 macro grid view and micro detailed view (new, high, design first).
- T-050 visual readability (note): hover label is covered by T-060 AC-4.

## The Sims reference

- Keep for the design work: residents have visible wants, and the player sees info about a building by pointing at it. Use as context for T-060, T-061, T-062 and T-053.
