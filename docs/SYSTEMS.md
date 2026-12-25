# Systems Design: Medieval Town Management Simulation

This document details each game system. It builds on REQUIREMENTS.md and ROADMAP.md.

## 1. Map and World

- Grid-based map. Tiles: grass, dirt road, stone road, water, forest, rock.
- The town starts next to a main road. Passerbys travel along the road.
- Buildings snap to the grid. Roads connect buildings to the main road.
- Zones: removed for now (T-059, 2026-12-21). No zone menu, keys, overlay or HUD label; old saves with zone entries load and ignore them. Reintroduce later only with a clear meaning.
- Camera: 2.5D view. Pan, zoom, and rotate in 8 directions (45-degree steps with Q/E). T-058 makes the rotation apply to the view (Camera2D `ignore_rotation` false). 2.5D presentation (T-027): building sprites are drawn with a small lift and shadow over a grass grid; world logic stays grid-aligned (no true isometric projection yet; macro/micro views are T-062).

## 2. Time System

- Real-time with pause and speed (1x, 2x, 4x). T-049: speed scales the whole simulation: clock, passerby and resident walking, and passerby spawning. Pause stops them.
- T-066 pause-and-plan: while paused the top bar shows `PAUSED - Speed: 1x`; placement and planning still work; unpausing resumes the same state. No construction timers exist yet.
- One in-game hour = one real minute. One in-game day = 24 real minutes.
- Day and night cycle. Some businesses close at night.
- Seasons deferred to a later update.

## 3. Resources

- v1 good registry (T-030): five goods are data in main.gd (GOODS): grain, ale, food, ore and tools. Each good has a name, a base price and a category.
- Stock model (T-065, resolved 2026-12-25): per-building stock only. Each building keeps its own stock in `building_stock` (cell -> good -> amount, cap GOOD_STOCK_CAP per building). There is no shared town pool and no fallback. The town total (`get_good_stock`) is only a derived sum for the HUD and alerts. Goods move between buildings only by cart (T-087), except the market trade stock pool (section 16) and money. Warnings fire per building when an input is empty or an output is full. Save/load persist `building_stock`; old saves with `town_goods` are converted on load.
- House larder and restock by cart (T-088): each house keeps a small larder (`building_stock`, target 4 ale and 4 food). Residents eat from their own house larder every consumption tick. A cart refills it from the nearest road-reachable building; food counts grain in the larder, and the cart hauls grain when no building holds food. A house is never a supplier: other buildings and visits cannot take from a larder. The player restock action charges the fee at once and sends carts from the nearest market with a road path to the inn; with no market, or no road, the action is refused and no money is taken.
- Local goods movement (T-087): a business takes an input by cart. It orders a haul, the load leaves the source at once, and the goods arrive when the cart reaches the building. The business stays idle until then. A cart moves at 2 cells per second and carries up to 4 units. A road path needs a clear column to the main road at both ends; with no path there is no cart, no stock change, and the building shows "no road to <good>". At most 12 carts. Carts stop when the game is paused, are saved in flight, and are dropped when a building at either end is demolished.
- Visits (resolved 2026-12-25): a visit uses only the visited inn or tavern's own stock at that moment (no instant pull from other buildings). Inns and taverns refill by cart on the consumption tick, to a target of 8 ale and 8 food (a tavern also keeps 4 grain for the farm bonus). Without stock, a visit gives base income only.
- Market purchases (resolved 2026-12-25): bought ale or food lands in the stock of a market building with room for the whole amount (lowest cell first). With no market, or no room, the purchase is refused and no money is taken. Selling removes the good from building stock and adds it to market trade stock.
- Ore and tools are registry-only in v1: no building makes or buys them yet. Tools need the blacksmith and a buyer, both deferred.

### Raw (Goods, Not Living Things)
- Grain (wheat, barley, oats)
- Wood
- Stone
- Iron ore
- Clay
- Wool
- Herbs
- Meat, milk, eggs, manure, hides (from livestock entities)
- Fresh fish (from fish entities)

