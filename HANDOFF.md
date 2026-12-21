# HANDOFF

Read this file first. Update it at the end of each session.

At session start, give the Director a short project state summary before the agenda (see docs/ORCHESTRATION.md §6.1 A1.1).

## Done

- Project cleanup: removed wiki/, state/, broken .githooks/. Fixed .gitignore. Revised README. Merged PR #58.
- Smarter project management: added this file and the backlog/inbox/done board.
- Repo split into royaume-game, royaume-hub and royaume-wiki (T-041). Old Royaume repo archived.

## Half-finished

- (none)

## Next

Next agenda window: the next 2 to 4 sessions (see TODO.md).

- Next session (Director, play session 2): speed fix + UI clarity first. Contracts drafted in `backlog/`, wait for Director co-sign:
  - T-058 camera rotation with Q/E (high, small): set Camera2D `ignore_rotation` to false.
  - T-049 pacing controls (high): speed 2x and 4x also scale passerby and resident walking and passerby spawning.
  - T-059 remove zoning for now (high, small).
  - T-060 clear UI and controls (high): small top bar, Build menu with Buildings and Actions only, Help panel (H), build prompt, hover building info.
- Later: T-061 passerby flow factors (time of day, weather); T-062 macro grid view and micro detailed view (design first).
- T-045 clear early-game goal (high): after the playability fixes. See `backlog/T-045-clear-early-game-goal.md`.
- T-042 agent performance observation: evaluation done (2026-12-21). Keep logging one entry per session (see research/agent-performance-log.md).
- Play session 2 notes: `inbox/2026-12-21-play-session-2.md`.

## Owner

- Active builder: none. T-057 is in `done/`. Next builder starts with T-058.
