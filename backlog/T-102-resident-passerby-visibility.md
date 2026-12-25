# T-102: Passerbys vanish and residents do not walk around

Priority: high
Status: backlog

## Goal

Keep people visible in the town: passerbys leave only when they should, and residents walk around town.

## Context

- Director playtest on 2026-12-25 (commit `3c704e9`): passerbys vanish after they walk off-screen or enter a building. Residents are not seen walking around the town at all.
- Passerbys are transient, but the world should still show residents moving in town.
- See the HANDOFF.md playtest record for 2026-12-25.

## Acceptance criteria

- [ ] Residents are visible walking around the town (between buildings and on roads).
- [ ] Passerbys stay visible while on screen and leave only by the stated rule.
- [ ] Passerbys that enter a building are handled by the stated rule (enter, then leave or vanish with a clear reason).
- [ ] The number of visible people matches the population and passerby count.
- [ ] Smoke prints `T-102 AC-1 PASS` and all existing markers plus `SMOKE PASS`. Perf prints `PERF PASS`.

## Verify

- Manual: watch the town for 2 minutes; residents walk around and passerbys do not vanish on screen.
- Smoke: `$GODOT --headless --path game --script res://tests/smoke.gd`.

## Notes

- Found in the 2026-12-25 playtest at commit `3c704e9`.
- Related: T-053 (residents), T-057 (passerby path to inn), T-061 (passerby flow factors).
