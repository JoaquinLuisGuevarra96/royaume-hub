# Project Evaluation and Improvement Plan

Date: 2026-12-24
Scope: the three public repos (`royaume-game`, `royaume-hub`, `royaume-wiki`) and the workspace root.

## 1. Evidence Checked

- Read the game scripts, tests, perf benchmark, CI workflows, project config, and key hub docs/backlog files.
- Ran on the current `royaume-game` branch (`feat/t052-quest-growth`):
  - Smoke: `SMOKE PASS` (exit 0). Godot prints exit-time RID/ObjectDB leak messages, which CI filters.
  - Perf: `PERF avg_ms=2.8953`, `PERF PASS` (limit 5.0 ms, exit 0).
- Checked git state, open PRs, branches, releases, and GitHub repo metadata.
- Did not run the game window or do a manual playtest.

## 2. Evaluation: External View (Player, Contributor, Public)

### Strengths

- Clear game concept and a working core loop: buildings, passers, residents, goods, trade, tech, save/load.
- Good amount of progress for a short history: 0.3.0 released, many features shipped, 0.4.0 release PR open.
- Consistent local style, visible HUD hints, tutorial, help panel, developer tools, and a perf benchmark.
- Public repos, Conventional Commits, PR title checks, secret scan, and CI gate on every PR.

### Issues and Inefficiencies

| # | Issue | Evidence | Impact |
|---|---|---|---|
| E1 | **Key bindings collide with camera movement.** `A` pans left and also toggles auto-pause; `S` pans down and also sells produce. | `project.godot` maps WASD; `ui_shell.gd:1332` handles `KEY_A`; `main.gd:404` handles `KEY_S`; camera reads `move_left/move_down`. | Players trigger actions while moving the camera. This is a visible correctness bug and is not in the Help list for `A`. |
| E2 | **House food chain is incomplete.** Houses request only `"food"` by cart, but farms produce only `"grain"`. Grain counts as food only when it is already in a house. No building produces `"food"`; `buy_food()` dumps goods into an arbitrary eligible building. | `main.gd:1452`, `main.gd:1520`, `economy.gd:357`, `economy.gd:90`. | Farm-to-house food supply can fail even with a clear road. Market purchases can land in a farm or brewery. |
| E3 | **Instant transfers remain on the main income loop.** Inn and tavern visits pull ale/food from any building with stock at once, with no road check and no travel time. | `main.gd:1556`, `main.gd:1586`, `economy.gd:106`. | Carts and road blocking are central mechanics, but selling still bypasses them. The player gets mixed rules. |
| E4 | **Save/load can leave stale map tiles.** Loading placed tiles clears `placed` and adds new nodes, but does not free old tile nodes or remove old `_placed_nodes` entries. | `grid_map.gd:262`, `grid_map.gd:106`. | Loading a smaller/older save can leave visual tiles from the previous game. A tile can look occupied while the logic says it is free. |
| E5 | **Save writes are not crash-safe and load lacks validation.** Direct `FileAccess.WRITE` overwrite; no backup; loaded cells are not bounds-checked. | `save_system.gd` write/load; `grid_map.gd:262`. | A crash during save can corrupt the only slot. A broken or edited save can create out-of-bounds state. |
| E6 | **README and docs drift from the game.** README badge says 0.2.0 while `VERSION` is 0.3.0 and release PR #50 targets 0.4.0. Controls miss newer keys/features. SYSTEMS still mentions `Camera2D`, 10 save slots, shared market stock and instant consumption; ROADMAP still lists zoning as shipped. | `royaume-game/README.md:2`, `VERSION`, `docs/SYSTEMS.md:11,181`, `docs/ROADMAP.md:135`. | New players and contributors get wrong instructions and wrong expectations. |
| E7 | **No license on three public repos.** GitHub `licenseInfo` is null. | Repo metadata. | Nobody may legally reuse or contribute without explicit permission. This blocks outside contribution. |
| E8 | **No playable build or media.** README has no screenshot/GIF and no downloadable build. Windows packaging is parked (T-040). | README, releases, T-040. | A visitor cannot try the game without installing Godot 4.8 and using the editor. |
| E9 | **Three-repo split has an empty wiki and duplicated process files.** `royaume-wiki` has only a README. `AGENTS.md`, `roles/`, and `scripts/` are duplicated in game and hub; `session-close.sh` and `roles/planner.md` already differ. | `royaume-wiki/README.md`; `diff -qr` results. | Extra maintenance and drift risk with little benefit. Contributors must know which copy is authoritative. |
| E10 | **Low-resolution placeholder art.** Sprites are about 0.5 KB each and the Director already asked for better sprite quality. Carts are colored boxes; town hall and brewery use colored fallback quads. | `game/assets/sprites/*.png`, TODO Future Agenda, `grid_map.gd` `_load_textures`. | Low visual appeal for an external audience. |

