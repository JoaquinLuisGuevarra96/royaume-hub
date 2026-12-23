# T-048: Save and load reliability

Priority: high
Status: done

## Goal

Make saving and loading safe and clear.

## Context

- Save and load work but lack autosave and clear slots.

## Acceptance criteria

- [x] The game autosaves on a timer. (Game-time timer to the current slot; stops while paused. Smoke T-048 AC-1.)
- [x] The player can pick a save slot. (F5 panel with 3 slots; Save and Load buttons per slot. Smoke T-048 AC-2.)
- [x] Each save slot shows day, money, and population before loading. (Slot preview; empty slot shows Empty. Smoke T-048 AC-3.)
- [x] A failed load shows a clear error. (Missing slot shows "empty", broken save shows "broken"; town unchanged. Smoke T-048 AC-4.)

## Verify

- Manual: save, reload, and confirm the town is unchanged.
- Smoke: T-048 AC-1 to AC-4 PASS, all existing markers, SMOKE PASS.
- Perf: PERF PASS (3.4102 ms and 3.8408 ms; limit 5.0 ms).

## Notes

- Rank: 4 of the brainstormed follow-ups.
- Built 2026-12-23 in `royaume-game` on `feat/save-load-reliability` (PR #20, squash-merged 5d0fb4b). Commits: 6dc168a (slot info and load errors in `main.gd`), 8b21293 (F5 Save/Load panel and slot previews in `ui_shell.gd`), 203176e (smoke checks), 3587643 (panels do not overlap).
- Contract v1 co-signed: `backlog/T-048.contract.json` (digest sha256:4ef89f438195c2b083fef896b867df69426689a76309cec3f3d4004a66c6788c).
- Gate rerun: all 6 contract verify commands pass. Review: same-context; finding F-048-001 low (Save/Load and Help panels overlapped) fixed in 3587643. Verdict: accepted. Deviations: none.
- Manual check pending in play session 3: save, reload, confirm the town is unchanged; a broken slot shows the error.