### Refined
- Flour (from grain)
- Lumber (from wood)
- Iron ingots (from ore)
- Bricks (from clay)
- Cloth (from wool)
- Leather (from hides)
- Ale (from grain)
- Wine (from grapes; needs vineyard, optional)
- Cheese (from milk)
- Salted fish, salted meat

### Manufactured
- Bread, porridge
- Tools, weapons, armor
- Clothing, shoes
- Furniture, barrels
- Medicine (herbs)

### Entities (not resources)
- Livestock: cattle, sheep, pigs, chickens. Managed on farms. Produce raw goods.
- Fish stocks: in rivers and ponds. Managed by fishing spots.

Each good has: weight, base price, storage type, spoilage (some).

## 4. Economy

### Internal Economy
- "Listing Price": the price a seller sets for a good in a shop or market. This is the official term for the internal price. The seller can be the player or an NPC shopkeeper.
- "Market Price": the town-wide average of listing prices. Used in reports.
- Supply and demand are influenced by economic factors (wages, taxes, events, population). They affect sales volume and profit, not the set price directly.
- The player or an NPC can tune listing prices.
- Council (player) can set price ceilings and floors later (politics phase). Some medieval councils did regulate prices via assizes. Optional.

### External Economy
- Some caravans arrive on a schedule. Others arrive at random.
- Each caravan buys and sells goods at outside prices.
- The player can import (buy from caravan) and export (sell to caravan).
- Profit = outside price vs listing price.
- Trade routes unlock with technology and reputation.
- v1 (T-019): outside (caravan) prices are ale buy 3 / sell 6 and food buy 2 / sell 5 money per unit. Import and export require a present caravan. A caravan arrives every 60 seconds of game time and stays for 15 seconds (caravan_present). Import (import_ale, import_food) moves stock from caravan into market trade stock and costs money at the outside buy price. Export (export_ale, export_food) moves stock from market trade stock to the caravan and grants money at the outside sell price. Market trade stock is an aggregate pool for trade; it is not building stock and not a town goods pool.
- Market days (v1): every 7 in-game days is a market day. On a market day the passerby spawn interval is halved and a flat stall fee of 10 money is collected once. Market day state is derived from the in-game day number (is_market_day).
- Trade panel (T-086): key F6 or the Actions button opens a panel with market stock, town stock, prices, caravan state, and buttons for market buy/sell of ale and food and caravan import/export. A failed action shows a short reason. Prices and rules are unchanged.

### Market Days
- Default: weekly market days. Larger towns can run daily markets. Configurable.
- Historical note: weekly markets were typical; daily markets existed in larger towns.
- On market days, passerbys surge. Sellers pay stall fees.
- Sellers of one good group together (historical practice).

## 5. Population

### Groups
- Passerbys: travelers on the road. Stop if services exist. Spend money. Leave.
  - Some visit regularly.
  - If they like the town and want to move, they apply for residency at the Town Hall (or other structure).
- Residents: people who live in town. Work, consume, pay taxes.

### Resident Attributes
- Demographics: age, gender, family, origin.
- Alignment: lawful/chaotic, good/evil (simple axes).
- Values: Military, Faith, Culture, Wealth, Science, Nature (six axes; "hexagonal arrangement" details TBD by designer).
- Vices and Virtues: tied to the 7 Deadly Sins and their opposites (the 7 Heavenly Virtues). Affect productivity, crime, happiness.
- Expectations: housing, food, safety, work.
- Needs: food, shelter, warmth, rest.
- Wants: better food, drink, entertainment, status goods.

### Behavior
- Residents seek work matching skills.
- Passerbys and residents move in 8 directions (or omni-directional) around the map, not only along the road.
- Passerbys (v1, T-021/T-023): a passerby can move in any of 8 directions (N, NE, E, SE, S, SW, W, NW); the spawner spawns passerbys on the main road at the left entry, moving East by default; despawn occurs when leaving the grid bounds. Residents are aggregate counts in v1, so only passerbys move as entities.
- Residents consume goods based on needs and wants.
- Unmet needs lower happiness and may cause leaving.
- Surplus goods lower prices and raise happiness.

