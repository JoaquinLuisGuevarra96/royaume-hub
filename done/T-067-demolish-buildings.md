# T-067: Demolish buildings

Priority: medium
Status: done

Built 2026-12-24 in `royaume-game` on `feat/town-management-essentials` (PR #39, squash-merged 94ba71b).

## Goal

Let the player remove a building with a cost in time, resources, and personnel.

## Context

- Today there is no delete or demolish action. Undo placement was considered, but demolish is preferred.
- Research: Manor Lords refunds the full construction cost and removes the building at once. Travian and Evony use timed demolition, with optional instant completion. SimCity BuildIt charges a demolition fee and gives materials back. Kepler refunds 100% while a building is under construction and 10% after completion.
- Historical note: demolition and salvage were common. Materials were reused, and crews took time to take a building down.

## Acceptance criteria

- [x] The player can select a placed building and choose Demolish.
- [x] Demolish has a clear cost and/or refund rule.
- [x] Demolish takes time or is instant with a stated rule.
- [x] If a personnel system exists, demolish uses or frees workers.
- [x] The tile becomes free for new placement.
- [x] A confirmation step prevents accidents.
- [x] Save and load keep demolish progress.

## Verify

- Manual: demolish one building and place another on the same tile.
- Smoke: `T-067 AC-1 PASS`.

## Notes

- Replaces undo placement.
- Roads may stay in place when a building is demolished.
- Built rule: instant demolish, refund is 50% of the current build cost (rounded down) and counts as income. Hover the building; the info panel has a Demolish button. The first click arms the confirm, the second click on the same building demolishes it; moving away or Cancel disarms. Per-building stock, per-inn state, business timer and worker slot are cleaned. The tile can be built on again at once.
- UI note: the info panel stays open while the mouse is over it, so its buttons are clickable. Manual play check pending.
