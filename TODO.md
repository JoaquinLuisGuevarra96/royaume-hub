# TODO

## Current State

- Game version: 0.2.0 in `royaume-game` (release-please). The old 0.3.0 release PR #5 was on the combined repo and was not merged before archive.
- Repo split done (T-041): `royaume-game`, `royaume-hub`, `royaume-wiki`. Old `Royaume` repo archived.
- Smoke test: PASS. Perf benchmark: about 1.35 ms (1 run).
- Playability: below the Director's standard. Windows packaging is parked far away until the game is playable.
- Repository cleanup in progress: removed `wiki/`, `state/`, `.githooks/`; fixed `.gitignore`; revised README.

## Next Agenda

Window: the next 2 to 4 sessions (set 2026-12-20). A new agenda is drafted after that.

- T-044 inn rework v2: done (PR #1 in royaume-game, smoke PASS). See `done/T-044-inn-rework-v2.md`.
- T-043 playability review (active, 2026-12-21): play session 1 done. One blocker gap: passerbys do not go to inns (T-057). Definition of "playable" drafted; waits for Director confirm. See `backlog/T-043-playability-review.md`.
- T-057 passerbys reach inns (new, high): top next work after T-043.
- T-042 agent performance observation (ongoing): one log entry per session; evaluate after 10 logged sessions.
- Not in this window: Windows packaging (T-040, parked), inn rework v2, per-resident depth, environmental events.

## Future Agenda

- Inn rework v2: more rooms, lodging capacity, appeal.
- Per-resident tracking and demographics depth.
- Environmental events (Phase 14, future distant version).
- Windows packaging (T-040): parked far away. Do not start until the Director says the game is playable. No timeline.

## Open Decisions

- What "playable" means to the Director: draft in T-043 Notes; waits for Director confirm.
- Rename currency from "money" to "coin" (research recommends "coin" as the generic term; see research/inn-lodging.md).
- Final list of buildings for v1 (see SYSTEMS.md draft).
- Start trigger for The Great Sickness event (TBD; future distant version, D-009).

## Decisions Settled

- Game name: Royaume (D-003).
- Post-Black Death and environmental events: planned for a future distant version; trigger TBD (D-009).

## Proposals

- (none open; the session-start summary sync was adopted in PR #10).

## Recent Sessions

- 2026-12-21: T-043 playability review, play session 1 (Director): placed two inns; passerbys did not go to them; stopped immediately. Gap T-057 opened (passerbys reach inns). Ranked gaps in `backlog/T-043-playability-review.md`.

- 2026-12-21: AGENDA_ACCEPTED (Director): Option A, T-043 playability review. Locked goal: the Director plays royaume-game 0.2.0, writes the definition of "playable", and the gaps become ranked tickets.

- 2026-12-20: adopted the session-start summary proposal: added one line to `AGENTS.md` §1.1 and `roles/planner.md` pointing to `docs/ORCHESTRATION.md` §6.1 A1.1 (PR #10, hold H2, left for Director merge).

- 2026-12-20: T-044 inn rework v2 implemented in royaume-game (feat/inn-rework-v2, PR #1): rooms = capacity, lodging 5 coins/night, appeal, save/load migration, UI, smoke PASS.

- 2026-12-20: added T-042 (agent performance observation) and T-043 (playability review); drafted the next agenda for the next 2 to 4 sessions. Evaluation date changed to 10 logged sessions.

- 2026-12-20: repo split into royaume-game, royaume-hub, royaume-wiki (T-041); Windows packaging parked far away (T-040). Smoke PASS on main before the split.
- 2026-12-20: session-start state summary rule (docs/ORCHESTRATION.md v3.3 A1.1, session-open.sh hint, HANDOFF.md note). Smoke PASS.
- 2026-12-20: performance pass v1 (T-033). Smoke PASS; baseline 3.389 ms, after 1.909 ms (-43.7%).
- 2026-12-20: audio pass v1 (T-032). Smoke PASS.
- 2026-12-20: population depth v2 (T-039). Smoke PASS.
