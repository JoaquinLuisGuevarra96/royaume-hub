# T-046: Onboarding and tutorial

Priority: high
Status: done

## Goal

Teach the player goods, stocks, passerbys, and income in the first minutes.

## Context

- New players do not know how the town economy works.

## Acceptance criteria

- [x] A short guided tutorial runs on the first play.
- [x] The tutorial explains goods, stocks, passerbys, and income.
- [x] The tutorial can be skipped.

## Verify

- Manual: a new player completes the tutorial without help.

## Notes

- Rank: 2 of the brainstormed follow-ups.
- Built 2026-12-21 in `royaume-game`: `feat/onboarding-tutorial-t046` (PR #9, merged 64b2c1d; commit ff0a23b) and text fix `fix/tutorial-text-t046` (PR #10, merged 73502f1).
- Changes: ordered tutorial objectives in `main.gd` teach placing an inn, income, goods and stock, housing, staff and tech; a "Skip Tutorial" button in the Actions menu calls `skip_tutorial()`; tutorial progress and skip flag are saved.
- Manual check pending: a new player completes the tutorial without help (play session 3).
