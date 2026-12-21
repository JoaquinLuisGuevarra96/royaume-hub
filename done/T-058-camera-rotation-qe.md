# T-058: Camera rotation with Q/E

Priority: high
Status: done

## Goal

Make Q and E turn the visible view in 45 degree steps.

## Context

- Play session 2 (2026-12-21): pressing Q or E does nothing.
- Cause: `Camera2D.ignore_rotation` is `true` by default. `camera.gd` changes `rotation`, but the view ignores it.
- The smoke test checks `rotation`, not the view, so it passed.

## Acceptance criteria

- [x] At runtime the main scene Camera2D has `ignore_rotation` false, so the view turns with Q/E.
- [x] Q and E still change rotation by -PI/4 and +PI/4.
- [x] Smoke test checks the view setting and passes.

## Verify

- Smoke test checks `ignore_rotation` false and Q/E rotation steps.

## Notes

- Built 2026-12-21 in `royaume-game` on `fix/speed-and-ui-clarity` (PR #4, merged b04a419; commit bc00123).
- Contract v1 co-signed: `backlog/T-058.contract.json` (digest sha256:3103d16ee8da82c1a0828b66d30bfab88f771aa84403ec8bceef847e4fad7d83).
- Fix: `camera.gd` sets `ignore_rotation = false` in `_ready`. Smoke checks `ignore_rotation` is false and Q/E rotation steps.
- Verify: T-058 AC-1 and AC-2 PASS; all 16 contract verify commands for the session exit 0; SMOKE PASS (19 markers). Review: same-context.
- This turns the flat map. A true 45 degree (isometric) view belongs to T-062.
