# T-053: Resident needs and wants depth

Priority: medium
Status: done (2026-12-25)

## Goal

Deepen the people side of the town.

## Context

- Residents have basic needs today. More depth can come later.

## Acceptance criteria

- [x] Residents gain new needs over time.
  - [x] Wants affect happiness and income.

- [x] The player can see unmet needs.
- [x] Hovering over a person shows their wants, needs, and basic info (name, origin, home, job).

## Verify

- Smoke test covers the new needs.

## Notes

- Rank: 9 of the brainstormed follow-ups.
- Start only after the core loop feels good.
- Slice 4 (2026-12-24, royaume-game PR #62): residents gain new needs over time. A resident starts with 2 needs (ale, food) and gains 1 more every 2 days in town, up to 4: `company` (met by a tavern) and `order` (met by a courthouse). Each resident record keeps `joined_day`; an old save without it sets `joined_day` to the save's day on load, so nobody gains all the new needs at once. The hover card shows each new need as `met` or `miss`. Each unmet new need costs 0.2 happiness at the end of the day, at most 1.0 per day, and the day log shows `Unmet needs`. Smoke check T-053 AC-3 covers growth, the cap, the hover text, the happiness loss, the tavern rule and the old-save load.
- Slice 1 (2026-12-24, royaume-game PR #54): the HUD shows the number of houses with unmet needs.
- Slice 3 (2026-12-24, royaume-game PR #60): wants now drive happiness and income. A partly served town loses 0.1 happiness per tick instead of staying flat. Rent is 1 money per employed resident, scaled by the share of houses with full wants (4 ale and 4 food); no served house means no rent. New helper `get_want_satisfaction`. Smoke check T-053 AC-2.
- Slice 2 (2026-12-24, royaume-game PR #59): a resident or visitor on the hovered cell shows a card: name, age, origin, home, job, house larder and what they want. Residents get a name and their moving entity is linked to the record, also after a save and load. Smoke check T-053 AC-1. This covers only the hover criterion; the other criteria stay open.
