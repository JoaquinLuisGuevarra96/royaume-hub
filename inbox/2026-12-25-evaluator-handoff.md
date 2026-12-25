# Evaluator handoff (2026-12-25)

Action list for Freebuff from the independent evaluation and post-PR verification track.
This is a note only; the evaluator did not modify game code, docs, or tests.

## Director decisions (settled 2026-12-25)

- **Licensing:** PolyForm Noncommercial 1.0.0 for code in all three repos (allows modding
  and community-made content, reserves commercial rights); CC BY-NC-SA 4.0 for
  `royaume-game/game/assets`. Sprites are generic and not clearly derived from other work.
  Do not add AI attribution trailers (`AGENTS.md:13`).
- **`royaume-wiki`:** populate with player-facing notes distinct from `royaume-hub/docs`.
  No destructive GitHub archive action.
- **`gdlint`:** make blocking only after P1-4 cleanup (`ci.yml` currently has
  `continue-on-error: true` plus `|| true`).

## Exact files to create or edit

### Licensing (P1-1)

- Create `royaume-game/LICENSE`, `royaume-hub/LICENSE`, `royaume-wiki/LICENSE`
  with the full PolyForm Noncommercial 1.0.0 text.
- Create `royaume-game/game/assets/LICENSE` with the full CC BY-NC-SA 4.0 text
  (covers all 10 PNGs in `game/assets/sprites/` plus `game/assets/icon.svg`;
  `.import` files are Godot metadata, not artwork).
- Update `royaume-game/README.md:69-71` and `royaume-hub/README.md:29-31`
  ("Not specified yet.") and add a License section to `royaume-wiki/README.md`.

### State truth (P0-1 / P1-3)

- `royaume-game/README.md:5`: version badge `0.2.0` -> `0.4.0` (or current release).
- `royaume-game/PROJECT.md:15`: "currently 0.3.0" -> `0.4.0`.
- `royaume-game/README.md` Verification commands: add `--headless --path game --import`
  before `smoke.gd`/`perf.gd`. On a clean clone without `--import`, Godot fails with
  `Could not find type "ValuesSystem"/"Economy"/"SaveSystem"`. CI already does this
  (`.github/workflows/ci.yml:31-37`).
- `royaume-game/.gitignore:17`: `export_presets.cfg` is ignored; decide whether to
  commit export presets for T-040 or leave parked.
- `royaume-hub/docs/ORCHESTRATION.md`, `docs/SYSTEMS.md`, `docs/SESSION_HISTORY.md`,
  `docs/THREE_D_GAMESPACE.md`, `backlog/T-058.contract.json`, `done/T-058-*.md`,
  `done/T-069-*.md`, `inbox/2026-12-21-play-session-2.md`: stale `state/`, `Camera2D`,
  `save_9.json`, `bun run`, `lifecycle.md`, `compute-digest.py`, `mutation-check.sh`,
  `check-refs.py`, `src/layout.ts` references (30+ hits).
- `royaume-game/roles/qa-reviewer.md` and `royaume-hub/roles/qa-reviewer.md`: `state/`
  references; `royaume-hub/roles/planner.md` and `scripts/session-close.sh` diverge
  from `royaume-game` copies.
- 12 files in `royaume-hub/done/` still contain unchecked `- [ ]` criteria.

### P0-3 remaining gap (T-093 merged as `eb35516`)

- 27 active `market_ale_stock` / `market_food_stock` references remain in
  `royaume-game/game/scripts/main.gd:182-183,1012-1042,1599-1646,1957-1958`,
  `save_system.gd:53-54,194-195`, and `ui_shell.gd:1148-1210`.
- `main.gd` `sell_produce()` still takes real grain and increments `market_food_stock`
  while real food stock does not change (headless probe: `grain_delta=-1`,
  `market_food_stock_delta=+1`, `real_food_delta=0`); caravan supply still writes to
  the legacy pools. Choose: remove both pools with save/UI migration, or document them
  as a named legacy caravan ledger and align `smoke.gd:4834`'s "Per-building stock only"
  comment with the shipped model.
- `royaume-hub/docs/SYSTEMS.md`, `HANDOFF.md`, `done/T-065-per-building-stock.md`
  must match whichever model ships.

### P0-4 save safety (T-094 / #67 landed on main as `e90e68d` — verified)

- Resolved: `save_system.gd:124-145` writes temp + rename with one backup per slot;
  `save_system.gd:151-178` validates on load, sets descriptive `last_load_error`, and
  falls back to the backup; `economy.gd` validates hauls/stock bounds and types;
  `grid_map.gd` frees stale `_placed_nodes`.