### Needs Over Time (T-053, v1)
- Starting needs: every resident has 2 needs, ale and food. The house larder serves them: 4 ale and 4 food per house is a full larder.
- Growth: a resident gains 1 new need every 2 days in town, up to 4 needs in total. The order is ale, food, company, order.
- Tavern rule: a tavern anywhere in town meets the `company` need.
- Courthouse rule: a courthouse anywhere in town meets the `order` need. Other buildings do not meet it.
- Hover card: hovering over a person shows each need they have as `met` or `miss`. Ale and food also show the larder count, for example `ale 1/4`.
- Happiness cost: each unmet new need (company or order) costs 0.2 happiness at the end of the day, at most 1.0 happiness per day. The day log then shows `Unmet needs`. Ale and food do not use this cost: household consumption already handles them.
- joined_day default: a resident record keeps the day they joined (`joined_day`) and grows needs from that day. An old save has no `joined_day`; the load then sets it to the day the save was made, so old residents do not gain every new need at once.
- Wants and money: the share of houses with full wants scales rent. Rent is 1 money per employed resident, times that share; with no house served there is no rent. Happiness goes up 0.5 when every house is served, down 1.0 when none is served, and down 0.1 when only some are served.

## 6. Buildings (Micro Sims)

### Classification
- Active buildings (managed): have a micro sim. Examples: tavern, market, farm, inn, counting house, courthouse, town hall, and production buildings.
- Passive buildings (structural): no sim. Examples: houses, walls, roads, decorations, well.

### v1 Active Buildings
- Starting Inn: draws passerbys, sells ale and food, generates income. The first building.
- Inn upgrade (T-029): the inn has one town-wide level, from 1 to 3. The build menu Actions section upgrades it for 100 money (level 2) and 250 money (level 3). Each level adds 3 money on a served visit and 0.5 happiness per level on a fully served visit (ale and food). An unserved visit gets no bonus. Base income stays 10, or 15 with hospitality. The upgrade needs at least one inn. The level is saved and clamped to 1 to 3.
- Market: stalls for selling goods. Shows prices. Generates stall fees.
- Farm: grows grain, raises livestock. Needs workers and land.
- Tavern: sells ale and food. Higher appeal than inn. Needs ale supply.
- Brewery: turns grain into ale for the inn and the tavern. Cost 140, build menu only (no key), colored-rectangle fallback.
- Counting House: collects a small tax (8 money every 60s). Cost 120, key L. Unlocks finance tech.
- Courthouse: handles disputes, crime, laws. Unlocks politics later.
- Town Hall: handles residency applications, council, records.
- Demolish (T-067): hover a building in the macro view and use the Demolish button in its info panel. The first click arms the confirm, the second click removes the building at once and refunds 50% of the current build cost (rounded down). The refund counts as income. Per-building stock, per-inn state, business timer and worker slot are cleaned; the tile is free again. Old saves keep loading.

### Later Active Buildings
- Blacksmith, carpenter, tailor, baker, butcher, tanner.
- Church, school, hospital.
- Warehouse, granary.
- Mine, quarry, lumber camp.
- Mill, brewery, winery.
- Guardhouse.

### Passive buildings
- Houses, walls, gate, roads, decorations, well.

### Building Attributes
- Level (upgrades).
- Staff count and wages.
- Input goods and output goods.
- Capacity (customers, storage).
- Condition (repair).
- Appeal (attracts passerbys).
- Cleanliness.

## 7. Technology Tree

Medieval advances, grouped:
- Agriculture: heavy plow, three-field rotation, horse collar, crop rotation.
- Construction: stone buildings, walls, roads.
- Industry: water mill, windmill, forge improvements.
- Trade: scales, ledgers, banking, contracts.
- Social: guilds, courts, schools.
- Military (optional): walls, militia, armor.

Each tech costs money and time (research). Unlocks buildings, goods, or bonuses.

