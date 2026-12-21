# T-059: Remove zoning for now

Priority: high
Status: backlog

## Goal

Take zoning out of the game until it has a clear meaning.

## Context

- Play session 2 (2026-12-21): zoning does not make sense to the Director.
- Zones are stored and drawn as a colored overlay only. No game rule reads them.
- Director decision (2026-12-21): remove zoning for now.

## Acceptance criteria

- [ ] The build menu has no Zones section and no zone buttons.
- [ ] R, C, F and X do nothing. No zone overlay is drawn. The top bar has no Zone label.
- [ ] Old saves with zone data still load without error.
- [ ] Smoke test is updated and passes.

## Verify

- Smoke test checks that zone buttons, zone keys, and the zone label are gone, and that an old save with zones loads.

## Notes

- Keep the save key `zones` readable so old saves do not break.
- Reintroduce zoning later only with a clear rule and its own menu.
