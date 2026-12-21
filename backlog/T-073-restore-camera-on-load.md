# T-073: Restore camera position on load

Priority: low
Status: backlog

## Goal

Restore zoom, pan, and rotation when a save loads.

## Context

- Today the camera resets to the default view on load.
- Research: POLIS and other browser city builders keep the current view while playing. Restoring view state is a common quality-of-life feature.
- Historical note: not needed; this is a control comfort item.

## Acceptance criteria

- [ ] Save stores camera zoom, position, and rotation.
- [ ] Load restores the saved camera view.
- [ ] Old saves load with the default view.
- [ ] Camera controls still work after load.

## Verify

- Manual: move and zoom the camera, save, reload, and confirm the view returns.

## Notes

- Related: T-058, T-069.