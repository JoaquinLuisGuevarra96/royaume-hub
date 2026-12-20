# TODO

## Current State

- Game version: 0.2.0 in `royaume-game` (release-please). The old 0.3.0 release PR #5 was on the combined repo and was not merged before archive.
- Repo split done (T-041): `royaume-game`, `royaume-hub`, `royaume-wiki`. Old `Royaume` repo archived.
- Smoke test: PASS. Perf benchmark: about 1.35 ms (1 run).
- Playability: below the Director's standard. Windows packaging is parked far away until the game is playable.
- Repository cleanup in progress: removed `wiki/`, `state/`, `.githooks/`; fixed `.gitignore`; revised README.

## Next Agenda

- Agent performance observation: evaluate on 2027-01-20 (see research/agent-performance.md).

## Future Agenda

- Inn rework v2: more rooms, lodging capacity, appeal.
- Per-resident tracking and demographics depth.
- Environmental events (Phase 14, future distant version).
- Windows packaging (T-040): parked far away. Do not start until the Director says the game is playable. No timeline.

## Open Decisions

- Final list of buildings for v1 (see SYSTEMS.md draft).
- Start trigger for The Great Sickness event (TBD; future distant version, D-009).

## Decisions Settled

- Game name: Royaume (D-003).
- Post-Black Death and environmental events: planned for a future distant version; trigger TBD (D-009).

## Proposals

- Sync the session-start state summary into `AGENTS.md` §1.1 and `roles/planner.md` (what: add one line pointing to docs/ORCHESTRATION.md §6.1 A1.1; why: AGENTS.md is a synced copy and role files are not edited on own initiative; benefit: the rule is seen even before ORCHESTRATION is read; cost: one sync edit; risk: low; measure: both files name A1.1).

## Recent Sessions

- 2026-12-20: repo split into royaume-game, royaume-hub, royaume-wiki (T-041); Windows packaging parked far away (T-040). Smoke PASS on main before the split.
- 2026-12-20: session-start state summary rule (docs/ORCHESTRATION.md v3.3 A1.1, session-open.sh hint, HANDOFF.md note). Smoke PASS.
- 2026-12-20: performance pass v1 (T-033). Smoke PASS; baseline 3.389 ms, after 1.909 ms (-43.7%).
- 2026-12-20: audio pass v1 (T-032). Smoke PASS.
- 2026-12-20: population depth v2 (T-039). Smoke PASS.
