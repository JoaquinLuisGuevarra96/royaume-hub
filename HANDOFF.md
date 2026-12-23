# HANDOFF

Read this file first. Update it at the end of each session.

At session start, give the Director a short project state summary before the agenda (see docs/ORCHESTRATION.md §6.1 A1.1).

## Done

- Project cleanup: removed wiki/, state/, broken .githooks/. Fixed .gitignore. Revised README. Merged PR #58.
- Smarter project management: added this file and the backlog/inbox/done board.
- Repo split into royaume-game, royaume-hub and royaume-wiki (T-041). Old Royaume repo archived.
- T-048 save and load reliability (royaume-game PR #20, 5d0fb4b): F5 Save/Load panel with 3 slots and previews, clear load errors, autosave to the current slot.
- T-062 macro and micro view design accepted 2026-12-23 (`docs/MACRO_MICRO_VIEW.md`, royaume-hub PR #23).

## Half-finished

- (none)
- T-047 economy feedback loop done and merged (royaume-game PR #12, commit 1735c8c). Manual visual check of warning markers pending.
- T-070 3D conversion merged (royaume-game PR #13, commit c9f0767). Design note `docs/THREE_D_GAMESPACE.md`. Open: Director visual check of the 3D scene and design note accept/reject.
- T-048 merged; manual check pending in play session 3 (save, reload, town unchanged; broken slot shows the error).

## Next

Next agenda window: the next 2 to 4 sessions (set 2026-12-22, see TODO.md).

- Finish T-070: Director checks the 3D scene and the design note `docs/THREE_D_GAMESPACE.md`; if accepted, move T-070 to `done/`.
- Play session 3 on the new main. Notes go to `inbox/`.
- T-062 macro and micro view design accepted 2026-12-23 and moved to `done/T-062-macro-micro-view.md` (doc in `docs/MACRO_MICRO_VIEW.md`, royaume-hub PR #23). The first code slice (View inside on the inn) needs a new ticket.
- T-048 done 2026-12-23 (royaume-game PR #20, 5d0fb4b); manual check pending in play session 3.
- Then one high-priority fix from the play notes.
- Board check done 2026-12-22: T-045, T-046, T-061, T-063 and T-064 moved to `done/`; manual checks pending in play session 3.
- T-042 agent performance observation: evaluation done (2026-12-21). Keep logging one entry per session (see research/agent-performance-log.md).
- Play session 2 notes: `inbox/2026-12-21-play-session-2.md`.
- Later: T-051 economy balance, T-065 per-building stock slice 2, T-071 to T-073, T-050, T-053, T-054, T-066, T-067, T-068, T-069.

## Owner

- Active builder: none. T-058, T-049, T-059, T-060 are in `done/`.
