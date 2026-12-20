# T-044: Inn rework v2 (lodging economy)

Priority: high
Status: backlog

## Goal

Rework the inn from a single town-wide level with visit income into a lodging building with rooms, capacity, appeal, and lodging income. This is a MINOR feature (feat).

## Design decisions from scoping (2026-12-20)

- Capacity is the number of rooms the player builds, not a fixed level. Room count is the source of truth.
- For now a guest stays one night. Variable stay length and player-set length come later, subject to historical research.
- Lodging price: 5 coins per guest per night, subject to historical research.
- Lodging ties into passerbys and happiness.
- The same "capacity = buildable parts" idea should later apply to other businesses. Future work, not this ticket.
- Currency may be renamed from "money" to "coin" (or a historically accurate term) after research. Tracked as an open decision, not this ticket.

## Scope (in)

- Inn room count (`inn_rooms`) replaces `inn_level` as the capacity source. Migration: old save level 1 -> 2 rooms, level 2 -> 3, level 3 -> 4.
- Player can add rooms at a cost (ROOM_COST). Capacity = room count.
- Lodging income per occupied room per night (5 coins), added to the nightly/tick income.
- Occupancy: served passerbys fill rooms up to capacity; empty rooms earn nothing.
- Appeal: room count and the hospitality tech affect passerby spawn rate or visit chance.
- Lodging consumes ale and food from town stock (like a served visit).
- Happiness effect from lodging (bonus when rooms are served, penalty when denied).
- UI: room count, occupied rooms, appeal, add-room cost and button.
- Save/load: persist `inn_rooms` (and migrate old `inn_level`).
- Smoke test: place inn, add a room, check room count and lodging income path.

## Out of scope

- No new building art or sprites.
- No new techs; reuse hospitality, brewing, frugal_construction.
- No variable stay length or player-set length (future).
- No rename of currency (tracked separately).
- No changes to tavern, market, farm, or other businesses.

## Acceptance criteria

- [x] Inn capacity equals the number of rooms built.
- [x] Adding a room increases capacity and costs ROOM_COST.
- [x] Lodging income is earned per occupied room per night (5 coins).
- [x] Appeal affects passerby spawn rate or visit chance.
- [x] Lodging consumes ale and food from town stock.
- [x] Save/load preserves `inn_rooms` and migrates old `inn_level`.
- [x] UI shows room count, occupied rooms, appeal, and add-room cost.
- [x] Smoke test passes.

## Verify

- `\"C:/Program Files/Godot/Godot_v4.8-stable_win64_console.exe\" --headless --path game --script res://tests/smoke.gd` prints `SMOKE PASS`.
- Manual: place inn, add a room, serve a passerby, confirm lodging income and stock change.

## Notes

- Work happens in `royaume-game` (game code). This ticket and plan live in `royaume-hub`.
- Historical research on lodging prices and stay length is pending; values are placeholders.