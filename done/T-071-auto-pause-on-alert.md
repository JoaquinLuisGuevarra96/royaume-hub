# T-071: Auto-pause on a new alert

Priority: medium
Status: done

Built 2026-12-23 in `royaume-game` (PR #36, squash-merged 86a8d36).

## Goal

Pause the game when a new shortage or visitor problem appears.

## Context

- Today alerts appear in the alert bar, but time keeps running.
- Research: Cities: Skylines II and Anno players often pause to read alerts and fix problems. A beginner guide for city builders recommends pause, observe, fix, then unpause.
- Historical note: not needed; this is a control clarity item.

## Acceptance criteria

- [x] A new alert pauses the game once.
- [x] The player can turn auto-pause off.
- [x] The alert that caused the pause is easy to see.
- [x] Unpausing does not re-trigger the same alert.

## Verify

- Manual: trigger low food and confirm the game pauses.
- Code: `ui_shell.gd` auto-pause block and the Actions toggle (`A`).

## Notes

- Builds on T-047.
- Implemented in PR #36; ticket was not moved to `done/` at that time. Manual check pending.
