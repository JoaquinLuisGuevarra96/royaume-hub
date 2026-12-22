# T-061: Passerby flow factors

Priority: medium
Status: done

## Goal

Change the passerby rate with time of day, weather and other factors.

## Context

- Play session 2 (2026-12-21): the Director wants the passerby rate to go up or down with time of day, weather and other factors.
- The spawner uses one fixed interval today (`passerby_spawner.gd`), changed only by one tech.
- Weather does not exist yet (T-054).

## Acceptance criteria

- [x] The spawn rate is higher in the day and lower at night.
- [x] A weather state changes the spawn rate (for example rain lowers it, clear weather raises it).
- [x] The player can see the current rate or its cause (Help panel, dashboard or HUD).
- [x] Smoke test covers day and night rates and one weather effect.

## Verify

- Smoke test checks the spawn interval changes with hour and weather.

## Notes

- Start after T-049 (speed scaling).
- Weather itself is T-054.
- Built 2026-12-21 in `royaume-game` on `feat/passerby-flow-factors-t061` (PR #11, merged ae7c790; commit dd26413).
- Changes: `get_spawn_interval()` doubles the interval at night (before 06:00 or from 18:00) and in rain; the dashboard shows "Spawn: X.Xs (weather, day/night)". Actions menu has a "Toggle Weather" test button.
- Smoke covers day/night and rain intervals (`smoke.gd` T-061 checks).
- Manual check pending: see the rate change in the game (play session 3).
