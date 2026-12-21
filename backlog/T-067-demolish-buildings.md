# T-067: Demolish buildings

Priority: medium
Status: backlog

## Goal

Let the player remove a building with a cost in time, resources, and personnel.

## Context

- Today there is no delete or demolish action. Undo placement was considered, but demolish is preferred.
- Research: Manor Lords refunds the full construction cost and removes the building at once. Travian and Evony use timed demolition, with optional instant completion. SimCity BuildIt charges a demolition fee and gives materials back. Kepler refunds 100% while a building is under construction and 10% after completion.
- Historical note: demolition and salvage were common. Materials were reused, and crews took time to take a building down.

## Acceptance criteria

- [ ] The player can select a placed building and choose Demolish.
- [ ] Demolish has a clear cost and/or refund rule.
- [ ] Demolish takes time or is instant with a stated rule.
- [ ] If a personnel system exists, demolish uses or frees workers.
- [ ] The tile becomes free for new placement.
- [ ] A confirmation step prevents accidents.
- [ ] Save and load keep demolish progress.

## Verify

- Manual: demolish one building and place another on the same tile.

## Notes

- Replaces undo placement.
- Roads may stay in place when a building is demolished.