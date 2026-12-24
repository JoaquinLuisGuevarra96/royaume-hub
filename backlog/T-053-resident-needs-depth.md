# T-053: Resident needs and wants depth

Priority: medium
Status: backlog

## Goal

Deepen the people side of the town.

## Context

- Residents have basic needs today. More depth can come later.

## Acceptance criteria

- [ ] Residents gain new needs over time.
- [ ] Wants affect happiness and income.
- [ ] The player can see unmet needs.
- [ ] Hovering over a person shows their wants, needs, and basic info (name, origin, home, job).

## Verify

- Smoke test covers the new needs.

## Notes

- Rank: 9 of the brainstormed follow-ups.
- Start only after the core loop feels good.
- Slice 1 (2026-12-24, royaume-game PR #54): the HUD shows the number of houses with unmet needs.
- Slice 2 (2026-12-24, royaume-game PR #59): a resident or visitor on the hovered cell shows a card: name, age, origin, home, job, house larder and what they want. Residents get a name and their moving entity is linked to the record, also after a save and load. Smoke check T-053 AC-1. This covers only the hover criterion; the other criteria stay open.
