# T-080: Passerbys clip behind buildings

Priority: high
Status: done

Built 2026-12-23 in `royaume-game` on `feat/passerby-alpha-cut` (PR #25, squash-merged 1442b29).

## Goal

Passerbys walking the road draw in front of the building sprites they pass, not clipped behind them.

## Context

- Director, play session 4: "Passerbys clip behind buildings when passing by them." See `inbox/2026-12-23-play-session-4.md`.
- Code finding: passerbys and buildings are both billboarded `Sprite3D` with transparency (`royaume-game/game/scripts/passerby.gd:37-50`, `game/scripts/grid_map.gd:281-306`). Transparent sprites sort by distance. A building sprite quad is 64x64 lifted to centre y=32; a passerby quad is on the road at y=16. A passerby on the road next to a building on row 7 or row 9 can draw behind the building sprite.
- Related: T-070 (3D world), T-074 (camera), T-057 (passerby path).

## Acceptance criteria

- [ ] A passerby on the road draws in front of building sprites on rows 7 and 9 at every Q/E yaw step and every zoom level.
- [ ] Buildings and passerbys keep a correct depth order with each other; the road is not covered oddly by a building sprite.
- [ ] No new art files. Perf stays at or below 5.0 ms.
- [ ] Smoke prints T-080 AC-1 PASS (or a recorded manual check at each yaw) and all existing markers plus SMOKE PASS. Perf prints PERF PASS.

## Verify

- Contract verify commands (smoke marker `T-080 AC-1 PASS`, perf `PERF PASS`) run from the `royaume-game` repo root.
- Manual: spawn passerbys past buildings on both sides of the road; turn with Q/E and zoom in and out; check no passerby is cut by a building sprite.

## Notes

- Bug from play session 4. Check Godot Sprite3D depth and alpha-cut options before changing positions.
