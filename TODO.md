# TODO

## Current State

- Game version: 0.4.0 in `royaume-game` (release-please, PR #50 merged 2026-12-25).
- Repo split done (T-041): `royaume-game`, `royaume-hub`, `royaume-wiki`. Old `Royaume` repo archived.
- Open PRs: none.
- Smoke test: PASS on merged branches (T-052 and T-053, 2026-12-24). Perf benchmark: PASS (2.65 ms and 3.24 ms, limit 5.0 ms).
- Playability: below the Director's standard. Windows packaging (T-040) is parked far away until the game is playable.
- Session history: `docs/SESSION_HISTORY.md` (append-only).

## Next Agenda

- Run one focused playtest on 0.4.0 and record results for the pending manual checks (see `HANDOFF.md`).
- Close out `backlog/` tickets whose code is already merged: T-070 (Director accept/reject of the 3D design note), T-087, T-088, T-089.
- Next code slice: T-056 colorblind-safe colors or keyboard navigation.
- Read `docs/EVALUATION_AND_PLAN.md` for the proposed next priorities (input key collisions, stale tiles on load, food and goods routing, save safety, docs truth pass).
- Not in this window: Windows packaging (T-040), medium and low priority backlog tickets (T-054, T-055).

## Future Agenda

- Sprite resolution and quality: make sprites higher resolution and better quality (Director note, 2026-12-23).
- Inn rework v2: more rooms, lodging capacity, appeal.
- Per-resident tracking and demographics depth.
- Environmental events (Phase 14, future distant version).
- Windows packaging (T-040): parked far away. Do not start until the Director says the game is playable. No timeline.

## Open Decisions

- Rename currency from "money" to "coin" (research recommends "coin" as the generic term; see research/inn-lodging.md).
- Meaning of zoning when it returns (TBD; removed for now, see T-059).
- Final list of buildings for v1 (see SYSTEMS.md draft).
- Start trigger for The Great Sickness event (TBD; future distant version, D-009).

## Decisions Settled

- Definition of "playable" (Director, 2026-12-21): place a building, passerbys want a building type and walk to it if it exists, pay with coins, and the player sees coins go up. See `done/T-043-playability-review.md`.
- Zoning removed for now (Director, 2026-12-21): zones had no gameplay effect; remove the zone menu, keys, overlay and HUD label. Reintroduce later only with a clear meaning. See `done/T-059-remove-zoning.md`.
- Help key is F10 (Director, 2026-12-21): H places Housing. Help also has a button in the Actions menu; it can move into a menu later. See `done/T-060-clear-ui-and-controls.md`.
- Game name: Royaume (D-003).
- Post-Black Death and environmental events: planned for a future distant version; trigger TBD (D-009).

## Proposals

- (none open; the session-start summary sync was adopted in PR #10).

## Latest Session

- 2026-12-25: Merged the 5 open PRs (game #63, #62, #50 release 0.4.0; hub #51, #50). Moved T-052, T-053 and T-090 to `done/`. Rewrote `HANDOFF.md` as current state. Split the append-only session history into `docs/SESSION_HISTORY.md`. See `docs/SESSION_HISTORY.md` for the full log.
