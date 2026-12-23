# Macro Grid View and Micro Detailed View (T-062)

## 1. Goal

This document designs two views for Royaume:

- **Macro view:** the town grid. The player plans, builds, and manages the whole town here.
- **Micro view:** one building in detail. The player goes inside a building and sees its staff, goods, rooms, and activity.

The world grid stays the source of truth. The views change how the player sees and edits the world. They do not change the rules.

## 2. Decision Summary (2026-12-23)

- The macro view uses the 3D world built in T-070 (`docs/THREE_D_GAMESPACE.md`), not a 2D-only scene.
- The grid is still `Vector2i(x, y)` cells in game logic. The 3D world only changes how the town is drawn.
- The macro camera is the current orthographic `Camera3D` (`game/scripts/camera.gd`): Q/E yaw in 45 degree steps, zoom 200 to 1200, and a pitch that moves with zoom (30 degrees up close, 60 degrees far, 45 degrees at the default zoom).
- The micro view is one building at a time. The first slice enters the inn only.
- This ticket is design only. No game code changes are part of it.

## 3. Macro View

### What it shows

- The whole town map: 24 x 16 cells of 64 world units on one ground plane (`game/scripts/grid_map.gd`).
- Buildings as 2D sprites shown as billboarded `Sprite3D` nodes, so they face the camera from any yaw.
- Roads, ground tiles, passerbys, and residents moving on the grid.
- Hover info for buildings and empty ground, warning markers above affected buildings, and alerts.
- The top bar, build menu, and the Save/Load panel (F5), Help panel (F10), and dashboard (F2).

### How the player moves in it

- Pan with WASD or the arrow keys. The pan follows the turned view.
- Zoom in and out with the mouse wheel or the + and - keys. Each step changes the view size by the same ratio (0.85), and the view eases to the new size in 0.22 s.
- Zoom stays centered on the screen center (the camera pivot) and does not follow the mouse cursor (T-074).
- Turn the view with Q and E in 45 degree steps (8 directions around the town).
- Click a building to get its info on hover. Click ground in build mode to place a building.
- Point at a building and press Enter to go into the micro view.

### Camera

- `Camera3D` in orthographic mode, fixed FOV 35 degrees, orbiting a ground pivot at a fixed radius.
- Default view: pivot at the town centre, view size 700, yaw 0, and pitch 45 degrees. This is the true 45 degree view.
- Pitch is a plain linear map of the view size: 30 degrees at size 200 (close and flat) to 60 degrees at size 1200 (far and top-down). It moves smoothly with the eased zoom.
- Zoom range stays 200 to 1200. Default size is 700.
- Mouse picking uses a ray to the ground plane (`screen_to_cell`) and `world_to_cell`. One cell is 64 units, so `x` maps to world x and `y` maps to world z.

### What stays on the macro view

- Building placement and removal.
- Roads and terrain changes.
- Population, money, and happiness at the town level.
- Save and load (F5 panel).

## 4. Micro View

### What it shows

- The player looks into one building and sees its own small simulation:
  - Staff at work stations.
  - Stored goods and the building's own stock.
  - Rooms and guests for an inn (rooms, occupied beds, appeal).
  - Customers or visitors in the building.
- A short status line: building name, level, income per visit, upkeep, and the current day and time.
- The same pause and speed state as the macro view.

### How the player switches to it

- Point at a building and press Enter, or click a "View inside" action on the building's info.
- Build mode is cancelled if it was on.
- The camera eases from the macro view to a close view of the selected building.
- The macro build menu and alerts fade out, and a small micro panel shows.
- Only business buildings can be entered. Houses and roads show a short "Nothing to see inside" note.

### How the player goes back

- Press Escape, or click "Back to town".
- The camera returns to the exact macro view it left: same pivot, zoom, yaw, and pitch.
- The macro UI returns.
- Escape in the micro view does not cancel build mode, because build mode is off there.

### What stays in sync

- There is one simulation. Both views read and write the same town state; there is no copy.
- Money, goods, and building stock change in both views in the same frame.
- Staff and resident counts stay the same.
- Time keeps running or stays paused at the same speed in both views.
- Build mode is off in the micro view.
- Save and load: the save file stores the town, not the current view. After a load, the game opens in the macro view at the default camera.

## 5. Camera

### Macro camera

- Orthographic 3D camera as built in T-070 and listed in section 3.
- Rotate with Q/E in 45 degree steps; tilt follows zoom (30 to 60 degrees, 45 at the default zoom).
- Grid lines and placement stay clear from every yaw and zoom.

### Micro camera

- Fixed close view aimed at the chosen building. It reuses the same `Camera3D` in orthographic mode.
- No free camera and no walking inside the town in the first slice.
- The micro view uses the macro yaw for its starting side, then holds still while the player is inside.
- The macro camera state is stored before entering and restored on exit.

### Limits

- No free 3D camera.
- No walking inside the macro view.
- The micro view is one building at a time.

## 6. Art Cost

### Macro view

- Reuse the current 2D billboard sprites and the 3D ground plane. No new models are needed for this slice.
- Later work can add simple 3D building meshes, ground detail, and lights and shadows without changing the grid.

### Micro view

- One simple interior layout per building type. The first slice needs only the inn.
- Reuse existing sprite pieces for staff, beds, goods, and customers.
- Start with the inn. Add tavern, market, and farm later, one layout at a time.
- Cost note: the micro view needs new interior art. Keep the first slice to one building to limit cost.

## 7. First Small Slice to Build

1. Keep the macro camera and grid as built in T-070 (no camera rework).
2. Add a "View inside" action and the Enter key on the hovered or selected building. Inn only.
3. Add a micro view for the inn: interior layout, rooms and occupied beds, appeal, ale and food stock, income, and visitors.
4. Add Escape and a "Back to town" button that restore the saved macro camera view and the macro UI.
5. Keep pause and speed working in both views and turn build mode off in the micro view.
6. Check that money and stock stay in sync, and that save and load still work from the macro view.

## 8. Risks

- Interior art is new work and can grow fast. Limit each micro layout to a few reused pieces.
- Enter is free today, but Escape already cancels build mode in the macro view. The micro view must turn build mode off first.
- The current view is not saved. Loading always returns to the macro view. Restoring camera position on load is a separate ticket (T-073).
- The macro performance budget stays at or below 5.0 ms. Measure perf again when the micro view is added.

## 9. Related Work

- `docs/THREE_D_GAMESPACE.md`: 3D gamespace conversion (T-070).
- `backlog/T-062-macro-micro-view.md`: this ticket.
- T-058 (camera Q/E fix), T-050 (hover info), T-045 (early-game goal), T-069 (mouse camera controls, future), T-073 (restore camera on load, future).

## 10. Acceptance

- The Director reads this doc and accepts or rejects it.
- No code changes are part of this ticket.
