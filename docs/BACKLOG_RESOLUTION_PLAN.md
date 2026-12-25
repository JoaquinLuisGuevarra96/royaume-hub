# Backlog Resolution Plan

Date: 2026-12-25
Scope: open tickets in `royaume-hub/backlog/` plus proposed new tickets from `docs/EVALUATION_AND_PLAN.md`.

## Open backlog tickets

| Ticket | Priority | Status | Notes |
|---|---|---|---|
| T-040 windows packaging | parked | blocked | Director must call the game playable first. |
| T-042 agent performance observation | low | ongoing | Log only. |
| T-054 events and variety | low | open | Weather/seasons; future variety. |
| T-055 disaster risk | low | open | Future variety. |
| T-056 accessibility | medium | open | Font toggle done; colorblind palette and keyboard nav open. |
| T-070 3D gamespace conversion study | medium | open | Awaits Director accept/reject of `docs/THREE_D_GAMESPACE.md`. |
| T-088 cart consumption and restock | medium | merged, unverified | Move to done/ after manual play check. |
| T-089 debug path overlay | low | merged, unverified | Move to done/ after manual play check. |

## Proposed new tickets (from evaluation)

| Ticket | Priority | Goal |
|---|---|---|
| T-091 input bindings | done (PR #64) | Move A/S off camera keys. |
| T-092 load clears stale tiles | done (PR #67) | Free stale placed tile nodes on load. |
| T-093 goods routing | done (PR #66) | Make grain/food and market destinations explicit. |
| T-094 save safety | done (PR #67) | Atomic save, backup, load validation. |
| T-095 hot-path cleanup | P1 | Cache counts, avoid per-frame scans, split god files. |
| T-096 modular tests and CI | P1 | Split smoke.gd, make gdlint blocking, add Windows smoke. |
| T-097 docs truth pass | P1 | Update docs to current state, add doc check. |
| T-098 process trim | P1 | Trim ORCHESTRATION, remove duplicated roles/scripts, decide wiki. |
| T-099 licensing | done (this session) | Add LICENSE files and README sections. |
| T-100 wiki population | done (this session) | Populate royaume-wiki with player-facing notes. |

## Resolution order

1. State truth and queue clear (P0-1): done. Keep TODO/HANDOFF/folders/version aligned.
2. Manual playtest (P0-6): run one focused playtest, record pass/fail for T-052, T-053, T-090, T-070, T-075, T-067, T-086, T-068, T-065, T-087, T-088, T-089.
3. Move merged-but-unverified tickets to done/ after manual checks: T-087, T-088, T-089.
4. Close T-070: Director accept/reject of `docs/THREE_D_GAMESPACE.md`.
5. Accessibility (T-056): colorblind-safe palette and keyboard navigation.
6. Structural cleanup (P1): T-095 hot-path, T-096 tests/CI, T-097 docs truth, T-098 process trim.
7. External appeal (P2): license (done), README media, playable build when Director calls it playable (unpark T-040).
8. Parked: T-040 until Director says the game is playable.

## Manual checks blocking closure

- T-052: complete three advisor tasks in a row.
- T-053: hover card after 2 days in town; new needs show as met or miss.
- T-090: Show/Hide Build Menu, Font, Restock Inn buttons.
- T-070: visual check of the 3D scene.
- T-056: font toggle; colorblind colors and keyboard nav still open.
- Stock model: place farm, house, inn with no market; let carts run; buy ale at market and check it lands in market building; visit to empty inn gives base income only.

## Notes

- gdlint stays non-blocking until P1 cleanup lands.
- Market legacy pools resolved: documented as the caravan trade ledger (market_ale_stock / market_food_stock), not per-building stock. See SYSTEMS.md section 16.
- 12 files in done/ still have unchecked criteria; reconcile during the manual playtest.
