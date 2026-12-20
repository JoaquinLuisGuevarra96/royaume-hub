# Roadmap: Medieval Town Management Simulation (codename: royaume)

## How to Read This Roadmap

- Phases are ordered. Each phase builds on the one before it.
- Each phase has a goal, deliverables, and an exit check.
- Do not start a phase until the previous phase's exit check passes.
- Estimates are rough and assume one developer.
- Realism target: systems match or try to match real medieval data (see SYSTEMS.md).

## Phase 0: Project Setup

- Goal: Prepare the Godot 4 project and tooling.
- Deliverables: Godot 4 project, folder structure, version control, README, input map.
- Exit check: Project opens and runs an empty scene.

## Phase 1: Foundation

- Goal: Core engine pieces the game needs.
- Deliverables: 2.5D camera (pan, zoom), grid map, tile placement, basic UI shell, save/load skeleton, time system with pause and speed, day/night light.
- Exit check: Player can place a tile, save, reload, and see it.

## Phase 2: Core Loop (First Playable)

- Goal: The smallest fun loop.
- Deliverables: Starting building (inn), passerbys, income, basic building placement, time controls, HUD, money.
- Exit check: Player can place the first building, attract passerbys, and earn income.

## Phase 3: Macro Management v1

- Goal: Manage the town as a whole.
- Deliverables: Budget view, population counter, happiness, tech tree v1 (5 techs; rough sketch only, D-012), tech tree v2 present-feature techs (inn, passerbys, income, budget; T-010), zoning (residential, commercial, farming).
- Exit check: Player can see town stats and research one tech.

## Phase 4: Resources and Internal Economy

- Goal: Goods flow inside the town.
- Deliverables: Raw, refined, manufactured goods (full list from SYSTEMS.md); production chains; internal prices; supply and demand; storage.
- Exit check: One full chain runs from raw to finished good with prices reacting.

## Phase 5: Micro Sims Batch 1

- Goal: First businesses as mini-sims.
- Deliverables: Tavern, market, farm. Each has inputs, outputs, staff, customers, upgrades.
- Exit check: Each of the three businesses runs on its own and affects the economy.

## Phase 6: Population Depth

- Goal: People feel real.
- Deliverables: Demographics, needs, wants, alignment, values, virtues, expectations. Residents seek work and consume goods. Passerbys and residents move in 8 directions (or omni-directional) around the map.
- Exit check: Population reacts to shortages and surpluses; happiness changes.

## Phase 7: Micro Sims Batch 2

- Goal: More businesses.
- Deliverables: Inn (upgraded), counting house, courthouse.
- Exit check: All six businesses run together without breaking the economy.

## Phase 8: External Economy

- Goal: Trade with the outside world.
- Deliverables: Trade routes, import, export, outside prices, caravans on a schedule, market days.
- Exit check: Player can import and export goods for profit.

## Phase 9: Technology Expansion

- Goal: Deeper tech tree.
- Deliverables: Full tech tree (agriculture, construction, industry, trade, social), tech effects on buildings and goods. It replaces the v1 sketch (D-012) and ties techs to present features (inn, passerbys, income, budget) as well as later features.
- Exit check: A tech unlocks a new building or good and changes gameplay.

## Phase 10: Politics (Optional)

- Goal: Laws and factions.
- Deliverables: Council, laws, alignment effects, faction relations (merchants, clergy, peasants, nobles).
- Exit check: A law changes population behavior or prices.

## Phase 11: Content and Balance

- Goal: Enough content for a full playthrough.
- Deliverables: More buildings (blacksmith, baker, church, warehouse, mine, mill, brewery), balance pass, difficulty levels.
- Exit check: A 2-hour playthrough reaches mid-game without soft-locks.

## Phase 12: Polish and Release

- Goal: Ship the app.
- Deliverables: Art pass (AI pixel art), audio, tutorial, performance pass, developer tools (debug mode, dashboard, god mode), packaging for Windows installer.
- Exit check: Installable Windows build runs end to end.

## Phase 13 (Future): Seasons Update ("The Seasons' Giving")

- Goal: Add seasons.
- Deliverables: Four seasons, crop cycles, weather effects on trade and farming.
- Exit check: Seasons change farming and prices.

## Phase 14 (Future): Environmental Events

- Goal: Environmental events that affect the town and tell a story.
- Deliverables: Event system (start, spread, end, messages); The Great Sickness (our version of the Black Death) as a mid/late-game event; sickness that spreads across the country and through the town; player responses (for example close the inn, buy medicine); later historical effects (labor shortage, higher wages, more demand for meat and quality goods).
- Trigger: TBD. The event needs residents, wages and goods (Phases 4 to 6).
- Exit check: TBD.
- Note: planned for a future distant version (D-009). Not part of Phase 3.

## Scope Limits (v1)

The following are out of scope for v1. They are deferred or rejected.

- No multiplayer.
- No web version.
- No modding support.
- No politics beyond the courthouse (Phase 10 deferred).
- No weather and no seasons ("The Seasons' Giving" update).
- No environmental events (Phase 14, future distant version).
- No per-resident tracking beyond aggregate counts and v1 records.
- No production chains beyond farm grain and brewery.
- No Windows packaging until the game is playable to the Director's standard and export templates are installed. Parked far away (T-040).

## Dependencies

- Phase 4 depends on Phase 3 (economy needs macro view).
- Phase 5 depends on Phase 4 (businesses need goods).
- Phase 6 depends on Phase 5 (people need businesses).
- Phase 8 depends on Phase 4 (trade needs goods and prices).
- Phase 10 depends on Phase 6 (politics needs population depth).

## Risks

- Scope creep: the system list is large. Mitigate by shipping Phase 2 first.
- Art asset volume: 2.5D needs many sprites. Mitigate with AI pixel art and a small palette.
- Simulation performance: many agents. Mitigate with aggregation and level of detail.
- Historical data gaps: not all prices exist. Use best estimates and document them.
- Solo dev time: phases may slip. Re-scope per phase, not all at once.

## Next Step

Shipped: Phase 1 (Foundation), Phase 2 (Core Loop), Phase 3 (Macro Management v1: budget view, tech tree v2 present-feature techs, zoning), Phase 8 v1 (external economy: caravan prices, import/export, market days), and Phase 12 developer tools (debug mode, dashboard, god mode). Phase 4-6 slices are in: inn goods, tavern, market, farm, housing and residents, needs and wants, and 8-direction passerby movement with main-road spawning. Courthouse v1 (Phase 7/10), the full tech tree (Phase 9), and the art pass with 2.5D presentation (Phase 12: pixel-art sprites, sprite lift/shadow, Q/E camera rotation) are in. Tutorial objectives v2 (Phase 12: five ordered guided objectives, auto-advance, saved step) are in. The town interconnection model v1 (Phase 4/5, T-030: one good registry, one capped town stock, one generic business tick, farm grain and a brewery chain) is in. The build-menu UI pass (Phase 12, T-031) makes the build menu the main way to place buildings, paint zones and trigger actions; keys stay as shortcuts. The inn upgrade (Phase 7, T-029) gives the inn one town-wide level from 1 to 3, with served-visit income and happiness bonuses. The audio pass (Phase 12, T-032) adds named code-generated sound effects and a looping background music track, muted with K. The performance pass (Phase 12, T-033) cuts per-frame update cost (HUD text diffing, hidden-panel skips, cached counts, cached passerby and spawner state) and adds the headless perf.gd benchmark. Remaining in Phase 12: Windows packaging, parked far away until the game is playable to the Director's standard (T-040). Environmental events are planned for a future distant version (Phase 14).
