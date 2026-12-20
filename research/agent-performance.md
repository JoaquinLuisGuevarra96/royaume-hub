# Agent Performance Observation Plan

## Objective

Observe the performance of coding agents working on Royaume over time. Plant a baseline today. Record performance as work happens. Evaluate on a later date.

## Planted Today

- Date planted: 2026-12-20.
- Baseline metrics:
  - Smoke test: `SMOKE PASS`.
  - Performance benchmark: mean about 1.909 ms over 3 runs (perf.gd, 20 buildings, 40 passerbys, 300 iterations).
  - Version: 0.3.0 pending at planting; the repo split moved the game to 0.2.0 in `royaume-game`.
- Log file: `research/agent-performance-log.md`.

## What To Record

Each session appends one entry to the log with:

- Date (ISO 8601).
- Session branch and PR.
- Tasks completed (IDs).
- Smoke test result.
- Performance benchmark result (mean ms, run count).
- Rework count (correction rounds).
- Notes (one short sentence).

## Recording Owner

- Primary: the session agent (self-report at close).
- Secondary: an external check (smoke and perf commands) run by the human or CI.

## Backfill

Sessions done between planting (2026-12-20) and the start of T-042 are added as backfill entries, built from the session history (see `TODO.md` Recent Sessions).

## Evaluation

- Trigger: 10 sessions after the baseline have log entries, or earlier if the Director asks. No fixed date.
- Compare later entries to the baseline.
- Questions to answer:
  - Did smoke stay green across sessions?
  - Did perf mean stay below 5.0 ms?
  - Did rework count stay at or below 1 per session?
- Outcome recorded in `research/agent-performance-log.md` under an "Evaluation" section.

## Out of Scope

- No automated telemetry or dashboards.
- No changes to game code for this plan.