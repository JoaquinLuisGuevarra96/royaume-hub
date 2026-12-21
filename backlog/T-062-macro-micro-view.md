# T-062: Macro grid view and micro detailed view

Priority: high
Status: backlog

## Goal

Design two views: a grid-based macro view of the town, and a detailed Minecraft-like or Roblox-like building view in the micro view.

## Context

- Play session 2 (2026-12-21): the Director likes a grid-based view in the macro view, and a detailed building view (Minecraft-like or Roblox-like) in the micro view.
- The game today is one flat 2D grid view with lifted sprites. There is no isometric tilt and no per-building detail view.
- This derives from The Sims: point at a building, see info, and go into it.

## Acceptance criteria

- [ ] A design doc exists in `royaume-hub/docs/` or `royaume-hub/research/`.
- [ ] The doc states what the macro view shows and how the player moves in it.
- [ ] The doc states what the micro view shows, how the player switches to it and back, and what stays in sync.
- [ ] The doc covers the camera (including a true 45 degree view), the art cost, and the first small slice to build.
- [ ] The Director accepts the design.

## Verify

- Manual: Director accepts the design doc.

## Notes

- Design first. No code in this ticket.
- Related: T-058 (camera rotation fix), T-050 (hover info), T-045 (goal).
