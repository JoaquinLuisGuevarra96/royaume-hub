# T-060: Clear UI and controls

Priority: high
Status: done

## Goal

Make the screen and the controls clear to a new player.

## Context

- Play session 2 (2026-12-21): UI and controls still feel unclear and not user-friendly.
- The top bar had 11 labels, many with status text and key hints (Stock, Build, Sound, Trade, Court, Zone).
- The build menu mixed Buildings, Zones, Actions and developer tools.
- There was no help panel that lists the controls.
- Hovering over a building showed no info (also T-050 AC-1).

## Acceptance criteria

- [x] The top bar shows only Money, Day and time, Speed, Population and Happiness.
- [x] The Build menu has only two sections: Buildings and Actions. Developer tools are not buttons in the menu; F1, F2 and F3 still work.
- [x] When a build mode is selected, a plain prompt says what will be placed and that Esc cancels.
- [x] A Help panel opens with the F10 key and a Help button. It lists the controls in plain words: pan, zoom, rotate, pause, speed, build keys, cancel, help, dashboard.
- [x] Hovering the mouse over a building shows its name and a short info line. Hovering empty ground shows nothing.
- [x] Sound, trade and court status stay reachable (Help panel or dashboard).
- [x] Smoke test covers the new checks and passes.

## Verify

- Smoke test checks top bar labels, menu sections, Help panel text, build prompt, and hover info.

## Notes

- Hover info also covers T-050 AC-1.
- No new art or icons in this task.
- Contract v2 (2026-12-21): Help key changed from H to F10, because H places Housing. Director co-signed.
- Director note: Help can also live in a menu later; the Help button stays in the Actions menu for now.
- Built 2026-12-21 in `royaume-game` on `fix/speed-and-ui-clarity` (PR #4, merged b04a419; commit 93519ff).
- Contract v2 co-signed: `backlog/T-060.contract.json` (digest sha256:c5ec2fc26cf0a9f7c02b184786a04212c82b9fe7a0c8659b741f0a0dcc62f737); v1 kept at `backlog/T-060.contract.v1.json`.
- Changes: top bar named TopBar with 5 labels; Build menu sections Buildings and Actions (developer buttons removed, F1/F2/F3 keys kept); build prompt label above the tutorial hint; Help panel (HelpPanel) on F10 and the Help button; hover label (HoverInfo) with building name and info; Sound/Trade/Court labels moved into the dashboard (F2).
- Verify: T-060 AC-1 to AC-6 PASS; SMOKE PASS (19 markers); all session verify commands exit 0; perf PERF PASS 3.15 to 3.93 ms (5 runs). Review: same-context.
- Low-risk note: the hover label sits top right and can overlap the budget panel when both show. Hover info for non-inn buildings is short (name plus one line).
