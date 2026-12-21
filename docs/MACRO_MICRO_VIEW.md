# Macro Grid View and Micro Detailed View (T-062)

## 1. Goal

This document designs two views for Royaume:

- **Macro view:** the town grid. The player plans, builds, and manages the whole town here.
- **Micro view:** one building in detail. The player goes inside a building and sees its staff, goods, and activity.

The design keeps the world grid as the source of truth. The views change how the player sees and edits the world. They do not change the rules.

## 2. Macro View

### What it shows

- The whole town map on the grid.
- Building sprites, roads, water, and terrain.
- Passerbys and residents moving on the grid.
- Hover info for buildings and empty ground.
- The top bar and build menu.

### How the player moves in it

- Pan with the mouse or arrow keys.
- Zoom in and out.
- Rotate in 8 directions with Q and E.
- Click a building to select it.
- Click ground in build mode to place a building.

### Camera

- The macro view uses a true 45 degree camera.
- The camera tilts down at 45 degrees from the top.
- Buildings still snap to the grid.
- The grid stays flat and square.
- Sprites use a small lift and shadow to read as 3D.

### What stays on the macro view

- Building placement and removal.
- Roads and terrain.
- Population and happiness at the town level.

## 3. Micro View

### What it shows

- The inside of one building.
- Staff working at stations.
- Stored goods and stock.
- Customers or visitors in the building.
- A short status line: level, income, upkeep.

### How the player switches to it

- Point at a building and press Enter, or click a "View inside" button.
- The camera moves close to the building.
- The macro UI fades, and a small micro UI shows.

### How the player goes back

- Press Escape, or click "Back to town".
- The camera returns to the macro view.
- The macro UI returns.

### What stays in sync

- Money, goods, and stock change in both views.
- Staff and resident counts stay the same.
- Time keeps running in both views.
- Build mode is off in the micro view.

## 4. Camera

### True 45 degree view

- Rotate and tilt together. The player sees the town from an angle.
- The grid lines stay clear, so placement stays easy.
- Buildings draw with lift and shadow, not true 3D models.

### Limits

- No free 3D camera.
- No walking inside the town in the macro view.
- The micro view is one building at a time.

## 5. Art Cost

### Macro view

- Reuse the current 2D sprites.
- Add a 45 degree shadow and lift.
- No new models needed.

### Micro view

- One simple interior layout per building type.
- Reuse sprite pieces for staff and goods.
- Start with a few buildings: inn, market, farm, tavern.

### Cost note

- The micro view needs new art. Keep the first slice small to limit cost.

## 6. First Small Slice to Build

1. Add the 45 degree camera to the macro view.
2. Keep the grid flat and placement unchanged.
3. Add a "View inside" action on the inn only.
4. Show inn staff, stock, and visitors in the micro view.
5. Add a "Back to town" control.
6. Test that money and stock stay in sync.

## 7. Acceptance

- The Director reads this doc and accepts or rejects it.
- No code changes are part of this ticket.