# Play session 4 notes (2026-12-23, Director, royaume-game main 8825a0f)

Status: notes as sent. The Director listed bugs and issues found while playing; asked to find other bugs and record all of them in the backlog.

## Director notes (as sent)

- Actions could be contextualized to per-building / per-business.
- Placing buildings could use a green-red hologram at the cursor.
- Building hover tooltips should be better: have an actual UI panel and organized information.
- All other UI should have panels and proper organization. Many UI intersect and clip out of screen.
- Passerbys clip behind buildings when passing by them.
- Restocking inns seems to only restock the first inn.
- "These are among the bugs and issues I've encountered. Find all other bugs and issues and record all of these in our backlogs."

## Code findings (assistant, read-only, main 8825a0f)

### Director items

1. **Restock inns only restocks the first inn.** Verified. `main.gd:1454` `restock_inn()` loops over the buildings, takes the first `"inn"` and breaks. It also takes 20 coins first, then `add_building_stock` caps each good at 40 (`GOOD_STOCK_CAP`), so a restock at the cap takes coins and adds less (or nothing). No per-building choice. Key O and the "Restock Inn (O)" button call the same function.
2. **Contextual per-building actions.** Verified. The Actions tab is town-wide: Restock Inn, Upgrade Inn, Add Room, Sell Produce, Toggle Curfew, Pause, Speeds. Inn level, rooms, occupied beds and appeal are town-wide values (`main.gd:480-540`), so every inn shows the same numbers in hover info (`ui_shell.gd:623-656`) and shares one lodging pool. There is no action for the building under the mouse. Unavailable actions fail with no message: restock with no inn or too little money (`main.gd:1454-1456`), curfew with no courthouse (`main.gd:691-694`), upgrade or add room with no inn (`main.gd:500-540`).
3. **Placement hologram.** Verified missing. Clicking with build mode on calls `try_place_building` (`main.gd:381`); `place_building` only checks grid bounds, `placed` and `buildings` (`grid_map.gd:117-125`). There is no preview at the cursor, no green/red valid marker, and no reach warning at placement time (reach is only shown after building, by alert and "!" marker).
4. **Building hover info.** Verified. Hover info is one plain Label line at the top right (`ui_shell.gd:427-441`, text from `get_hover_info` at `ui_shell.gd:623-656`). Width is 552 px (anchor right, offset_left -560); long text, such as an inn with a warning, runs past the box and off the right edge of the screen.
5. **UI panels intersect and clip.** Verified in `ui_shell.gd`:
   - Help panel (224..900, 40..380) overlaps the Tech panel (224..784, 40..600) and the hover label (720..1272, 40..72). Opening T then F5 or F10 does not close the other panel; only Help and Save exclude each other (`ui_shell.gd:554-575`).
   - Tech panel is 560 px tall and holds 20 tech rows in a plain VBox with no scroll (20 rows plus header need about 640 px), so the bottom rows spill past the panel.
   - Alerts label is one line at the bottom left with no wrap or clip; a town with several alerts runs past the right edge of the screen.
   - Stock label at 220..432 on the same row as the centered goal label can meet it at 1280 width.
   - Warning markers are labels with `z_index = 200` (`ui_shell.gd:824`), so they draw above open panels.
   - In the micro view, keys B, T, F5, F10, F1, F2 still open macro panels over the MicroPanel (8..424, 40..300) (`ui_shell.gd:703`).
6. **Passerbys clip behind buildings.** Verified setup. Passerbys and buildings are both billboarded `Sprite3D` with transparency (`passerby.gd:37-50`, `grid_map.gd:281-306`). Transparent sprites sort by distance, and a building sprite quad is 64x64 lifted to centre y=32 while a passerby quad is on the road at y=16. A passerby walking the road next to a building on row 9 or row 7 can draw behind the building sprite.

### Other bugs and issues found

7. **Goal after the tutorial is weak** (also play session 3). `get_tutorial_text()` ends with "Tutorial complete: your town is running. Keep growing!" (`main.gd:1516-1521`); the only goal label is the fixed "pop 10, coins 500" bar (`ui_shell.gd` `lbl_goal`). No next step or tech path is shown.
8. **Stock labels and warning markers unclear** (also play session 3; T-047 manual check failed). Also: warning markers are projected from the cell centre with a fixed -48 px offset (`ui_shell.gd:772-860`), so they drift off the building top as the zoom changes in orthographic view.
9. **Save and load entity positions** (also play session 3). Passerbys are not saved (`main.gd` save data has no passerby list); residents save and restore positions, so after load passerbys are missing or stay where they were.
10. **Residency rule conflict.** `on_passerby_visited` adds a resident automatically when `population < get_resident_capacity()` (`main.gd:1438-1444`), with no Town Hall. `apply_for_residency()` (T-038) requires a Town Hall (`main.gd:662-672`) and is not called by any game path. One rule is dead and the two disagree.
11. **Micro view and panels.** Micro view keys still toggle budget, tech, help, save, debug and dashboard panels (see item 5). No feedback line either when an action fails (see item 2).

## Manual checks

- T-075 micro view: not reported yet.
- T-061 passerby rate, T-063 build 3 buildings, Q/E turn and 3D view: not reported.
- T-070 design note accept/reject: still open.

## Tickets opened

- T-076 Contextual per-building actions (high)
- T-077 Building placement hologram preview (high)
- T-078 Building info panel on hover (high)
- T-079 UI panels, layout and overlap fixes (high)
- T-080 Passerbys clip behind buildings (high)
- T-081 Restock all inns and do not charge at stock cap (high)
- T-082 Goal clarity after the tutorial (high)
- T-083 Stock labels and warning markers clarity (medium)
- T-084 Save and load entity positions (low)
- T-085 Residency rule conflict, Town Hall vs automatic settling (low)
