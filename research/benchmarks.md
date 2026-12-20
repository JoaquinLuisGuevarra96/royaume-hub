# Benchmark Research: Medieval Town / City Management Sims

Date: 2026-12-17. Sources: official developer pages, wikis, Steam pages, and reviews cited per game.


## Methodology and scope

**Purpose.** These benchmarks inform the design of "royaume" (medieval town management sim). Each entry is based on official sources (developer pages, wikis, Steam pages) plus attributed reviews where noted. Claims are tagged by source type.

**Selection criteria.** Games chosen because they overlap with at least two of: medieval/historical setting, town or city management, production chains, population as a system, or organic layout. Cities: Skylines is included as a UI/feedback reference despite its modern setting.

**Scope notes.**
- Features, balance, and build state may have changed since the cited sources (especially Early Access titles: Manor Lords, Ostriv).
- "What I could not verify" sections record gaps rather than guessing.
- Weaknesses attributed to reviews are labeled as such and are not treated as established facts.

**Comparison dimensions used:** core loop, population model, production chains, layout model, trade, progression, UI legibility, scope, and lessons.


## 1. Banished (Shining Rock Software, 2014)

**Positioning.** Survival-focused town builder. Players lead exiled settlers and try to keep them alive while growing a village. Core hook: **people, not buildings, are the key resource** — villagers age, work, have children and die, so housing alone does not create instant population growth.

- **Core loop:** build, allocate workers, provision, adapt. Place buildings and work areas; assign villagers; gather and craft goods; monitor inventories and workforce; adjust as needs or hazards change.
- **Resources/production:** buildings buildable when materials available, no skill-tree gating. Production chains (materials -> tools/clothing). Map-to-map scarcity varies; mining/quarrying land competes with expansion.
- **Population/labor:** villagers born, grow, work, form families, die. 20 occupations (farming, hunting, blacksmithing, teaching, healing). Growth via families and immigration.
- **Seasons/risk:** winter prep core pressure; starvation, disease, hypothermia, harsh winters, dry summers, dangerous jobs.
- **Trade:** no money; visiting merchants barter; trade important for livestock and crop seeds; merchants can bring illness. Settlements isolated (no player-run town network).
- **Scope:** self-sufficient settlement, not a grand kingdom; developer described smaller, more intimate town-building than SimCity; no combat/castles in pre-release Q&A.
- **UI:** job assignments revised for sensible worker placement; UI code ~20% of game-level code; UI system redesigned later.

**Strengths:** tight labor/food/materials/population links; multiple viable survival approaches; long-term planning pressure from population turnover and scarcity.

**Weaknesses:** open-ended with little formal progression (no skill trees); narrow scope (no politics/military/inter-settlement); isolated settlements limit economic scale; documented pathfinding inefficiency in large sprawling towns.

**Lessons:** make population part of the economy; keep production chains legible; use seasons to reshape priorities; offer freedom plus direction (optional goals/milestones); treat logistics/UI as core; choose intended scale explicitly.

## 2. Foundation (Polymorph Games)

**Positioning.** Medieval settlement builder prioritizing organic-looking growth and player-authored architecture alongside a substantial production-and-needs economy. Trade-off: simulation can become hard to read/manage as town grows.

- **Core loop:** place Village Centre; assign villagers to workplaces; shape settlement as housing/services attract growth; workplaces gather/process goods; villagers consume to meet needs.
- **Zoning:** paint functional areas (housing, gathering, extraction); buildings and foot traffic shape layout/paths; zones can overlap.
- **Population:** immigrants take jobs and consume goods; needs include water, food, housing; unmet needs reduce happiness and can cause departure; higher ranks have more demanding needs.
- **Economy:** resources from production, trade, quests, military; production buildings gather/transform; trade routes with player-set import/export limits; travel time affects production and access.
- **Progression:** Common path + three estates (Labour, Kingdom, Clergy) unlock tech via prosperity/splendour/gold/influence; 1.0 added configurable rulesets and aspirations.
- **UI:** HUD surfaces selected resources/finances; Compendium lists recipes; Royal Book handles resource/trade info. Reviewers report unclear warnings/logistics; developer planned clarity improvements.

**Strengths:** distinctive gridless building, natural paths, customizable monuments; economy and population reinforce each other; flexible audience fit via rulesets.

**Weaknesses:** legibility lagging complexity (unclear warnings, hard-to-follow logistics); organic growth working against efficient logistics; less direct control over housing/pathing.

**Lessons:** make town beautiful through its rules but allow correction; pair every complex system with clear diagnosis; scale management tools with economy (filtering, chain views, stock targets); treat population as economic system; offer distinct play styles; make customization functional as well as expressive.

