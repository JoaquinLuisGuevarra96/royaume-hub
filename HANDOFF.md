# HANDOFF

Read this file first. Update it at the end of each session.

At session start, give the Director a short project state summary before the agenda (see docs/ORCHESTRATION.md §6.1 A1.1).

## Done

- Project cleanup: removed wiki/, state/, broken .githooks/. Fixed .gitignore. Revised README. Merged PR #58.
- Smarter project management: added this file and the backlog/inbox/done board.
- Repo split into royaume-game, royaume-hub and royaume-wiki (T-041). Old Royaume repo archived.
- T-048 save and load reliability (royaume-game PR #20, 5d0fb4b): F5 Save/Load panel with 3 slots and previews, clear load errors, autosave to the current slot.
- T-062 macro and micro view design accepted 2026-12-23 (`docs/MACRO_MICRO_VIEW.md`, royaume-hub PR #23).
- T-074 zoom to screen center (royaume-game PR #21, cdc43d7): zoom around the screen center; ignores the mouse cursor. Manual check passed 2026-12-23.
- T-075 view inside the inn (royaume-game PR #22, 8825a0f): Enter or View inside on the inn opens the inn micro view; Escape or Back to town returns to the exact macro view; load opens the macro view at the default camera.
- T-069 mouse camera controls (royaume-game PR #38, 75ff346): wheel zoom with limits, WASD/arrow move, right/middle drag pan that follows yaw, Help lists the controls.
- T-071 auto-pause on alert (PR #36, 86a8d36) and T-072 road access preview (PR #37, 1760523): code was already in main; tickets moved to done.
- T-067 demolish buildings (PR #39, squash-merged 94ba71b): hover info panel has Demolish; first click arms, second confirms; instant; 50% refund as income; per-building state cleaned; tile free.
- T-068 daily event log (PR #39, squash-merged 94ba71b): F9 scrollable panel; one entry per finished day with income, expenses, net and events; saved; old saves load empty.
- T-086 trade panel (PR #39, squash-merged 94ba71b, new): F6 and Actions button; market buy/sell and caravan import/export; prices, stock, caravan state and refusal reasons.
- T-066 pause-and-plan mode (royaume-game PR #43, squash 864ea23): top bar shows `PAUSED - Speed: 1x` while paused; pause stops the clock, passers, residents, spawning and business ticks; placement works while paused; unpausing resumes the same state; Help lists `Pause: P or Space`; smoke T-066 AC-1 PASS.
- T-065 per-building stock (royaume-game PR #44, squash 955919e): slice 1 code was already in main; added smoke checks for every acceptance criterion and fixed stale design notes. Per-building stock is the only stock; the town total is derived; old saves convert on load. Manual play check pending.

- T-087 local goods movement (royaume-game PR #45): carts carry goods along the roads; a business waits for its input; a blocked road gives a "no road to grain" warning. Ticket in `backlog/T-087-local-goods-movement.md`. Manual play check pending.
- T-088 cart rule for consumption and restock (royaume-game PR #46): houses keep a larder that carts refill; houses are never suppliers; restock needs a road-reachable market and the goods arrive by cart. Ticket in `backlog/T-088-cart-consumption-restock.md`. Manual play check pending.
- T-089 developer path overlay (royaume-game PR #47): with F1 on, a yellow line shows the road path from the hovered building to its supplier and cyan lines show live cart routes. Developer-only; no new control. Ticket in `backlog/T-089-debug-path-overlay.md`. Manual play check pending.
- T-073 restore camera on load (royaume-game PR #49, 4b01fcf): the camera view is saved and restored on load. Ticket in `done/T-073-restore-camera-on-load.md`.
- T-050 tooltips and icons (royaume-game PRs #51 and #52): HUD and build buttons show tooltips and building icons. Ticket in `done/T-050-visual-readability.md`.
- T-052 advisor quest (royaume-game PR #53, then PR #63): the advisor runs a chain of 5 tasks that scale with town growth (one more building per round, 10 more coins per round) and saves its progress as `quest_index`, so a reload does not pay twice. Remaining: the Director's manual check of three tasks in a row.
- T-053 unmet needs label (royaume-game PR #54): the HUD shows how many houses have unmet needs. Remaining: needs over time, wants affect happiness and income, hover info for a person.
- T-056 font size toggle (royaume-game PR #55): the player can change the HUD font size. Remaining: colorblind-safe colors, keyboard navigation.
- UI slices 1 to 3 (royaume-game PRs #56, #57 and #58): collapsible build menu, hover text clamped to the screen and regrouped Actions, and passerbys walk on road centers in all 8 directions.

## Half-finished

- T-047 economy feedback loop done and merged (royaume-game PR #12, commit 1735c8c). Manual visual check of warning markers pending.
- T-070 3D conversion merged (royaume-game PR #13, commit c9f0767). Design note `docs/THREE_D_GAMESPACE.md`. Open: Director visual check of the 3D scene and design note accept/reject.
- T-048 merged; manual check in play session 3: save and load work; entities do not return to initial positions.
- T-075 view inside the inn (T-062 slice 1): done and merged (royaume-game PR #22, 8825a0f); ticket in `done/T-075-view-inside-inn.md`. Manual check pending.
- T-081 restock all inns: done and merged (royaume-game PR #24, 6298a73); ticket in `done/T-081-restock-all-inns.md`. restock_inn() now takes an optional cell; no-arg restocks all inns; per-inn via cell; no charge at cap.
- T-080 passerbys clip behind buildings: done and merged (royaume-game PR #25, 1442b29); ticket in `done/T-080-passerbys-clip-behind-buildings.md`. Alpha cut (ALPHA_CUT_DISCARD) on passerby and building Sprite3D.
- T-079 UI panels and overlap/clipping: done and merged (royaume-game PR #26, 8c64ee6); ticket in `done/T-079-ui-panels-and-overlap.md`. Panel mutual exclusion, Tech scroll, alerts wrap, stock/goal no overlap, warning z_index under panels, micro view blocks macro toggles.
- T-076 contextual per-building actions: done and merged (royaume-game PR #27, f72eb56); ticket in `done/T-076-contextual-per-building-actions.md`. Per-inn state (level, rooms, occupied, appeal), contextual panel on hover, micro view uses per-inn values.
- T-077 placement hologram: done and merged (royaume-game PR #28); ticket in `done/T-077-building-placement-hologram.md`. Green/red hologram follows cursor in build mode with reason line.
- T-078 building info panel: done and merged (royaume-game PR #29); ticket in `done/T-078-building-info-panel.md`. Hover info panel with title, grouped rows, Enter hint, wraps text.
- T-082 goal clarity: done and merged (royaume-game PR #30); ticket in `done/T-082-goal-clarity-after-tutorial.md`. Goal and next-step panel with concrete action hint.
- T-083 stock labels and warning markers: done and merged (royaume-game PR #31); ticket in `done/T-083-stock-labels-warning-markers.md`. Warning markers now stay above buildings at any zoom/yaw.
- T-084 save/load entity positions: done and merged (royaume-game PR #32); ticket in `done/T-084-save-load-entity-positions.md`. Director decision: passerbys reset on load; residents saved and restored.
- T-085 residency rule conflict: done and merged (royaume-game PR #33); ticket in `done/T-085-residency-rule-conflict.md`. Director decision: Town Hall required for new residents.

## Next

Next agenda window: the next 2 to 4 sessions (set 2026-12-22, see TODO.md).

- Finish T-070: Director checks the 3D scene and the design note `docs/THREE_D_GAMESPACE.md`; if accepted, move T-070 to `done/`.
- Play session 3 notes are partial: `inbox/2026-12-23-play-session-3.md`. T-070 accept/reject and several manual checks still wait on Director.
- Next session: play session 4 backlog cleared. T-051 tuning (starting money 200) done; manual 10-minute play check still recommended.
- Next play session on main 8825a0f: T-075 manual micro view check, plus the still open checks (T-061 passerby rate, T-063 build 3 buildings, Q/E turn and 3D view) and T-070 design note accept/reject.
- T-062 macro and micro view design accepted 2026-12-23 and moved to `done/T-062-macro-micro-view.md` (doc in `docs/MACRO_MICRO_VIEW.md`, royaume-hub PR #23). First code slice is T-075 (see Half-finished).
- T-048 done 2026-12-23 (royaume-game PR #20, 5d0fb4b); manual check pending in play session 3.
- Then the next high-priority fixes from the play notes: goal clarity, stock labels and warning markers, save/load entity positions.
- Board check done 2026-12-22: T-045, T-046, T-061, T-063 and T-064 moved to `done/`; manual checks pending in play session 3.
- T-042 agent performance observation: evaluation done (2026-12-21). Keep logging one entry per session (see research/agent-performance-log.md).
- Play session 2 notes: `inbox/2026-12-21-play-session-2.md`.
- Manual check of the T-067 demolish click flow, T-086 trade panel and T-068 event log in a play session.
- T-056 stays open with its remaining acceptance criteria (colorblind-safe colors, keyboard navigation).
- Waiting on the Director: game PRs #62 (T-053 needs over time) and #63 (T-052 quest growth), hub PRs #50 and #51 (their docs and board records), and game release-please PR #50 (0.4.0). After the merges, move T-052 and T-053 to `done/`.
- Manual checks for the Director: three T-052 tasks in a row, the T-053 hover card after 2 days, and the T-090 buttons.

## Owner

- Active builder: none. T-058, T-049, T-059, T-060 are in `done/`.
