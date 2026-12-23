# T-062: Macro grid view and micro detailed view

Priority: high
Status: done

## Goal

Design two views: a grid-based macro view of the town, and a detailed Minecraft-like or Roblox-like building view in the micro view.

## Context

- Play session 2 (2026-12-21): the Director likes a grid-based view in the macro view, and a detailed building view (Minecraft-like or Roblox-like) in the micro view.
- The game today is one flat 2D grid view with lifted sprites. There is no isometric tilt and no per-building detail view.
- This derives from The Sims: point at a building, see info, and go into it.

## Acceptance criteria

- [x] A design doc exists in `royaume-hub/docs/` or `royaume-hub/research/`.
- [x] The doc states what the macro view shows and how the player moves in it.
- [x] The doc states what the micro view shows, how the player switches to it and back, and what stays in sync.
- [x] The doc covers the camera (including a true 45 degree view), the art cost, and the first small slice to build.
- [x] The Director accepts the design. (Accepted 2026-12-23.)

## Verify

- Manual: Director accepts the design doc. Done 2026-12-23.

## Notes

- Design first. No code in this ticket.
- Related: T-058 (camera rotation fix), T-050 (hover info), T-045 (goal).
- Design updated 2026-12-23 (`docs/MACRO_MICRO_VIEW.md`): aligned with the T-070 3D camera, micro view switch in/out and sync rules, art cost, and first slice (View inside on the inn).
- Merged in royaume-hub PR #23 (94a134a). Director accepted the design on 2026-12-23. No code changes were part of this ticket.
