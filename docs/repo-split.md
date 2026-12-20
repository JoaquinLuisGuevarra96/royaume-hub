# Plan: Split Royaume into Three Repos

Status: done (2026-12-20). Repos: JoaquinLuisGuevarra96/royaume-game, royaume-hub, royaume-wiki. Old Royaume repo archived.

## Repos

- game: Godot 4.8 project (game/**), tests, assets.
- wiki: design notes and references (was wiki/).
- hub: documentation, research, decisions, project management (docs/, research/, TODO.md, HANDOFF.md, backlog/, inbox/, done/).

## Steps

1. Create the three new repositories.
2. Move game/** (and game tests) to game repo; keep its .gitignore.
3. Move docs/, research/, TODO.md, HANDOFF.md, backlog/, inbox/, done/ to hub repo.
4. Move wiki content (if any) to wiki repo.
5. Update README in each repo to point to the others.
6. Archive or delete the old combined repo after verification.

## Risks

- Cross-repo links break; update paths in docs.
- Release-please config lives in hub; game repo needs its own versioning.
- Export templates and CI move with the game repo.

## Out of scope

- No code changes in this plan.
