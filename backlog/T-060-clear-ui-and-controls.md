# T-060: Clear UI and controls

Priority: high
Status: backlog

## Goal

Make the screen and the controls clear to a new player.

## Context

- Play session 2 (2026-12-21): UI and controls still feel unclear and not user-friendly.
- The top bar has 11 labels, many with status text and key hints (Stock, Build, Sound, Trade, Court, Zone).
- The build menu mixes Buildings, Zones, Actions and developer tools.
- There is no help panel that lists the controls.
- Hovering over a building shows no info (also T-050 AC-1).

## Acceptance criteria

- [ ] The top bar shows only Money, Day and time, Speed, Population and Happiness.
- [ ] The Build menu has only two sections: Buildings and Actions. Developer tools are not buttons in the menu; F1, F2 and F3 still work.
- [ ] When a build mode is selected, a plain prompt says what will be placed and that Esc cancels.
- [ ] A Help panel opens with the F10 key and a Help button. It lists the controls in plain words: pan, zoom, rotate, pause, speed, build keys, cancel, help, dashboard.
- [ ] Hovering the mouse over a building shows its name and a short info line. Hovering empty ground shows nothing.
- [ ] Sound, trade and court status stay reachable (Help panel or dashboard).
- [ ] Smoke test covers the new checks and passes.

## Verify

- Smoke test checks top bar labels, menu sections, Help panel text, build prompt, and hover info.

## Notes

- Hover info also covers T-050 AC-1.
- Contract v2 (2026-12-21): Help key changed from H to F10, because H places Housing. Director co-signed.
- Director note: Help can also live in a menu later; the Help button stays in the Actions menu for now.
- No new art or icons in this task.
