# T-066: Pause-and-plan mode

Priority: medium
Status: backlog

## Goal

Let the player pause time and place or plan buildings without the simulation running.

## Context

- Today pause stops the simulation, but placement is instant. A future construction update may make buildings take time, resources, and personnel.
- Research: Cities: Skylines II and many city builders let players pause and build at their own pace. Captain of Industry has a planning mode that starts construction paused. Anno 117 has planning mode with ghost outlines and no cost until build. A forum discussion on RPG.net describes construction contracts that bundle demolition, roads, zoning, and buildings before one build action.
- Historical note: medieval building projects used contracts, crews, and phased work. Planning before spending money reduced risk.

## Acceptance criteria

- [ ] Pause stops the clock, passerbys, residents, spawning, and business ticks.
- [ ] Placement and planning work while paused.
- [ ] A clear "PAUSED" state is visible.
- [ ] If construction timers exist, paused buildings do not progress.
- [ ] Unpausing resumes all systems in the same state.
- [ ] The pause shortcut is documented in Help (F10).

## Verify

- Manual or smoke: pause, place a building, and confirm no money or stock changes until unpause.

## Notes

- Ties into a future construction update.
- Keep the existing pause shortcut (P or Space).