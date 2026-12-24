# T-066: Pause-and-plan mode

Priority: medium
Status: done

Built 2026-12-24 in `royaume-game` on `feat/pause-and-plan-mode` (PR #43, squash `c9936a6`).

## Goal

Let the player pause time and place or plan buildings without the simulation running.

## Context

- Today pause stops the simulation, but placement is instant. A future construction update may make buildings take time, resources, and personnel.
- Research: Cities: Skylines II and many city builders let players pause and build at their own pace. Captain of Industry has a planning mode that starts construction paused. Anno 117 has planning mode with ghost outlines and no cost until build. A forum discussion on RPG.net describes construction contracts that bundle demolition, roads, zoning, and buildings before one build action.
- Historical note: medieval building projects used contracts, crews, and phased work. Planning before spending money reduced risk.

## Acceptance criteria

- [x] Pause stops the clock, passerbys, residents, spawning, and business ticks.
- [x] Placement and planning work while paused.
- [x] A clear "PAUSED" state is visible.
- [x] If construction timers exist, paused buildings do not progress. (No construction timers exist today.)
- [x] Unpausing resumes all systems in the same state.
- [x] The pause shortcut is documented in Help (F10).

## Verify

- Manual or smoke: pause, place a building, and confirm no money or stock changes until unpause.
- Smoke: `T-066 AC-1 PASS`.

## Notes

- Ties into a future construction update.
- Keep the existing pause shortcut (P or Space).
- Built: top bar shows `PAUSED - Speed: 1x` while paused (ui_shell.gd). Pause already stopped the clock, passerbys, residents, spawning and business ticks; placement already worked while paused; Help already listed `Pause: P or Space`. Added T-066 smoke checks for all of these. Manual play check pending.
