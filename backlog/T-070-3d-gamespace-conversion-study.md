# T-070: 3D gamespace conversion study

Priority: low
Status: in progress (code merged in royaume-game PR #13; design note and visual check pending)

## Goal

Study converting the 2D gamespace to a true 3D world for the 2.5D plan.

## Context

- Today the game is a 2D grid with lifted sprites. T-062 plans macro and micro views. A 3D world could add depth, lighting, and true camera angles.
- Research: Godot supports 2D sprites in a 3D world through Sprite3D and billboard modes. A Godot devlog describes moving from 2D to a flat 3D world with billboard sprites. A rendering article describes 2D logic with 3D rendering for depth, occlusion, and batching. Cult of the Lamb is a common style reference.
- Historical note: not needed; this is a technical design item.

## Acceptance criteria

- [ ] A design note compares a 2D-only world with a 3D world.
- [ ] The note lists impact on grid logic, camera, art, save and load, and performance.
- [ ] The note states a first small slice to test.
- [ ] The Director accepts or rejects the approach.

## Verify

- Manual: Director reviews the design note.

## Notes

- Director decision (2026-12-22): T-070 runs as a feat session, not a spike.
- Work started (2026-12-22): royaume-game commit faf4497 on feat/3d-gamespace-conversion converts grid, camera and actors to 3D (rebased on main 1735c8c). Smoke PASS, perf PASS (3.87 ms). PR #13 merged c9f0767 on 2026-12-22.
- Design note: `docs/THREE_D_GAMESPACE.md`.
- Director visual check of the 3D scene and design note accept/reject are still open.
- Related: T-062, T-058, T-069.