## 3. Evaluation: Internal View (Engineering, Tests, Process)

### Strengths

- Simulation rules are partly isolated in `economy.gd` and `values_system.gd`.
- CI runs import, smoke, perf, and a scene boot check on every PR; gitleaks and commit/branch checks exist.
- Perf work (T-033) already removed some per-frame work; baseline is under the 3 ms range today.
- Contracts and review records give a strong audit trail, and backlog tickets carry acceptance criteria.

### Issues and Inefficiencies

| # | Issue | Evidence | Impact |
|---|---|---|---|
| I1 | **God files and tight coupling.** `main.gd` is 1974 lines, `ui_shell.gd` 1923, `smoke.gd` 4699 in a single `_init()`. UI and rules call each other through `has_method`, `"buildings" in g`, and direct field access. | File sizes and grep results. | High change cost and regression risk. One ticket touches several giant files. |
| I2 | **Per-frame allocations on the hot path.** UI calls `get_quest_text()` every frame, which calls `get_building_count()` -> `get_buildings()` -> `duplicate()` of the building dictionary. Hover info scans every person node every frame, even when the mouse has not moved. | `ui_shell.gd:1540`, `main.gd:485`, `main.gd:610`, `grid_map.gd:175`, `main.gd:1341,1354`. | Wasted work scales with town size and entity count. The perf test passes now but does not guard against this. |
| I3 | **Duplicated UI panel close logic.** Each `toggle_*` repeats the same panel list and boolean resets. | `ui_shell.gd` toggle functions. | The overlap bug (T-079) already came from this pattern. Every new panel can reintroduce it. |
| I4 | **Test suite is hard to isolate and extend.** Smoke is one giant function, mutates shared state, and writes saves; CI needs log filtering for exit leaks. No unit boundaries. | `smoke.gd:7`, 58 PASS markers; smoke run output. | Failures are hard to locate. New tests encourage more appending to one file. |
| I5 | **CI weak spots.** `gdlint` is optional (`continue-on-error: true`, `|| true`). Perf has an absolute 5 ms threshold on shared runners. CI runs only on Ubuntu while the target is Windows desktop. | `.github/workflows/ci.yml`. | Style errors never block. Perf can be flaky under host load. Target-platform regressions are missed. |
| I6 | **Docs/state sprawl and contradictions.** `TODO.md` is 31.7 KB of append-only session history; `HANDOFF.md` says "Active builder: none" while the workspace is on feature branches with open PRs. T-090 is marked done while still in `backlog/`. T-070 is still open after code merge. | `TODO.md`, `HANDOFF.md`, `backlog/T-090`, `backlog/T-070`. | Agents and the Director must reconcile state by hand. Stale state causes wrong decisions. |
| I7 | **Process template leftovers.** ORCHESTRATION references missing `state/`, `docs/lifecycle.md`, `scripts/compute-digest.py`, `mutation-check.sh`, `check-refs.py`, `bun run test`, `bunx tsc`, and `src/layout.ts`. | `docs/ORCHESTRATION.md:45,66,135,541,613,647,663`. | The normative process does not match this repo. It adds overhead and can block a literal reader. |
| I8 | **Open work is stuck.** Game PRs #62, #63, #50 (release 0.4.0); hub PRs #50, #51. Several stale local/remote branches. | `gh pr list`, `git branch -a`. | `main` is behind merged work in progress; release notes/version are stale; branches pile up. |
| I9 | **Many manual checks are pending.** 32 mentions of pending manual checks in TODO/HANDOFF. | `grep` count. | Smoke cannot verify click flows and readability, so "done" features remain unverified for players. |
| I10 | **Hardcoded local paths in docs/contracts.** Commands use `"C:/Program Files/Godot/Godot_v4.8-stable_win64_console.exe"`. | README, PROJECT, contract files. | Onboarding breaks on other machines, and CI/other agents must rewrite commands. |
| I11 | **Dead or legacy code paths.** `get_inn_appeal`, `upgrade_inn`, `add_inn_room`, `get_farm_count`, `get_market_count`, `get_courthouse_count` remain alongside per-building versions. | grep call counts. | Two competing models (town-wide inn values vs per-building state) confuse future changes. |