## 3. Manor Lords (Slavic Magic, Hooded Horse)

**Positioning.** Medieval town-and-region management with real-time tactical battles. Distinctive pitch: organic, historically inspired settlement-building plus interconnected labor, seasonal production, trade, warfare. Developer describes it as city-builder with battles, smaller scale, relaxed pace. Not grand-strategy.

- **Core loop:** build infrastructure, gather food/fuel/materials, house families, assign jobs, balance household needs vs production/trade, then specialize/expand. Seasons and winter supply create recurring cycles. Military threats force choice between militia (pulls labor) or mercenaries (costs wealth).
- **Town planning:** gridless placement/rotation; roads/terrain shape town; burgage plots for housing; larger homes support backyard production (vegetables, chickens).
- **Agriculture:** farms tied to land fertility and seasonal calendar; labor for plowing/sowing/harvesting; crop rotation/fallow for declining fertility. Dev advises against early farming priority (heavy labor/infrastructure).
- **Economy:** production chains; import/export; regional wealth (villagers) vs lord's treasury (mercenaries, taxes) separate.
- **Combat:** real-time battles on same map; militia/retinues/mercenaries; casualties matter (soldiers from population). Battles not as large/frequent as some expect.
- **UI/management:** surfaces population/job assignment, living space, approval, public order, regional wealth, livestock, supplies, settlement progress, stock vs surplus. Speed controls, hotkeys, help. Output/consumption deliberately obscured in many cases.

**Scope:** Early Access launched April 26, 2024; major mechanics present, content/polish/balance/bugs remain; no set date to leave EA. Developer rules out Europe-spanning grand strategy.

**Strengths:** strong identity (gridless, terrain-aware, burgage plots); systems reinforce each other; expansion trade-offs (resource differences, fertility/forest/wildlife effects); combat economically consequential.

**Weaknesses:** EA incompleteness (walls, WIP options, goods with little use beyond export); management legibility (opaque output/consumption); labor/timing pressure (farming heavy, seasonal constraints); narrower strategic scope than presentation implies.

**Lessons:** make place-making a core mechanic; connect households to economy; use seasons for planning rhythms; make conflict costly to town; expose enough info for informed decisions; be precise about scope and unfinished features.

## 4. Ostriv (yevhen8)

**Positioning.** 18th-century Ukrainian town-building and management sim. Prioritizes believable, organic settlement growth and hands-on economic simulation over combat or fast-paced scenario play. Key differentiators: freeform town planning, visible physical logistics, seasonal and household-level detail.

- **Core loop:** plan -> build -> staff and supply -> meet needs -> grow or adjust. Housing/workplaces, connect gathering/production/storage/transport/local markets; households and businesses need goods; workers/materials must reach right places; seasonal farming, winter, trade affect sustainability.
- **Resources/production:** farming includes crop rotation, soil nutrients, ploughing, seasonal timing; production chains raw->goods; storage, spoilage, transport constraints. Dev balances historical research with playability.
- **Buildings/layout:** no rigid grid/angle restrictions; town around terrain; irregular streets/blocks; buildings are functional parts of networks.
- **Population:** people and families with jobs and household needs, not just aggregate; gardens feed households and produce goods for sale; later features add basic health/illness/perishable goods.
- **Economy:** local market stalls, household finances, wages, taxes, imports/exports, trade infrastructure; alpha trade system basic; negotiations/discounts/reputation/statistics on roadmap (planned, not shipped).
- **UI/management:** exposes operational details (market products, family income, missing construction resources, workforce/vacancy) rather than hiding behind automation.

**Scope/status:** Early Access; stated ambition includes sandbox building and story campaign; Steam identifies incomplete. Longer-term: more production chains, improved trade, civic/social systems, more stats, more maps, modding. Combat explicitly not planned (focus on city building, economy, social aspects).

**Strengths:** distinctive town identity (freeform); systems reinforce setting; readable tangible activity (construction/material movement); strong niche positioning (no combat dilution).

**Weaknesses:** onboarding/cognitive load (detailed logistics control); pacing/feature completeness (slow dev, delays, possible crashes); expansion burden (more realism = more to track); limited appeal outside niche.

**Lessons:** make spatial freedom a core promise; make logistics legible before deep; tie historical flavor to decisions; build clear growth rhythm; budget for support/iteration.

## 5. Cities: Skylines (Colossal Order, 2015) — original, not CS2

