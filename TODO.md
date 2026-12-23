# TODO

## Current State

- Game version: 0.2.0 in `royaume-game` (release-please). The old 0.3.0 release PR #5 was on the combined repo and was not merged before archive.
- Repo split done (T-041): `royaume-game`, `royaume-hub`, `royaume-wiki`. Old `Royaume` repo archived.
- Smoke test: PASS (2026-12-23, feat/view-inside-inn, now main 8825a0f). Perf benchmark: 3.53 to 4.06 ms in 3 passing runs on the branch; earlier runs failed under high system load (game window, browser and other apps open) and main cdc43d7 failed in the same load window; gate rerun passed (limit 5.0 ms, runs 2026-12-23).
- Playability: below the Director's standard. Windows packaging is parked far away until the game is playable.
- Repository cleanup: done (removed `wiki/`, `state/`, `.githooks/`; fixed `.gitignore`; revised README).

## Next Agenda

Window: the next 2 to 4 sessions (set 2026-12-22). A new agenda is drafted after that.

- T-074 zoom to screen center: done 2026-12-23 (royaume-game PR #21, cdc43d7); moved to `done/T-074-zoom-to-screen-center.md`. Manual check passed 2026-12-23: the Director tested zoom in the game window and confirmed it stays centered on the screen.
- T-070 finish (3D conversion, feat session): code merged in royaume-game (PR #13, c9f0767). Design note: `docs/THREE_D_GAMESPACE.md`. Open: Director visual check of the 3D scene and design note accept/reject.
- Play session 3 on the new main (5d0fb4b): notes are partial in `inbox/2026-12-23-play-session-3.md` (royaume-hub PR #27). T-070 accept/reject and several manual checks still wait on Director.
- T-062 macro and micro view design (high): accepted by Director 2026-12-23; moved to `done/T-062-macro-micro-view.md` (doc in `docs/MACRO_MICRO_VIEW.md`, royaume-hub PR #23). First code slice is T-075 view inside the inn: done 2026-12-23 (royaume-game PR #22, 8825a0f); moved to `done/T-075-view-inside-inn.md`. Manual check pending: point at the inn and press Enter, check the micro panel, press Escape to return.
- T-048 save and load reliability: done 2026-12-23 (royaume-game PR #20, 5d0fb4b). Manual check: save and load work; entities do not return to initial positions (see play notes). Remaining in window: T-070 close-out, T-075 manual check.
- T-042 agent performance observation: evaluation done (2026-12-21, 10 logged sessions after baseline). Keep logging one entry per session (see `research/agent-performance-log.md`).
- Not in this window: Windows packaging (T-040, parked), T-051 economy balance, T-065 per-building stock slice 2, medium and low backlog tickets.

## Future Agenda

- Sprite resolution and quality: make sprites higher resolution and better quality (Director note, 2026-12-23).
- Inn rework v2: more rooms, lodging capacity, appeal.
- Per-resident tracking and demographics depth.
- Environmental events (Phase 14, future distant version).
- Windows packaging (T-040): parked far away. Do not start until the Director says the game is playable. No timeline.
- New backlog (2026-12-21 brainstorm): per-building stock (T-065), resident wants and hover info (T-053), weather, climate and seasons (T-054), pause-and-plan mode (T-066), save slot previews (T-048), demolish buildings (T-067), daily event log (T-068), mouse camera controls (T-069), 3D gamespace conversion (T-070, code merged in PR #13).
- New backlog (2026-12-21 second brainstorm): auto-pause on alert (T-071), road access preview (T-072), restore camera on load (T-073).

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

## Recent Sessions

- 2026-12-23: T-075 merged (royaume-game PR #22, squash 8825a0f, branch feat/view-inside-inn deleted): commit 096fbc0. Terminal state: Complete. Stop code: CONSENSUS. Retro: worked — all T-075 smoke checks passed on the first run and perf dropped back under the limit when the old game window closed; friction — perf failed for a while from system load (game window, browser, other apps), and main failed in the same load window, so the branch was compared against main to show the cause was not the change; the game window from the T-074 zoom check was closed before the perf runs. No proposal. Moved the ticket to `done/T-075-view-inside-inn.md`; manual micro view check pending in the next play session. Open from before: T-070 design note accept/reject, royaume-game PR #19 left open.
- 2026-12-23: T-075 gate, review and verdict: gate rerun passed all 7 contract verify commands (AC-1 to AC-7 rc 0; T-075 AC-1 to AC-5 PASS, all existing markers, SMOKE PASS; PERF PASS, limit 5.0 ms; passing branch runs 4.0595, 3.7031, 3.5275 ms). Review: same-context (Freebuff has no cold instances); no findings. Verdict: accepted, next_step 8. Deviations: none. Scope: only the 4 artifact paths (`game/scripts/camera.gd`, `game/scripts/main.gd`, `game/scripts/ui_shell.gd`, `game/tests/smoke.gd`).
- 2026-12-23: T-075 contract v1 co-signed (Director): digest sha256:6f3a2b6c369d3a36490b8d37cdae7c02dbd2c5c74cb4bbbe7d42f2aee466714c, controlled route. Step [2] CO-SIGN complete; build starts on `feat/view-inside-inn` in `royaume-game`.
- 2026-12-23: AGENDA_ACCEPTED (Director): Option A, T-075 view inside the inn (T-062 slice 1). Locked goal: point at the inn and press Enter or click View inside to enter an inn micro view with live inn data and a close camera; Escape or Back to town restores the exact macro view and UI; build mode is off in the micro view; pause, speed, save and load stay in sync. Scope: royaume-game code (game/scripts/main.gd, game/scripts/camera.gd, game/scripts/ui_shell.gd, game/tests/smoke.gd) plus ticket T-075 and contract `backlog/T-075.contract.json` in royaume-hub. Predicted bump: minor (feat). Branch: `feat/view-inside-inn` in royaume-game. Hold: none. Step [1] PLAN: ticket `backlog/T-075-view-inside-inn.md` and contract v1 written, planner-signed (digest sha256:6f3a2b6c369d3a36490b8d37cdae7c02dbd2c5c74cb4bbbe7d42f2aee466714c); waits for Director co-sign. Notes recorded in the same PR: T-074 manual zoom check passed; sprite resolution and quality note added to Future Agenda; stale zoom line in `docs/MACRO_MICRO_VIEW.md` section 3 fixed. Open from before: T-070 design note accept/reject, royaume-game PR #19 left open.
- 2026-12-23: T-074 merged (royaume-game PR #21, squash cdc43d7, branch fix/zoom-to-screen-center deleted): commit d787b1c. Terminal state: Complete. Stop code: CONSENSUS. Retro: worked — gate and review passed on the first build and the code and test changes fit in one commit; friction — perf had one outlier at 5.1451 ms with the game window open (perf check is flaky under load), and royaume-game PR #19 (refactor/code-quality) remains an open leftover that blocks royaume-game session-open/session-close checks. No proposal. Moved the ticket to `done/T-074-zoom-to-screen-center.md`; manual zoom check pending in the next play session.
- 2026-12-23: T-074 gate, review and verdict: gate rerun passed all 3 contract verify commands (AC-1 rc 0, AC-2 rc 0, AC-3 rc 0; T-074 AC-1 PASS, all existing markers, SMOKE PASS; PERF PASS 4.7678 ms, limit 5.0 ms). Review: same-context (Freebuff has no cold instances); no findings. Verdict: accepted, next_step 8. Deviations: none. Scope: only the 2 artifact paths (`game/scripts/camera.gd`, `game/tests/smoke.gd`). Local tests used an isolated APPDATA folder because the game window was open.
- 2026-12-23: T-074 contract v1 co-signed (Director): digest sha256:dd7a6242668ee5ba611f8be4c392a77f8fcfbcad7130738fb0acd094b155fb6f, controlled route. Step [2] CO-SIGN complete; build starts on `fix/zoom-to-screen-center`.
- 2026-12-23: AGENDA_ACCEPTED (Director): zoom fix from play session 3. Locked goal: zoom in and out around the screen center (the camera pivot), not the mouse cursor. Scope: royaume-game code (`game/scripts/camera.gd`, `game/tests/smoke.gd`) plus ticket T-074 and contract `backlog/T-074.contract.json` in royaume-hub. Predicted bump: patch (fix). Branch: `fix/zoom-to-screen-center` in royaume-game. Hold: none. Step [1] PLAN: ticket and contract v1 written, planner-signed (digest sha256:dd7a6242668ee5ba611f8be4c392a77f8fcfbcad7130738fb0acd094b155fb6f); waits for Director co-sign. ID note: the previous agenda log named T-074 for T-062 slice 1 before that ticket was created; T-074 is now this zoom fix and T-062 slice 1 will be T-075. Reconcile: royaume-game PR #19 (`refactor/code-quality`) is still open and not merged; royaume-game session-open reports that leftover; the zoom branch starts from clean main. Play session 3 notes are partial; T-070 close-out still waits on Director.
- 2026-12-23: AGENDA_ACCEPTED (Director): Option A, play session 3 and T-070 close-out. Locked goal: the Director plays royaume-game main (5d0fb4b) and writes notes to inbox/; the Planner records the notes, checks the board, and closes T-070 if the Director accepts docs/THREE_D_GAMESPACE.md after the 3D visual check. Scope: play notes record, board check, T-070 close-out (royaume-hub docs only). Branch: docs/play3-t070-close in royaume-hub. Bump: none. Hold: none. Next session after this: T-062 slice 1 (View inside on the inn, ticket T-074, controlled, feat). Note: royaume-game PR #19 is still open; royaume-game session-open is not clean until it merges.
- 2026-12-23: T-062 design accepted (Director): accepted `docs/MACRO_MICRO_VIEW.md` and moved the ticket to `done/T-062-macro-micro-view.md`. Docs only; no game code. Next code ticket from this design is not opened yet.
- 2026-12-23: T-062 design doc updated (royaume-hub PR #23, branch docs/t062-macro-micro-3d): `docs/MACRO_MICRO_VIEW.md` aligned with the T-070 3D camera (orthographic Camera3D, zoom 200-1200, pitch 30-60 degrees, default 45 degrees at size 700, Q/E yaw 45 degree steps, billboard sprites, cells 24x16 of 64 units), micro view switch in/out and sync rules, art cost, first slice (View inside on the inn). Direct route, docs only. Terminal state: Complete (PR #23 merged, branch deleted). Stop code: CONSENSUS. Retro: worked — design claims checked against `camera.gd` and `grid_map.gd` constants; friction — T-062 acceptance lives in the backlog ticket while docs work uses PRs, so the ticket stays in `backlog/` until Director accept. No proposal. Waits Director accept/reject.
- 2026-12-23: AGENDA_ACCEPTED (Director): Option A, T-062 macro and micro view design update. Locked goal: update docs/MACRO_MICRO_VIEW.md with the 3D camera decision, micro view switch and sync rules, art cost and first small slice. Scope: royaume-hub docs only. Bump: none. Branch: docs/t062-macro-micro-3d in royaume-hub. Hold: none.
- 2026-12-23: T-048 merged (royaume-game PR #20, squash 5d0fb4b, branch feat/save-load-reliability deleted): commits 6dc168a, 8b21293, 203176e, 3587643. Terminal state: Complete. Stop code: CONSENSUS. Retro: worked — the smoke checks for slots, previews and errors passed on the first run; friction — `git push ... | tail -1` hid a failed push before `gh pr create`, so the PR was created on a retry. No proposal. Moved the ticket to `done/T-048-save-load-reliability.md`; manual save/reload check pending in play session 3.
- 2026-12-23: T-048 gate, review and verdict: gate rerun passed all 6 contract verify commands (T-048 AC-1 to AC-4 PASS, all existing markers, SMOKE PASS, PERF PASS 3.8408 ms, limit 5.0 ms). Review: same-context (Freebuff has no cold instances); finding F-048-001 low (Save/Load and Help panels overlapped) fixed in 3587643; no open findings. Verdict: accepted, next_step 8. Deviations: none. Scope: only the 3 artifact paths.
- 2026-12-23: T-048 contract v1 co-signed (Director): digest sha256:4ef89f438195c2b083fef896b867df69426689a76309cec3f3d4004a66c6788c, controlled route. Co-sign batch: T-048 v1. Step [1] PLAN: locked goal and preview for T-048; branch feat/save-load-reliability in royaume-game to open on plan approval.
- 2026-12-23: AGENDA_ACCEPTED (Director): Option A, T-048 save and load reliability. Locked goal: make saving and loading safe and clear (autosave on a timer, a save slot picker that shows day, money and population before loading, and a clear error when a load fails). Scope: royaume-game code (game/scripts/main.gd, game/scripts/ui_shell.gd, game/tests/smoke.gd) plus contract backlog/T-048.contract.json in royaume-hub. Predicted bump: minor (feat). Branch: feat/save-load-reliability in royaume-game. Hold: none predicted. Reconcile: royaume-game branch refactor/code-quality pushed as a PR (not merged, not discarded); royaume-game returned to main. State note: state/ is not used in this repo; session log lives in this file. Contract v1 waits for Director co-sign.
- 2026-12-22: AGENDA_ACCEPTED (Director): window for the next 2 to 4 sessions: finish T-070 (3D conversion: design note, PR, merge), play session 3 on the new main, T-062 macro and micro view design, one high-priority fix or T-048 save and load reliability, plus the board check. Branches: feat/3d-gamespace-conversion (royaume-game PR #13) and docs/t070-agenda-board-design (royaume-hub).
- 2026-12-22: Board check: moved T-045, T-046, T-061, T-063 and T-064 to `done/` (game code in main from PRs #6 to #11; manual checks pending). Added T-070 design note `docs/THREE_D_GAMESPACE.md`; royaume-game PR #13 merged c9f0767.
- 2026-12-22: T-070 3D gamespace conversion (feat session, Director decision) committed in royaume-game on feat/3d-gamespace-conversion: faf4497 converts grid, camera and actors to 3D, rebased on main 1735c8c. Smoke PASS, perf PASS (3.87 ms, limit 5.0). No PR yet; next session continues T-070.
- 2026-12-21: T-047 economy feedback loop completed in royaume-game (feat/economy-feedback-loop, PR #12 squash-merged 1735c8c): slice 1 floating +coins (febf313), slice 2 stock display, low-stock alerts, warning markers and hover cause (ad6c568). Smoke PASS (19 markers), perf 3.67 ms (limit 5.0). Review: same-context. T-047 moved to done/. Terminal state: Complete. Stop code: CONSENSUS.
- 2026-12-21: AGENDA_ACCEPTED (Director): Option A, finish T-047 economy feedback loop. Locked goal: complete T-047 (show per-good stock, warn when a good runs out, warning marker above affected buildings, explain cause on hover), building on the T-047 first slice (floating +coins, committed febf313). Scope: royaume-game code + hub backlog/housekeeping. Predicted bump: minor (feat). Branch: feat/economy-feedback-loop (in royaume-game). Hold: none predicted. State note: state/ is not used in this repo (removed in cleanup); session log lives in this file. Board note: T-045, T-046 and T-061 appear implemented in game but are not in done/; not in this session's scope unless amended.

- 2026-12-21: Implemented T-047 first slice in royaume-game (floating +coins text at the building on a visit); added backlog tickets T-065 to T-073; updated TODO.md and HANDOFF.md. Smoke PASS.
- 2026-12-21: Speed fix + UI clarity built in royaume-game (fix/speed-and-ui-clarity, PR #4, merged b04a419): T-058 camera `ignore_rotation`, T-049 speed scales passerby and resident walking and spawning, T-059 zoning removed, T-060 small top bar, Help panel on F10 with Help button, build prompt, hover building info, sound/trade/court in dashboard. T-060 contract v2 co-signed (F10). Smoke PASS (19 markers), perf 3.15 to 3.93 ms (5 runs; limit 5.0 ms), all 16 contract verify commands exit 0. Review: same-context. Terminal state Complete; stop code CONSENSUS. Retro: worked — code read found the Q/E cause and the speed gap; smoke caught each task; friction — local smoke raced with the open game window on save_0 (verify used a separate APPDATA); the signed T-060 contract had the H key conflict, fixed by v2 co-sign; no proposal.

- 2026-12-21: T-060 contract v2 co-signed (Director): Help key changed from H to F10 because H places Housing. Full batch T-058, T-049, T-059, T-060 now signed.

- 2026-12-21: AGENDA_ACCEPTED (Director): speed fix + UI clarity. Locked goal: Q/E turn the view (T-058), game speed scales walking and spawning (T-049), zoning removed for now (T-059), clear top bar, Build menu, Help panel, build prompt and hover building info (T-060). Batch co-sign (G7): T-058, T-049, T-059, T-060. Branch fix/speed-and-ui-clarity in royaume-game. Predicted bump: minor (0.4.0).

- 2026-12-21: Play session 2 by the Director on royaume-game main 6880830. Notes in `inbox/2026-12-21-play-session-2.md`. Answers: Q/E does nothing; remove zoning; next session speed fix + UI clarity. Opened T-058, T-059, T-060, T-061, T-062; updated T-049 and T-050. Cause of Q/E found: `Camera2D.ignore_rotation` is true.

- 2026-12-21: T-057 passerbys reach inns built in royaume-game (feat/passerby-path-to-inn, PR #3, merged 6880830): wish cycle (inn, tavern, market), road on row 8 drawn, reach and path to the nearest matching business, alert for far or blocked businesses, smoke AC-1 to AC-7 PASS, perf 3.2123 ms (limit 5.0 ms). Review: same-context. Deviation: 3 commits, not 4 (test coverage shares the passerby commit). Terminal state Complete; stop code CONSENSUS. Retro: worked — smoke caught the vertical-path bug before any commit; friction — perf about 1.35 to 3.2 ms; no proposal. Manual play pass by the Director pending after release.

- 2026-12-21: AGENDA_ACCEPTED (Director): T-057 passerbys reach inns. Locked goal: passerbys want a building type, walk along the visible road to the matching building the player placed, pay coins, and the player sees a clear signal when a business cannot get visitors. Step [1] PLAN: preview and contract v1 written; waits for Director co-sign.

- 2026-12-21: T-043 playability review done (Director confirmed the definition of "playable"; T-057 updated with the passerby wish). T-042 log entry added; 11 sessions logged. Retro: worked — play session then code read found the cause fast; friction — the play session had no logged start point; no proposal.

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
