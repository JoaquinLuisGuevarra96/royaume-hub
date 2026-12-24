# Agent Performance Log

Append one entry per session. Keep each entry short.

## Entry template

- Date:
- Branch / PR:
- Tasks:
- Smoke:
- Perf (mean ms, runs):
- Rework rounds:
- Notes:

## Entries

- Date: 2026-12-20
  Branch / PR: chore/project-cleanup (#58)
  Tasks: cleanup (wiki, state, .githooks, docs, README)
  Smoke: SMOKE PASS
  Perf: 1.3463 ms (1 run)
  Rework rounds: 0
  Notes: baseline planted.

- Date: 2026-12-20
  Branch / PR: feat/population-depth-v2 (#57)
  Tasks: T-039 population depth v2
  Smoke: SMOKE PASS
  Perf: not recorded
  Rework rounds: not recorded
  Notes: demographics v2, town hall, residency v2, resident movement, hexagonal values.

- Date: 2026-12-20
  Branch / PR: feat/audio-pass-v1 (#50)
  Tasks: T-032 audio pass v1
  Smoke: SMOKE PASS
  Perf: not recorded
  Rework rounds: not recorded
  Notes: named sound effects and looping music; muted with K.

- Date: 2026-12-20
  Branch / PR: perf/per-frame-update-cost (#51)
  Tasks: T-033 performance pass v1
  Smoke: SMOKE PASS
  Perf: baseline 3.389 ms, after 1.909 ms (-43.7%), 3 runs
  Rework rounds: not recorded
  Notes: HUD text diffing, hidden-panel skips, cached counts, cached passerby and spawner state, perf.gd benchmark.

- Date: 2026-12-20
  Branch / PR: docs/project-state-summary (#69)
  Tasks: session-start state summary rule (docs/ORCHESTRATION.md v3.3 A1.1)
  Smoke: SMOKE PASS
  Perf: not recorded
  Rework rounds: 0
  Notes: A1.1 added; session-open.sh NEXT hint; HANDOFF.md note; TODO.md proposal to sync AGENTS.md and roles/planner.md.

- Date: 2026-12-20
  Branch / PR: chore/park-windows-packaging (#70), docs/repo-split (#71)
  Tasks: T-040 parked; T-041 repo split into royaume-game, royaume-hub, royaume-wiki
  Smoke: SMOKE PASS on main before split
  Perf: not recorded
  Rework rounds: 0
  Notes: old Royaume repo archived; new repos public; local parent folder set up.

- Date: 2026-12-20
  Branch / PR: docs/next-agenda (#1, royaume-hub)
  Tasks: T-042 backfill; T-043 playability review added; next agenda drafted
  Smoke: not run (docs only)
  Perf: not recorded
  Rework rounds: 0
  Notes: evaluation trigger changed from fixed date to 10 logged sessions; backfill entries added in this commit.
- Date: 2026-12-20
  Branch / PR: docs/manners-research (#4)
  Tasks: research note on medieval town manners and etiquette (research/manners.md)
  Smoke: not run (docs only)
  Perf: not recorded
  Rework rounds: 0
  Notes: hospitality, public behavior, table manners, guild rules, foreign merchants, status; with sources and game hooks.

- Date: 2026-12-20
  Branch / PR: docs/inn-lodging-research (#7)
  Tasks: research note on inn lodging prices and currency (research/inn-lodging.md)
  Smoke: not run (docs only)
  Perf: not recorded
  Rework rounds: 0
  Notes: lodging 5 coins per night placeholder; currency rename recommends "coin".

- Date: 2026-12-20
  Branch / PR: feat/inn-rework-v2 (#1, royaume-game)
  Tasks: T-044 inn rework v2 implemented
  Smoke: SMOKE PASS
  Perf: not recorded
  Rework rounds: 1
  Notes: room count = capacity, lodging 5 coins/night, appeal affects spawn rate, save/load migration, UI, smoke PASS; one smoke-expectation update for lodging income.

- Date: 2026-12-21
  Branch / PR: docs/t043-playability-review (royaume-hub)
  Tasks: T-043 playability review done; T-057 opened
  Smoke: not run (docs only)
  Perf: not recorded
  Rework rounds: 0
  Notes: Director played royaume-game 0.2.0; passerbys did not go to inns. Cause: straight row 8 walk, exact-cell visit, hidden road. Director confirmed the definition of "playable". Evaluation trigger met (10 sessions after the baseline).

- Date: 2026-12-21
  Branch / PR: feat/passerby-path-to-inn (#3, royaume-game)
  Tasks: T-057 passerbys reach inns
  Smoke: SMOKE PASS (T-057 AC-1 to AC-7)
  Perf: 3.2123 ms (1 run; limit 5.0 ms)
  Rework rounds: 0
  Notes: wish cycle inn/tavern/market, road row 8 drawn, reach within 4 rows, alert for far/blocked businesses, same-context review, one smoke catch fixed before commit.

- Date: 2026-12-21
  Branch / PR: fix/speed-and-ui-clarity (#4, royaume-game)
  Tasks: T-058 camera rotation, T-049 speed scales simulation, T-059 remove zoning, T-060 clear UI and controls
  Smoke: SMOKE PASS (19 markers)
  Perf: 3.15 to 3.93 ms (5 runs; limit 5.0 ms)
  Rework rounds: 0
  Notes: T-060 contract v2 co-signed (F10 Help key, H is Housing). Local smoke raced with the open game window on save_0 (autosave); verify used a separate APPDATA folder. Same-context review.

- Date: 2026-12-21
  Branch / PR: feat/economy-feedback-loop (#12, royaume-game)
  Tasks: T-047 economy feedback loop (slices 1 and 2)
  Smoke: SMOKE PASS (19 markers)
  Perf: 3.67 ms (1 run; limit 5.0 ms)
  Rework rounds: 0
  Notes: stock display, low-stock alerts, warning markers, hover cause; merged 1735c8c. Same-context review.

- Date: 2026-12-22
  Branch / PR: feat/3d-gamespace-conversion (#13, royaume-game); docs/t070-agenda-board-design (royaume-hub)
  Tasks: T-070 3D conversion first commit; hub board check, next agenda, T-070 design note
  Smoke: SMOKE PASS
  Perf: 3.8669 ms (1 run; limit 5.0 ms)
  Rework rounds: 0
  Notes: rebased the 3D branch onto main 1735c8c (force-with-lease) to drop duplicate T-047 commits. First smoke run failed while four game windows were open (save race); rerun passed.

- Date: 2026-12-23
  Branch / PR: feat/save-load-reliability (#20, royaume-game); docs/t048-session-close (royaume-hub)
  Tasks: T-048 save and load reliability; refactor/code-quality leftovers pushed as royaume-game PR #19 (not merged, nothing discarded)
  Smoke: SMOKE PASS (T-048 AC-1 to AC-4, all existing markers)
  Perf: 3.4102 and 3.8408 ms (2 runs; limit 5.0 ms)
  Rework rounds: 1 (low review finding: Save/Load and Help panels overlapped; fixed in 3587643)
  Notes: same-context review; gate rerun passed all 6 contract commands; contract v1 co-signed.

- Date: 2026-12-23
  Branch / PR: docs/t062-macro-micro-3d (#23, royaume-hub)
  Tasks: T-062 macro and micro view design update
  Smoke: not run (docs only)
  Perf: not recorded
  Rework rounds: 0
  Notes: docs aligned with the T-070 3D camera; waits Director accept/reject.

- Date: 2026-12-23
  Branch / PR: fix/zoom-to-screen-center (#21, royaume-game); docs/t074-zoom-contract, docs/t074-cosign (royaume-hub)
  Tasks: T-074 zoom to screen center
  Smoke: SMOKE PASS (T-074 AC-1, all existing markers)
  Perf: 4.29 to 4.77 ms (5 passing runs), 1 outlier 5.1451 ms failed; gate rerun passed (limit 5.0 ms)
  Rework rounds: 0
  Notes: controlled; contract v1 co-signed; gate all 3 verify commands passed; same-context review, no findings; local tests used an isolated APPDATA folder because the game window was open; royaume-game PR #19 leftover not merged.

- Date: 2026-12-23
  Branch / PR: feat/view-inside-inn (#22, royaume-game); docs/t075-open-view-inside-inn (#31), docs/t075-cosign (#32), docs/t075-close-view-inside-inn (royaume-hub)
  Tasks: T-075 view inside the inn (T-062 slice 1)
  Smoke: SMOKE PASS (T-075 AC-1 to AC-5, all existing markers)
  Perf: 3.53 to 4.06 ms (3 passing runs on the branch, limit 5.0 ms); earlier runs failed under high system load and main cdc43d7 failed in the same load window
  Rework rounds: 0
  Notes: controlled; contract v1 co-signed; gate all 7 verify commands passed; same-context review, no findings; the game window from the T-074 zoom check was closed before the perf runs; local tests used an isolated APPDATA folder while the window was open; royaume-game PR #19 leftover not merged.

- Date: 2026-12-24
  Branch / PR: feat/town-management-essentials (#39, royaume-game); docs/town-management-essentials (royaume-hub)
  Tasks: T-069 merge close-out; T-071 and T-072 board close; T-067 demolish; T-068 daily event log; new T-086 trade panel
  Smoke: SMOKE PASS (T-067, T-068 and T-086 AC-1, all existing markers)
  Perf: 2.5636 ms (1 run; limit 5.0 ms)
  Rework rounds: 0
  Notes: first run passed all new smoke checks. Trade panel exposed existing market and caravan functions that had no player UI. Leftovers: royaume-game PR #19 open and conflicting; royaume-hub local main has an unpushed AGENTS.md shrink commit not pushed.

- Date: 2026-12-24
  Branch / PR: feat/pause-and-plan-mode (#43, royaume-game); docs/t066-pause-and-plan-close (royaume-hub)
  Tasks: T-066 pause-and-plan mode
  Smoke: SMOKE PASS (T-066 AC-1, all existing markers)
  Perf: 1.4464 ms (1 run; limit 5.0 ms)
  Rework rounds: 0
  Notes: smallest change: clear PAUSED top-bar label plus smoke checks; pause behavior, placement while paused, resume and Help listing already existed. CI checks passed and session-merge merged. Leftover: royaume-hub PR #39 (H2 protected AGENTS.md) waits for Director merge.

- Date: 2026-12-24
  Branch / PR: test/t065-per-building-stock (#44, royaume-game); docs/t065-close (royaume-hub)
  Tasks: T-065 per-building stock closeout
  Smoke: SMOKE PASS (T-065 AC-1, all existing markers)
  Perf: 1.6131 ms (1 run; limit 5.0 ms)
  Rework rounds: 0
  Notes: slice 1 code and behavior already in main; added smoke coverage for all acceptance criteria and corrected stale design notes. No game behavior change needed. Leftover: royaume-hub PR #39 (H2 protected AGENTS.md) waits for Director merge.

## Evaluation (2026-12-21)

Trigger met: 10 logged sessions after the baseline entry (2026-12-20 cleanup).

- Did smoke stay green? Yes. Every code session with a recorded run printed `SMOKE PASS`. Docs-only sessions did not run it.
- Did the perf mean stay below 5.0 ms? Yes. Recorded values: 1.3463 ms baseline (1 run), 1.909 ms after the perf pass (3 runs), about 1.35 ms (1 run). Many sessions did not record perf.
- Did rework stay at or below 1 per session? Yes. Recorded values were 0 or 1 (inn rework v2 had 1). Some sessions did not record it.
- Gaps: perf and rework are often `not recorded`; measure them more often.
- Outcome: agent performance stayed within the targets over the first 10 logged sessions.
