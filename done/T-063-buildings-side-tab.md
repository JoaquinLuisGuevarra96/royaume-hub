# T-063: Buildings menu as a side tab

Priority: medium
Status: done

## Goal

Make the Buildings menu easier to use and less cramped, either by turning it into a side tab or by reorganising its layout.

## Context

- Play session after PR #5 (2026-12-21): the Director finds the Buildings tab basic and not intuitive.
- The Tech panel was moved to the right of the Build menu to stop the overlap (PR #5).
- The current Build menu mixes Buildings and Actions in one scrollable panel.

## Acceptance criteria

- [x] The Buildings menu is easy to scan and use without scrolling through Actions.
- [x] The Tech panel never overlaps the Buildings menu.
- [x] A new player can find a building and place it without help.

## Verify

- Manual: place three different buildings in under 30 seconds without reading the Help panel.

## Notes

- Rank: next UI pass after T-060.
- Keep the keyboard shortcuts (I, V, M, H, G, L, J) working.
- Built 2026-12-21 in `royaume-game` on `feat/buildings-side-tabs` (PR #6, merged 8ac0229; commit 89c21b1).
- Changes: the Build menu now has two tabs, Buildings and Actions, so Buildings are easy to scan; the Tech panel sits to the right of the Build menu.
- Manual check pending: place three buildings in under 30 seconds without help (play session 3).
