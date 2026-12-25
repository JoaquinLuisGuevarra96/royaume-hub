# royaume-hub

Docs, research, backlog and session state for Royaume, a medieval town management simulation game.

## Repositories

- [royaume-game](https://github.com/JoaquinLuisGuevarra96/royaume-game): Godot 4.8 game, tests, assets.
- `royaume-hub` (this repo): docs, research, backlog and session state.
- [royaume-wiki](https://github.com/JoaquinLuisGuevarra96/royaume-wiki): design notes and references.

## Folders

- `docs/`: requirements, systems, roadmap, orchestration, manual tests, repo split plan.
- `research/`: benchmarks, historical notes, agent performance log.
- `backlog/`, `inbox/`, `done/`: task board (see `backlog/CONVENTIONS.md`).
- `roles/`, `scripts/`, `AGENTS.md`, `PROJECT.md`: authoritative agent rules and session scripts for all Royaume repos.
- `TODO.md`, `HANDOFF.md`: current state and handoff notes.
- Task tracker: file tickets only (`backlog/`, `inbox/`, `done/`). Do not use GitHub Issues.

## Session start

1. Run `bash scripts/session-open.sh`.
2. Read `HANDOFF.md` and `TODO.md`.
3. Give the Director a short project state summary, then the agenda (see `docs/ORCHESTRATION.md` §6.1 A1.1).

## Game verification

Run in the `royaume-game` repo: smoke test prints `SMOKE PASS`; performance benchmark prints `PERF PASS` below 5.0 ms. Commands are in that repo's `README.md`.

## License

Licensed under the PolyForm Noncommercial License 1.0.0 (see `LICENSE`).