## 4. Resolution Plan

### Priority 0: Fix correctness and unblock the release (1 to 2 sessions)

1. **Clear the queue and make state truthful.**
   - Merge hub PR #51 and game PR #63, hub PR #50 and game PR #62, then merge/refresh release PR #50 (0.4.0).
   - Delete merged/stale branches after merge.
   - Move T-052, T-053, T-090 to the right folder; close T-070 or record the Director's accept/reject.
   - Rewrite `HANDOFF.md` to a short current-state file. Move session history out of `TODO.md` into a dedicated log.
   - Verify: `TODO.md`, `HANDOFF.md`, folders, open PRs, and release version agree.

2. **Fix input conflicts (new ticket: T-091 input bindings).**
   - Keep WASD/arrows for camera only.
   - Move auto-pause off `A` and sell produce off `S` (for example auto-pause to `F8`, sell produce to `X` or `F7`).
   - Update Help, README, and add a smoke check that pressing each movement key does not change money/auto-pause state.
   - Verify: smoke marker + manual press of W/A/S/D.

3. **Fix load visuals (new ticket: T-092 load clears stale tiles).**
   - In `grid_map.gd`, rebuild or free all placed-tile nodes not present in the loaded save, while preserving the fixed main road strip.
   - Add a smoke check: place extra tiles, load an older save, assert node count and no stale nodes.
   - Verify: smoke marker + visual load check.

4. **Repair the food chain and goods destination (new ticket: T-093 goods routing).**
   - Let houses haul `"grain"` as food, or convert grain to food at the farm/market explicitly. Do not mix `"food"` and `"grain"` implicitly.
   - Make market purchases go into a specific market building stock, or make the market's own stock the destination.
   - Decide whether inn/tavern visits also wait for carts. If yes, use the existing haul system; if no, document the exception clearly and stop claiming all meaningful transfers use carts.
   - Add smoke checks for a farm -> house grain path, blocked road, and market buy destination.
   - Verify: smoke markers + manual short play.

5. **Harden saves (new ticket: T-094 save safety).**
   - Write to a temp file and rename; keep one previous backup per slot.
   - Clamp/reject out-of-bounds cells and malformed fields on load.
   - Add a smoke check that recovers from a corrupted current save and loads a backup/valid slot.
   - Verify: smoke marker + manual save/load/corrupt-file test.

6. **Run one focused playtest and clear the manual backlog.**
   - Use `docs/manual-tests.md` plus the pending items: T-052 three tasks, T-053 hover card, T-090 buttons, T-070 3D view, T-075 micro view, T-067 demolish, T-086 trade, T-068 log.
   - Record pass/fail per item and open bugs from failures. Do not mark a feature player-verified from smoke alone.
   - Verify: a completed checklist with dates and commit hash.

### Priority 1: Reduce structural risk and process friction (next 2 to 4 sessions)

7. **Shrink the hot path and split the monoliths (new ticket: T-095 hot-path cleanup).**
   - Cache building counts and invalidate on place/demolish/load instead of copying `buildings` every frame.
   - Only scan people for hover when the mouse/cell changes.
   - Split `main.gd` by concern: simulation/economy facade, actions, queries, save state. Split `ui_shell.gd` into HUD, panels, overlays, and a panel manager.
   - Remove legacy town-wide inn functions or mark them as test-only compatibility.
   - Verify: smoke + perf before/after with numbers; add a large-town perf case.

8. **Make tests modular and CI meaningful.**
   - Split `smoke.gd` into per-system test scripts or functions that start a fresh scene and isolated save directory.
   - Add unit tests for economy, save migration, and routing rules.
   - Make `gdlint` blocking after a cleanup pass. Use `gdformat` if adopted.
   - Change perf gating to a relative baseline plus a generous absolute cap, or report median of repeated runs.
   - Add a Windows runner for smoke on the target OS (once packaging is unparked, also build and run the exported app).
   - Verify: CI green with each job actually failing on a real error.

