# 3D Gamespace Conversion (T-070)

## 1. Goal

Compare a 2D-only gamespace with a flat 3D world, and state the impact on the game. The Director accepts or rejects the approach.

## 2. Comparison

| Topic | 2D-only world (today before T-070) | Flat 3D world (this approach) |
| --- | --- | --- |
| View | Node2D scene, Camera2D, flat grid | Node3D scene, Camera3D, flat ground plane on the x/z plane |
| Depth | Sprites lifted by draw order and offset | Real depth; buildings and actors sort by z |
| Camera angle | Top-down only (Q/E turned the camera only after T-058) | Orthographic 3D camera with Q/E yaw at 45 degrees and a true top-down option |
| Art | 2D sprites | 2D sprites as billboarded Sprite3D; 3D models can be added later without changing the grid |
| Lighting and shadows | None | Possible with 3D lights later |
| Cost | Low | Medium: scene, camera, actors, save/load and tests must change together |

The grid stays the source of truth in both worlds. The 3D world changes how the town is drawn, not the rules.

## 3. Impact

### Grid logic

- Cells stay `Vector2i(x, y)`; `y` maps to world `z`.
- One cell is 64 world units. Ground is one PlaneMesh; road strips, colours and buildings sit on top.
- Building sprites use billboard mode, so they face the camera from any yaw.

### Camera

- `Camera3D` in orthographic mode, positioned above the town and aimed at the centre (`Vector3(768, 0, 512)`).
- Zoom range stays 200 to 1200; pan moves on x and z; Q/E turn the yaw.
- Mouse picking uses `Camera3D.unproject_position` and `world_to_cell`.

### Art

- Current 2D sprites stay usable as billboarded Sprite3D, so no new art is needed for this slice.
- Later slices can add 3D building meshes, ground detail, lights and shadows for the T-062 macro and micro views.

### Save and load

- Save files store residents by their world position. Old saves keep `x` and `y`; on load, `y` becomes `position.z` when `z` is missing.
- Grid cells, buildings and stock keep their old format.

### Performance

- Headless perf test: 3.08 to 3.87 ms on the current machine (limit 5.0 ms), compared with about 3.15 to 3.93 ms before the conversion.
- Drawing adds no new textures; the main cost is the 3D sprite draw.

## 4. First Small Slice

Done on branch `feat/3d-gamespace-conversion` in `royaume-game` (commit `faf4497`, on `main` `1735c8c`):

1. Convert the main scene, grid, camera, passerbys, residents and spawner to 3D nodes.
2. Keep the grid flat and placement unchanged.
3. Keep sprites billboarded.
4. Keep save and load compatible with old saves.
5. Update smoke and perf tests; both pass.

## 5. Next Slices (not in this ticket)

- 3D ground detail and simple 3D building meshes.
- Lights and shadows.
- Mouse camera controls (T-069).
- Micro view interior for one building (T-062).

## 6. Risks

- The visual result is not checked yet by the Director in the game window.
- The 3D scene costs more draw work than 2D sprites as the town grows; measure perf again after adding models.

## 7. Decision

Director: accept or reject the 3D approach.
