# T-082: Goal clarity after the tutorial

Built 2026-12-23 in `royaume-game` on `feat/goal-clarity` (PR #30, squash-merged).

Priority: high
Status: done

## Goal

After the tutorial, the player always sees the current goal and a clear next step.

## Context

- Play session 3 (2026-12-23): after the tutorial the goal "expand the town and climb the tech tree/building levels" was not shown clearly. The tutorial could be finished (pass). See `inbox/2026-12-23-play-session-3.md`.
- `get_tutorial_text()` ends with "Tutorial complete: your town is running. Keep growing!" (`royaume-game/game/scripts/main.gd:1516-1521`).
- The only goal label is the fixed "pop 10, coins 500" bar (`ui_shell.gd`, `lbl_goal`).
- Related: T-045 (clear early-game goal), T-079 (UI panels), T-078.

## Acceptance criteria

- [ ] A visible goal and next-step panel stays after the tutorial ends: the current town goal (population, coins, next building or tech) with progress.
- [ ] A short "next step" hint names one concrete action (for example "Build housing (H)" or "Research a tech (T)").
- [ ] The panel updates with town state and hides in the micro view.
- [ ] The panel does not overlap other panels (see T-079).
- [ ] Smoke prints T-082 AC-1 PASS and all existing markers plus SMOKE PASS. Perf prints PERF PASS (limit 5.0 ms).

## Verify

- Contract verify commands (smoke markers `T-082 AC-n PASS`, perf `PERF PASS`) run from the `royaume-game` repo root.
- Manual: finish the tutorial in the game window; check a goal and next step stay visible.

## Notes

- From play session 3, recorded as a ticket during play session 4 notes intake.
