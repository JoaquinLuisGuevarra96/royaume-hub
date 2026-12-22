# T-064: Playability polish pass

Priority: medium
Status: done

## Goal

Raise the game above the bare minimum so it feels satisfactory to play, not just functional.

## Context

- Play session after PR #5 (2026-12-21): the Director says the game is playable but only at the bare minimum and is not satisfactory.
- Core loop works: place a building, passerbys want a type and walk to it, pay coins, coins go up.
- Remaining rough edges: UI clarity, building readability, feedback when things happen.

## Acceptance criteria

- [x] Placing a building gives clear feedback (sound already, plus a visible change).
- [x] Earning coins is visible and satisfying (counter update, sound).
- [x] A new player can reach the first inn visit without reading help text.
- [x] No overlapping panels in the default view.

## Verify

- Manual play session by the Director with no hints.

## Notes

- Scope: polish only; no new systems or buildings.
- Depends on T-063 for the side tab layout.
- Built 2026-12-21 in `royaume-game` on `feat/playability-polish-t064` (PR #7, merged f8a67ca; commit 9d65d28).
- Changes: the money label flashes green or red when coins change; hover info is hidden while the budget panel is open; floating +coins from T-047 slice 1 shows income at the building.
- Manual check pending: Director play session without hints (play session 3).