### Current Status (Full Tech Tree, Phase 9 / T-026)
- The v1 sketch (T-008) and v2 present-feature techs (T-010) are replaced by a full tech tree of 20 techs. It closes D-012.
- The full tech tree has 20 techs across 5 groups: Agriculture (heavy_plow, three_field, horse_collar, crop_rotation), Construction (stone_buildings, road_improvements, frugal_construction, stone_walls), Industry (water_mill, windmill, forge_improvements, brewing), Trade (scales_ledgers, hospitality, bookkeeping, tavern_keeping, banking), and Social (guilds, courts, schools).
- Effects on present features and goods: farm output (+2 heavy_plow, +3 three_field, +2 water_mill, +4 crop_rotation, +3 windmill), farm interval 45s (horse_collar), residents per house 6 (stone_buildings), passerby spawn 3s (road_improvements), inn cost 35 (frugal_construction), housing cost 60 (stone_walls), farm cost 55 (forge_improvements), inn restock 7 each (brewing), market income +2 (scales_ledgers), inn income +5 (hospitality), research cost -25% (bookkeeping), tavern income +5 (tavern_keeping), export prices +1 per unit (banking), tavern income +3 (guilds), court fine +2 and crime reduction +2 (courts), research speed +25% (schools).
- Base values stay the same when no tech is researched.

## 8. Politics (Optional, Later Phase)

- Council of elders or guild masters.
- Laws: price controls, curfews, taxes, market rules.
- Factions: merchants, clergy, peasants, nobles.
- Alignment and values affect faction support.
- A law can change prices, crime, happiness, or trade.

## 9. Save and Load

- Save to local file. Multiple slots (save_0.json..save_9.json).
- Autosave on a timer (every 120 seconds of game time).
- Save includes: map, buildings, people, economy, time, tech. Per-building stock, per-inn state, worker assignments and the daily event log (T-068) are saved. Old saves load an empty event log.

## 10. UI

- Top bar (T-060): money, day and time, speed, population, happiness only. Sound, trade and court status are in the dashboard (F2).
- Left panel: build menu.
- Right panel: selected building or person details.
- Budget view: total income, total expenses and net; toggle with key B.
- Tech panel: 20 techs with group, cost, time and status; toggle with key T.
- Bottom: alerts and messages. Alert bar shows low food, low money, and unhappy residents.
- Tutorial hint: short hints at the bottom guide the first run. Tutorial v2 (T-028) adds guided objectives: five ordered objectives (place an inn, earn income, build housing, employ residents, research a tech) tracked by tutorial_step in main.gd. The step auto-advances when the current objective is met, and when all five are done the hint says the tutorial is complete. The TutorialHint label shows the current objective text. tutorial_step is saved and loaded; old saves start at step 0. No new keys; objectives never block player actions.
- Build menu (T-060, T-090): left panel with two sections, Buildings and Actions; selecting an item sets build_mode or triggers the action. The Show/Hide Build Menu button sits at the top of the panel, below the top bar, and the menu stays hidden until the button is pressed again. The goal panel sits to the right of the menu. A refused restock now shows its reason in the alert line for a few seconds. Keys stay as shortcuts; Town Hall and Brewery have no key. Developer tools are keys only (F1 debug, F2 dashboard, F3 god mode, F4 grant money in god mode). Zone buttons are removed (T-059).
- Build prompt (T-060): when a build mode is selected, a plain line above the tutorial hint says what will be placed and that Esc cancels.
- Help panel (T-060): toggle with F10 or the Help button. Lists the controls in plain words: pan, zoom, rotate, pause, speed, build keys, actions, cancel, help, dashboard, developer tools.
- Person hover info (T-053): hovering over a resident shows their name, age, origin, home, job, and the ale and food in their house larder with what they want. Hovering over a visitor shows their name and the building they want. A person on the hovered cell takes the place of the building text.
- Hover info (T-060): hovering over a building shows its name and a short info line (for an inn: level, occupied/rooms, appeal); empty ground shows nothing. A brewery with no grain also says "cart on the way" or "no road to grain" (T-087).
- Inn level (T-029): the Actions section has an InnLevel label (current level and the next upgrade cost) and an upgrade button. At level 3 the button shows the max state and is disabled.
- Sound: toggle with K (mutes sound effects and music together; the dashboard and the Sound button show on or off). Audio pass (T-032) adds named sound effects generated in code (build, upgrade, denied, income, restock, research) and one looping code-generated background music track on its own player, so sound effects do not cut the music off. No external audio files.
- Art (art pass, T-027): pixel-art sprites in assets/sprites/ for inn, tavern, market, housing, farm, counting house, courthouse, road, grass, and passerbys; buildings draw with a small lift and shadow; colored-rectangle fallback stays when a sprite file is absent.
- Performance pass (T-033): HUD labels update only when their text changes; hidden budget and tech panels skip their update work and the tech list updates only when its state changes; counting-house and courthouse counts are cached and refreshed at most every 0.5 s; business timers update in place; passerbys cache their unit direction and grid method checks; the spawner caches node references; the grid building dictionary is read without copying. Headless benchmark: `"$GODOT" --headless --path game --script res://tests/perf.gd` runs a small town (20 buildings, 40 passerbys) and a large town (100 buildings, 200 passerbys), 300 iterations each, and prints PERF avg_ms and PERF PASS (5.0 ms and 20.0 ms limits). T-033 result: baseline mean 3.389 ms, after mean 1.909 ms over 3 runs each.
- Trade panel (T-086): F6 or the Actions button. Shows market and town stock, prices, caravan state, buy/sell and import/export buttons, and a done or refusal line. Closes with F6 or another panel; hidden in the micro view.
- Daily event log (T-068): F9 or the Actions button. Scrollable panel. One entry per finished in-game day with income, expenses, net and key events (built, demolished, market day, caravan, research, shortages), plus today so far. Saved with the game; old saves load an empty log.
- Demolish (T-067): the building info panel has a Demolish button; the first click arms the confirm, the second confirms. Instant, with 50% of the current build cost back as income.
- Minimap (maybe later).

