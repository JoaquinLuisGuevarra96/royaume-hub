# HANDOFF

Read this file first. Update it at the end of each session.

At session start, give the Director a short project state summary before the agenda (see docs/ORCHESTRATION.md §6.1 A1.1).

Last updated: 2026-12-25.

## Current state

- Game version: 0.4.0 in `royaume-game` (release PR #50 merged 2026-12-25).
- Open PRs: none in `royaume-game` or `royaume-hub`.
- Recent game fixes on main: input keys moved off WASD (T-091, PR #64); stock model and goods routing resolved (T-093, PR #66).
- Stock model: per-building stock only, no shared town pool. Houses haul grain as food. Market buys land in a market building. Visits use only the visited building's stock, refilled by cart. Details in `docs/SYSTEMS.md` sections 3, 15 and 16 and in `done/T-065-per-building-stock.md`.
- Smoke and perf: PASS (T-093 and all markers, 2026-12-25).
- History: full session log is in `docs/SESSION_HISTORY.md`.

## Recently moved to done/

- T-052 advisor and quest system: `done/T-052-advisor-quest-system.md` (royaume-game PR #63, hub PR #51).
- T-053 resident needs and wants depth: `done/T-053-resident-needs-depth.md` (royaume-game PRs #54, #59, #60, #62; hub PR #50).
- T-090 playtest UI fixes: `done/T-090-playtest-ui-fixes.md` (royaume-game PR #61).

## Open work

- `backlog/`: T-040 (parked), T-042 (ongoing log), T-054, T-055, T-056 (colorblind colors, keyboard navigation), T-070 (3D design note waits for Director accept/reject), T-087, T-088, T-089.
  - T-087, T-088 and T-089 are merged in the game but still sit in `backlog/`; move them to `done/` after a manual play check.
- Design notes in `docs/`: `SYSTEMS.md`, `REQUIREMENTS.md`, `ROADMAP.md`, `ORCHESTRATION.md`, `MACRO_MICRO_VIEW.md`, `THREE_D_GAMESPACE.md`, `manual-tests.md`, `EVALUATION_AND_PLAN.md` (untracked local file, not committed).

## Pending manual checks for the Director

- T-052: complete three advisor tasks in a row.
- T-053: hover card after 2 days in town; new needs show as met or miss.
- T-090: the Show/Hide Build Menu, Font and Restock Inn buttons.
- T-070: visual check of the 3D scene and accept/reject of `docs/THREE_D_GAMESPACE.md`.
- T-056: font toggle; colorblind colors and keyboard navigation are still open.
- T-075 micro view, T-067 demolish, T-086 trade panel, T-068 event log, T-065 per-building stock, T-087/T-088 cart play.
- Stock model: place a farm, a house and an inn with no market and let the carts run; buy ale at a market and check it lands in the market building; check a visit to an empty inn gives base income only.

## Next

- Run one focused playtest and record pass/fail for the pending manual checks.
- Next candidate slice: T-056 colorblind-safe colors or keyboard navigation.
- `docs/EVALUATION_AND_PLAN.md` lists the next priorities (stale tiles on load, save safety, doc truth pass; input key collisions and goods routing are now done).
- T-040 (Windows packaging) stays parked until the Director says the game is playable.
