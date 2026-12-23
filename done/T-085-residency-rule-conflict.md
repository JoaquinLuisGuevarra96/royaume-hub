# T-085: Residency rule conflict: Town Hall vs automatic settling

Built 2026-12-23 in `royaume-game` on `feat/residency-rule-town-hall` (PR #33, squash-merged). Director decision: Town Hall required for new residents; residency goes through apply_for_residency().

Priority: low
Status: done

## Goal

One clear rule for how passerbys become residents.

## Context

- Code finding (play session 4 audit): `on_passerby_visited` adds a resident automatically when `population < get_resident_capacity()`, with no Town Hall (`royaume-game/game/scripts/main.gd:1438-1444`).
- `apply_for_residency()` (T-038) requires a Town Hall (`royaume-game/game/scripts/main.gd:662-672`). No game path calls it. The two rules disagree and one path is dead.
- Related: T-038, T-046.

## Acceptance criteria

- [ ] Director decision recorded: a Town Hall is needed for new residents or not.
- [ ] Code implements one path only; the dead path is removed or wired to the game.
- [ ] Smoke prints T-085 AC-1 PASS and all existing markers plus SMOKE PASS. Perf prints PERF PASS (limit 5.0 ms).

## Verify

- Contract verify commands (smoke markers `T-085 AC-n PASS`, perf `PERF PASS`) run from the `royaume-game` repo root.
- Manual: check a passerby settling with and without a Town Hall after the rule is chosen.

## Notes

- Found in the play session 4 read-only audit (see `inbox/2026-12-23-play-session-4.md`). Needs a Director answer first.