## 11. Realism Notes

- Use historical prices as base values, scaled for gameplay.
- Crops and goods follow real production chains.
- Occupations and roles follow historical town structure.
- Market and trade rules follow historical practice where fun allows.
- The game should try to be realistic, but not at the cost of fun, difficulty, or other experience.

## 12. Developer Tools

Developer-only tools, not shown to the player by default (Phase 12, T-020):

- Debug mode (F1): toggles an overlay label showing grid, building, passerby, population, money, research, caravan and cart state. It also draws the road path from the hovered building to its supplier for each good it uses (yellow) and every live cart route (cyan). With F1 off, no line is drawn (T-089).
- Dashboard (F2): panel with live money, income, passerbys, and population.
- God mode (F3): when on, building placement is free (no cost deducted). Grant 1000 money with F4 while god mode is on.
- Developer state is runtime-only and is not persisted in saves.

## 13. Values System (Hexagonal)

Six values: Military, Wealth, Science, Culture, Nature, Faith.

Definitions:
- Military: force, command, defense, war, logistics, coercive power.
- Wealth: accumulation, extraction, finance, trade, material surplus, economic capacity.
- Science: methodical inquiry, evidence, education, innovation, applied technology.
- Culture: expression, custom, art, identity, communication, institutions of meaning.
- Nature: wildness, instinct, ecological embeddedness, untamed life, terrain mastery, survival wisdom. Not "natural resources" or "agriculture" broadly.
- Faith: revelation, doctrine, sacred authority, devotion, religious institutions.

Hex arrangement (cycle order):

Military -> Wealth -> Science -> Culture -> Nature -> Faith -> Military

Opposite pairs (across the hex). They are threshold-gated inverses: each degrades the other only when the gap between them exceeds a threshold. Below threshold, no automatic penalty.
- Military <-> Culture
- Wealth <-> Nature
- Science <-> Faith

Complements (adjacent on the hex). Mutual baseline boosters. Each value has two complements.
- Military: Wealth, Faith
- Wealth: Military, Science
- Science: Wealth, Culture
- Culture: Science, Nature
- Nature: Culture, Faith
- Faith: Nature, Military

Complement effects (examples):
- Military-Wealth: wealth funds armies and logistics; military protects trade and order.
- Wealth-Science: wealth funds research; science yields productivity and new wealth.
- Science-Culture: science gives education and inquiry; culture gives communication and exchange.
- Culture-Nature: culture gives folklore and stewardship; nature gives symbols and identity.
- Nature-Faith: nature gives sacred groves and rites; faith gives protection and taboo.
- Faith-Military: faith gives morale and justification; military gives protection and patronage.

