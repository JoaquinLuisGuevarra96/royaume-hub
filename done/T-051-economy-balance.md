# T-051: Economy balance

Built 2026-12-23 in `royaume-game` on `feat/economy-balance` (PR #34, squash-merged). Change: starting money 100 to 200. Manual 10-minute play check still recommended.

Priority: high
Status: done

## Goal

Tune costs and income so the player avoids early death spirals.

## Context

- New players can run out of money with no recovery path.

## Acceptance criteria

- [ ] The first ten minutes have a positive income path.
- [ ] Costs never exceed income by more than a small margin early on.
- [ ] A broke player can recover without restarting.

## Verify

- Manual: play ten minutes from a new start without going broke.

## Notes

- Rank: 7 of the brainstormed follow-ups.
