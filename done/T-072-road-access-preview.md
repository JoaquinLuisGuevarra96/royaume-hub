# T-072: Road access preview before placement

Priority: medium
Status: done

Built 2026-12-23 in `royaume-game` (PR #37, squash-merged 1760523).

## Goal

Show if a new building can get visitors before it is placed.

## Context

- Today a building can be placed where passerbys cannot reach it.
- Research: Anno and Cities: Skylines show access problems with icons and overlays. SlimCity lists buildings cut off from roads as a critical problem.
- Historical note: medieval businesses needed road access for customers and carts.

## Acceptance criteria

- [x] Placement preview shows whether the tile has road access.
- [x] A clear warning appears for unreachable placement.
- [x] The warning explains the missing road or path.
- [x] Smoke or manual covers one reachable and one unreachable tile.

## Verify

- Manual: try to place a building with no road access and see the warning.
- Smoke: `T-072 AC-1 PASS`.

## Notes

- Builds on T-057 unreachable business checks.
- Implemented in PR #37; ticket was not moved to `done/` at that time. Manual check pending.
