# Inspirations: Media That Shaped "royaume"

Media (games, manga/anime) that inspired the design of "royaume" (medieval town management sim). Each entry: what it is, core loop, key mechanics, why it compels, and lessons for our game.

---

## 1. Minecolonies (Minecraft mod)

**What it is.** Open-source Minecraft mod by Let's Dev Together (LDT), a non-profit community. Lets you found and govern a colony inside Minecraft with NPC workers, specialized buildings, a town hall, and multiplayer permissions. Pitch: you are "the designer, administrator and boss" of a town that grows at your own pace.

### Core loop
1. Found colony: place Town Hall, receive first four citizens.
2. Build housing and essentials: residences raise citizen cap, food/dining halls feed colonists, mines supply stone/ores, warehouses and couriers move goods.
3. Assign workers and place building orders: Builder constructs/upgrades buildings block-by-block from blueprints using stored/delivered resources. A Builder can only build other huts up to their own hut's level.
4. Let requests resolve automatically: workers request items; others craft; couriers deliver. Player steps in only when the chain cannot solve itself.
5. Grow, upgrade, research, defend: population expands via beds and Tavern recruits; buildings upgrade; research unlocks larger settlements; raids stress the colony.

### Key mechanics
- **Colonists and jobs:** citizens have skills/traits; higher skills = faster/more efficient. Skills increase through work but are capped by home level (level 1 caps skill at 20; level 5 at 99). Work stops at night, in rain/snow, or if a citizen died the previous in-game day.
- **Buildings and construction:** huts have levels; Builder's Hut level gates what other buildings can be upgraded to; buildings require specific materials; construction is a real time-and-labor process, not an instant purchase.
- **Requests and production chains:** built around a Warehouse and Couriers. Citizen checks inventory/hut/racks first; if missing, requests item. If in warehouse, courier fetches/delivers. If not, game looks for a citizen who can craft it and recursively requests ingredients. Example: Builder needs oak stairs -> Carpenter can make them -> requests oak planks -> if none, requests oak logs -> Carpenter makes planks then stairs. Unfulfillable requests become manual requests (red gear over citizen's head); mayor can deliver directly or put in warehouse. Clipboard lists requests; building priority controls pickup order.
- **Food and saturation:** citizens have saturation that drains via work and sleep; higher-level workers lose more at night. Well-fed citizen heals faster and levels better; at zero saturation they stop working, stop leveling, get Slowness, repeatedly ask for food. Food is tiered; citizens will not eat food below the requirement set by residence level. Vanilla food carries a penalty. Crops are biome-limited; some high-tier dishes need ingredients from multiple biomes, pushing trade between colonies. Without a Dining Hall, citizens must be fed manually.
- **Happiness:** both colony-wide and individual. Higher colony happiness improves starting level/skills of new colonists; higher individual happiness raises max Intelligence reachable at Library. Colony happiness depends mainly on security, housing, saturation, with partial progress counting. More guards per citizen and higher-level residences improve it. Negative factors accumulate at night: sickness, homelessness, unemployment, having nothing to do, failing to reach bed, injury, mourning after a citizen dies. Surviving a raid without losing colonists gives a colony-wide boost.
- **Raids:** hostile attacks spawn at night, generally outside the colony, with warning messages and progress UI. Larger colonies can face multiple waves or groups from different directions. When a raid is active, colonists stop working and run home. Raiders break doors, target guards and colonists, path toward hut blocks; they can break blocks, place ladders/blocks, swim through water/lava. Raid type depends on biome (Nordic, Mummy, Pirate, Amazon, Barbarian). Defeating raiders yields equipment and sometimes Ancient Tomes. If colonists die, their family mourns and does not work that day; guards are not mourned. Raid difficulty increases as you defeat more raiders and develop the colony (exact scaling not publicly known).

### Why it compels
- Visible automation: colonists walk, haul, craft, build, eat, sleep, defend. Colony feels like a living machine.
- Recursive supply chains turn "my builder needs stairs" into a chain of dependencies solvable by other workers.
- Construction as spectacle: buildings rise block-by-block from blueprints; upgrading is an observable project.
- Meaningful constraints: housing caps population and skill growth; food quality tied to residence level; worker traits matter; Builder's Hut level is a bottleneck for the whole town.
- External pressure and stories: raids interrupt the calm building loop, force defense investment, create consequences (mourning, lost production).
- Player authorship: full control over layout, worker count, housing, hiring/firing, pace.

### Lessons for "royaume"
1. Make supply chains explainable: show a citizen's need, the recipe chain, and the missing link plainly.
2. Use a central stockpile plus visible hauling: warehouse and couriers make distance and priorities matter (carts, roads, haulers).
3. Tie growth to both beds and jobs: population rises because housing and work exist, not just time. Tavern recruitment as an active choice.
4. Make needs tiered and legible: food quality tied to residence level gives an aspirational ladder and a reason to build better farms, kitchens, trade routes.
5. Use happiness as a feedback system, not a single meter: break into security, housing, food, employment, health, social factors; partial improvement counts; effects concrete (better recruits, better learning, productivity).
6. Turn raids into stress tests for the whole economy: a raid reveals whether food, housing, guards, worker assignment hold up.
7. Keep the player as administrator, not micromanager: automate by default, expose bottlenecks, allow direct intervention.
8. Design around one clear bottleneck per phase: MineColonies uses Builder's Hut as an early gate.

**Could not verify:** exact raid difficulty scaling not publicly documented; current balance/version details.

---

## 2. Don't Starve Together (Klei Entertainment)

**What it is.** Klei's standalone multiplayer expansion to Don't Starve: an "uncompromising wilderness survival game" where players "fight, farm, build and explore," cooperating or alone in a procedurally generated world called "The Constant."

### Core loop
Gather -> craft -> build -> survive the night -> prepare for next season -> explore for better resources -> repeat. Death is always close: darkness, hunger, cold/heat, monsters, sanity all kill. The world is the antagonist.

Official verbs: Explore, Fight, Farm, Build, with seasonal bosses, shadow creatures, farm crops feeding back into survival.

### Mechanics
- **Survival meters:** Health, hunger, sanity coupled. Starving drains health; eating can restore or damage sanity; food spoils in stages, losing value and eventually hurting sanity.
- **Seasons:** Four seasons form the calendar: Autumn/Spring milder, Winter freezing + scarcity, Summer overheating + wildfires. Players stockpile in mild seasons for harsh ones.
- **Sanity:** Darkness, monsters, rain, bad food, isolation reduce sanity; daylight, sleep, cooked food, flowers, friendly company restore it. Low sanity spawns shadow creatures.
- **Food and farming:** Foraging, hunting, trapping, cooking, farming. "Reap What You Sow" update made crops seasonal, nutrient-dependent, stress-sensitive: tending, watering, crop choice, rotation improve yields.
- **Crafting:** Recipes unlocked by prototyping at knowledge structures (Science Machine, Alchemy Engine); once prototyped, item craftable anywhere. New prototypes grant sanity boost.
- **Base building:** Structures support survival and production (fire pits, crock pots, drying racks, ice boxes, farms, storage, science stations). Bases lootable/destructible by bosses and fires.
- **Multiplayer:** Private/public servers; co-op share a world. Death turns player into ghost until revived; team can resurrect. Server playstyle presets tune difficulty.

### Why it compels
1. Punishing systems teach better than tutorials: Klei rejected tutorials/achievements; reward is knowledge gained from failure.
2. Intrinsic goals beat quest lists: explicit quests made players optimize narrowly and stop when list ran out; removing them let discovery drive motivation.
3. Every system feeds another: food -> sanity -> combat; seasons -> food; crafting -> both. Emergent stories and hard trade-offs.
4. Distinctive tone: Gorey/Addams-style art and dark comedy make bleak survival charming.
5. Loss creates meaning, co-op softens it: permanent-feeling death makes preparation matter; ghost revival keeps group stories going.

### Lessons for "royaume"
- Make the calendar the antagonist: structure years around preparation for harsh seasons; let players read coming winter in stores/workforce.
- Use coupled meters, not parallel bars: food -> health -> productivity; morale/faith -> unrest -> migration; sanitation -> disease -> labor.
- Turn knowledge into infrastructure: prototyping at a workshop permanently unlocks a recipe for the town while costing materials and creating morale payoff. Knowledge becomes a civic asset.
- Let food be a logistics chain, not a resource node: spoilage, preservation, crop seasons, soil nutrients, labor allocation. A granary matters because grain rots without it.
- Permit expressive building, then threaten it: fires, raids, disease, winter make choices vulnerable. Base layout is a statement and a liability.
- Resist the quest log: give readable needs and systemic pressures; let players form their own goals.
- Design failure as a lesson, not a reset: a collapsed settlement should leave the player understanding why.
- If multiplayer, make death social: ghost/revival creates interdependence.

**Could not verify:** exact current season lengths/tuning (version-dependent); player retention claims are design interpretation.

---

## 3. Oxygen Not Included (Klei Entertainment)

**What it is.** Subterranean colony sim on an asteroid. Scarcities of oxygen, warmth, sustenance are constant threats. Guide colonists from "simply surviving" to "thriving."

### Core loop
Minute-to-minute: dig out starting biome for materials and space; build life-critical rooms (toilet -> cots -> food -> oxygen -> power); research next tier; print more Duplicants; expand into new biomes. Resources deplete with first breath, so dig fast. Structural point: closed system (one asteroid, finite water/air/space), so goal is "become sustainable before you run out."

Pacing rule: "Don't expand too fast too early" (including accepting new Duplicants), because more dupes spread small oxygen/food supply thinner; first build is an Outhouse because bladders fill once per cycle.

### Mechanics
- **Resources and closed-loop economy:** every tile a limited resource; mass conservation: "Everything that has an input needs to have some kind of output, so that all the air, minerals, energy, and so forth can keep flowing around in these ecological and industrial cycles." Tuning new content without breaking balance described as "extremely challenging." "Extreme Recycling": waste -> fuel, unbreathable gas -> air, critters -> food.
- **Duplicants (people as systems):** unique per-run traits (positive/negative), interests (1-3, boosting starting attributes, XP gain, +1 Morale on related skills), needs (calories, bladder, sleep, oxygen, temperature comfort). Not directly commanded; player assigns errands/priorities and dupes route themselves. Stress at 100% makes them unresponsive to orders.
- **Jobs/skills:** Duplicants level by doing: passive + active XP -> skill points -> skill tree. Skills gate capabilities (hard digging, plumbing, conveyor rails, exosuit use) and boost attributes; a skill's tier adds to that dupe's Morale requirement, discounted if it matches an interest. Specialization is a morale cost, not a free upgrade. Must build decor, leisure, better food, rooms to afford specialists.
- **Stress:** numerical causes (low oxygen, soggy feet, popped eardrums, cold/heat, full bladder, interrupted sleep, death/mourning, low Morale, Red Alert). Relief from sleep, high Morale, chitchat, massage, medicine, good food. At 100% stress expressed as per-dupe behavioural archetypes, telegraphed from 60%: Vomiter (pollutes water), Destructive (damages machinery), Binge Eater (eats 2000 kcal x3), Ugly Crier (-Decor), Banshee (stresses others). One stressed dupe can cascade into colony failure.
- **Systems simulation:** simultaneous gas pressure/flow, liquid plumbing, temperature/heat transfer, power grids, germs/disease, critters, with overlays. Thermodynamics ("too cold and you'll freeze, too hot and you'll fry"), "Complex Gas and Liquid Simulations," "Power Grid Simulations" with runoff/overloads/meltdowns, Oxygen overlay showing air moving in real time. Design process bottom-up: "Much of the early design was bottom up, creating the temperature, pressure, and chemical simulations... and developing the gameplay within the challenges that simulation provided." "We started by playing with systems and figuring out what interesting challenges emerged." Honest caveat: "mostly an illusion" - "Other than the way fire spreads, there's very little simulation running under the hood; the rest is simple behaviors and magic happening just off the player's screen." Perceived complexity is what matters.
- **Automation:** Automation Upgrade added Boolean logic: AND/OR/XOR/NOT, Buffer and Filter gates, plus Thermo, Atmo, Liquid and Clock sensors driving shutoffs, so players can "build your own logic circuitry" and "run your base at absolute peak efficiency." Physical/tile-based: Automation Wire occupies tiles, gates are 2x1/2x2 buildings, sensors read gas pressure, temperature, light, germ count, conveyor contents; logic is a late research tier ("Advanced Automation," "Computing"), plus Memory Toggles and conveyor meters/rails for material logistics. Later: Meter Valves for precise amounts, conveyor-rail techs moved earlier in tree.
- **Base building:** rooms/buildings interface to every system: toilets/wash basins (germs), cots and decor (stress), farm tiles/grills (food + water), Oxygen Diffuser -> Electrolyzer (oxygen + hydrogen byproduct), manual generator -> battery -> grid, insulated tiles and airlocks to seal biomes, storage bins. Klei keeps evolving rooms as morale architecture: Kitchen/Spice Grinder and Banquet Hall room type granting "a large Morale boost."

### Why it compels
- Layered, persistent problems rather than one puzzle: "no particular obstacle is supposed to be particularly difficult - it's the layering that makes intense decisions... Each need is not so difficult, but it's easy to let something slip while you're working on your next megaproject." Suffocation stays a threat even after oxygen "solved."
- A machine for generating engineering problems: converting one rig to solve another problem feels like mastery, but "the solutions never hold... there is no true equilibrium in ONI."
- "Happy disasters": players set own goals; sim kicks back in unexpected ways; system must keep fighting back so no perfect solution exists.
- Learn-by-doing, minimal tutorial: teach through gameplay, discovery, UI rather than hand-holding.
- Readable data is the real design problem: "you can't really know if you're set up without trying it a bunch of times... we try to visualize the data in such a way that players can make an informed guess," and "if they fail, try and make that fun."
- Characters make abstract failure funny and personal: distinct stress responses turn a spreadsheet error into a vomiting dupe contaminating drinking water.

### Lessons for "royaume"
1. Pick one physical, conserved medium and simulate it honestly: water and mills, grain and spoilage, firewood/charcoal and heat, waste and disease, roads and haulage - make them flow, accumulate, be conserved rather than abstract counters.
2. Design a closed loop with a recycling ladder: early brute-force consumes finite stock; mid-game converts waste streams into inputs (cesspit -> fertiliser, waste wood -> charcoal, offal -> tallow).
3. Make survival needs persistent and layered, not a tech-tree finish line: winter, feasts, plague, fire keep recurring so a solved need degrades into a quality problem.
4. Let citizens be indirect: errands, priorities, skills, schedules; emergent pathing/hauling create stories.
5. Couple specialisation to a social cost: every skill tier raises that dupe's Morale requirement, so a master smith needs better housing, food, ale, decoration. Job system becomes engine of town-building/culture game.
6. Express pressure as character behaviour, telegraphed: stress archetypes (drunk, brawler, glutton, heretic, gossip) visible before firing, with social contagion. Beats an unrest percentage.
7. Invest in overlays and legible data: heat/fire-risk, water, sanitation/disease, haulage-distance, "why is this villager unhappy" lenses.
8. Save player-built logic for late game, keep it physical: medieval analogue: water-driven linkages, bell/clockwork signals, guild charters and standing orders automating hauling, brewing, watch rotations.
9. Make expansion a trap you chose: accepting migrants and founding new districts before infrastructure supports them.
10. Prototype systems bottom-up, then author challenges on top: build sim first, play, see what problems emerge, then add buildings/needs that force caring about that subsystem.

**Could not verify:** exact balance numbers (kcal, stress %, XP curves) version-dependent; ONI has no formal job-assignment interface (errands/priorities); no GDC talk text found (two 2017 Game Developer interviews predate 1.0).

---

## 4. Dungeon Meshi (Delicious in Dungeon) - manga/anime

**What it is.** Manga by Ryoko Kui (anime adaptation). Laios' sister is eaten by a red dragon in the dungeon; he returns with no money or food and declares "Food shall be self-providing from within the dungeon!" - "Slimes, basilisks, mimics and even dragons... while eating those that attack you." Tagline: "to eat, or to be eaten." The monster diet is forced by economics, not whimsy: they lost gear/food and can't afford supplies, so they cannibalise their own expedition budget.

### World and economy
- A dungeon on a quiet island turned a village into a major trade hub: weapon shops, corpse-retrievers, guilds, elf-dwarf territorial disputes, a lord plus veteran Tansu deliberately subsidising deeper expeditions for their own ends. Logistics (sell gear vs buy rations, cut party size) on-screen.
- Saturated mana makes death reversible: dying in the dungeon traps the soul, so resurrection is cheap. Eating someone forecloses it - food, mortality, economy interlock.
- Early floors already stripped of treasure, pushing adventurers deeper and riskier - explicitly acknowledged depletion economy.

### Food and ecology
- Recipes list ingredients, quantities and nutritional values; Kui set out with theme of shokuiku ("food education") - not preaching, "something like a mother telling kids how to eat properly."
- Kui's method is monster-first: start with what lives on floor 1 (slimes, giant insects), then ask "what recipe can I make?"
- Deliciousness treated as ecological signal: dungeon monsters taste better than surface equivalents - a nod to the dungeon's "fearsome and unrestrained vitality."

### Monster ecology
- Monsters are animals with habits, not spawn tables: slime anatomy/internal organs and how it attacks your breath; basilisks have two heads that confuse the body and lay unfertilised eggs every few days (become an omelette).
- Kui reasons from niche to form: what would a treasure bug feed on, how would it live, so what shape is it?
- Full food webs: producers -> slimes/bladefish -> kelpies/mermaids -> krakens; coin bugs parasitise mimics and leave "gold" behind, spreading species via adventurers; giant frogs have immunity to tentacles that colonise trap-holes in walls; walking armour is a colony of edible molluscs.
- Stewardship mechanics: Senshi farms vegetables in soil of animated golems, trades them to orcs, "pays back" the floor by cleaning latrines, using wastewater as fertiliser. Over-harvesting small monsters collapses mid-tier predators and produces erratic, dangerous consequences (a kraken).
- Dungeon behaves like an organism with an immune system; adventurers' own activity (displacing monsters, importing surplus food) can spike populations and drive monsters onto the surface; elves' Canaries respond with culls.

### Tone
- Premise is a joke that lets serious things in: co-interviewer credits "silly title" with setting readers' expectations that the work "won't lecture you about difficult things." Kui chose shokuiku frame; plot built on simple skeleton (rescue princess, beat wizard, become king) that expanded into something much darker.
- Kui says she didn't want the ending too serious, wanting it "purely enjoyable."
- Comedy sits next to real dread: Marcille's disgust running gag; eating thematically loaded (prey whose predator is someone else).
- Kui's information discipline: avoids names, numbers, calendars, currencies that would force readers to convert values; avoids explaining in text what art can show.

### Why it compels
- Core appeal is extrapolation, not novelty: monsters and meals reasoned out; nobody in a supposedly mundane world ever goes hungry or sleeps - food is how the setting earns its realism.
- Re-asks RPG conventions: a dungeon crawl usually grants monsters "minimal agency, existing only in relation to the party"; here they are organisms in a web, and the harvest is an intervention in that web.

### Lessons for "royaume"
1. Model calories, soil and waste, not just coin: every ingredient has a producer, a preparation and a leftover; waste is an input (goat manure, wastewater, vegetable scraps). Food chain as closed loop where town's sanitation, farms, monster populations are one system.
2. Let the map deplete and re-tier: Tansu's warning that shallow levels are cleared and you must go deeper is a ready-made pressure curve: harvested zones shift demand outward, raise risk, force political decisions (subsidies, permits, culls).
3. Give the wild a metabolism: predator/prey pairing, scavengers, parasites, an "immune system" pushing back against over-harvest; tie collapse to visible consequences so "don't take more than you need" is economics, not a morality pop-up.
4. Derive local culture from ecology, not reverse: Kui's floor-first workflow (what lives here -> what food does it yield -> what does that say about the people) can generate cuisines, guilds, taboos, trade goods per region/biome.
5. Make death a ledger line: cheap resurrection plus "eaten = unrecoverable" produces corpse-runs, retrieval services, insurance-like guild contracts, moral friction with neighbours who find your diet distasteful.
6. Tone: warm kitchen, cold arithmetic: surface voice comic and domestic (mug recipes, bickering, bureaucratic resignation letters); numbers and logistics concrete; dark material emerges from honesty rather than melodrama.
7. Don't over-explain: Kui's rule - no calendars, no exchange rates, no regional names needing translation - generalises to UI: show the stew and the hearth, not a spreadsheet of lore proper nouns.
8. Let the player be edible: thematically, tension comes from demi-humans no longer outside the food chain. A settlement sim where winter, predators or famine can actually eat your town reads as more serious than one where threat is only armed.

[NOTE: Dungeon Meshi compels me because ]

**Could not verify:** concrete in-world numbers (currency, wages, taxes, grain prices, exchange/trade terms); precise mechanics of dungeon's mana/energy budget and monster population replenishment; whether Adventurer's Bible World Guide contains specific "economy" section.

---

## Cross-cutting: inspiration -> design takeaways

| Inspiration | Strongest transferable idea |
|---|---|
| Minecolonies | Recursive, explainable supply chains with a central stockpile and visible hauling |
| Don't Starve Together | Coupled meters and a calendar as antagonist; intrinsic goals over quest logs |
| Oxygen Not Included | Closed-loop physical economy; specialisation as a social cost; telegraphed stress archetypes; overlays as product |
| Dungeon Meshi | Ecology as economy: depletion, food webs, waste recycling, tone of warm kitchen + cold arithmetic |

## What I could not verify (inspirations)
- Minecolonies: raid scaling formula not public; version/balance details.
- DST: current season tuning version-dependent; retention claims are interpretation.
- ONI: exact balance numbers version-dependent; no formal job-assignment interface; no GDC talk text.
- Dungeon Meshi: no canonical numeric tables; ecosystem mechanics documented via secondary analysis.
EOF