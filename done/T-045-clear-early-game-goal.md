# T-045: Clear early-game goal and win condition

Priority: high
Status: done

## Goal

Give the player a clear goal and a win condition in the first minutes.

## Context

- The game has no stated goal today.
- Players do not know what success looks like.

## Acceptance criteria

- [x] The game shows a short goal on the first screen.
- [x] The player can see progress toward the goal at all times.
- [x] The game states a clear win condition.

## Verify

- Manual: a new player can state the goal after one minute of play.

## Notes

- Rank: 1 of the brainstormed follow-ups.
- Built 2026-12-21 in `royaume-game` on `feat/early-game-goal-t045` (PR #8, merged c02913b; commit 08e8665).
- Changes: goal label at top centre shows "Goal: pop X/10, coins Y/500" at all times, then "Goal met: town thrives!" when population is 10 or more and coins are 500 or more (`ui_shell.gd`).
- Manual check pending: Director states the goal after one minute of play (play session 3).
