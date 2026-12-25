# T-052: Advisor and quest system

Priority: medium
Status: done (2026-12-25)

## Goal

Give the player small guided tasks with rewards.

## Context

- Players lack direction after the first few minutes.

## Acceptance criteria

- [x] An advisor gives short tasks.
- [x] Each task has a clear reward.
- [x] Tasks scale with town growth.

## Verify

- Manual: complete three tasks in a row.

## Notes

- Rank: 8 of the brainstormed follow-ups.
- Slice 1 (2026-12-24, royaume-game PR #53): the advisor gives one short task with a reward.
- Slice 2 (2026-12-24, royaume-game PR #63): the single task is now a chain of 5 tasks (inn, housing, farm, tavern, market). Each full round asks for one more building of each kind and pays 10 more coins: round 1 wants 1 inn for 25 coins, round 2 wants 2 inns for 35, round 4 wants 4 for 55. A task completes only when the town has the target number of that building. The advisor panel shows progress and reward, for example `Advisor quest: Place an inn (0/1, reward: 25 coins)`. `quest_index` is saved and restored, so a reload does not pay the same rewards again; old saves start at the first task. Smoke check T-052 AC-1.
- Merged 2026-12-25 (royaume-game PR #63, hub PR #51). Manual check of three tasks in a row still pending.
