# T-086: Trade and market panel

Priority: high
Status: done

Built 2026-12-24 in `royaume-game` on `feat/town-management-essentials` (PR #39, squash-merged 94ba71b).

## Goal

Give the player a panel to use the market and caravan trade that already exist in code.

## Context

- The external economy (T-019) has working functions for market buy/sell and caravan import/export in `game/scripts/main.gd`, but no UI calls them. The manual checklist had market and caravan trade checks that a player could not perform.
- The dashboard only showed a short trade status line. This ticket was not in the backlog before this session; it was opened while picking the biggest playability gaps.

## Acceptance criteria

- [x] A Trade panel opens with F6 and from the Actions menu.
- [x] The panel shows market stock, town stock, prices and whether a caravan is here.
- [x] Buttons buy and sell ale and food at the market.
- [x] Buttons import and export ale and food with a present caravan.
- [x] A failed action shows a short reason (no caravan, no stock, not enough coins).
- [x] The panel closes with F6 or when another panel opens, and stays out of the inn micro view.
- [x] Smoke prints `T-086 AC-1 PASS` and Help lists the control.

## Verify

- Manual: open Trade (F6), buy and sell ale and food, wait for a caravan, import and export, and read the refusal reasons.
- Smoke: `T-086 AC-1 PASS`.

## Notes

- Uses existing rules and prices unchanged: market buy ale 4 / food 3, sell ale 2 / food 1; caravan import ale 3 / food 2, export ale 6 / food 5 (plus Banking export bonus).
- Manual play check pending.
