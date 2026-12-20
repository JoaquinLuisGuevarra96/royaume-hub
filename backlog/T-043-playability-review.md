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

- [ ] The Director plays the current build (royaume-game main) for at least one session and records what blocks or spoils play.
- [ ] The Director writes a short definition of "playable" in the Notes of this ticket.
- [ ] Each gap becomes a new ticket in `backlog/` (T-###) or an open decision in `TODO.md`.
- [ ] The gaps are ranked by priority, and the top 1 to 2 are named as the next work.

## Verify

- Manual: Director confirms the definition and the ranked gap list.
- `grep -qw "T-043" TODO.md`

## Notes

- Assistant can help: run the build, capture notes during the play, turn notes into tickets.
