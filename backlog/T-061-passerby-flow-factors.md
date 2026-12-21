# T-061: Passerby flow factors

Priority: medium
Status: backlog

## Goal

Change the passerby rate with time of day, weather and other factors.

## Context

- Play session 2 (2026-12-21): the Director wants the passerby rate to go up or down with time of day, weather and other factors.
- The spawner uses one fixed interval today (`passerby_spawner.gd`), changed only by one tech.
- Weather does not exist yet (T-054).

## Acceptance criteria

- [ ] The spawn rate is higher in the day and lower at night.
- [ ] A weather state changes the spawn rate (for example rain lowers it, clear weather raises it).
- [ ] The player can see the current rate or its cause (Help panel, dashboard or HUD).
- [ ] Smoke test covers day and night rates and one weather effect.

## Verify

- Smoke test checks the spawn interval changes with hour and weather.

## Notes

- Start after T-049 (speed scaling).
- Weather itself is T-054.