Neutral pairs (distance-2 on the hex): neutral by default; may become situational via events, policies, or institutions.
- Military-Science, Military-Nature
- Wealth-Culture, Wealth-Faith
- Science-Nature
- Culture-Faith

Core rules:
1. Two complements per value, always adjacent.
2. One opposite per value, across the hex.
3. Opposites are threshold-gated inverses.
4. Complements are mutual baseline boosters.
5. Distance-2 pairs are neutral by default.
6. Nature means wildness/instinct/ecological embeddedness, not "the environment" or "natural resources."

## 14. Environmental Events

Planned for a future distant version (D-009). No event code in v1.

- Events change the town and support environmental storytelling.
- Event system: start, spread, end, and messages in the message log.

### The Great Sickness (Working Name)

Our version of the Black Death. It is a mid/late-game event.

- Trigger: TBD.
- Spread: the sickness starts outside the town. Travelers on the road bring it in. At first it spreads through passerbys and inns. With residents, it spreads house to house.
- Effects: fewer passerbys, lower income, lower happiness. Later, with residents: sickness and death, labor shortage, higher wages, more demand for meat and quality goods, decline of serfdom (see REQUIREMENTS.md section 3 and research/historical.md section 13).
- Player response: close the inn; later, buy herbs and medicine, or build a hospital.
- Story: alerts and messages tell the event (for example "A traveler arrives coughing").

### Other Events

Famine, fire, or a hard winter can use the same event system later: TBD.

## 15. Needs and Wants (Inn and Tavern Consumers, v1)

- Needs: food (bread) and drink (ale). A consumer is fully served only when both are in stock.
- Wants: a better drink (ale) or a better meal.
- Effect on a visit: with both ale and food in the visited building's own stock it grants its full stock bonus and town happiness rises; with one in stock it grants a partial bonus; with none it grants base income only and town happiness falls. A visit never pulls goods from other buildings; carts refill the inn or tavern.
- Needs and wants are aggregate in v1; per-consumer tracking is deferred.

## 16. Market (v1)

- Market building (cost 150). Grants a small fee per passerby visit.
- Internal prices: buy ale 4, buy food 3, sell ale 2, sell food 1 (money per unit).
- Market trade stock pool (aggregate ale and food) is separate from building stock and is not a town goods pool. It holds goods for caravan import and export and is what a market purchase draws from.
- Caravans supply the market: every 30 seconds of game time, 5 ale and 5 food are added.
- Buy moves stock from the market trade pool into a market building's own stock; sell removes the good from building stock and adds it to the market trade pool. Both adjust money.
- With no market building, or no room for the whole purchase, a buy is refused and takes no money (T-093).
- Prices are fixed in v1; supply and demand adjustment is deferred.

## 17. Farm (v1)

- Farm building (cost 70). Key G places a farm.
- The farm runs on the generic business tick (see below). Every 60 seconds of game time each farm adds 5 grain to its own building stock. The agriculture techs raise the amount and shorten the interval.
- Grain counts as food in consumption: residents draw ale and food from building stocks (the town total) and use grain when food runs out. Farms thus affect happiness and reduce market dependence.
- Grain lives in farm stock (T-065). A brewery takes grain by cart. Houses haul grain as food when no building holds food. A tavern keeps its own grain stock, hauled by cart, for the farm visit bonus.
- Farms count as businesses for employment (4 residents per farm).
- Production chains (v1): farms can sell produce into market food stock (sell_produce) for money; tavern visits grant a small bonus when farm stock is above zero.

## 18. Generic Business Tick (v1, T-030)

- BUSINESS_DEFS in main.gd is the one place that defines a business: its inputs, outputs, interval, upkeep and cost. get_business_def() reads it.
- _process_businesses() is the one production tick. It runs with game time, so a paused game or a missing TimeSystem stops it. Each building with a definition keeps its own timer in `business_timers` (cell -> seconds).
- A cycle needs every input and room for every output in the building's own stock before it starts; it first orders missing inputs by cart from the nearest building with stock and a road path (T-087). If an input is still missing or an output would exceed GOOD_STOCK_CAP, it stops. Then it pays upkeep from money into total_expenses, takes the inputs and adds the outputs. A building type with no definition does not tick.
- v1 definitions: farm (no input, 5 grain every 60s, no upkeep) and brewery (3 grain to 1 ale every 30s, upkeep 3).
- A new business is one entry in BUSINESS_DEFS, a cost, a grid look and a build menu row. The tick does not change.

