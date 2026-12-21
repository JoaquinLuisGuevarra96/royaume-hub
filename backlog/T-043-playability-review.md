# T-043: Playability review

Priority: high
Status: backlog

## Goal

Find out why the game is not playable to the Director's standard. The Director plays the current build and lists the gaps. The list becomes the next work.

## Context

- Director note (2026-12-20): the game is not in a playable state to the Director's standard.
- Current build: `royaume-game` main, version 0.2.0. Smoke test passes.
- No roadmap step or ticket names this gap yet.

## Acceptance criteria

- [x] The Director plays the current build (royaume-game main) for at least one session and records what blocks or spoils play.
- [ ] The Director writes a short definition of "playable" in the Notes of this ticket.
- [x] Each gap becomes a new ticket in `backlog/` (T-###) or an open decision in `TODO.md`.
- [x] The gaps are ranked by priority, and the top 1 to 2 are named as the next work.

## Verify

- Manual: Director confirms the definition and the ranked gap list.
- `grep -qw "T-043" TODO.md`

## Notes

### Play session 1 (2026-12-21, Director, royaume-game main 0.2.0)

- Tried: placed two inns.
- Blocked or spoiled: the passerbys did not go to the inns.
- Felt good: the UI was better than before (Director).
- Stop point: "immediately" — the passerbys were not going to the inns.
- Result: the core loop does not close. No visit, no income.

### Definition of "playable" (draft, waits for Director confirm)

"Playable" means: I place an inn, and passerbys walk to it. I see money go up. I do not want to stop immediately.

### Cause found by the assistant (code read)

- Passerbys spawn at the left edge of row 8 and move east in a straight line (`scripts/passerby.gd`, `scripts/passerby_spawner.gd`).
- A passerby visits a building only when it steps on that exact cell. Inns on other cells are ignored.
- The main road is not drawn. `placed` starts empty, so the player cannot see where passerbys walk (`scripts/grid_map.gd`).
- A placed tile blocks building placement (`place_building` rejects `placed.has(cell)`). A road tile on the row also blocks an inn on that cell.

### Ranked gaps

1. Blocker: passerbys do not go to inns. When an inn is not on the hidden row 8 line, it gets no visitors and no income. The player cannot see the road. New ticket: T-057.
2. T-045 clear early-game goal (unchanged rank 1 of the brainstormed follow-ups).

### Next work (top 1 to 2)

1. T-057: passerbys reach inns (new, high).
2. T-045: clear early-game goal (existing, high).

- Assistant can help: run the build, capture notes during the play, turn notes into tickets.
