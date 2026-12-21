# T-058: Camera rotation with Q/E

Priority: high
Status: backlog

## Goal

Make Q and E turn the visible view in 45 degree steps.

## Context

- Play session 2 (2026-12-21): pressing Q or E does nothing.
- Cause: `Camera2D.ignore_rotation` is `true` by default. `camera.gd` changes `rotation`, but the view ignores it.
- The smoke test checks `rotation`, not the view, so it passed.

## Acceptance criteria

- [ ] At runtime the main scene Camera2D has `ignore_rotation` false, so the view turns with Q/E.
- [ ] Q and E still change rotation by -PI/4 and +PI/4.
- [ ] Smoke test checks the view setting and passes.

## Verify

- Smoke test checks `ignore_rotation` false and Q/E rotation steps.

## Notes

- This is a flat top-down map that turns. A true 45 degree (isometric) view belongs to T-062.