9. **Docs truth pass and single source of truth.**
   - Update REQUIREMENTS, SYSTEMS, ROADMAP, README, Help, and A1.1 summary to the current 3D/per-building-stock/cart/no-zoning/3-slot state.
   - Update the version badge and feature list; add a screenshot/GIF to README.
   - Replace hardcoded Godot paths with a `GODOT` environment variable or `godot` command in docs and contracts.
   - Add a small docs check: VERSION matches README badge, all relative links exist, no removed keywords such as `Camera2D` or "zoning shipped" in current-state docs.
   - Verify: doc check passes; README setup works from a clean machine with `godot` on PATH.

10. **Simplify process and repo layout.**
   - Trim ORCHESTRATION to this repo's real files and commands; remove references to `state/`, `bun`, mutation scripts, and `lifecycle.md`, or add the missing files if they are truly wanted.
   - Remove duplicated `roles/` and `scripts/` from one repo (or make one copy authoritative) and delete drift.
   - Decide the wiki: populate it or archive it and fold links into hub.
   - Prefer GitHub Issues or keep file tickets, but use one tracker only.
   - Verify: a new agent can follow `AGENTS.md` + `PROJECT.md` + ORCHESTRATION without hitting a missing path.

### Priority 2: Improve external appeal and finish product depth (after P0/P1)

11. **Public project basics.**
   - Add a `LICENSE` chosen by the Director (needs an explicit decision).
   - Add a concise `CONTRIBUTING.md` and issue/PR templates if outside contributions are wanted.
   - Publish a playable Windows build when the Director calls the game playable, and link it from README. Unpark T-040 only by Director decision.

12. **Player experience backlog.**
   - Finish T-056: colorblind-safe palette, keyboard navigation, keep font scaling.
   - Raise sprite quality/resolution (Director note) and replace cart/fallback boxes with art.
   - Close out T-070, T-052, T-053 with manual checks.
   - Add settings persistence for audio, font size, and auto-pause.
   - Add late-game pressure and variety later: T-054 weather/seasons, T-055 disaster/risk, and the Phase 14 event system per roadmap.
   - Consider trade quantity buttons (x1/x5/x10), clearer road/cart feedback in normal play, and a real minimap only after the core UI is stable.

## 5. Suggested Order and Success Measures

| Step | Measure |
|---|---|
| P0 release/state | Open PR queue empty or only fresh work; TODO/HANDOFF/folders/version agree |
| P0 input fix | Pressing A/S never triggers an action; Help and README list all keys |
| P0 load visual fix | Loading an older save leaves no stale tiles |
| P0 food/goods | Farm grain reaches houses by cart; market buys land in the market; tests cover both |
| P0 save safety | Crash/corrupt test recovers; backup exists |
| P0 manual pass | All manual checklist items have a recorded result |
| P1 hot path | Perf under baseline with a larger town; no per-frame building dictionary copy or full person scan |
| P1 tests/CI | Modular tests pass; gdlint blocks; Windows smoke runs |
| P1 docs/process | Doc check passes; no missing references in ORCHESTRATION; no duplicated authority |
| P2 external | License present; README has media and a runnable build; player checklist passes |

## 6. Existing Ideas Confirmed by This Evaluation

- T-056 accessibility (colorblind colors, keyboard navigation) is still open and worth finishing.
- T-054/T-055 (weather/seasons, disasters) remain valid low-priority variety goals.
- Better sprite resolution is already in Future Agenda.
- Existing open PRs and release PR should be resolved before new feature work starts.
- The Director's playtest notes already identified UI overlap/clarity problems; the remaining manual checks should close them.

## 7. New Ideas Proposed Here

- **T-091 input bindings:** remove WASD/action key collisions and test them.
- **T-092 load clears stale tiles:** fix visual leftovers on load.
- **T-093 goods routing:** make grain/food and market destinations explicit and consistent with cart rules.
- **T-094 save safety:** atomic save, backup, load validation.
- **T-095 hot-path cleanup:** cache counts, avoid per-frame scans/copies, start splitting god files.
- **Docs check:** automated version/link/stale-term check.
- **Process trim:** remove template leftovers and duplicated scripts/roles; choose one wiki/home for design notes.
- **Settings persistence:** keep audio, font size, and auto-pause between launches.
- **Release visibility:** license, README media, and a downloadable build once playable.
