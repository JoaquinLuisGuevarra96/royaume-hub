# T-059: Remove zoning for now

Priority: high
Status: done

## Goal

Take zoning out of the game until it has a clear meaning.

## Context

- Play session 2 (2026-12-21): zoning does not make sense to the Director.
- Zones are stored and drawn as a colored overlay only. No game rule reads them.
- Director decision (2026-12-21): remove zoning for now.

## Acceptance criteria

- [x] The build menu has no Zones section and no zone buttons.
- [x] R, C, F and X do nothing. No zone overlay is drawn. The top bar has no Zone label.
- [x] Old saves with zone data still load without error.
- [x] Smoke test is updated and passes.

## Verify

- Smoke test checks that zone buttons, zone keys, and the zone label are gone, and that an old save with zones loads.

## Notes

- Keep the save key `zones` readable so old saves do not break.
- Reintroduce zoning later only with a clear rule and its own menu.
- Built 2026-12-21 in `royaume-game` on `fix/speed-and-ui-clarity` (PR #4, merged b04a419; commit 475022a).
- Contract v1 co-signed: `backlog/T-059.contract.json` (digest sha256:e3d06d03fcede3c31ec594ffbda6af9d8a0054676f1ece84eba1d9e49742ec5e).
- Removed: Zones section in the build menu, R/C/F/X zone keys, zone storage and overlay in `grid_map.gd`, zone load in `main.gd`, Zone label in `ui_shell.gd`. The save still writes `zones: []`; old saves with zone entries load and ignore them.
- Verify: T-059 AC-1 to AC-3 PASS; SMOKE PASS (19 markers); all session verify commands exit 0. Review: same-context.
