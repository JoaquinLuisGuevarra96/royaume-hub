# T-064: Playability polish pass

Priority: medium
Status: backlog

## Goal

Raise the game above the bare minimum so it feels satisfactory to play, not just functional.

## Context

- Play session after PR #5 (2026-12-21): the Director says the game is playable but only at the bare minimum and is not satisfactory.
- Core loop works: place a building, passerbys want a type and walk to it, pay coins, coins go up.
- Remaining rough edges: UI clarity, building readability, feedback when things happen.

## Acceptance criteria

- [ ] Placing a building gives clear feedback (sound already, plus a visible change).
- [ ] Earning coins is visible and satisfying (counter update, sound).
- [ ] A new player can reach the first inn visit without reading help text.
- [ ] No overlapping panels in the default view.

## Verify

- Manual play session by the Director with no hints.

## Notes

- Scope: polish only; no new systems or buildings.
- Depends on T-063 for the side tab layout.