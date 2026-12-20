# Agent Performance Observation Plan

## Objective

Observe the performance of coding agents working on Royaume over time. Plant a baseline today. Record performance as work happens. Evaluate on a later date.

## Planted Today

- Date planted: 2026-12-20.
- Baseline metrics:
  - Smoke test: `SMOKE PASS`.
  - Performance benchmark: mean about 1.909 ms over 3 runs (perf.gd, 20 buildings, 40 passerbys, 300 iterations).
  - Version: 0.3.0 (release-please pending).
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

## Evaluation

- Evaluation date: 2027-01-20 (30 days after planting).
- Compare later entries to the baseline.
- Questions to answer:
  - Did smoke stay green across sessions?
  - Did perf mean stay below 5.0 ms?
  - Did rework count stay at or below 1 per session?
- Outcome recorded in `research/agent-performance-log.md` under an "Evaluation" section.

## Out of Scope

- No automated telemetry or dashboards.
- No changes to game code for this plan.