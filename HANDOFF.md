# HANDOFF

Read this file first. Update it at the end of each session.

At session start, give the Director a short project state summary before the agenda (see docs/ORCHESTRATION.md §6.1 A1.1).

Last updated: 2026-12-25.

## Current state

- Game version: 0.4.0 in `royaume-game` (release PR #50 merged 2026-12-25).
- Open PRs: none in `royaume-game` or `royaume-hub`.
- Recent game fixes on main: input keys moved off WASD (T-091, PR #64); stock model and goods routing resolved (T-093, PR #66).
- Stock model: per-building stock only, no shared town pool. Houses haul grain as food. Market buys land in a market building. Visits use only the visited building's stock, refilled by cart. Details in `docs/SYSTEMS.md` sections 3, 15 and 16 and in `done/T-065-per-building-stock.md`.
- Smoke and perf: PASS (T-093 and all markers, 2026-12-25).
- History: full session log is in `docs/SESSION_HISTORY.md`.

## Recently moved to done/

- T-052 advisor and quest system: `done/T-052-advisor-quest-system.md` (royaume-game PR #63, hub PR #51).
- T-053 resident needs and wants depth: `done/T-053-resident-needs-depth.md` (royaume-game PRs #54, #59, #60, #62; hub PR #50).
- T-090 playtest UI fixes: `done/T-090-playtest-ui-fixes.md` (royaume-game PR #61).
- T-088 cart rule for resident consumption and player restock: `done/T-088-cart-consumption-restock.md` (playtest pass 2026-12-25).
- T-089 developer path overlay: `done/T-089-debug-path-overlay.md` (playtest pass 2026-12-25).

## Open work

- `backlog/`: T-040 (parked), T-042 (ongoing log), T-054, T-055, T-056 (colorblind colors, keyboard navigation), T-070 (3D design note waits for Director accept/reject).
  - Playtest defects from 2026-12-25 are filed as T-101 to T-105: T-101 (buildings on roads), T-102 (passerby/resident visibility), T-103 (caravan entity invisible), T-104 (hover-tooltip actions inaccessible), T-105 (micro view lacks features).
- Design notes in `docs/`: `SYSTEMS.md`, `REQUIREMENTS.md`, `ROADMAP.md`, `ORCHESTRATION.md`, `MACRO_MICRO_VIEW.md`, `THREE_D_GAMESPACE.md`, `manual-tests.md`, `EVALUATION_AND_PLAN.md` (untracked local file, not committed).

## Playtest record

- Date: 2026-12-25. Build: commit `3c704e9` in `royaume-game` (`feat/merge-refactor-and-a11y`).
- Overall: meets playtest requirements. Several defects and one design revamp note remain (see below).
- T-052: PASS (three advisor tasks in a row).
- T-053: PASS (hover card after 2 days in town shows new needs as met or miss).
- T-090: PASS (Show/Hide Build Menu, Font and Restock Inn buttons work).
- T-070: PASS for the visual check. Director accept/reject of `docs/THREE_D_GAMESPACE.md` is still open.
- T-056: FAIL. The colorblind feature does not work. The font toggle works. Keyboard navigation is still open.
- T-075: PASS (micro view enters and functions), but it lacks its actual features.
- T-067: FAIL. Demolish is in the hover tooltip, which closes when the mouse leaves the building, so the action is hard to reach.
- T-086: PASS (trade panel).
- T-068: PASS (daily event log).
- T-065: PASS (per-building stock).
- T-087 / T-088: PASS (cart play).
- T-089: PASS (developer path overlay).
- Stock model: PASS (farm, house and inn with no market; carts run; market buy lands in the market building; empty inn visit gives base income only).

### Defects found (2026-12-25, `3c704e9`)

- Buildings can be placed on roads. They should not.
- Passerbys and residents are transient: passerbys vanish after they leave the screen or enter a building. Residents are not seen walking around town at all.
- The colorblind feature does not work (T-056).
- Building-specific actions stay in the hover tooltip (for example Demolish and Restock Inn) and become inaccessible when the mouse moves away. Move them to the micro view.
- Micro view enters and functions, but has no actual features yet.
- The caravan entity does not show itself in the world.

### Design note

- Building-specific actions in the micro view are tolerable for dev work now, but need a design revamp later.

## Next

- Run one focused playtest and record pass/fail for the pending manual checks.
- Next candidate slice: T-056 colorblind-safe colors or keyboard navigation.
- `docs/EVALUATION_AND_PLAN.md` lists the next priorities (stale tiles on load, save safety, doc truth pass; input key collisions and goods routing are now done).
- T-040 (Windows packaging) stays parked until the Director says the game is playable.