- Verification: import exit 0, `SMOKE PASS` 61 PASS / 0 FAIL (`T-094 AC-1 PASS`,
  242 lines of assertions covering temp/backup, corrupt-save recovery, failed-load
  state preservation, bad-field sanitization, and stale tile node freeing),
  `PERF avg_ms=3.8445` (`PERF PASS`).
- Not explicitly covered by a historical old-format save fixture: missing-field
  defaults are exercised through bad-field sanitization instead.

### Research doc corrections (`royaume-hub/research/historical.md`)

- Line 115: "England and Wales: 2,252 places / 2,464 markets / 2,767 fairs" — these
  three figures are **England only** (Gazetteer Basic Introduction); Wales adds
  141 places / 138 markets / 166 fairs.
- Lines 81 and 185: "~6,500 mills in England by Domesday" — Domesday records
  5,624-6,082 mills; ~6,500 is a later 14th-century figure (Holt 2021).
- Line 146: "carpenters 4d/day by 1360s (vs 3d prescribed)" — the 1351 Statute of
  Labourers listed 2d for carpenters, 3d for other masons, 4d for master masons;
  3d was the pre-plague customary wage, not the statutory rate. Munro dates constant
  4d carpenters' wages from the 1370s.

### UX / T-056

- `royaume-hub/backlog/T-056-accessibility.md` and `HANDOFF.md:36` list the font
  toggle as pending, but it is implemented at `ui_shell.gd:48-50,214-219,888-900`
  (`FONT_SCALES=[1.0,1.25,1.5]`). Colorblind-safe palette and keyboard navigation
  are genuinely absent.

### Wiki (P2)

- Populate `royaume-wiki/README.md` plus player-facing guide/lore/design notes;
  keep distinct from `royaume-hub/docs`.

## Verified baselines (isolated clones, sequential, temp APPDATA)

Godot: `C:\Program Files\Godot\Godot_v4.8-stable_win64_console.exe`;
`--headless --path <copy>\game --import`, then `--script res://tests/smoke.gd` and
`--script res://tests/perf.gd`. Never run smoke/perf concurrently against one APPDATA.

| Commit | Import | Smoke | Perf (5.0 ms limit) |
|---|---|---|---|
| `98b8ca4` (0.4.0) | exit 0 | `SMOKE PASS` 58 / 0 FAIL | `2.4720 ms` |
| `24a8707` (T-091, #64) | exit 0 | `SMOKE PASS` 59 / 0 FAIL, `T-091 AC-1 PASS` | `1.6840 ms` |
| `eb35516` (T-093, #66) | exit 0 | `SMOKE PASS` 60 / 0 FAIL, `T-093 AC-1 PASS` | `1.8845 ms` |

`state-drift-check.py --root C:\Users\joaqu\Repos\Royaume --upstream-game`:
3 PASS, 4 WARN, 2 FAIL (version consistency; distribution basics).

## Open backlog (not analyzer-owned)

- **B1 GUI playtest:** `royaume-hub/docs/manual-tests.md` + `HANDOFF.md` pending
  manual checks; requires a human GUI session and recorded pass/fail with commit hash.
  Headless verification cannot measure feel, layout, or input handling visually.
- **B2b Actions log bodies:** blocked after 3 attempts — `/actions/runs/.../logs`
  returned 403, artifact zip 401, and `gh` is not installed / no token is present.
  Run metadata shows latest main CI `51753954381` with `GDScript lint (warning)`
  and `Headless smoke checks` both success; log bodies, flakiness, fork secret-scan
  behavior, and gitleaks licensing remain unverified.
- **B3 Formal legal advice on AI-generated sprite title:** no generator/model ToS,
  prompts, or human-editing record exists; PNGs carry zero license/provenance chunks.
  License-terms check (not legal advice): PolyForm NC 1.0.0 reserves commercial
  purposes and grants modding/new works, includes a patent license, and requires a
  `Required Notice:` copyright line; its Distribution License is **not** expressly
  qualified by "permitted purpose", an ambiguity still open upstream
  (polyformproject/polyform-licenses#87). If preventing commercial redistribution
  of unchanged copies matters, a custom clause is needed — PolyForm Strict forbids
  changes and would block modding. CC BY-NC-SA 4.0 requires attribution,
  noncommercial use, and share-alike on adapted sprites. U.S. Copyright Office
  2023 guidance / 2025 report: fully AI-generated material lacks human authorship,
  so human selection, arrangement, or editing is what supports copyright claims.
- **B4 Remaining uncited historical claims:** spot-check complete on the claims
  used by game mechanics (three-field, Gazetteer counts and market days, Henham
  yields, HistoryExtra prices, Cologne walls, Postan quote, tally sticks,
  year-and-a-day custom, Munro wool 25,480 sacks / 110,400 broadcloths, Genoese
  galley Bruges 1277). No further numeric errors found beyond the three corrections
  above; primary manorial records remain unconsulted.
