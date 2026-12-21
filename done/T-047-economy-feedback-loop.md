# T-047: Economy feedback loop

Priority: high
Status: done

## Goal

Show the player income per visit, stock levels, and warnings when stock runs out.

## Context

- Players cannot see why money rises or falls.

## Acceptance criteria

- [x] The UI shows income per visit (floating +coins at the visited building; T-047 slice 1, game commit febf313).
- [x] The UI shows current stock for each good (lbl_stock: "Stock: ale/food/grain"; game commit ad6c568).
- [x] The UI warns when a good runs out (alerts: Low ale, Low food, Low grain; game commit ad6c568).
- [x] A warning marker appears above a building with a stock shortage or other alert ("!" label above affected buildings and unreachable businesses; game commit ad6c568).
- [x] The marker clears when the issue is fixed (markers removed when stock recovers or business becomes reachable; game commit ad6c568).
- [x] Hovering or clicking the marker explains the cause (hover text appends "- warning: <reason>"; game commit ad6c568).

## Verify

- Manual: the player can explain a money change after one visit.

## Notes

- Rank: 3 of the brainstormed follow-ups.
- Slice 1 (2026-12-21): floating +coins text at the building on a visit (game commit febf313, pushed to main). Smoke PASS.
- Slice 2 (2026-12-21): stock display label, low-stock alerts, warning markers above affected buildings, hover explains the cause (game commit ad6c568, branch feat/economy-feedback-loop). Smoke PASS (SMOKE PASS, 19 markers), perf PASS (3.67 ms, limit 5.0 ms). Review: same-context (Freebuff has no cold instances).
- Manual visual verification of the warning markers and stock label is pending (Director play pass).