**Positioning.** Modern municipal city simulator, early settlement to large city. Emphasis on land use, roads/transit, utilities, public services, city finances, citizen needs — not historical town-life or dynastic simulation.

- **Core loop:** build, grow, balance, expand. Lay roads/infrastructure; zone land; attract residents/businesses; meet service needs; balance budget and land-use demand; unlock services/expansion at milestones.
- **Zoning:** residential/commercial/industrial-office zones; buildings develop over time; demand bars (industry needs workers and buyers; commerce needs customers); imbalance -> unemployment, business failure, unhappy residents.
- **Traffic/transport:** roads serve movement and zoning; public transport, road layout, congestion major planning concerns. Dev retrospective: original traffic AI agents chose destinations by proximity, then stuck to chosen route even under congestion.
- **Economy/services:** mayor balances income/expenses; utilities and public services (education, police, fire, healthcare); citizens react to city conditions.
- **UI:** tool-panel-led: choose service/road tool, place/adjust; map, demand bars, milestones, budget readouts; advisor panel tips.
- **Scope:** base-game buildable area 9 of 25 map tiles (Remastered up to 25). Auto-growing zoning gives less direct control per building than placing/managing lots.

**Strengths:** legible feedback loop (zoning demand, finances, service needs); build-then-grow rhythm; transport/service remit makes layout consequential.

**Weaknesses:** base tile limit; less direct control per building; traffic AI route-sticking under congestion.

**Lessons for medieval sim:** readable needs/consequences (small set of indicators); build-then-grow rhythm with option to hand-place important buildings; movement as planning problem (bottlenecks at gates/bridges/markets); services with visible reach and cost; progression as historically grounded stages (hamlet -> chartered town -> market center -> fortified hub) rather than denser zones.

## Feature comparison matrix

Legend: Strong = clearly present and central; Partial = present but limited; None = not a focus.

| Dimension | Banished | Foundation | Manor Lords | Ostriv | Cities: Skylines |
|---|---|---|---|---|---|
| Historical/medieval setting | Partial (generic medieval) | Strong | Strong | Partial (18th c. Ukraine) | None (modern) |
| Population as economic system | Strong | Strong | Strong | Strong | Partial (citizens as demand) |
| Organic/gridless layout | Partial | Strong | Strong | Strong | Partial (zoning) |
| Production chains depth | Medium | Medium | Medium | Strong | Low (zoning) |
| Trade (import/export) | Partial (barter merchants) | Strong | Strong | Partial (alpha) | Low |
| Seasons as pressure | Strong | Partial | Strong | Strong | None |
| Combat/warfare | None | Partial (quests) | Strong | None | None |
| Progression/unlocks | Low | Strong | Partial | Partial | Strong (milestones) |
| UI legibility at scale | Medium | Weak (reviews) | Weak (official FAQ) | Weak (anecdotal) | Strong |
| Scope (town vs city vs region) | Town | Town/region | Town/region | Town | City |

## Cross-cutting synthesis

**Common strengths to emulate**
- Tight coupling between population, labor, production, and needs (Banished, Foundation, Manor Lords).
- Legible feedback: demand indicators, budget, service reach (Cities: Skylines).
- Organic, terrain-aware, gridless place-making as a core pleasure (Foundation, Manor Lords, Ostriv).
- Seasons creating recurring planning rhythms (Banished, Manor Lords, Ostriv).
- Trade as a way to specialize and obtain scarce goods (Banished, Foundation, Manor Lords, Ostriv).

**Common pitfalls to avoid**
- Opaque production/output figures (Manor Lords FAQ acknowledges this).
- Legibility lagging behind simulation complexity (Foundation reviews).
- Cognitive overload from detailed logistics without enough diagnosis (Ostriv).
- Over-promising scope (Manor Lords dev explicitly scoped down; Ostriv long EA).
- Traffic/pathfinding scaling issues in large settlements (Banished, Cities: Skylines).

**Differentiation opportunities for "royaume"**
- Combine medieval town-life depth (Ostriv/Manor Lords) with clearer legibility (Cities: Skylines-style indicators).
- Add the planned values/alignment and vices/virtues systems (unique among these).
- Active vs passive buildings split keeps sims focused on businesses that matter.
- Internal price terms (Listing Price vs Market Price) and market days give economic identity.
- Politics optional/later keeps MVP focused; trade system (caravans, theft/piracy) adds external pressure.

## Could not verify
- Player sentiment/sales/comparative performance not assessed.
- Ostriv current feature completeness (roadmap items) not independently audited.
- Foundation population cap and late-game performance ceiling not found in official sources.
- Manor Lords current build state may have changed since cited FAQ.