# T-042: Agent performance observation

Priority: medium
Status: backlog

## Goal

Observe how coding agents perform on Royaume over time, compare to the baseline planted on 2026-12-20, and evaluate the result. Plan: `research/agent-performance.md`. Log: `research/agent-performance-log.md`.

## Scope

- Add one short log entry at the end of each session (date, branch/PR, tasks, smoke, perf mean and run count, rework rounds, notes).
- Backfill log entries for the sessions done since 2026-12-20 from the session history.
- Evaluate when 10 sessions after the baseline have entries, or earlier if the Director asks. Do not use a fixed date.
- Record the outcome under an "Evaluation" section in `research/agent-performance-log.md`.

## Out of scope

- No automated telemetry or dashboards.
- No game code changes.

## Acceptance criteria

- [x] `research/agent-performance.md` states the same scope: backfill, evaluation after 10 logged sessions (no fixed date).
- [x] `research/agent-performance-log.md` has entries for all sessions since 2026-12-20.
- [ ] Every new session adds one entry at close.
- [ ] At evaluation: the log has an "Evaluation" section that answers the three questions in the plan and gives an outcome.

## Verify

- `test -f research/agent-performance-log.md && grep -qw "Evaluation" research/agent-performance.md`
- Manual: count the entries in `research/agent-performance-log.md` against `TODO.md` Recent Sessions.
