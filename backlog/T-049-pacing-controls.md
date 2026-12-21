# T-049: Pacing controls

Priority: high
Status: backlog

## Goal

Let the player pause, speed up, and see the day and night cycle.

## Context

- The game runs at one speed with no pause.
- Play session 2 (2026-12-21): pause and speed buttons exist, but speed changes only the clock. Passerbys and residents walk at the same speed at 1x, 2x and 4x, and the spawner does not speed up.

## Acceptance criteria

- [ ] The player can pause the game.
- [ ] The player can speed up the game.
- [ ] The day and night cycle is visible.
- [ ] Speed 2x and 4x scale the whole simulation: passerbys and residents move faster, and the passerby spawn timer runs faster, in the same ratio as the clock.
- [ ] Pause still stops walking and spawning.

## Verify

- Smoke test checks passerby, resident and spawner rate at 1x, 2x and 4x.

## Notes

- Rank: 5 of the brainstormed follow-ups.
- Play session 2 added the speed scaling criterion. Passerby rate factors (time of day, weather) are T-061.
