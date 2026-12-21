# T-069: Mouse camera controls

Priority: medium
Status: backlog

## Goal

Add the usual mouse camera controls: zoom, pan, and move.

## Context

- Today the camera is controlled mainly by keys. Mouse wheel, drag pan, and move may be missing or unclear.
- Research: POLIS uses wheel zoom, right-drag or space-drag pan, and arrow keys to move the map. City Architect uses right-drag or space-drag pan and wheel zoom. Godot Camera2D supports zoom and drag. Q and E rotate the view (T-058).
- Historical note: not needed; this is a control clarity item.

## Acceptance criteria

- [ ] Mouse wheel zooms in and out with limits.
- [ ] Right mouse drag or middle mouse drag pans the view.
- [ ] Arrow keys or WASD move the camera.
- [ ] Controls are listed in Help (F10).
- [ ] Zoom and pan work with the rotated view.

## Verify

- Manual: zoom, pan, and move with mouse and keyboard; confirm the camera never gets stuck.

## Notes

- Builds on T-058 (camera rotation fix).