## 19. Brewery (v1, T-030)

- Brewery building (cost 140). No key: place it from the Build menu.
- Every 30 seconds of game time it turns 3 grain into 1 ale and pays 3 money upkeep.
- It stops when grain is short, when the ale stock is full, or when money is below the upkeep.
- Brewery ale sits in brewery stock; inns and taverns pull ale from the nearest building with stock.

## 20. Courthouse (v1, T-025)

- Courthouse building (cost 150). Key J places a courthouse.
- Every 60 seconds of game time each courthouse holds a court session: collects a fine of 6 money and lowers crime by 5.
- Crime rises by 1 on each consumption tick when residents are unemployed (cap 100).
- Curfew law: toggle with key U; requires at least one courthouse. While active, each court session lowers crime by an extra 3 per courthouse and lowers happiness by 0.5.
- Crime, curfew state, and court timer are saved with the game.

## 21. Housing and Residents (v1)

- Housing building (cost 80). Each house holds 4 residents.
- Resident count = housing count * 4 (aggregate).
- Housing provides capacity (4 per house). Residents are admitted from passerbys at an inn when capacity is available, for a residency fee. Residents are employed at existing businesses; each business holds 4 workers. Workers auto-assign to open slots; unemployed residents lower happiness.
- Consumption: every 60 seconds of game time, each house consumes 1 ale and 1 food from its own larder, and grain counts as food (T-088). The larder is refilled by cart from the nearest road-reachable building, so a house whose road is blocked stays hungry. When every house is served, happiness rises by 0.5; when no house is served, it falls by 1.0; a partial result lowers it by 0.1 (T-053).
- Wants drive income (T-053): each house wants 4 ale and 4 food. Rent is 1 money per employed resident, scaled by the share of houses whose wants are met: full rent when every house is served, none when no house is served, and a proportional part in between. `get_want_satisfaction` reports that share.
- Residents are aggregate in v1 for economy (count, consumption, rent, workers). Per-resident tracking v1 (T-034) stores individual records (id, name, origin, age, housing cell, employed building) without changing the aggregate economy. add_resident is called when a passerby is admitted. Records persist across save/load (old saves load empty).
- Resident movement as entities v1 (T-037): residents can move as entities (resident.gd) with 8-direction travel, speed 60, despawn on grid bounds. main.gd exposes spawn_resident_entity, get_resident_entity_count, clear_resident_entities. Entities are tracked in resident_entities and persist across save/load (positions). Aggregate economy stays unchanged. Rendering uses the passerby sprite as a placeholder.
- Needs and wants depth v1 (T-035): resident needs for food and drink are tracked (get_resident_needs). Consumption reacts to shortages (happiness falls) and surpluses (happiness rises).
- Residency v2 v1 (T-038): town hall building (TOWN_HALL_COST 200) handles residency applications. has_town_hall() checks for a town hall; apply_for_residency() admits one resident when a town hall exists and housing capacity is available, for RESIDENCY_FEE. The v1 inn-visit admission path remains for compatibility. Building type "town_hall" is placeable via try_place_building and drawn in the grid.
- Values system v1 (T-036): six town-level value scores (Military, Wealth, Science, Culture, Nature, Faith) with hex relation tables. Complements boost when both are at or above 50; opposites apply a threshold-gated penalty when their gap exceeds 30. Getters: get_values, get_value, set_value, get_value_complements, get_value_opposite, get_value_harmony, get_value_happiness_bonus. Scores are saved and loaded (default 0). Per-resident value assignment is deferred.
- Population depth v2 (T-039): demographics. Resident records carry an age field (child/adult/elder, default adult). add_resident accepts an age parameter. get_demographics() returns counts by age group (children, adults, elders). Age is persisted across save/load (old saves default to adult). Aggregate economy stays unchanged. Economy balance: the tavern farm bonus now consumes 1 grain from town stock when granted, so the farm-to-tavern exchange is costed rather than free money.
