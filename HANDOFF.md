# HANDOFF

Read this file first. Update it at the end of each session.

At session start, give the Director a short project state summary before the agenda (see docs/ORCHESTRATION.md §6.1 A1.1).

Last updated: 2026-12-25.

## Current state

- Game version: 0.4.0 in `royaume-game` (release PR #50 merged 2026-12-25).
- Open PRs: none in `royaume-game` or `royaume-hub`.
- Main game commit at release: 98b8ca4 (release 0.4.0); last feature commits: 07ffa4b (T-053), 0c437f0 (T-052).
- Smoke and perf: PASS on the merged branches (T-052 perf 2.65 ms, T-053 perf 3.24 ms, limit 5.0 ms).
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

## Next

- Run one focused playtest and record pass/fail for the pending manual checks.
- Next candidate slice: T-056 colorblind-safe colors or keyboard navigation.
- `docs/EVALUATION_AND_PLAN.md` lists the next priorities (input key collisions, stale tiles on load, food/goods routing, save safety, doc truth pass).
- T-040 (Windows packaging) stays parked until the Director says the game is playable.
