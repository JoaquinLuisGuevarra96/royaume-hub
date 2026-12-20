# Requirements: Medieval Town Management Simulation

Working title: "royaume" (codename). Final name TBD.

## 1. Game Identity

- Genre: Town/city management simulation
- Perspective: 2.5D (isometric-style view with depth)
- Platform: Windows desktop (installable app, not a web app)
- Engine: Godot 4
- Language: GDScript for v1 (C# only if profiling shows a need)
- Players: Single player
- Time model: Real-time with pause and speed controls (1x, 2x, 4x)
- Save system: Local save files on the player's machine
- Art: AI-generated pixel art sprites

## 2. Setting and Player Role

- Setting: Generic medieval Europe, High Middle Ages (about 1000 to 1300).
- The player is the town leader (lord or mayor). The player founded the town from scratch.
- The town starts on empty vast land, next to a main road or pathway.
- The player's first building draws in passerbys and generates income.
- Over time the player builds more structures, invests in new technology, creates products and services, and watches the town grow.

## 3. Historical Grounding

The systems should match or try to match real medieval data. Key facts to build on:

- Population: Europe grew from about 14 million (600) to about 74 million (1300). Towns grew with it.
- Agriculture: three-field crop rotation (wheat, legumes or barley, fallow). Heavy plow, horse collar, ox teams. Strips of about 1 acre.
- Occupations: townsmen were multi-occupational. They mixed farming, land rent, trade, crafts, and admin work.
- Markets: weekly markets and seasonal fairs. Stall fees. Sellers of one good grouped together. Markets run by lords, councils, churches.
- Trade: wool was England's top export. Cloth came back as import. Italian city-states (Venice, Genoa, Pisa) and the Hanseatic League dominated long trade. Herring, grain, wine, timber, furs.
- Prices (1390s, from Earl of Derby's accounts): ale 3/4d to 1d per gallon; wine from Bordeaux 3d to 4d per gallon; bacon 15d per side; chicken 2d each; fresh cod 20d each; sugar loaf 18d per lb; apples 7d per hundred; eggs 33d for 425; furred gown 5s 4d.
- Towns as central places: towns form a hierarchy. Larger towns supply manufactured goods to smaller towns. Smaller towns collect raw goods and send them up.
- Post-Black Death (after 1349, optional late-game): wages rose, people ate more meat, demand shifted to quality goods. This can be a late-game event or expansion.
- Norms: councils set prices, weights, and measures. Fraud was punished. Outsiders could sell on market days.

## 4. Core Gameplay Loop

1. Place and manage buildings.
2. Attract passerbys and residents.
3. Produce and trade goods and services.
4. Earn income and spend it on growth.
5. Research new technology.
6. Repeat, watching the town grow.

## 5. Management Layers

- Macro management: manage the town as a whole. Budget, population, happiness, technology, zoning, policies.
- Micro management: manage each business. Each business is its own small simulation.
- The game merges many "micro sims" into one "macro sim".

## 6. Systems (summary; details in SYSTEMS.md)

- Buildings (micro sims): tavern, inn, counting house, courthouse, farm, market, and more.
- Economy: internal (inside prices, supply and demand) and external (import, export, outside prices).
- Population: passerbys and residents. Demographics, alignment, values, virtues, expectations, needs, wants.
- Resources: raw, refined, manufactured goods.
- Technology: tech tree with medieval advances.
- Politics: optional, later phase. Laws, council, factions.
- Time and world: day and night cycle. Seasons deferred to a later update.

## 7. Visual and Audio

- 2.5D isometric-style view.
- Medieval art style, AI-generated pixel art.
- Sound effects and music (later phases).

## 8. Non-Goals for v1

See ROADMAP.md "Scope Limits (v1)" for the full list. Short version:

- No multiplayer, no web version, no modding support.
- No politics, weather, or seasons in v1.

## 9. Open Questions (remaining)

- Exact name of the game (codename "royaume" for now).
- Final list of buildings for v1 (see SYSTEMS.md draft).
- Whether to include the post-Black Death event as a late-game scenario.

## 10. Verification and Evidence

- Smoke test (observed): `"C:/Program Files/Godot/Godot_v4.8-stable_win64_console.exe" --headless --path game --script res://tests/smoke.gd` prints `SMOKE PASS`.
- Performance benchmark (observed): `"C:/Program Files/Godot/Godot_v4.8-stable_win64_console.exe" --headless --path game --script res://tests/perf.gd` prints `PERF PASS` below 5.0 ms.
- Evidence labels: observed (run on this machine), documented (in this file), designed (planned, not yet run), tested (covered by smoke/perf).
