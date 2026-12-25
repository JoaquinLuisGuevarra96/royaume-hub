# T-090: Playtest UI fixes

Priority: high
Status: done (2026-12-24, merged in royaume-game PR #61)

## Goal

Fix the UI bugs the Director reported in the 2026-12-24 playtest.

## Reported bugs

- The Show/Hide Build Menu button does nothing.
- That button overlaps the top UI.
- The tutorial panel on the left overlaps the build menu.
- The Font button does nothing.
- The Restock Inn button does nothing.

## Causes

- Build menu: the UI loop forced every macro panel visible again on each frame
  in the macro view, so the menu came back at once after a hide.
- Layout: the toggle sat at y 8 to 36 inside the top bar area, and the goal
  panel sat at x 8 to 320, y 220 to 320, on top of the build menu.
- Font: a CanvasLayer has no `theme` property; the theme now goes on each
  Control child.
- Restock: a refused restock sent a denied sound and returned false, with no
  text, so the player saw nothing.

## Acceptance criteria

- [x] The Show/Hide Build Menu button hides and shows the menu, and the menu
      stays hidden across frames.
- [x] The button does not overlap the top bar.
- [x] The goal panel does not overlap the build menu.
- [x] The Font button changes the HUD font size.
- [x] A refused restock shows a reason in the alert line.

## Verify

- Smoke: `T-090 AC-1 PASS`, `T-056` font theme check, `SMOKE PASS`.

## Notes

- Manual play check by the Director is still needed for the button clicks.
