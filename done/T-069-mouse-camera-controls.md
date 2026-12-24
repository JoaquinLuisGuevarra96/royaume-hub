# T-069: Mouse camera controls

Priority: medium
Status: done

Built 2026-12-24 in `royaume-game` on `feat/mouse-camera-controls` (PR #38, squash-merged 75ff346). Follow-up fixes for drag pan are in PR #39 (`feat/town-management-essentials`).

## Goal

Add the usual mouse camera controls: zoom, pan, and move.

## Context

- Today the camera is controlled mainly by keys. Mouse wheel, drag pan, and move may be missing or unclear.
- Research: POLIS uses wheel zoom, right-drag or space-drag pan, and arrow keys to move the map. City Architect uses right-drag or space-drag pan and wheel zoom. Godot Camera2D supports zoom and drag. Q and E rotate the view (T-058).
- Historical note: not needed; this is a control clarity item.

## Acceptance criteria

- [x] Mouse wheel zooms in and out with limits.
- [x] Right mouse drag or middle mouse drag pans the view.
- [x] Arrow keys or WASD move the camera.
- [x] Controls are listed in Help (F10).
- [x] Zoom and pan work with the rotated view.

## Verify

- Manual: zoom, pan, and move with mouse and keyboard; confirm the camera never gets stuck.
- Smoke: `T-069 AC-1 PASS`.

## Notes

- Builds on T-058 (camera rotation fix).
- Built: camera.gd drag pan uses the yaw basis; Help lists right/middle drag. Smoke passes. Manual mouse check pending.
